# Outline
**목표**
- 도서관 관리 시스템 웹 애플리케이션 구현
- 일반 사용자와 관리자로 구분된 역할 기반 접근 제어 구현
- 도서 대출/반납, 검색, 통계 기능을 포함한 종합적인 도서 관리 시스템 개발

---

# 0. System Overview

## 0-1. 현재 상황
- **서버**: library.kontrack.kr 도메인으로 서비스 중
- **기술 스택**: Docker, MySQL, Node.js/Express, Nginx, HTML/CSS/JavaScript
- **배포 환경**: 기존 kontrack.kr 서버의 Nginx 컨테이너와 네트워크 공유
- **SSL/HTTPS**: Let's Encrypt 인증서를 활용한 보안 통신

## 0-2. Relational Schema
![assignment2_1_2022086244_김건_pages-to-jpg-0002](https://github.com/user-attachments/assets/3658b2c7-4a77-41d6-82bd-9d0936317aa0)

### ERD Structure
```
users (사용자)
  ├─ id (VARCHAR(50), PK)
  ├─ name (VARCHAR(120))
  ├─ password (VARCHAR(255))
  ├─ role (ENUM: 'user', 'admin')
  └─ created_at (TIMESTAMP)

authors (저자)
  ├─ id (INT, PK, AUTO_INCREMENT)
  └─ name (VARCHAR(160), UNIQUE)

categories (카테고리)
  ├─ id (INT, PK, AUTO_INCREMENT)
  └─ name (VARCHAR(80), UNIQUE)

books (도서)
  ├─ id (INT, PK, AUTO_INCREMENT)
  ├─ title (VARCHAR(255))
  ├─ published_year (INT)
  └─ created_at (TIMESTAMP)

book_authors (도서-저자 관계, Many-to-Many)
  ├─ book_id (INT, FK → books.id)
  └─ author_id (INT, FK → authors.id)
  └─ PRIMARY KEY (book_id, author_id)

book_categories (도서-카테고리 관계, Many-to-Many)
  ├─ book_id (INT, FK → books.id)
  └─ category_id (INT, FK → categories.id)
  └─ PRIMARY KEY (book_id, category_id)

book_copies (도서 사본)
  ├─ id (INT, PK, AUTO_INCREMENT)
  ├─ book_id (INT, FK → books.id)
  ├─ status (ENUM: 'available', 'borrowed')
  └─ created_at (TIMESTAMP)

loans (대출 기록)
  ├─ id (INT, PK, AUTO_INCREMENT)
  ├─ user_id (VARCHAR(50), FK → users.id)
  ├─ copy_id (INT, FK → book_copies.id)
  ├─ checkout_at (TIMESTAMP)
  ├─ due_at (TIMESTAMP)
  └─ returned_at (TIMESTAMP, NULL)
```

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
   - JOIN 성능 향상을 위한 외래키 인덱스

### Dummy Data
- **사용자**: user1~user10 (일반 사용자 10명), admin1~admin5 (관리자 5명)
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
- **핵심**: Nginx 리버스 프록시를 활용한 API 통신
- `/api/books` → Nginx → `http://library-backend:3000/api/books`
- CORS 문제 없이 동일 도메인에서 요청 가능

### main.js - 메인 로직

#### 1. 도서 검색 (다중 검색 타입)
```javascript
async function searchBooks() {
    try {
        const searchTerm = document.getElementById('searchInput')?.value || '';
        const searchType = document.getElementById('searchType')?.value || 'title';
        const sortBy = document.getElementById('sortBy')?.value || 'title';
        const filterCategory = document.getElementById('filterCategory')?.value || '';
        
        const params = new URLSearchParams({
            search: searchTerm,
            searchType: searchType,  // title, author, category
            sortBy: sortBy,
            sortOrder: 'ASC'
        });
        
        // 카테고리 필터 추가
        if (filterCategory && filterCategory !== 'all') {
            params.append('categoryId', filterCategory);
        }
        
        const response = await apiCall(`/books?${params}`);
        if (response.success) {
            allBooks = response.books;
            renderBooksTable(allBooks);
        }
    } catch (error) {
        console.error('도서 검색 오류:', error);
        alert('도서 목록을 불러올 수 없습니다.');
    }
}
```
- **검색 타입**: 제목, 저자, 카테고리 중 선택 가능
- **정렬**: 제목, 저자, 카테고리, 출판연도
- **필터**: 특정 카테고리로 필터링

#### 2. 도서 대출
```javascript
async function borrowBook(bookId) {
    try {
        // 대출 가능한 사본 찾기
        const copiesResponse = await apiCall(`/books/${bookId}/copies`);
        if (!copiesResponse.success || copiesResponse.copies.length === 0) {
            alert('대출 가능한 사본이 없습니다.');
            return;
        }
        
        const availableCopy = copiesResponse.copies.find(c => c.status === 'available');
        if (!availableCopy) {
            alert('현재 대출 가능한 사본이 없습니다.');
            return;
        }
        
        // 대출 요청
        const response = await apiCall('/loans/checkout', {
            method: 'POST',
            body: JSON.stringify({
                userId: currentUser.id,
                copyId: availableCopy.id
            })
        });
        
        if (response.success) {
            alert('대출이 완료되었습니다.');
            navigateToPage('mybooks'); // 즉시 내 대출 페이지로 이동
        }
    } catch (error) {
        alert(error.message || '대출에 실패했습니다.');
    }
}
```
- **즉시 반영**: 대출 성공 시 내 대출 페이지로 이동하여 즉시 확인 가능

## 2-2. 서버 사이드 (Backend)

### server.js - Express 서버 설정
```javascript
const express = require('express');
const app = express();

// UTF-8 인코딩 강제 (한글 깨짐 방지)
app.use(express.json({ charset: 'utf-8' }));
app.use(express.urlencoded({ extended: true, charset: 'utf-8' }));

app.use((req, res, next) => {
  res.setHeader('Content-Type', 'application/json; charset=utf-8');
  next();
});

// API 라우트
app.use('/api/auth', require('./routes/auth'));
app.use('/api/books', require('./routes/books'));
app.use('/api/loans', require('./routes/loans'));
app.use('/api/stats', require('./routes/stats'));
app.use('/api/admin', require('./routes/admin'));

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```
- **charset=utf-8**: 한글 인코딩 문제 해결의 핵심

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
3. Transaction 사용으로 원자성 보장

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
```javascript
router.get('/', async (req, res) => {
  try {
    const { 
      search = '', 
      searchType = 'title', // title, author, category
      sortBy = 'title',
      sortOrder = 'ASC',
      categoryId = ''
    } = req.query;
    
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
    
    const params = [];
    const conditions = [];
    
    // 검색 조건
    if (search) {
      if (searchType === 'title') {
        conditions.push('b.title LIKE ?');
        params.push(`%${search}%`);
      } else if (searchType === 'author') {
        conditions.push('a.name LIKE ?');
        params.push(`%${search}%`);
      } else if (searchType === 'category') {
        conditions.push('c.name LIKE ?');
        params.push(`%${search}%`);
      }
    }
    
    // 카테고리 필터
    if (categoryId) {
      conditions.push('bcat.category_id = ?');
      params.push(categoryId);
    }
    
    if (conditions.length > 0) {
      query += ' WHERE ' + conditions.join(' AND ');
    }
    
    query += ' GROUP BY b.id, b.title, b.published_year';
    
    // 정렬
    if (sortBy === 'title') {
      query += ` ORDER BY b.title ${sortOrder}`;
    } else if (sortBy === 'published_year') {
      query += ` ORDER BY b.published_year ${sortOrder}`;
    } else if (sortBy === 'author') {
      query += ` ORDER BY authors ${sortOrder}`;
    } else if (sortBy === 'category') {
      query += ` ORDER BY categories ${sortOrder}`;
    }
    
    const [books] = await db.execute(query, params);
    
    res.json({ 
      success: true, 
      books: books.map(book => ({
        ...book,
        canBorrow: book.available_copies > 0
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
```javascript
router.post('/checkout', async (req, res) => {
  const connection = await db.getConnection();
  
  try {
    const { userId, copyId } = req.body;
    
    await connection.beginTransaction();
    
    // 1. 연체 상태 확인
    const [overdueLoans] = await connection.execute(`
      SELECT id 
      FROM loans 
      WHERE user_id = ? 
        AND returned_at IS NULL 
        AND DATEDIFF(NOW(), due_at) > 0
      LIMIT 1
    `, [userId]);
    
    if (overdueLoans.length > 0) {
      await connection.rollback();
      return res.status(403).json({ 
        success: false, 
        message: '연체 중인 도서가 있어 대출할 수 없습니다.' 
      });
    }
    
    // 2. 현재 대출 중인 도서 수 확인 (최대 3권)
    const [currentLoans] = await connection.execute(`
      SELECT COUNT(*) as count 
      FROM loans 
      WHERE user_id = ? AND returned_at IS NULL
    `, [userId]);
    
    if (currentLoans[0].count >= 3) {
      await connection.rollback();
      return res.status(403).json({ 
        success: false, 
        message: '최대 3권까지만 대출 가능합니다.' 
      });
    }
    
    // 3. 사본 상태 확인
    const [copies] = await connection.execute(`
      SELECT bc.id, bc.book_id, bc.status 
      FROM book_copies bc 
      WHERE bc.id = ?
    `, [copyId]);
    
    if (copies.length === 0) {
      await connection.rollback();
      return res.status(404).json({ 
        success: false, 
        message: '사본을 찾을 수 없습니다.' 
      });
    }
    
    if (copies[0].status !== 'available') {
      await connection.rollback();
      return res.status(403).json({ 
        success: false, 
        message: '대출 가능한 상태가 아닙니다.' 
      });
    }
    
    // 4. 동일한 책을 이미 대출 중인지 확인
    const [sameBookLoans] = await connection.execute(`
      SELECT l.id 
      FROM loans l
      JOIN book_copies bc ON l.copy_id = bc.id
      WHERE l.user_id = ? 
        AND bc.book_id = ? 
        AND l.returned_at IS NULL
      LIMIT 1
    `, [userId, copies[0].book_id]);
    
    if (sameBookLoans.length > 0) {
      await connection.rollback();
      return res.status(403).json({ 
        success: false, 
        message: '동일한 책을 2권 이상 대출할 수 없습니다.' 
      });
    }
    
    // 5. 대출 처리
    const checkoutAt = new Date();
    const dueAt = new Date(checkoutAt);
    dueAt.setDate(dueAt.getDate() + 7); // 7일 후
    
    const [loanResult] = await connection.execute(`
      INSERT INTO loans (user_id, copy_id, checkout_at, due_at)
      VALUES (?, ?, ?, ?)
    `, [userId, copyId, checkoutAt, dueAt]);
    
    // 6. 사본 상태 업데이트
    await connection.execute(`
      UPDATE book_copies 
      SET status = 'borrowed' 
      WHERE id = ?
    `, [copyId]);
    
    await connection.commit();
    
    res.json({ 
      success: true, 
      message: '대출이 완료되었습니다.',
      loanId: loanResult.insertId,
      dueAt: dueAt
    });
    
  } catch (error) {
    await connection.rollback();
    console.error('대출 오류:', error);
    res.status(500).json({ 
      success: false, 
      message: '대출 중 오류가 발생했습니다.' 
    });
  } finally {
    connection.release();
  }
});
```

**동시성 제어 및 일관성 보장**:
1. **Transaction**: `BEGIN TRANSACTION` → 모든 검증 → `COMMIT` / `ROLLBACK`
2. **순차적 검증**: 연체 → 대출 권수 → 사본 상태 → 중복 대출 순으로 확인
3. **원자성**: 모든 작업이 성공하거나 모두 실패 (중간 상태 없음)
4. **Connection Pool**: `getConnection()` / `release()`로 연결 관리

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

### 비밀번호 변경 (auth.js)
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
3. **Transaction**: 검증과 업데이트를 원자적으로 처리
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

### 이달의 독서왕 (stats.js)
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

### 이달의 핫한 저자 (stats.js)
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
2. **Transaction**: 도서, 저자, 카테고리, 사본 생성이 모두 성공해야 함
3. **lastInsertId**: 방금 생성한 도서 ID를 가져와 관계 테이블에 사용

---

# 5. 추가 구현 기능

## 5-1. 검색 타입 선택
- **기능**: 제목/저자/카테고리 중 선택하여 검색
- **UI**: 드롭다운 메뉴로 검색 타입 선택
- **구현**: `searchType` 파라미터를 백엔드로 전달하여 동적 WHERE 절 생성

## 5-2. 카테고리 필터
- **기능**: 특정 카테고리에 속한 도서만 필터링
- **UI**: 카테고리 드롭다운 메뉴
- **구현**: `categoryId` 파라미터로 `book_categories` 테이블 조인

## 5-3. 대출 즉시 반영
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

# 6. 레이스 컨디션 및 일관성 제어

## 6-1. 동시 회원가입 방지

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

## 6-2. 도서 대출 시 경쟁 상태 방지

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
    
    // 5. 사본 상태 업데이트 (원자적으로)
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
2. **원자성**: 모든 작업(loans 생성 + book_copies 업데이트)이 함께 성공/실패
3. **일관성**: `book_copies.status`와 `loans` 테이블이 항상 일치

## 6-3. 데이터 일관성 보장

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

## 6-4. Connection Pool 관리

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

**3단계**: 컨테이너 재시작
```bash
cd ~/kontrack/upbit_auto_trading
docker-compose -f docker-compose_server.yml up -d nginx

cd ~/library
docker-compose up -d
```

**검증**:
```bash
# Nginx 컨테이너에서 backend 핑 테스트
docker exec kontrack-nginx ping -c 3 library-backend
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

**5단계**: 기존 데이터 재생성
```bash
# 기존 볼륨 삭제 후 재생성
docker-compose down
docker volume rm library_library_mysql_data
docker-compose up -d
```

**검증**:
```sql
-- MySQL 컨테이너에서 확인
docker exec -it library-mysql mysql -uroot -p
SHOW VARIABLES LIKE 'character_set%';
-- 모든 character_set 변수가 utf8mb4여야 함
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
1. **Application Level 검증 제거**: SELECT 쿼리 없이 바로 INSERT
2. **Database Level 제어**: PRIMARY KEY가 동시성을 자동으로 제어
3. **Optimistic Locking**: 충돌 발생 시 에러로 처리

**타임라인**:
```
T1: User A: INSERT (id='test') → BEGIN
T2: User B: INSERT (id='test') → WAIT (A's lock)
T3: User A: COMMIT → SUCCESS
T4: User B: ER_DUP_ENTRY → ROLLBACK
```

---