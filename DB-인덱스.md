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

## 인덱스 추가

`자동 생성된 인덱스에 의해 대부분 쿼리가 커버됨`

- 커버 안되는 인덱스 추가

`CREATE INDEX idx_users_github_id ON users(github_id);`

`EXPLAIN SELECT * FROM users WHERE github_id = 'test';`

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/120f8046-997b-468c-b43a-030b846baf49" />

github_id 인덱스를 사용해서 정확히 1개 행을 효율적으로 조회

## 복합 인덱스

`변경이 적고 조회가 많은 쿼리`

### profiles 테스트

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

### 모든 템플릿 조회 (Folders + Templates)

`CREATE INDEX idx_folders_user_id_id ON folders(user_id, id);`

```sql
-- 모든 폴더안 템플릿 조회
EXPLAIN 
SELECT f.*, t.* 
FROM folders f 
LEFT JOIN templates t ON f.id = t.folder_id 
WHERE f.user_id = 1;
```

#### 복합 인덱스 X

`FK 인덱스 자동 사용 (user_id=1, 폴더 3개)`
 
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/34568fe6-0190-44cc-ad40-d20cd7c40673" />

#### 복합 인덱스 적용

`적은 데이터에서 인덱스 사용이 오히려 성능 저하(전체를 탐색하는게 빠름)`

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/ff2cfb59-d120-4ea9-a343-52824bc45023" />

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/b5e73946-b32c-40ec-a9eb-52b799015e89" />

#### 조회할 사용자에 데이터 추가

`폴더 1,000개, 각 폴더당 템플릿 5개(총 5,000개) 추가`    
`MySQL 옵티마이저가 인덱스 사용 안하고 전체 조회(filtered: 99.7%)`

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/db214f41-d57e-4bf5-bfe4-e295708af8a5" />

#### 다른 사용자 데이터 추가

`다른 사용자 폴더 300개 추가`   
`복합 인덱스를 사용하기는 시작했지만 여전히 느림 (전체 데이터가 더 큼)`

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/f5c89c83-425a-4403-abb9-c1d67ceadc6e" />

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/1fc4a0f8-20b0-45f1-b1aa-487ff4451eea" />

#### 조회할 사용자 폴더 삭제

`조회할 사용자 폴더를 1,000개 -> 3개로 감소 (각 폴더당 템플릿 2개)`    
`복합 인덱스 사용으로 성능 향상`

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/b1dbb693-5df0-40f0-94d4-bf22790355a0" />

### 정렬된 메모 조회 SQL 성능 개선

`총 메모 개수`

```sql
SELECT COUNT(*) FROM memos;

-- 61935개
```

`복합 인덱스 추가`

```sql
CREATE INDEX idx_memos_user_id_updated_at ON memos(user_id, updated_at DESC);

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

#### 복합 인덱스 X (FK 단일 인덱스 사용)

`filesort 사용한 정렬 연산`

<img width="721" height="46" alt="image" src="https://github.com/user-attachments/assets/9c0f59f3-7024-408b-a2d0-c7a739850c81" />

#### 복합 인덱스 사용

<img width="934" height="48" alt="image" src="https://github.com/user-attachments/assets/b5b424cf-dcab-4fea-9d1a-e595bd5a6c5e" />

`PROFILES 쿼리 실행 시간`

<img width="885" height="36" alt="image" src="https://github.com/user-attachments/assets/14437967-3303-4b20-95db-2fdded0750d3" />

#### EXPLAIN ANALYZE 분석

```
인덱스 사용 X
'-> Sort: m.updated_at DESC  (cost=4.55 rows=13) (actual time=0.121..0.124 rows=13 loops=1)
    -> Index lookup on m using idx_memos_id (user_id=8)  (cost=4.55 rows=13) (actual time=0.0954..0.102 rows=13 loops=1)'

총 걸린시간(actual time):0.124ms
1. user_id=8인 데이터 13건 찾는 시간: 0.102ms 
2. 정렬(Sort) 시간: 0.022ms

인덱스 사용 O
'-> Index lookup on m using idx_memos_user_id_updated_at (user_id=8)  (cost=4.55 rows=13) (actual time=0.0531..0.0565 rows=13 loops=1)'

총 걸린시간(actual time):0.0565ms (정렬 없음)

0.124ms -> 0.0565ms 단축
```

`Performance Schema`

```
SELECT m.id, m.created_at, m.updated_at 
FROM memos m 
WHERE m.user_id = 8 
ORDER BY m.updated_at DESC;
```

<img width="614" height="123" alt="image" src="https://github.com/user-attachments/assets/03b01c9e-b98b-40b4-917e-d293316aa743" />

#### 쓰기 시간 측정

```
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

<img width="505" height="123" alt="image" src="https://github.com/user-attachments/assets/1b82220c-42ad-4ef7-855b-6e95e8c64190" />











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