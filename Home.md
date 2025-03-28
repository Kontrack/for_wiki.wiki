## 주식 거래 애플리케이션 Wiki

### 개요
이 주식 거래 애플리케이션은 사용자가 주식 거래를 수행할 수 있도록 설계되었습니다. 사용자는 계좌 잔액을 관리하고, 주식의 매수와 매도 주문을 체결하며, 보유 주식과 거래 내역을 확인할 수 있습니다. 애플리케이션은 Node.js, Express, MySQL, EJS로 구현되었으며, 다양한 거래 기능을 지원합니다.

---
<img width="648" alt="image" src="https://github.com/user-attachments/assets/bc699eae-e17a-4790-86c0-0b5fe10d5b66" />


### Design

#### **요구사항 조건에 따른 애플리케이션 설계**
1. **로그인 및 회원가입**: 사용자가 로그인하고, 새로운 계정을 생성할 수 있습니다. 로그인 시 ID와 비밀번호를 확인하며, 로그인 성공 시 주식 페이지로 리다이렉트됩니다.
2. **주식 목록 조회 및 거래 내역**: 사용자는 주식 목록을 확인하고, 보유 주식 현황 및 개인 거래 내역을 조회할 수 있습니다. 주식의 가격 변동률이 색상으로 표시되어 한눈에 확인이 가능합니다.
3. **매수/매도 주문**: 매수와 매도 주문 기능을 지원하여 사용자가 주식을 사고팔 수 있습니다. 
4. **잔액 관리**: 입출금 기능을 통해 사용자 계좌의 예수금을 관리합니다.
5. **미체결 주문 관리**: 미체결된 주문 내역이 표시되며, 사용자는 필요한 경우 주문을 취소할 수 있습니다.

---

### Implement

#### **주요 SQL 문 및 기능 구현**

1. **사용자 관리 SQL**:
   - **사용자 생성**: `INSERT INTO user (id, pw, cash_balance) VALUES (?, ?, 1000000);`
     - 회원가입 시 사용자 ID와 비밀번호를 설정하고, 초기 예수금을 부여합니다.
   - **사용자 인증**: `SELECT user_key, cash_balance FROM user WHERE id = ? AND pw = ?;`
     - 로그인 시 사용자의 ID와 비밀번호를 검증합니다.

2. **주식 목록 및 정보 조회 SQL**:
   - **주식 목록 가져오기**: `SELECT stock_id, name, current_price, prev_price FROM stocks;`
   - **보유 주식 조회**: 
     - `SELECT s.stock_id, s.name, o.avg_purchase, o.volume, o.available_volume, s.current_price FROM own o JOIN stocks s ON o.stock_id = s.stock_id WHERE o.user_key = ?;`
     - 사용자가 보유한 주식의 평균 매입가와 보유량을 포함하여 조회합니다.

3. **매수/매도 주문 SQL**:
   - **매수 주문 처리**: `INSERT INTO transactions (stock_id, price, volume, user_key) VALUES (?, ?, ?, ?);`
     - 매수 주문이 체결될 때 거래 내역에 기록합니다.
   - **보유 주식 업데이트**: 
     - 보유한 주식이 없는 경우 `INSERT INTO own (user_key, stock_id, avg_purchase, volume, available_volume) VALUES (?, ?, ?, ?, ?);`
     - 보유 중인 주식일 경우 `UPDATE own SET volume = ?, avg_purchase = ? WHERE user_key = ? AND stock_id = ?;`
     - 매수 주문 체결 후 보유 주식 현황을 업데이트합니다.

4. **입출금 SQL**:
   - **입금**: `UPDATE user SET cash_balance = cash_balance + ? WHERE user_key = ?;`
   - **출금**: `UPDATE user SET cash_balance = cash_balance - ? WHERE user_key = ? AND cash_balance >= ?;`
     - 사용자의 예수금 잔액을 관리하고, 잔액이 부족할 경우 출금을 제한합니다.

5. **거래 내역 조회 SQL**:
   - `SELECT s.name AS stock_name, t.price, t.volume, DATE_FORMAT(t.date, '%Y-%m-%d') AS transaction_date FROM transactions t JOIN stocks s ON t.stock_id = s.stock_id WHERE t.user_key = ? ORDER BY t.date DESC;`
   - 사용자의 모든 거래 내역을 조회하여 제공하며, `pair` 테이블을 통해 매수/매도 타입도 관리합니다.

---

### Trouble Shooting

#### **문제 및 해결 과정**
1. **보유 주식 업데이트 문제**:
   - **문제**: 매수 주문이 체결되어도 `own` 테이블에 사용자의 보유 주식 정보가 제대로 반영되지 않았습니다.
   - **해결**: `handleOrder` 함수 내에서 매수 체결 시 `own` 테이블을 업데이트하는 로직을 추가했습니다. 기존에 보유한 주식이 있다면 수량과 평균 매입가를 업데이트하고, 보유하지 않은 주식이라면 새로운 레코드를 추가하도록 수정했습니다.

2. **거래 내역 표시 문제**:
   - **문제**: 매수와 매도 주문이 체결될 때 `내 주식 거래 내역`에 기록되지 않는 문제가 발생했습니다.
   - **해결**: `pair` 테이블을 사용해 거래 내역이 올바르게 저장되도록 `transaction_id`를 추가하고, 사용자 ID로 필터링하여 거래 내역을 정확히 표시하도록 수정했습니다. 

3. **미체결 주문 취소 시 예수금 및 보유 수량 오류**:
   - **문제**: 미체결 주문을 취소할 때 사용자의 예수금 및 보유 주식 수량이 올바르게 반영되지 않는 문제가 있었습니다.
   - **해결**: `cancelOrder` 함수에 예수금 및 보유 주식 수량 업데이트 로직을 추가하여, 매수/매도 주문 취소 시 정확히 반영되도록 했습니다.

---

### Additional Insights

1. **`pair` 테이블을 활용한 매수/매도 구분**:
   - `pair` 테이블에 `transaction_id`와 `type` 필드를 통해 매수/매도 여부를 구분하여 `transactions` 테이블과 연결했습니다. 이를 통해 거래 내역에서 매수/매도를 명확히 구분할 수 있게 되어 관리가 용이해졌습니다.

2. **효율적인 데이터 조회 및 표시**:
   - SQL 쿼리를 효율적으로 구성하여 `stocks`, `own`, `transactions` 등 관련 테이블을 조인하여 데이터베이스 요청 수를 최소화했습니다. 이를 통해 로딩 속도를 최적화할 수 있었습니다.

3. **중복 코드 제거 및 재사용성 개선**:
   - `handleOrder` 함수에서 공통적인 매수/매도 로직을 재사용 가능하도록 구성하여 코드의 유지보수성과 가독성을 높였습니다.