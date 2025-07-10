## 테이블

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
    
    SESSIONS {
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
    NOTES ||--o{ SESSIONS : "생성"
    
    SESSIONS ||--o{ CHATS : "기록"
    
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

## 자동 생성된 인덱스

### 클러스터 인덱스(Clustered Index)

`9개 테이블 모두 id 컬럼을 PRIMARY KEY로 하는 클러스터드 인덱스가 자동 생성`    
`모든 데이터가 id 순서로 물리적으로 정렬되어 저장되며 범위 검색과 순차 접근이 최적화됨`

<img width="640" alt="image" src="https://github.com/user-attachments/assets/54e02a56-cd59-46de-b119-664bf5915bcc" />

### 비클러스터 인덱스(Non-Clustered Index)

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