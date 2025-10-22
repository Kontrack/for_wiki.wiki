# Outline
**접속 주소**  
[library.kontrack.kr](https://library.kontrack.kr)

---

**목표**
- 도서관 관리 시스템 웹 애플리케이션 구현
- 일반 사용자와 관리자로 구분된 역할 기반 접근 제어 구현
- 도서 대출/반납, 검색, 통계 기능을 포함한 종합적인 도서 관리 시스템 개발

---

# 0. System Overview

## 0-1. 기존 환경
집에서 개인 워크스테이션을 운용 중이며, kontrack.kr이라는 도메인을 보유하고 있다.
이를 활용하여 기존 도메인에 library.kontrack.kr라는 DNS 레코드를 새롭게 할당하고,
해당 레코드를 도서관 관리 시스템 전용 서버 컨테이너 환경과 연결하였다.

워크스테이션은 Ubuntu 24.04 LTS 기반으로 동작하며,
Docker 및 Docker Compose를 이용해 각 서비스(백엔드, MySQL, Nginx Reverse Proxy 등)를 컨테이너 단위로 관리한다.
또한 SSL 인증서는 Let’s Encrypt를 통해 자동 발급·갱신되도록 설정하여,
HTTPS 기반의 안전한 통신이 가능하도록 구성하였다.

library.kontrack.kr 도메인은 내부적으로 kontrack 메인 네트워크(kontrack-network) 및
별도의 library 전용 네트워크(library-network) 와 연동되며,
두 프로젝트(kontrack 및 library)가 독립적으로 동작하면서도 필요한 경우 상호 통신할 수 있도록 network bridge를 구성하였다.

## 0-2. Relational Schema
![assignment2_1_2022086244_김건_pages-to-jpg-0002](https://github.com/user-attachments/assets/3658b2c7-4a77-41d6-82bd-9d0936317aa0)

### Core Design Principles

1. **Normalization**
   - 도서와 저자는 Many-to-Many 관계 → `book_authors` 중간 테이블 사용
   - 도서와 카테고리도 Many-to-Many 관계 → `book_categories` 중간 테이블 사용
   - 한 권의 책(book)이 여러 개의 사본(book_copies)을 가질 수 있도록 분리

2. **Constraints**
   - `users.id`: PRIMARY KEY로 동시 가입 시 중복 방지
   - `authors.name`, `categories.name`: UNIQUE 제약으로 중복 저자/카테고리 방지
   - 모든 외래키는 `ON DELETE CASCADE`로 참조 무결성 유지

3. **Index Optimization**
   - 검색 빈도가 높은 컬럼에 인덱스 추가 (title, name, checkout_at 등)
   - JOIN 성능 향상을 위한 foreign key index

### Dummy Data
- **사용자**: user1\~user10 (일반 사용자 10명), admin1\~admin5 (관리자 5명)  
***디버깅의 편의성을 위해 비밀번호는 user1234 및 admin1234로 통일하였으며, 암호화는 적용하지 않고 모두 평문으로 db에 저장하였다.**
- **도서**: 64권 (전 카테고리 커버, 다양한 저자/출판연도)
- **카테고리**: 소설, 판타지, SF, 역사, 자기계발, 경제/경영, 과학, 예술, 철학, 심리학
- **저자**: 57명 (한국/외국 작가 포함, 김영하는 복수 도서 저자)
- **대출 기록**: 100건 이상 (현재 대출 중 43건, 과거 반납 완료 다수)
- **특수 케이스**:
  - 5권은 모든 사본이 대출 중 (대출 불가 상태 테스트용)
  - 각 사용자는 최대 3권까지만 대출 중 (제한 테스트)
  - 연체 기록 포함 (연체 로직 테스트용)

---

# 1. 기술 스택 및 시스템 구조

## 1-1. 기술 스택

### Backend
- **Node.js (Express.js)**: RESTful API 서버
- **MySQL 8.0**: 관계형 데이터베이스
- **mysql2**: Node.js MySQL 드라이버 (Promise 기반)

### Frontend
- **HTML/CSS/JavaScript (Vanilla)**: 순수 웹 기술 사용
- **SPA (Single Page Application)**: 클라이언트 사이드 라우팅

### Infrastructure
- **Docker & Docker Compose**: 컨테이너 오케스트레이션
- **Nginx**: 웹 서버 + 리버스 프록시
- **Let's Encrypt**: SSL/TLS 인증서

## 1-2. 시스템 아키텍처

```
[Client Browser]
      ↓ HTTPS (443)
[Nginx Container]
      ↓ HTTP Proxy (/api/*)
[library-backend Container] ←→ [library-mysql Container]
      ↓                              ↓
[Node.js/Express]              [MySQL 8.0]
      ↓                              ↓
  Port 3000                      Port 3306
```

### 네트워크 구성
```yaml
networks:
  library-network:
    driver: bridge
  # kontrack-nginx 컨테이너도 library-network에 연결됨
```

- `library-backend`와 `library-mysql`은 `library-network`에서 통신
- 기존 `kontrack-nginx` 컨테이너가 `library-network`에 external로 연결
- Nginx는 `/api/*` 요청을 `library-backend:3000`으로 프록시

---

# 2. JavaScript 구현부

## 2-1. 클라이언트 사이드 (Frontend)

### config.js - API 호출 헬퍼

이 파일은 백엔드 API와의 통신을 추상화하고, 사용자 세션 관리를 담당하는 유틸리티 함수들을 제공한다.

```javascript
const API_BASE_URL = '/api'; // Nginx가 /api를 백엔드로 프록시

async function apiCall(endpoint, options = {}) {
    const url = `${API_BASE_URL}${endpoint}`;
    const defaultHeaders = {
        'Content-Type': 'application/json',
    };

    const response = await fetch(url, {
        ...options,
        headers: {
            ...defaultHeaders,
            ...options.headers,
        },
    });

    const data = await response.json();

    if (!response.ok) {
        throw new Error(data.message || 'API 호출 오류');
    }
    return data;
}
```

**주요 기능**:
1. **API Base URL 설정**: Nginx 리버스 프록시를 통해 `/api` 경로로 요청
   - 프론트엔드: `https://library.kontrack.kr/api/books`
   - Nginx가 `http://library-backend:3000/api/books`로 프록시
   - Same-Origin Policy를 만족하여 CORS 문제 없이 통신

2. **Fetch API Wrapper**: 
   - `options` 객체로 HTTP 메서드, body, 헤더 등을 유연하게 전달
   - 모든 요청에 `Content-Type: application/json` 헤더 자동 추가
   - Spread Operator(`...`)를 사용하여 기본 헤더와 커스텀 헤더 병합

3. **에러 처리**:
   - HTTP 상태 코드가 200번대가 아니면 에러 throw
   - 백엔드의 에러 메시지를 프론트엔드로 전달
   - `try-catch` 블록에서 일관된 에러 핸들링 가능

4. **사용 예시**:
```javascript
// GET 요청
const books = await apiCall('/books');

// POST 요청
const result = await apiCall('/auth/login', {
    method: 'POST',
    body: JSON.stringify({ id: 'user1', password: 'user1234' })
});
```

### main.js - 메인 로직

`main.js`는 SPA(Single Page Application) 방식으로 동작하는 메인 페이지의 모든 클라이언트 로직을 담당한다. 페이지 전환, API 호출, DOM 조작, 이벤트 처리 등을 수행한다.

#### 1. 도서 검색 (다중 검색 타입)

사용자가 입력한 검색어와 선택한 옵션(검색 타입, 정렬 기준, 카테고리 필터)을 조합하여 백엔드 API에 쿼리를 전송하고, 결과를 테이블 형태로 렌더링한다.

```javascript
async function searchBooks() {
    try {
        // 1. DOM에서 사용자 입력값 추출
        const searchTerm = document.getElementById('searchInput')?.value || '';
        const searchType = document.getElementById('searchType')?.value || 'title';
        const sortBy = document.getElementById('sortBy')?.value || 'title';
        const filterCategory = document.getElementById('filterCategory')?.value || '';
        
        // 2. URLSearchParams를 사용하여 쿼리 스트링 생성
        const params = new URLSearchParams({
            search: searchTerm,
            searchType: searchType,  // title, author, category
            sortBy: sortBy,
            sortOrder: 'ASC'
        });
        
        // 3. 카테고리 필터가 설정되어 있으면 추가
        if (filterCategory && filterCategory !== 'all') {
            params.append('categoryId', filterCategory);
        }
        
        // 4. API 호출 및 결과 렌더링
        const response = await apiCall(`/books?${params}`);
        if (response.success) {
            allBooks = response.books;  // 전역 변수에 저장 (추가 필터링 용도)
            renderBooksTable(allBooks);  // DOM 업데이트
        }
    } catch (error) {
        console.error('도서 검색 오류:', error);
        alert('도서 목록을 불러올 수 없습니다.');
    }
}
```

**주요 로직**:
1. **Optional Chaining(`?.`)**: `getElementById`가 `null`을 반환해도 에러 없이 처리
2. **Nullish Coalescing(`||`)**: 값이 없으면 기본값 사용
3. **URLSearchParams**: URL 쿼리 스트링을 안전하게 생성 (자동 인코딩)
4. **조건부 파라미터 추가**: 카테고리가 선택된 경우에만 `categoryId` 추가
5. **전역 상태 관리**: `allBooks` 변수에 결과를 저장하여 클라이언트 사이드 필터링 가능
6. **에러 처리**: `try-catch`로 네트워크 오류나 API 오류를 사용자에게 알림

**API 요청 예시**:
```
GET /api/books?search=해리포터&searchType=title&sortBy=title&sortOrder=ASC&categoryId=2
```

#### 2. 도서 대출

도서 대출은 2단계로 이루어진다: (1) 대출 가능한 사본 조회, (2) 대출 요청. 이 과정에서 낙관적 UI 업데이트를 통해 사용자 경험을 향상시킨다.

```javascript
async function borrowBook(bookId) {
    try {
        // 1. 해당 도서의 모든 사본 조회
        const copiesResponse = await apiCall(`/books/${bookId}/copies`);
        if (!copiesResponse.success || copiesResponse.copies.length === 0) {
            alert('대출 가능한 사본이 없습니다.');
            return;
        }
        
        // 2. 대출 가능한(available) 사본 찾기
        const availableCopy = copiesResponse.copies.find(c => c.status === 'available');
        if (!availableCopy) {
            alert('현재 대출 가능한 사본이 없습니다.');
            return;
        }
        
        // 3. 대출 요청 (POST)
        const response = await apiCall('/loans/checkout', {
            method: 'POST',
            body: JSON.stringify({
                userId: currentUser.id,    // 전역 변수에서 가져옴
                copyId: availableCopy.id   // 선택한 사본 ID
            })
        });
        
        // 4. 성공 시 즉시 내 대출 페이지로 이동 (낙관적 UI 업데이트)
        if (response.success) {
            alert('대출이 완료되었습니다.');
            navigateToPage('mybooks'); // SPA 라우팅으로 페이지 전환
        }
    } catch (error) {
        // 백엔드에서 전달한 에러 메시지 표시 (예: "최대 3권까지만 대출 가능합니다.")
        alert(error.message || '대출에 실패했습니다.');
    }
}
```

**주요 로직**:
1. **2단계 API 호출**:
   - 1단계: GET `/books/${bookId}/copies` - 모든 사본 조회
   - 2단계: POST `/loans/checkout` - 대출 요청
   - 두 단계로 나눈 이유: 클라이언트에서 대출 가능 여부를 미리 확인하여 불필요한 요청 방지

2. **Array.find()**: 배열에서 조건을 만족하는 첫 번째 요소 반환
   ```javascript
   const availableCopy = copies.find(c => c.status === 'available');
   // copies = [{ id: 1, status: 'borrowed' }, { id: 2, status: 'available' }]
   // availableCopy = { id: 2, status: 'available' }
   ```

3. **조기 반환(Early Return)**: 조건을 만족하지 않으면 즉시 함수 종료
   - 깊은 중첩을 피하고 코드 가독성 향상

4. **낙관적 UI 업데이트**: 대출 성공 시 즉시 내 대출 페이지로 이동
   - 페이지 전환 시 `loadMyLoans()` 자동 호출로 최신 데이터 로드
   - 사용자가 추가 액션 없이 결과 확인 가능

5. **전역 상태 사용**: `currentUser` 전역 변수에서 로그인한 사용자 정보 참조

## 2-2. 서버 사이드 (Backend)

### server.js - Express 서버 설정

Node.js의 Express 프레임워크를 사용하여 RESTful API 서버를 구성한다. 미들웨어 체인으로 요청을 처리하며, 라우터를 모듈화하여 관심사를 분리한다.

```javascript
const express = require('express');
const app = express();

// 1. Body Parser 미들웨어 (JSON 및 URL-encoded 데이터 파싱)
app.use(express.json({ charset: 'utf-8' }));
app.use(express.urlencoded({ extended: true, charset: 'utf-8' }));

// 2. 전역 미들웨어 (모든 응답에 UTF-8 헤더 강제 적용)
app.use((req, res, next) => {
  res.setHeader('Content-Type', 'application/json; charset=utf-8');
  next();  // 다음 미들웨어로 제어 전달
});

// 3. 라우터 등록 (모듈화된 API 엔드포인트)
app.use('/api/auth', require('./routes/auth'));       // 인증 관련
app.use('/api/books', require('./routes/books'));     // 도서 관련
app.use('/api/loans', require('./routes/loans'));     // 대출/반납
app.use('/api/stats', require('./routes/stats'));     // 통계
app.use('/api/admin', require('./routes/admin'));     // 관리자

// 4. 서버 시작
const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

**주요 개념**:

1. **미들웨어 체인**: Express는 요청을 여러 미들웨어를 거쳐 처리
   ```
   요청 → body parser → charset 설정 → 라우터 → 응답
   ```

2. **Body Parser**:
   - `express.json()`: `Content-Type: application/json` 요청의 body를 파싱하여 `req.body`에 저장
   - `express.urlencoded()`: HTML 폼 데이터를 파싱 (extended: true는 중첩 객체 허용)
   - `charset: 'utf-8'`: 한글 등 유니코드 문자 처리

3. **전역 미들웨어**:
   - 모든 응답에 `Content-Type: application/json; charset=utf-8` 헤더 추가
   - 한글 깨짐 문제 해결의 핵심
   - `next()` 호출로 다음 미들웨어로 제어 전달

4. **라우터 모듈화**:
   - 각 도메인별로 파일 분리 (`routes/auth.js`, `routes/books.js` 등)
   - 유지보수성 향상 및 코드 재사용성 증가
   - 예: `/api/auth/login` 요청 → `routes/auth.js`의 `/login` 핸들러 실행

5. **환경 변수**: `process.env.PORT`로 포트를 동적으로 설정
   - 개발: 3000번 포트
   - 프로덕션: Docker 환경 변수로 설정 가능

**요청 흐름 예시**:
```
POST /api/auth/login
└→ express.json() → body 파싱 (req.body = { id: 'user1', password: 'user1234' })
   └→ charset 미들웨어 → res.setHeader('Content-Type', 'application/json; charset=utf-8')
      └→ auth 라우터 → /login 핸들러 실행
         └→ 응답: { success: true, user: {...} }
```

---

# 3. Docker 및 Nginx 설정

## 3-1. Docker Compose 구성

### docker-compose.yml
```yaml
services:
  library-mysql:
    image: mysql:8.0
    container_name: library-mysql
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:-library2024}
      MYSQL_DATABASE: library
      TZ: Asia/Seoul
    command:
      --character-set-server=utf8mb4
      --collation-server=utf8mb4_unicode_ci
      --skip-character-set-client-handshake
      --init-connect='SET NAMES utf8mb4'
    volumes:
      - library_mysql_data:/var/lib/mysql
      - ./init.sql:/docker-entrypoint-initdb.d/01-init.sql
      - ./dummy_data.sql:/docker-entrypoint-initdb.d/02-dummy_data.sql
    ports:
      - "3307:3306"
    networks:
      - library-network
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-p${MYSQL_ROOT_PASSWORD:-library2024}"]
      interval: 10s
      timeout: 5s
      retries: 5

  library-backend:
    build: ./backend
    container_name: library-backend
    restart: unless-stopped
    env_file:
      - ./backend/.env
    ports:
      - "3001:3000"
    depends_on:
      library-mysql:
        condition: service_healthy
    networks:
      - library-network
    volumes:
      - ./backend:/app
      - /app/node_modules

networks:
  library-network:
    driver: bridge

volumes:
  library_mysql_data:
    driver: local
```

**핵심 포인트**:
1. **한글 인코딩**: `--character-set-server=utf8mb4`, `--collation-server=utf8mb4_unicode_ci`
2. **Health Check**: MySQL이 완전히 시작될 때까지 backend 대기
3. **초기화**: `init.sql`, `dummy_data.sql`을 자동 실행

## 3-2. Nginx 설정

### nginx.conf (library.kontrack.kr 서버 블록)
```nginx
# HTTPS 서버
server {
    listen 443 ssl http2;
    server_name library.kontrack.kr;
    
    # SSL 인증서
    ssl_certificate /etc/letsencrypt/live/kontrack.kr/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/kontrack.kr/privkey.pem;
    
    # 정적 파일 서빙
    root /usr/share/nginx/html/library;
    index index.html;
    
    # Clean URL 라우팅
    location = / {
        return 301 /login;
    }
    
    location = /login {
        try_files /index.html =404;
    }
    
    location = /register {
        try_files /register.html =404;
    }
    
    location = /main {
        try_files /main.html =404;
    }
    
    # API 프록시 (백엔드 연결)
    location /api/ {
        proxy_pass http://library-backend:3000/api/;
        proxy_http_version 1.1;
        
        # 헤더 전달
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # 타임아웃 설정
        proxy_read_timeout 60s;
        proxy_send_timeout 60s;
        proxy_connect_timeout 60s;
    }
    
    location / {
        return 404;
    }
    
    error_page 404 /login;
}
```

**핵심 기능**:
1. **리버스 프록시**: `/api/*` 요청을 backend 컨테이너로 전달
2. **Clean URL**: `.html` 확장자 없이 `/login`, `/register`, `/main` 접근
3. **SPA 라우팅**: 404 에러 시 `/login`으로 리다이렉트

---

# 4. 주요 기능 및 SQL 구현부

## 4-1. 회원가입 및 로그인

### 회원가입 (auth.js)
```javascript
router.post('/register', async (req, res) => {
  const connection = await db.getConnection();
  
  try {
    const { id, name, password, role, adminCode } = req.body;
    
    // 관리자 가입 시 추가 코드 검증
    if (role === 'admin') {
      const ADMIN_CODE = process.env.ADMIN_CODE || '2022086244';
      if (adminCode !== ADMIN_CODE) {
        return res.status(403).json({ 
          success: false, 
          message: '관리자 가입 코드가 올바르지 않습니다.' 
        });
      }
    }
    
    await connection.beginTransaction();
    
    // PRIMARY KEY로 동시성 제어
    await connection.execute(
      'INSERT INTO users (id, name, password, role) VALUES (?, ?, ?, ?)',
      [id, name, password, role || 'user']
    );
    
    await connection.commit();
    
    res.status(201).json({ 
      success: true, 
      message: '회원가입이 완료되었습니다.',
      userId: id
    });
    
  } catch (error) {
    await connection.rollback();
    
    // PRIMARY KEY 중복 시 에러 처리
    if (error.code === 'ER_DUP_ENTRY') {
      return res.status(400).json({ 
        success: false, 
        message: '이미 사용 중인 아이디입니다.' 
      });
    }
    
    res.status(500).json({ 
      success: false, 
      message: '회원가입 중 오류가 발생했습니다.' 
    });
  } finally {
    connection.release();
  }
});
```

**동시성 제어 메커니즘**:
1. `id` 컬럼이 PRIMARY KEY → 데이터베이스 수준에서 중복 방지
2. 두 사용자가 동시에 같은 ID로 가입 시도 → 한 명만 성공, 나머지는 `ER_DUP_ENTRY` 에러
3. Transaction 사용으로 atomicity 보장

### 로그인 (auth.js)
```javascript
router.post('/login', async (req, res) => {
  try {
    const { id, password } = req.body;
    
    const [users] = await db.execute(
      'SELECT id, name, role FROM users WHERE id = ? AND password = ?',
      [id, password]
    );
    
    if (users.length === 0) {
      return res.status(401).json({ 
        success: false, 
        message: '아이디 또는 비밀번호가 올바르지 않습니다.' 
      });
    }
    
    const user = users[0];
    
    res.json({ 
      success: true, 
      message: '로그인 성공',
      user: {
        id: user.id,
        name: user.name,
        role: user.role
      }
    });
    
  } catch (error) {
    console.error('로그인 오류:', error);
    res.status(500).json({ 
      success: false, 
      message: '로그인 중 오류가 발생했습니다.' 
    });
  }
});
```

**보안 고려사항**:
- **Prepared Statement** 사용으로 SQL Injection 방지
- 실제 프로덕션에서는 bcrypt 등으로 비밀번호 해싱 필요 (과제에서는 평문 저장)

## 4-2. 도서 검색 및 조회

### 도서 목록 조회 (books.js)

도서 목록 API는 복잡한 JOIN과 집계 함수를 사용하여 도서, 저자, 카테고리, 사본 정보를 한 번의 쿼리로 조회한다. 또한 동적 쿼리 생성을 통해 다양한 검색 및 필터 조건을 지원한다.

```javascript
router.get('/', async (req, res) => {
  try {
    // 1. 쿼리 파라미터 추출 (기본값 설정)
    const { 
      search = '',                // 검색어
      searchType = 'title',       // 검색 타입: title, author, category
      sortBy = 'title',           // 정렬 기준
      sortOrder = 'ASC',          // 정렬 순서: ASC, DESC
      categoryId = ''             // 카테고리 필터
    } = req.query;
    
    // 2. 기본 SELECT 쿼리 (모든 도서와 관련 정보 조회)
    let query = `
      SELECT DISTINCT
        b.id,
        b.title,
        b.published_year,
        GROUP_CONCAT(DISTINCT a.name ORDER BY a.name SEPARATOR ', ') as authors,
        GROUP_CONCAT(DISTINCT c.name ORDER BY c.name SEPARATOR ', ') as categories,
        COUNT(DISTINCT bc.id) as total_copies,
        COUNT(DISTINCT CASE WHEN bc.status = 'available' THEN bc.id END) as available_copies
      FROM books b
      LEFT JOIN book_authors ba ON b.id = ba.book_id
      LEFT JOIN authors a ON ba.author_id = a.id
      LEFT JOIN book_categories bcat ON b.id = bcat.book_id
      LEFT JOIN categories c ON bcat.category_id = c.id
      LEFT JOIN book_copies bc ON b.id = bc.book_id
    `;
    
    // 3. 동적 WHERE 절 생성을 위한 배열
    const params = [];        // Prepared Statement 파라미터
    const conditions = [];    // WHERE 조건들
    
    // 4. 검색 조건 추가 (검색어가 있는 경우만)
    if (search) {
      if (searchType === 'title') {
        conditions.push('b.title LIKE ?');
        params.push(`%${search}%`);  // 부분 일치 검색 (LIKE %검색어%)
      } else if (searchType === 'author') {
        conditions.push('a.name LIKE ?');
        params.push(`%${search}%`);
      } else if (searchType === 'category') {
        conditions.push('c.name LIKE ?');
        params.push(`%${search}%`);
      }
    }
    
    // 5. 카테고리 필터 추가 (선택된 경우만)
    if (categoryId) {
      conditions.push('bcat.category_id = ?');
      params.push(categoryId);
    }
    
    // 6. WHERE 절 결합 (조건이 있는 경우만)
    if (conditions.length > 0) {
      query += ' WHERE ' + conditions.join(' AND ');
    }
    
    // 7. GROUP BY로 중복 제거 (JOIN으로 인한 row 증가 처리)
    query += ' GROUP BY b.id, b.title, b.published_year';
    
    // 8. 정렬 조건 추가
    if (sortBy === 'title') {
      query += ` ORDER BY b.title ${sortOrder}`;
    } else if (sortBy === 'published_year') {
      query += ` ORDER BY b.published_year ${sortOrder}`;
    } else if (sortBy === 'author') {
      query += ` ORDER BY authors ${sortOrder}`;  // GROUP_CONCAT 결과로 정렬
    } else if (sortBy === 'category') {
      query += ` ORDER BY categories ${sortOrder}`;
    }
    
    // 9. 쿼리 실행
    const [books] = await db.execute(query, params);
    
    // 10. 응답 데이터 가공 (대출 가능 여부 추가)
    res.json({ 
      success: true, 
      books: books.map(book => ({
        ...book,
        canBorrow: book.available_copies > 0  // available_copies > 0이면 대출 가능
      }))
    });
    
  } catch (error) {
    console.error('도서 목록 조회 오류:', error);
    res.status(500).json({ 
      success: false, 
      message: '도서 목록 조회 중 오류가 발생했습니다.' 
    });
  }
});
```

**주요 로직 상세 설명**:

1. **구조 분해 할당 + 기본값**:
   ```javascript
   const { search = '', searchType = 'title' } = req.query;
   ```
   - `req.query`는 URL 쿼리 스트링 파라미터 (예: `?search=해리포터&searchType=title`)
   - 값이 없으면 기본값 사용 (예: `search`가 없으면 빈 문자열)

2. **GROUP_CONCAT 집계 함수**:
   ```sql
   GROUP_CONCAT(DISTINCT a.name ORDER BY a.name SEPARATOR ', ') as authors
   ```
   - 여러 저자를 쉼표로 구분된 하나의 문자열로 결합
   - 예: `"김영하, 박완서, 이문열"`
   - `DISTINCT`로 중복 제거, `ORDER BY`로 알파벳 순 정렬

3. **COUNT with CASE WHEN**:
   ```sql
   COUNT(DISTINCT CASE WHEN bc.status = 'available' THEN bc.id END) as available_copies
   ```
   - `status`가 `'available'`인 사본만 카운트
   - `DISTINCT`로 중복 카운트 방지

4. **LEFT JOIN 사용 이유**:
   - `INNER JOIN` 사용 시: 저자/카테고리가 없는 도서는 결과에서 제외됨
   - `LEFT JOIN` 사용 시: 저자/카테고리가 없어도 도서는 조회됨 (NULL로 표시)

5. **동적 쿼리 생성 패턴**:
   ```javascript
   const conditions = [];
   const params = [];
   if (search) {
     conditions.push('b.title LIKE ?');
     params.push(`%${search}%`);
   }
   query += ' WHERE ' + conditions.join(' AND ');
   ```
   - 조건에 따라 WHERE 절을 동적으로 생성
   - SQL Injection 방지를 위해 Prepared Statement 사용
   - `conditions` 배열을 `AND`로 결합하여 복잡한 쿼리 구성

6. **GROUP BY 필요성**:
   - 여러 테이블을 JOIN하면 1개 도서가 N개 row로 증가 (Cartesian Product)
   - 예: 도서 1개 + 저자 2명 + 카테고리 3개 = 6개 row
   - `GROUP BY`로 도서 ID별로 그룹화하여 1개 row로 축약

7. **Spread Operator + 추가 필드**:
   ```javascript
   books.map(book => ({
     ...book,                         // 기존 필드 복사
     canBorrow: book.available_copies > 0  // 새 필드 추가
   }))
   ```
   - 각 도서 객체에 `canBorrow` 필드 추가
   - 프론트엔드에서 대출 버튼 활성화/비활성화에 사용

**SQL 핵심 기법**:
1. **GROUP_CONCAT**: 여러 저자/카테고리를 하나의 문자열로 결합
2. **LEFT JOIN**: 저자/카테고리가 없는 도서도 조회 가능
3. **CASE WHEN**: 대출 가능한 사본 수 계산
4. **동적 쿼리 생성**: 검색 타입과 필터에 따라 WHERE 절 동적 구성
5. **Prepared Statement**: SQL Injection 방지

### 인기 도서 차트 (books.js)
```javascript
router.get('/charts/popular', async (req, res) => {
  try {
    const { categoryId } = req.query;
    
    // 서브쿼리로 대출 수 먼저 계산
    let query = `
      SELECT 
        b.id,
        b.title,
        GROUP_CONCAT(DISTINCT a.name ORDER BY a.name SEPARATOR ', ') as authors,
        GROUP_CONCAT(DISTINCT c.name ORDER BY c.name SEPARATOR ', ') as categories,
        COALESCE(loan_counts.loan_count, 0) as loan_count
      FROM books b
      LEFT JOIN book_authors ba ON b.id = ba.book_id
      LEFT JOIN authors a ON ba.author_id = a.id
      LEFT JOIN book_categories bcat ON b.id = bcat.book_id
      LEFT JOIN categories c ON bcat.category_id = c.id
      LEFT JOIN (
        SELECT bc.book_id, COUNT(DISTINCT l.id) as loan_count
        FROM book_copies bc
        JOIN loans l ON bc.id = l.copy_id
        WHERE l.checkout_at >= DATE_SUB(NOW(), INTERVAL 3 MONTH)
        GROUP BY bc.book_id
      ) loan_counts ON b.id = loan_counts.book_id
    `;
    
    const params = [];
    
    if (categoryId) {
      query += ` WHERE bcat.category_id = ?`;
      params.push(categoryId);
    }
    
    query += `
      GROUP BY b.id, b.title, loan_counts.loan_count
      HAVING loan_count > 0
      ORDER BY loan_count DESC
      LIMIT 10
    `;
    
    const [books] = await db.execute(query, params);
    
    res.json({ 
      success: true, 
      books 
    });
    
  } catch (error) {
    console.error('인기 도서 차트 조회 오류:', error);
    res.status(500).json({ 
      success: false, 
      message: '인기 도서 차트 조회 중 오류가 발생했습니다.' 
    });
  }
});
```

**SQL 핵심 기법**:
1. **서브쿼리**: `loan_counts`를 먼저 계산하여 중복 카운트 방지
2. **DATE_SUB**: 최근 3개월 데이터만 필터링
3. **COALESCE**: NULL 대신 0 반환
4. **HAVING**: GROUP BY 후 필터링

## 4-3. 도서 대출/반납

### 대출 처리 (loans.js)

대출 처리는 도서관 시스템의 가장 핵심적인 비즈니스 로직으로, 여러 단계의 검증과 Transaction을 통해 데이터 일관성을 보장한다. Connection Pool에서 연결을 가져와 Transaction을 시작하고, 모든 검증을 통과한 후에만 대출을 실행한다.

```javascript
router.post('/checkout', async (req, res) => {
  // 1. Connection Pool에서 개별 연결 획득 (Transaction 사용을 위해 필요)
  const connection = await db.getConnection();
  
  try {
    const { userId, copyId } = req.body;
    
    // 2. Transaction 시작 (모든 작업이 atomic하게 실행되도록 보장)
    await connection.beginTransaction();
    
    // ===== 검증 단계 1: 연체 상태 확인 =====
    const [overdueLoans] = await connection.execute(`
      SELECT id 
      FROM loans 
      WHERE user_id = ? 
        AND returned_at IS NULL          -- 반납하지 않은 대출
        AND DATEDIFF(NOW(), due_at) > 0  -- 반납 기한이 지남 (연체)
      LIMIT 1                            -- 하나라도 있으면 됨
    `, [userId]);
    
    if (overdueLoans.length > 0) {
      await connection.rollback();  // Transaction 취소
      return res.status(403).json({ 
        success: false, 
        message: '연체 중인 도서가 있어 대출할 수 없습니다.' 
      });
    }
    
    // ===== 검증 단계 2: 최대 대출 권수 확인 (최대 3권) =====
    const [currentLoans] = await connection.execute(`
      SELECT COUNT(*) as count 
      FROM loans 
      WHERE user_id = ? 
        AND returned_at IS NULL  -- 현재 대출 중인 도서만 카운트
    `, [userId]);
    
    if (currentLoans[0].count >= 3) {
      await connection.rollback();
      return res.status(403).json({ 
        success: false, 
        message: '최대 3권까지만 대출 가능합니다.' 
      });
    }
    
    // ===== 검증 단계 3: 사본 상태 확인 =====
    const [copies] = await connection.execute(`
      SELECT bc.id, bc.book_id, bc.status 
      FROM book_copies bc 
      WHERE bc.id = ?
    `, [copyId]);
    
    // 사본이 존재하지 않는 경우
    if (copies.length === 0) {
      await connection.rollback();
      return res.status(404).json({ 
        success: false, 
        message: '사본을 찾을 수 없습니다.' 
      });
    }
    
    // 사본이 이미 대출 중인 경우 (status가 'borrowed')
    if (copies[0].status !== 'available') {
      await connection.rollback();
      return res.status(403).json({ 
        success: false, 
        message: '대출 가능한 상태가 아닙니다.' 
      });
    }
    
    // ===== 검증 단계 4: 중복 대출 방지 (같은 책의 다른 사본 대출 불가) =====
    const [sameBookLoans] = await connection.execute(`
      SELECT l.id 
      FROM loans l
      JOIN book_copies bc ON l.copy_id = bc.id
      WHERE l.user_id = ? 
        AND bc.book_id = ?         -- 같은 도서인지 확인
        AND l.returned_at IS NULL  -- 반납하지 않은 대출
      LIMIT 1
    `, [userId, copies[0].book_id]);
    
    if (sameBookLoans.length > 0) {
      await connection.rollback();
      return res.status(403).json({ 
        success: false, 
        message: '동일한 책을 2권 이상 대출할 수 없습니다.' 
      });
    }
    
    // ===== 대출 실행 =====
    // 5-1. 대출 날짜 및 반납 기한 계산
    const checkoutAt = new Date();
    const dueAt = new Date(checkoutAt);
    dueAt.setDate(dueAt.getDate() + 7); // 대출일로부터 7일 후
    
    // 5-2. loans 테이블에 새 대출 기록 삽입
    const [loanResult] = await connection.execute(`
      INSERT INTO loans (user_id, copy_id, checkout_at, due_at)
      VALUES (?, ?, ?, ?)
    `, [userId, copyId, checkoutAt, dueAt]);
    
    // 5-3. 사본 상태를 'borrowed'로 업데이트 (atomic하게)
    await connection.execute(`
      UPDATE book_copies 
      SET status = 'borrowed' 
      WHERE id = ?
    `, [copyId]);
    
    // 6. Transaction Commit (모든 작업이 성공적으로 완료됨)
    await connection.commit();
    
    // 7. 성공 응답 (insertId: 새로 생성된 대출 기록의 ID)
    res.json({ 
      success: true, 
      message: '대출이 완료되었습니다.',
      loanId: loanResult.insertId,  // MySQL AUTO_INCREMENT로 생성된 ID
      dueAt: dueAt                  // 프론트엔드에서 반납 기한 표시에 사용
    });
    
  } catch (error) {
    // 에러 발생 시 모든 변경 사항 롤백
    await connection.rollback();
    console.error('대출 오류:', error);
    res.status(500).json({ 
      success: false, 
      message: '대출 중 오류가 발생했습니다.' 
    });
  } finally {
    // 성공/실패 여부와 관계없이 Connection Pool에 연결 반환
    connection.release();
  }
});
```

**주요 로직 상세 설명**:

1. **Connection Pool 사용**:
   ```javascript
   const connection = await db.getConnection();
   ```
   - `db.getConnection()`: 풀에서 사용 가능한 연결 하나를 가져옴
   - Transaction을 사용하려면 개별 연결이 필요 (풀 공유 연결은 Transaction 불가)
   - `finally` 블록에서 반드시 `release()`로 연결 반환 (메모리 누수 방지)

2. **Transaction의 필요성**:
   - 대출 기록 삽입 + 사본 상태 업데이트가 둘 다 성공해야 함
   - 한 작업만 성공하면 데이터 불일치 발생
   - 예: 대출 기록은 생성되었는데 사본은 여전히 'available' 상태

3. **DATEDIFF 함수로 연체 계산**:
   ```sql
   DATEDIFF(NOW(), due_at) > 0
   ```
   - `NOW()`: 현재 날짜/시간
   - `due_at`: 반납 기한
   - `DATEDIFF(NOW(), due_at)`: 현재 날짜 - 반납 기한 (일 단위)
   - `> 0`: 양수면 연체 (반납 기한이 지났음)

4. **COUNT 쿼리 최적화**:
   ```sql
   SELECT COUNT(*) as count FROM loans WHERE user_id = ? AND returned_at IS NULL
   ```
   - 전체 row를 가져오지 않고 개수만 계산 (메모리 효율적)
   - `returned_at IS NULL`: 반납하지 않은 대출만 (현재 대출 중인 도서)

5. **Date 객체 조작**:
   ```javascript
   const checkoutAt = new Date();        // 현재 날짜/시간
   const dueAt = new Date(checkoutAt);   // checkoutAt 복사
   dueAt.setDate(dueAt.getDate() + 7);   // 7일 후
   ```
   - JavaScript의 `Date` 객체는 mutable (원본 변경됨)
   - 새 `Date` 객체를 생성하여 복사본 만들기
   - `setDate()`: 날짜 설정 (자동으로 월/연도 조정)

6. **insertId 활용**:
   ```javascript
   loanId: loanResult.insertId
   ```
   - MySQL의 `AUTO_INCREMENT` 컬럼에 생성된 값
   - 프론트엔드에서 반납 시 이 ID를 사용

7. **finally 블록의 중요성**:
   ```javascript
   finally {
     connection.release();  // 반드시 실행됨
   }
   ```
   - `try` 블록이 성공하든 실패하든 항상 실행
   - 연결을 반환하지 않으면 Connection Pool 고갈 → 서버 멈춤

**동시성 제어 및 일관성 보장**:
1. **Transaction**: `BEGIN TRANSACTION` → 모든 검증 → `COMMIT` / `ROLLBACK`
2. **순차적 검증**: 연체 → 대출 권수 → 사본 상태 → 중복 대출 순으로 확인
3. **Atomicity**: 모든 작업이 성공하거나 모두 실패 (중간 상태 없음)
4. **Connection Pool**: `getConnection()` / `release()`로 연결 관리
5. **Isolation Level**: MySQL 기본값인 REPEATABLE READ 사용
   - Transaction 내에서 다른 Transaction의 변경 사항이 보이지 않음
   - 동시에 같은 사본을 대출하려는 시도를 효과적으로 차단

### 반납 처리 (loans.js)
```javascript
router.post('/return', async (req, res) => {
  const connection = await db.getConnection();
  
  try {
    const { loanId } = req.body;
    
    await connection.beginTransaction();
    
    // 1. 대출 정보 확인
    const [loans] = await connection.execute(`
      SELECT l.id, l.copy_id, l.returned_at
      FROM loans l
      WHERE l.id = ?
    `, [loanId]);
    
    if (loans.length === 0) {
      await connection.rollback();
      return res.status(404).json({ 
        success: false, 
        message: '대출 기록을 찾을 수 없습니다.' 
      });
    }
    
    if (loans[0].returned_at !== null) {
      await connection.rollback();
      return res.status(400).json({ 
        success: false, 
        message: '이미 반납된 도서입니다.' 
      });
    }
    
    // 2. 반납 처리
    const returnedAt = new Date();
    
    await connection.execute(`
      UPDATE loans 
      SET returned_at = ? 
      WHERE id = ?
    `, [returnedAt, loanId]);
    
    // 3. 사본 상태 업데이트
    await connection.execute(`
      UPDATE book_copies 
      SET status = 'available' 
      WHERE id = ?
    `, [loans[0].copy_id]);
    
    await connection.commit();
    
    res.json({ 
      success: true, 
      message: '반납이 완료되었습니다.',
      returnedAt: returnedAt
    });
    
  } catch (error) {
    await connection.rollback();
    console.error('반납 오류:', error);
    res.status(500).json({ 
      success: false, 
      message: '반납 중 오류가 발생했습니다.' 
    });
  } finally {
    connection.release();
  }
});
```

**일관성 보장**:
- `loans.returned_at`와 `book_copies.status`를 동시에 업데이트
- Transaction으로 두 테이블의 일관성 유지

## 4-4. 추가 기능

프로젝트의 기본 요구사항 외에 사용자 경험 향상을 위해 추가로 구현한 기능들이다.

### 1. 비밀번호 변경 (auth.js)
*경로: 메인페이지 -> 설정탭  
로그인 후 사용자가 자신의 비밀번호를 변경할 수 있는 기능이다. 현재 비밀번호를 확인한 후 새 비밀번호로 업데이트하며, 프론트엔드에서 새 비밀번호와 새 비밀번호 확인이 일치하는지 검증한다.
```javascript
router.post('/change-password', async (req, res) => {
  const connection = await db.getConnection();
  
  try {
    const { userId, currentPassword, newPassword } = req.body;
    
    if (!userId || !currentPassword || !newPassword) {
      return res.status(400).json({ 
        success: false, 
        message: '모든 필드를 입력해주세요.' 
      });
    }
    
    // 새 비밀번호 길이 검증
    if (newPassword.length < 4) {
      return res.status(400).json({ 
        success: false, 
        message: '새 비밀번호는 최소 4자 이상이어야 합니다.' 
      });
    }
    
    await connection.beginTransaction();
    
    // 현재 비밀번호 확인
    const [users] = await connection.execute(
      'SELECT id FROM users WHERE id = ? AND password = ?',
      [userId, currentPassword]
    );
    
    if (users.length === 0) {
      await connection.rollback();
      return res.status(401).json({ 
        success: false, 
        message: '현재 비밀번호가 올바르지 않습니다.' 
      });
    }
    
    // 비밀번호 변경
    await connection.execute(
      'UPDATE users SET password = ? WHERE id = ?',
      [newPassword, userId]
    );
    
    await connection.commit();
    
    res.json({ 
      success: true, 
      message: '비밀번호가 변경되었습니다.' 
    });
    
  } catch (error) {
    await connection.rollback();
    console.error('비밀번호 변경 오류:', error);
    res.status(500).json({ 
      success: false, 
      message: '비밀번호 변경 중 오류가 발생했습니다.' 
    });
  } finally {
    connection.release();
  }
});
```

**핵심 로직**:
1. **3단계 검증**: 현재 비밀번호, 새 비밀번호, 새 비밀번호 확인이 모두 일치해야 함
2. **현재 비밀번호 확인**: 데이터베이스에서 직접 검증
3. **Transaction**: 검증과 업데이트를 atomic하게 처리
4. **Frontend 검증**:
```javascript
async function changePassword(event) {
    event.preventDefault();
    
    const currentPassword = document.getElementById('currentPassword').value;
    const newPassword = document.getElementById('newPassword').value;
    const confirmPassword = document.getElementById('confirmPassword').value;
    
    // 새 비밀번호 확인
    if (newPassword !== confirmPassword) {
        alert('새 비밀번호가 일치하지 않습니다.');
        return;
    }
    
    // 현재 비밀번호와 같은지 확인
    if (currentPassword === newPassword) {
        alert('새 비밀번호는 현재 비밀번호와 달라야 합니다.');
        return;
    }
    
    const response = await apiCall('/auth/change-password', {
        method: 'POST',
        body: JSON.stringify({
            userId: currentUser.id,
            currentPassword: currentPassword,
            newPassword: newPassword
        })
    });
    
    if (response.success) {
        alert('비밀번호가 성공적으로 변경되었습니다.');
        if (confirm('다시 로그인하시겠습니까?')) {
            logout();
        }
    }
}
```

### 2. 이달의 독서왕 (stats.js)  
*경로: 메인페이지 -> 인기도서탭 하단   
<img width="2880" height="1526" alt="image" src="https://github.com/user-attachments/assets/6a5a63fc-b304-46bd-837f-d1157a008fd0" />

현재 월에 가장 많은 도서를 대출한 상위 3명의 사용자를 조회하는 기능이다. 메인 페이지에서 대출 장려를 위한 게임화 요소로 활용된다.
```javascript
router.get('/top-readers', async (req, res) => {
  try {
    const [readers] = await db.execute(`
      SELECT 
        u.id,
        u.name,
        COUNT(l.id) as loan_count
      FROM users u
      JOIN loans l ON u.id = l.user_id
      WHERE YEAR(l.checkout_at) = YEAR(NOW())
        AND MONTH(l.checkout_at) = MONTH(NOW())
      GROUP BY u.id, u.name
      ORDER BY loan_count DESC
      LIMIT 3
    `);
    
    res.json({ 
      success: true, 
      topReaders: readers 
    });
    
  } catch (error) {
    console.error('독서왕 조회 오류:', error);
    res.status(500).json({ 
      success: false, 
      message: '독서왕 조회 중 오류가 발생했습니다.' 
    });
  }
});
```

**SQL 핵심 기법**:
- **YEAR() / MONTH()**: 현재 월의 데이터만 필터링
- **GROUP BY + COUNT**: 사용자별 대출 수 집계
- **ORDER BY + LIMIT**: 상위 3명만 조회

### 3. 이달의 핫한 저자 (stats.js)

현재 월에 가장 많이 대출된 저자(해당 저자의 모든 책을 포함)를 조회하는 기능이다. 인기 있는 저자를 파악하여 도서 큐레이션에 활용할 수 있다.
```javascript
router.get('/hot-author', async (req, res) => {
  try {
    const [authors] = await db.execute(`
      SELECT 
        a.id,
        a.name,
        COUNT(DISTINCT l.id) as loan_count
      FROM authors a
      JOIN book_authors ba ON a.id = ba.author_id
      JOIN book_copies bc ON ba.book_id = bc.book_id
      JOIN loans l ON bc.id = l.copy_id
      WHERE YEAR(l.checkout_at) = YEAR(NOW())
        AND MONTH(l.checkout_at) = MONTH(NOW())
      GROUP BY a.id, a.name
      ORDER BY loan_count DESC
      LIMIT 1
    `);
    
    if (authors.length > 0) {
      res.json({ 
        success: true, 
        hotAuthor: authors[0] 
      });
    } else {
      res.json({ 
        success: true, 
        hotAuthor: null 
      });
    }
    
  } catch (error) {
    console.error('핫한 저자 조회 오류:', error);
    res.status(500).json({ 
      success: false, 
      message: '핫한 저자 조회 중 오류가 발생했습니다.' 
    });
  }
});
```

**SQL 핵심 기법**:
- **다중 JOIN**: authors → book_authors → book_copies → loans
- **COUNT(DISTINCT l.id)**: 저자의 모든 책에 대한 총 대출 수

## 4-5. 관리자 기능   
<img width="2880" height="1528" alt="image" src="https://github.com/user-attachments/assets/0efef274-d2d0-4c92-b4d7-6999ee3975c6" />

### 도서 추가 (admin.js)
```javascript
router.post('/books', async (req, res) => {
  const connection = await db.getConnection();
  
  try {
    const { title, publishedYear, authors, categories, copyCount } = req.body;
    
    await connection.beginTransaction();
    
    // 1. 도서 생성
    const [bookResult] = await connection.execute(
      'INSERT INTO books (title, published_year) VALUES (?, ?)',
      [title, publishedYear || null]
    );
    const bookId = bookResult.insertId;
    
    // 2. 저자 처리
    if (authors && authors.length > 0) {
      for (const authorName of authors) {
        // 저자가 없으면 생성
        await connection.execute(
          'INSERT IGNORE INTO authors (name) VALUES (?)',
          [authorName.trim()]
        );
        
        // 저자 ID 조회
        const [authorRows] = await connection.execute(
          'SELECT id FROM authors WHERE name = ?',
          [authorName.trim()]
        );
        
        if (authorRows.length > 0) {
          // 도서-저자 관계 생성
          await connection.execute(
            'INSERT INTO book_authors (book_id, author_id) VALUES (?, ?)',
            [bookId, authorRows[0].id]
          );
        }
      }
    }
    
    // 3. 카테고리 처리 (저자와 동일한 로직)
    if (categories && categories.length > 0) {
      for (const categoryName of categories) {
        await connection.execute(
          'INSERT IGNORE INTO categories (name) VALUES (?)',
          [categoryName.trim()]
        );
        
        const [categoryRows] = await connection.execute(
          'SELECT id FROM categories WHERE name = ?',
          [categoryName.trim()]
        );
        
        if (categoryRows.length > 0) {
          await connection.execute(
            'INSERT INTO book_categories (book_id, category_id) VALUES (?, ?)',
            [bookId, categoryRows[0].id]
          );
        }
      }
    }
    
    // 4. 사본 생성
    const copies = parseInt(copyCount) || 1;
    for (let i = 0; i < copies; i++) {
      await connection.execute(
        'INSERT INTO book_copies (book_id, status) VALUES (?, ?)',
        [bookId, 'available']
      );
    }
    
    await connection.commit();
    
    res.status(201).json({ 
      success: true, 
      message: '도서가 추가되었습니다.',
      bookId: bookId
    });
    
  } catch (error) {
    await connection.rollback();
    console.error('도서 추가 오류:', error);
    res.status(500).json({ 
      success: false, 
      message: '도서 추가 중 오류가 발생했습니다.' 
    });
  } finally {
    connection.release();
  }
});
```

**SQL 핵심 기법**:
1. **INSERT IGNORE**: 중복 저자/카테고리는 무시하고 계속 진행
2. **Transaction (Atomicity)**: 도서, 저자, 카테고리, 사본 생성이 모두 성공해야 함
3. **lastInsertId**: 방금 생성한 도서 ID를 가져와 관계 테이블에 사용

---

# 5. 사용자 경험 개선 기능

프로젝트의 기본 요구사항을 충족한 후 사용자 편의성 향상을 위해 추가로 구현한 기능들이다.

## 5-1. 검색 타입 선택
- **기능**: 제목/저자/카테고리 중 선택하여 검색
- **UI**: 드롭다운 메뉴로 검색 타입 선택
- **구현**: `searchType` 파라미터를 백엔드로 전달하여 동적 WHERE 절 생성

## 5-2. 카테고리 필터링
- **기능**: 특정 카테고리에 속한 도서만 필터링
- **UI**: 카테고리 드롭다운 메뉴
- **구현**: `categoryId` 파라미터로 `book_categories` 테이블 조인

## 5-3. 대출 후 즉시 반영
- **문제**: 대출 후 페이지를 새로고침해야 내 대출 목록에 표시됨
- **해결**: 대출 성공 시 `navigateToPage('mybooks')`로 즉시 내 대출 페이지로 이동

## 5-4. 대출 이력 통합
- **기능**: 현재 대출 중 + 과거 반납 완료 기록을 하나의 테이블에 표시
- **구현**: `status=all` 파라미터로 모든 기록 조회
- **UI 차별화**:
  - 대출 중: 파란색 텍스트 + "대출 중" 배지
  - 연체 중: 빨간색 텍스트 + "연체 중" 배지
  - 반납 완료: 기본 텍스트 + "반납완료" 배지

---

# 6. Concurrency Control 및 Data Consistency

데이터베이스의 동시성 제어와 데이터 일관성을 보장하기 위해 구현한 메커니즘들이다. Race Condition 방지와 Transaction 관리를 통해 안전한 데이터 처리를 구현하였다.

## 6-1. 동시 회원가입 방지 (Duplicate Registration Prevention)

### 문제 상황
두 사용자가 동시에 동일한 ID로 회원가입 시도 시, 검증 로직만으로는 둘 다 통과할 수 있음:

```
User A: SELECT WHERE id = 'test' → 없음 → INSERT
User B: SELECT WHERE id = 'test' → 없음 → INSERT
결과: 두 레코드 모두 생성됨 (데이터 중복)
```

### 해결 방법
```javascript
// 1. PRIMARY KEY 제약 조건 활용
CREATE TABLE users (
    id VARCHAR(50) PRIMARY KEY,  // 데이터베이스 수준 중복 방지
    ...
);

// 2. Transaction + PRIMARY KEY
await connection.beginTransaction();
await connection.execute(
  'INSERT INTO users (id, name, password, role) VALUES (?, ?, ?, ?)',
  [id, name, password, role || 'user']
);
await connection.commit();

// 3. 에러 처리
if (error.code === 'ER_DUP_ENTRY') {
  return res.status(400).json({ 
    success: false, 
    message: '이미 사용 중인 아이디입니다.' 
  });
}
```

**핵심 원리**:
- PRIMARY KEY는 데이터베이스 엔진 수준에서 잠금(lock)을 걸어 동시 삽입 방지
- 먼저 도착한 트랜잭션만 성공, 나머지는 `ER_DUP_ENTRY` 에러 발생
- Application Level이 아닌 **Database Level**에서 제어 → 안전성 보장

## 6-2. 도서 대출 시 경쟁 상태 방지 (Race Condition in Book Checkout)

### 문제 상황
여러 사용자가 동시에 마지막 남은 사본을 대출 시도:

```
User A: 사본 상태 확인 (available) → 대출 진행
User B: 사본 상태 확인 (available) → 대출 진행
결과: 두 사용자가 같은 사본을 대출 (데이터 불일치)
```

### 해결 방법
```javascript
router.post('/checkout', async (req, res) => {
  const connection = await db.getConnection();
  
  try {
    await connection.beginTransaction();
    
    // 1. 연체 확인
    // 2. 대출 권수 확인
    // 3. 사본 상태 확인 (트랜잭션 내에서)
    const [copies] = await connection.execute(`
      SELECT bc.id, bc.book_id, bc.status 
      FROM book_copies bc 
      WHERE bc.id = ?
    `, [copyId]);
    
    if (copies[0].status !== 'available') {
      await connection.rollback();
      return res.status(403).json({ 
        success: false, 
        message: '대출 가능한 상태가 아닙니다.' 
      });
    }
    
    // 4. 대출 레코드 생성
    await connection.execute(`
      INSERT INTO loans (user_id, copy_id, checkout_at, due_at)
      VALUES (?, ?, ?, ?)
    `, [userId, copyId, checkoutAt, dueAt]);
    
    // 5. 사본 상태 업데이트 (atomic하게)
    await connection.execute(`
      UPDATE book_copies 
      SET status = 'borrowed' 
      WHERE id = ?
    `, [copyId]);
    
    await connection.commit();
    
  } catch (error) {
    await connection.rollback();
    // 에러 처리
  } finally {
    connection.release();
  }
});
```

**핵심 원리**:
1. **Transaction Isolation**: 트랜잭션이 시작되면 다른 트랜잭션의 변경 사항이 보이지 않음
2. **Atomicity**: 모든 작업(loans 생성 + book_copies 업데이트)이 함께 성공/실패
3. **Consistency**: `book_copies.status`와 `loans` 테이블이 항상 일치

## 6-3. 데이터 일관성 보장 (Data Consistency)

### 문제 상황
`book_copies.status`와 `loans.returned_at`가 불일치:
- 사본은 'borrowed'인데 대출 기록이 없음
- 대출 기록이 있는데 사본은 'available'

### 해결 방법
```sql
-- 더미 데이터 생성 시 일관성 확보
-- 1. borrowed 상태인 모든 사본은 returned_at IS NULL인 loans 레코드 필요
INSERT INTO loans (user_id, copy_id, checkout_at, due_at, returned_at) VALUES
('user1', 2, '2025-10-14 10:00:00', '2025-10-21 10:00:00', NULL);

-- 2. returned_at이 NULL이 아니면 status는 available
INSERT INTO loans (user_id, copy_id, checkout_at, due_at, returned_at) VALUES
('user1', 3, '2025-09-01 10:00:00', '2025-09-08 10:00:00', '2025-09-07 14:00:00');

-- 3. 반납 처리 시 트랜잭션으로 묶어서 동시 업데이트
BEGIN TRANSACTION;
UPDATE loans SET returned_at = NOW() WHERE id = ?;
UPDATE book_copies SET status = 'available' WHERE id = ?;
COMMIT;
```

**검증 쿼리**:
```sql
-- 불일치 사본 찾기 (있으면 안 됨)
SELECT bc.id, bc.status, COUNT(l.id) as active_loans
FROM book_copies bc
LEFT JOIN loans l ON bc.id = l.copy_id AND l.returned_at IS NULL
GROUP BY bc.id, bc.status
HAVING (bc.status = 'borrowed' AND active_loans = 0)
    OR (bc.status = 'available' AND active_loans > 0);
```

## 6-4. Connection Pool 관리 (Connection Pool Management)

### 문제 상황
Connection을 release하지 않으면 pool이 고갈되어 서버가 멈춤

### 해결 방법
```javascript
router.post('/checkout', async (req, res) => {
  const connection = await db.getConnection();
  
  try {
    // 모든 비즈니스 로직
    await connection.beginTransaction();
    // ... SQL 실행 ...
    await connection.commit();
    
  } catch (error) {
    await connection.rollback();
    // 에러 처리
    
  } finally {
    connection.release();  // 반드시 release
  }
});
```

**핵심 원리**:
- `try-catch-finally` 패턴으로 에러가 발생해도 connection 반환 보장
- Connection Pool 크기 설정 (`connectionLimit: 10`)

---

# Troubleshooting

## 1. Docker 네트워크 연결 오류

### 문제 상황
```
Error: getaddrinfo ENOTFOUND library-backend
```
- Nginx가 `library-backend` 호스트명을 찾지 못함
- 백엔드 API 호출 시 404 또는 502 에러 발생

### 원인
- `kontrack-nginx` 컨테이너와 `library-backend` 컨테이너가 다른 네트워크에 존재
- Docker Compose의 네트워크 격리로 인해 서로 통신 불가

### 해결 방법

**1단계**: `library` 프로젝트의 네트워크를 외부에서 접근 가능하게 설정
```yaml
# docker-compose.yml (library 프로젝트)
networks:
  library-network:
    driver: bridge
    # external 속성 없이 일반 네트워크로 생성
```

**2단계**: 기존 `kontrack` 프로젝트의 Nginx가 `library-network`에 참여
```yaml
# docker-compose_server.yml (kontrack 프로젝트)
services:
  nginx:
    image: nginx:alpine
    container_name: kontrack-nginx
    networks:
      - kontrack-network
      - library-network  # 추가

networks:
  kontrack-network:
    driver: bridge
  library-network:
    external: true
    name: library_library-network  # Docker Compose가 생성한 실제 네트워크명
```

## 2. 한글 인코딩 문제

### 문제 상황
- 프론트엔드에서 한글이 `?????` 또는 깨진 문자로 표시됨
- 데이터베이스에는 정상적으로 한글이 저장되어 있음

### 원인
1. MySQL 컨테이너의 기본 character set이 `latin1`
2. Express 서버의 응답 헤더에 charset 미지정
3. 클라이언트와 서버 간 인코딩 불일치

### 해결 방법

**1단계**: MySQL 컨테이너 설정 변경
```yaml
# docker-compose.yml
services:
  library-mysql:
    image: mysql:8.0
    command:
      --character-set-server=utf8mb4
      --collation-server=utf8mb4_unicode_ci
      --skip-character-set-client-handshake
      --init-connect='SET NAMES utf8mb4'
    environment:
      TZ: Asia/Seoul
```

**2단계**: 데이터베이스 초기화 스크립트에 charset 지정
```sql
-- init.sql
CREATE TABLE users (
    id VARCHAR(50) PRIMARY KEY,
    name VARCHAR(120) NOT NULL,
    ...
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**3단계**: Express 서버에서 UTF-8 강제
```javascript
// server.js
app.use(express.json({ charset: 'utf-8' }));
app.use(express.urlencoded({ extended: true, charset: 'utf-8' }));

// 모든 응답에 charset 헤더 추가
app.use((req, res, next) => {
  res.setHeader('Content-Type', 'application/json; charset=utf-8');
  next();
});
```

**4단계**: 데이터베이스 연결 설정
```javascript
// backend/.env
DB_CHARSET=utf8mb4
```

```javascript
// backend/config/database.js
const pool = mysql.createPool({
  host: process.env.DB_HOST,
  port: process.env.DB_PORT,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
  charset: 'utf8mb4',
  waitForConnections: true,
  connectionLimit: 10,
  queueLimit: 0
});
```

## 3. 동시 회원가입 레이스 컨디션

### 문제 상황
- 두 사용자가 동시에 같은 ID로 가입 시도
- 검증 로직을 통과하여 둘 다 성공
- 데이터베이스에 중복 레코드 생성 (Primary Key 제약 없을 때)

### 원인
```javascript
// 잘못된 구현
const [existing] = await db.execute('SELECT * FROM users WHERE id = ?', [id]);
if (existing.length > 0) {
  return res.status(400).json({ message: '중복 아이디' });
}
await db.execute('INSERT INTO users ...', [id, ...]);
```
- SELECT와 INSERT 사이에 시간 간격 존재
- 두 요청이 동시에 SELECT를 실행하면 둘 다 "중복 없음" 판정

### 해결 방법

**1단계**: PRIMARY KEY 제약 조건 활용
```sql
-- init.sql
CREATE TABLE users (
    id VARCHAR(50) PRIMARY KEY,  -- 데이터베이스 레벨에서 중복 방지
    name VARCHAR(120) NOT NULL,
    password VARCHAR(255) NOT NULL,
    role ENUM('user', 'admin') NOT NULL DEFAULT 'user',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB;
```

**2단계**: Transaction + 에러 처리
```javascript
// auth.js
router.post('/register', async (req, res) => {
  const connection = await db.getConnection();
  
  try {
    await connection.beginTransaction();
    
    // PRIMARY KEY 제약에 의존 (SELECT 없이 바로 INSERT)
    await connection.execute(
      'INSERT INTO users (id, name, password, role) VALUES (?, ?, ?, ?)',
      [id, name, password, role || 'user']
    );
    
    await connection.commit();
    res.status(201).json({ success: true, message: '회원가입 완료' });
    
  } catch (error) {
    await connection.rollback();
    
    // PRIMARY KEY 중복 에러 처리
    if (error.code === 'ER_DUP_ENTRY') {
      return res.status(400).json({ 
        success: false, 
        message: '이미 사용 중인 아이디입니다.' 
      });
    }
    
    res.status(500).json({ success: false, message: '서버 오류' });
    
  } finally {
    connection.release();
  }
});
```

**핵심 원리**:
애플리케이션 레벨에서 중복 검증을 수행하지 않고, 데이터베이스 자체의 제약 조건을 활용해 동시성 문제를 제어한다.
즉, 클라이언트에서는 SELECT 쿼리로 사전 확인을 하지 않고 바로 INSERT를 수행하며,
PRIMARY KEY 제약 조건이 동일한 ID의 중복 삽입을 자동으로 차단한다.

이 과정에서 데이터베이스는 내부적으로 Optimistic Locking 방식으로 작동하여,
동시에 여러 요청이 들어올 경우 충돌이 발생하면 에러를 반환하고 트랜잭션을 롤백한다.
이를 통해 불필요한 lock 경쟁 없이도 안전한 데이터 일관성을 유지할 수 있다.