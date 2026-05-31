<details>
  <summary>테이블</summary>

```mermaid
erDiagram
    USERS {
        BIGINT id PK
        VARCHAR githubId
        VARCHAR name
        VARCHAR htmlUrl
        VARCHAR avatarUrl
        VARCHAR principalName
    }
    
    NOTES {
        BIGINT id PK
        BIGINT user_id FK
        VARCHAR noteName
        DATETIME createdAt
        DATETIME updatedAt
    }
    
    TEXTS {
        BIGINT id PK
        BIGINT note_id FK
        TEXT markdownText
    }
    
    CONVERSATIONS {
        BIGINT id PK
        BIGINT note_id FK
        VARCHAR title
        DATETIME createdAt
        DATETIME updatedAt
    }
    
    CHATS {
        BIGINT id PK
        BIGINT session_id FK
        VARCHAR role
        TEXT content
        DATETIME time
    }
    
    FOLDERS {
        BIGINT id PK
        BIGINT user_id FK
        VARCHAR title
    }
    
    TEMPLATES {
        BIGINT id PK
        BIGINT folder_id FK
        VARCHAR title
        VARCHAR description
        TEXT content
    }
    
    MEMOS {
        BIGINT id PK
        BIGINT user_id FK
        TEXT text
        DATETIME createdAt
        DATETIME updatedAt
    }
    
    APIS {
        BIGINT id PK
        BIGINT user_id FK
        VARCHAR aiModel
        VARCHAR apiKey
    }
    %% Relationships
    USERS ||--o{ NOTES : "소유"
    USERS ||--o{ FOLDERS : "관리"
    USERS ||--o{ MEMOS : "작성"
    USERS ||--o{ APIS : "저장"
    
    NOTES ||--|| TEXTS : "포함"
    NOTES ||--o{ CONVERSATIONS : "생성"
    
    CONVERSATIONS ||--o{ CHATS : "기록"
    
    FOLDERS ||--o{ TEMPLATES : "보관"
```

## 테이블 사용 쿼리

- Users 테이블
```sql
-- github_id로 users 조회
SELECT * FROM users WHERE github_id = ?     
-- github_id로 user_id 조회
SELECT u.id FROM users u WHERE u.github_id = ?
-- github_id로 principal_name 조회
SELECT u.principal_name FROM users u WHERE u.github_id = ?
-- 사용자 데이터 일괄 삭제
DELETE FROM chats WHERE sessions.notes.users.id = ?
DELETE FROM sessions WHERE notes.users.id = ?
DELETE FROM templates WHERE folders.users.id = ?
DELETE FROM folders WHERE users.id = ?
DELETE FROM texts WHERE notes.users.id = ?
DELETE FROM notes WHERE users.id = ?
DELETE FROM memos WHERE users.id = ?
DELETE FROM apis WHERE users.id = ?
DELETE FROM users WHERE id = ?
```
- Notes 테이블
```sql
-- user_id로 모든 notes 조회
SELECT * FROM notes WHERE user_id = ?
-- note_id로 모든 notes 조회
SELECT * FROM notes WHERE id = ?
```

- Texts 테이블
```sql
-- note_id로 tests 조회
SELECT * FROM texts WHERE note_id = ?
```

- Sessions 테이블
```sql
-- note_id로 모든 sessions 조회
SELECT * FROM sessions WHERE note_id = ?
-- 사용자의 모든 sessions 삭제
DELETE FROM sessions WHERE notes.users.id = ?
```

- Chats 테이블
```sql
-- session_id로 모든 chats 조회
SELECT * FROM chats WHERE session_id = ?
```

- Folders 테이블
```sql
-- user_id로 folders 조회
SELECT * FROM folders WHERE user_id = ?
-- 사용자의 folders와 templates 조회 (fetchJoin)
SELECT f.*, t.* FROM folders f 
LEFT JOIN templates t ON f.id = t.folder_id 
WHERE f.user_id = ?
```

- Templates 테이블
```sql
-- template_id로 모든 templates 조회
SELECT * FROM templates WHERE id = ?
```

- Memos 테이블
```sql
-- user_id로 모든 memos 조회
SELECT * FROM memos WHERE user_id = ?
```

- APIs 테이블
```sql
-- user_id로 모든 api 키 조회
SELECT * FROM apis WHERE user_id = ?
```

</details>

## 자동 생성된 인덱스

### 클러스터드 인덱스(Clustered Index)

`9개 테이블 모두 id 컬럼을 PRIMARY KEY로 하는 클러스터드 인덱스가 자동 생성`    
`모든 데이터가 id 순서로 물리적으로 정렬되어 저장되며 범위 검색과 순차 접근이 최적화됨`

<img width="640" alt="image" src="https://github.com/user-attachments/assets/54e02a56-cd59-46de-b119-664bf5915bcc" />

### 비클러스터드 인덱스(Non-Clustered Index)

`JPA/Hibernate가 외래키 관계를 분석하여 7개의 외래키 인덱스(FK)와 1개(Notes-Texts 1:1 관계)의 UNIQUE 제약조건 인덱스(UK)를 자동 생성`    
`논리적 포인터를 통해 조인 성능과 외래키 검색 최적화됨`    

<img width="640" alt="image" src="https://github.com/user-attachments/assets/f9fa54b8-47be-4437-99eb-7b190fb17306" />

## 단일 인덱스

`자동 생성된 인덱스에 의해 대부분 쿼리가 커버됨`

### 문제

- PK와 FK 제약조건으로 인해 자동 생성되는 인덱스만으로는 자주 호출되는 `github_id` 조건절 조회를 커버하지 못함
- 인덱스가 없는 일반 컬럼을 조건으로 유저를 조회할 때마다 테이블 전체를 탐색하는 풀 테이블 스캔 O(N) 발생

### 인덱스 적용/실행 계획 검증

`자동 생성 인덱스로 커버되지 않는 일반 컬럼에 단일 인덱스 추가해 조회 방식을 최적화`

```sql
-- github_id 단일 인덱스 생성
CREATE INDEX idx_users_github_id ON users(github_id);

-- 쿼리 실행 계획(EXPLAIN) 분석
EXPLAIN SELECT * FROM users WHERE github_id = 'test';
```

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/120f8046-997b-468c-b43a-030b846baf49" /><br>

> github_id 인덱스를 사용해서 정확히 1개 행을 효율적으로 조회

## 복합 인덱스

`변경이 적고 조회가 많은 쿼리 분석`

### 문제

- N+1 문제 해결을 위해 `Folders`와 `Templates`에 Fetch Join을 적용한 후 `EXPLAIN`으로 실행 계획을 분석한 결과, 테이블 풀 스캔 발생

1. 복합 인덱스 생성

- 읽기 성능 향상을 위해 복합 인덱스 `(user_id, id)`를 추가하고 `EXPLAIN ANALYZE`로 분석한 결과 여전히 테이블 풀 스캔 발생

```sql
-- 인덱스 생성
CREATE INDEX idx_folders_user_id_id ON folders(user_id, id);

-- 모든 폴더안 템플릿 조회
EXPLAIN 
SELECT f.*, t.* 
FROM folders f 
LEFT JOIN templates t ON f.id = t.folder_id 
WHERE f.user_id = 1;
```

2. 데이터 추가 (5만 개)

- 서로 다른 사용자 데이터 5만 개 추가해 EXPLAIN ANALYZE 사용한 분석 결과, 조회 속도 22ms → 0.23ms로 단축

```
'-> Nested loop left join  (cost=4.55 rows=3.21) (actual time=0.113..0.23 rows=17 loops=1)
    -> Index lookup on f using idx_folders_user_id_id (user_id=8)  (cost=1.05 rows=3) (actual time=0.0298..0.0317 rows=3 loops=1)
    -> Index lookup on t using FKmj6x7ss6l1cwbv806o0tefmba (folder_id=f.id)  (cost=1.09 rows=1.07) (actual time=0.0378..0.0646 rows=5.67 loops=3)'

'-> Nested loop left join  (cost=3079 rows=56.1) (actual time=0.227..22.1 rows=17 loops=1)
    -> Filter: (f.user_id = 8)  (cost=3018 rows=52.5) (actual time=0.2..22 rows=3 loops=1)
        -> Table scan on f  (cost=3018 rows=29782) (actual time=0.0662..19.7 rows=52145 loops=1)
    -> Index lookup on t using FKmj6x7ss6l1cwbv806o0tefmba (folder_id=f.id)  (cost=1.05 rows=1.07) (actual time=0.0169..0.033 rows=5.67 loops=3)'
```

> [!IMPORTANT]
> `EXPLAIN` 실행 결과 `possible_keys`에 기존 FK 단일 인덱스와 새로 만든 복합 인덱스 두 개가 모두 조회, 옵티마이저가 최종적으로 새 복합 인덱스가 아닌 기존 FK 단일 인덱스를 선택
> 
> **InnoDB**        
> MySQL InnoDB 스토리지 엔진은 보조 인덱스 내부 리프 노드에 PK(클러스터드 인덱스 키)를 암묵적으로 포함해 저장하는 특성          
> 기존에 존재하던 FK 단일 인덱스 `(user_id)`는 물리적으로 이미 `(user_id, id)` 복합 인덱스와 완벽히 동일하게 동작        
> 결과적으로 새로 생성한 복합 인덱스는 중복 데이터, 불필요한 쓰기 비용 발생, 새로 만든 복합 인덱스 삭제         

3.  데이터 추가 (90만 개)

- FK 단일 인덱스가 큰 데이터에서도 성능을 보장하는지 확인하기 위해 90만 개 추가해 테스트

```
'-> Nested loop left join  (cost=73.2 rows=51.3) (actual time=0.17..1.07 rows=62 loops=1)
    -> Index lookup on f using idx_folders_user_id_id (user_id=8)  (cost=16.8 rows=48) (actual time=0.0771..0.425 rows=48 loops=1)
    -> Index lookup on t using FKmj6x7ss6l1cwbv806o0tefmba (folder_id=f.id)  (cost=1.07 rows=1.07) (actual time=0.00915..0.0122 rows=0.354 loops=48)'

'-> Nested loop left join  (cost=83965 rows=56.1) (actual time=0.223..403 rows=62 loops=1)
    -> Filter: (f.user_id = 8)  (cost=83903 rows=52.5) (actual time=0.199..402 rows=48 loops=1)
        -> Table scan on f  (cost=83903 rows=831742) (actual time=0.068..364 rows=834320 loops=1)
    -> Index lookup on t using FKmj6x7ss6l1cwbv806o0tefmba (folder_id=f.id)  (cost=1.06 rows=1.07) (actual time=0.0114..0.0123 rows=0.354 loops=48)'
```

4. 결과

- **풀 스캔 O(N):** 22ms -> **403ms** (데이터 증가량에 비례해 성능 급격히 저하)
- **인덱스 스캔 O(log N):** 0.23ms -> **1ms** (데이터가 급증해도 성능 보장)

---

> [!NOTE]
> 데이터 분포에 따른 인덱스 profiles 테스트

<details>
<summary> 테스트 결과 </summary>

```sql
SET profiling = 1;

SELECT f.*, t.* 
FROM folders f 
LEFT JOIN templates t ON f.id = t.folder_id 
WHERE f.user_id = 1;

SELECT f.*, t.* 
FROM folders f IGNORE INDEX (idx_folders_user_id_id)
LEFT JOIN templates t ON f.id = t.folder_id 
WHERE f.user_id = 1;

SHOW PROFILES;
```
---

`FK 인덱스 자동 사용 (user_id=1, 폴더 3개)`
 
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/34568fe6-0190-44cc-ad40-d20cd7c40673" />

`적은 데이터에서 인덱스 사용이 오히려 성능 저하(전체를 탐색하는게 빠름)`

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/ff2cfb59-d120-4ea9-a343-52824bc45023" />

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/b5e73946-b32c-40ec-a9eb-52b799015e89" />

`폴더 1,000개, 각 폴더당 템플릿 5개(총 5,000개) 추가`    
`MySQL 옵티마이저가 인덱스 사용 안하고 전체 조회(filtered: 99.7%)`

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/db214f41-d57e-4bf5-bfe4-e295708af8a5" />

`다른 사용자 폴더 300개 추가`   
`복합 인덱스를 사용하기는 시작했지만 여전히 느림 (전체 데이터가 더 큼)`

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/f5c89c83-425a-4403-abb9-c1d67ceadc6e" />

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/1fc4a0f8-20b0-45f1-b1aa-487ff4451eea" />

`조회할 사용자 폴더를 1,000개 -> 3개로 감소 (각 폴더당 템플릿 2개)`    
`복합 인덱스 사용으로 성능 향상`

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/b1dbb693-5df0-40f0-94d4-bf22790355a0" />

</details>

---

### 인덱스 정렬 연산 분석 및 읽기/쓰기 트레이드오프 검증

### 문제

- 서비스에서 많이 사용될거라고 예상되는 쿼리 분석 중, 메모 목록 최신순 조회 쿼리가 인덱스에 정렬 조건이 반영되어 있지 않아 실행 계획에서 메모리 내 정렬 연산인 **`filesort`**가 매번 발생

```sql
-- 메모 개수: 61935개
SELECT COUNT(*) FROM memos;

EXPLAIN 
SELECT
    m.id,
    m.created_at,
    m.updated_at
FROM memos m
WHERE
    m.user_id = 8
ORDER BY
    m.updated_at DESC;
```

- filesort 사용한 정렬 연산 (약 60,000건의 데이터 중 조건에 맞는 13건 탐색)

<img width="721" height="46" alt="image" src="https://github.com/user-attachments/assets/9c0f59f3-7024-408b-a2d0-c7a739850c81" /><br>

- **EXPLAIN ANALYZE 분석 결과:** 총 조회 시간(actual time) **0.124ms** 소요
  - 순수 데이터 탐색 시간: 0.102ms
  - 데이터 정렬 연산(`filesort`) 시간: **0.022ms**

```
'-> Sort: m.updated_at DESC  (cost=4.55 rows=13) (actual time=0.121..0.124 rows=13 loops=1)
    -> Index lookup on m using idx_memos_id (user_id=8)  (cost=4.55 rows=13) (actual time=0.0954..0.102 rows=13 loops=1)'
```

1. 정렬 포함 복합 인덱스 추가

```sql
-- 인덱스 생성
CREATE INDEX idx_memos_user_id_updated_at ON memos(user_id, updated_at DESC);
```

- 복합 인덱스 사용

<img width="934" height="48" alt="image" src="https://github.com/user-attachments/assets/b5b424cf-dcab-4fea-9d1a-e595bd5a6c5e" /><br>

```
'-> Index lookup on m using idx_memos_user_id_updated_at (user_id=8)  (cost=4.55 rows=13) (actual time=0.0531..0.0565 rows=13 loops=1)'
```

- **EXPLAIN ANALYZE 분석 결과:** 총 조회 시간(actual time) **0.0565ms** 소요
  - **개선 결과:** 인덱스 생성 시점부터 이미 역순으로 정렬되어 저장되 불필요한 `filesort`가 완전히 제거
  - **성능 변화:** 조회 속도가 0.124ms에서 **0.0565ms**로 약 54% 단축

`PROFILES 쿼리 실행 시간`

<img width="885" height="36" alt="image" src="https://github.com/user-attachments/assets/14437967-3303-4b20-95db-2fdded0750d3" /><br>

2. Performance Schema을 사용한 성능 분석

- 읽기 성능분석

```sql
SELECT m.id, m.created_at, m.updated_at 
FROM memos m 
WHERE m.user_id = 8 
ORDER BY m.updated_at DESC;
```

<img width="614" height="123" alt="image" src="https://github.com/user-attachments/assets/03b01c9e-b98b-40b4-917e-d293316aa743" /><br>

- **Performance Schema 읽기 성능 측정 결과:**  0.51ms (인덱스 X) → 0.43ms (인덱스 O )
  - **EXPLAIN ANALYZE 결과 비교:** 쿼리 실행 시간(EXPLAIN ANALYZE)으로 측정한 값의 차이(0.07~0.08ms)와 비슷함

- 쓰기 성능 분석

```sql
UPDATE memos SET updated_at = NOW(), text = '수정1' WHERE id = 43;

INSERT INTO memos (user_id, text, created_at, updated_at) 
VALUES (8, 'new', NOW(), NOW());

SELECT 
    SQL_TEXT as `실행된 쿼리`,
    ROUND(TIMER_WAIT / 1000000000, 4) AS `총_실행시간(ms)`,
    ROUND(LOCK_TIME / 1000000000, 4) AS `락_대기시간(ms)`
FROM performance_schema.events_statements_history
WHERE SQL_TEXT LIKE '%MEMO_%'
  AND SQL_TEXT NOT LIKE '%performance_schema%'
ORDER BY EVENT_ID ASC;
```

<img width="505" height="123" alt="image" src="https://github.com/user-attachments/assets/1b82220c-42ad-4ef7-855b-6e95e8c64190" /><br>

| 쿼리 타입 | 인덱스 적용 전 | 인덱스 추가 후 | 쓰기 지연 |
| :--- | :--- | :--- | :--- |
| **`INSERT`** | 66.77 ms | 114.35 ms | **+ 47.58 ms** |
| **`UPDATE`** | 46.87 ms | 88.64 ms | **+ 41.77 ms** |

- **트레이드 오프**
  - **얻은 이득 (읽기):** 정렬 연산 제거로 인한 **0.022ms** 단축
  - **잃은 손실 (쓰기):** 매 요청마다 약 **40~50ms** 쓰기 지연 발생

> [!IMPORTANT]
> 서비스 특성상 사용자당 정렬해야 하는 메모의 수가 크지 않아 `filesort`로 인한 CPU 사용 적고 인덱스 정렬하기 위한 DB 쓰기 부하가 더 크다고 판단해 복합 인덱스 삭제     


<!--

### 대화창 조회 

`CREATE INDEX idx_conversations_note_created ON conversations(note_id, created_at DESC);`

```sql
-- 모든 폴더안 템플릿 조회
EXPLAIN 
SELECT f.*, t.* 
FROM folders f 
LEFT JOIN templates t ON f.id = t.folder_id 
WHERE f.user_id = 1;
```

#### 복합 인덱스 X

`FK 인덱스 자동 사용 + filesort 사용한 정렬 처리 (user_id=1, 대화창 3개)`

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/2d61da32-be62-444f-bcb8-92ad10c90ad0" />

#### 복합 인덱스 적용

`적은 데이터에서 인덱스 사용 차이 거의 없음`

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/28acd894-3378-4481-838f-2c4bc2794564" />

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/a1e5cb4e-d258-4dd1-aa10-b471051d1750" />

#### 다른 사용자 데이터 추가

`다른 사용자 대화창 1000개 추가`

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/d466755c-6e08-4f8e-aae1-02f5906d8b65" />

#### 조회할 사용자에 데이터 추가

`대화창 1000개 추가 (총 2000개 중에 1000개 조회)`    
`인덱스 사용이 더 느리거나 비슷`

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/36004493-8cd7-4a25-898f-ed85b9a8c5f2" />

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/7e9a1653-0f57-4d3d-9e2f-aa6b00283de3" />

#### 다른 사용자에 데이터 추가

`다른 사용자 대화창 5000개 추가 (총 6000개 중에 1000개 조회)`    
`전체 데이터보다 검색 결과가 작을 수록 인덱스 효과 좋아짐`

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/0ca23491-48e5-4ff6-b48e-633844fd0d44" />


## performance schema

### 권한 부여

`NAS 접속`: `ssh <yi5oyu_admin>@<IP 주소>`    
`컨테이너 root 접속`: `sudo docker exec -it mysql-md mysql -u root -p`    
`권한 주기`: `GRANT SELECT ON performance_schema.* TO 'yi5oyu'@'%';`

### 모든 테이블 확인
`SHOW TABLES FROM performance_schema;`
-->