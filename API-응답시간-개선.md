<details>
<summary>
모니터링 결과
</summary>

`단일 사용자 테스트 모니터링`

<img width="1280" alt="{54CB22D7-7AA8-4485-893B-3AACE9E67C1E}" src="https://github.com/user-attachments/assets/b8cff87f-dd03-431a-a9a9-c258c4ae2485" />

`개선 후`

<img width="1280" height="611" alt="{7EF2AEE5-F69C-4123-A139-168486FCF824}" src="https://github.com/user-attachments/assets/7ca3db9c-a9aa-43b5-be26-9da12202896e" />

</details>

## 로그인(리다이렉트)

<img width="1296" height="478" alt="image" src="https://github.com/user-attachments/assets/a0565a5d-6773-422c-b4b0-b207c818690c" />

### 캐시 사용한 로그인 성능 개선

`로그인 데이터 플로우`

1. 사용자가 GitHub OAuth 로그인 시도
2. GitHub 인증. `/login/oauth2/code/github`로 리다이렉트
3. `UserService.saveUser()` 메서드 실행
   - 기존 유저: 정보 업데이트
   - 신규 유저: 유저 생성 + 초기 폴더/템플릿 데이터 생성
4. 메인 페이지로 리다이렉트

### 문제/원인

GET [302] - REDIRECTION | 832ms(평균) 1.34s(최고) 321ms(최저)

`신규 유저 생성시에 발생하는 문제 확인`

1. 신규 유저 가입할때마다 동일한 디스크에서 동일한 JSON 파일 2개를 매번 새로 읽음
2. 하나의 트랜잭션에서 유저 저장, 폴더/템플릿 생성이 동기적으로 실행

`데이터 플로우`

1. DB 유저 정보 조회
   - 기존 유저: 변경사항 확인 후 있으면 DB 업데이트
   - 신규 유저: JSON 파일 디스크에서 읽어 DB 저장

<details>
<summary>
기존 코드
</summary>

```java
// UserService
    @Transactional
    public Users saveUser(String githubId, String name, String htmlUrl, String avatarUrl, String principalName) {

        Optional<Users> user = userRepository.findByGithubId(githubId);
        if (user.isPresent()) {
            Users existingUser = user.get();
            boolean updated = false;

            if (!Objects.equals(existingUser.getName(), name)) {
                existingUser.setName(name);
                updated = true;
            }
            if (!Objects.equals(existingUser.getAvatarUrl(), avatarUrl)) {
                existingUser.setAvatarUrl(avatarUrl);
                updated = true;
            }
            if (!Objects.equals(existingUser.getPrincipalName(), principalName)) {
                existingUser.setPrincipalName(principalName);
                updated = true;
            }

            return updated ? userRepository.save(existingUser) : existingUser;
        }

        // 새 유저 저장
        Users newUser = Users.builder()
            .githubId(githubId)
            .name(name)
            .htmlUrl(htmlUrl)
            .avatarUrl(avatarUrl)
            .principalName(principalName)
            .build();

        Folders myFolder = Folders.builder()
            .users(newUser)
            .title("내 템플릿")
            .build();

        Folders gitFolder = Folders.builder()
            .users(newUser)
            .title("깃 허브")
            .build();

        // JSON 파일에서 템플릿 데이터 로드
        List<Map<String, String>> myTemplates;
        List<Map<String, String>> gitTemplates;

        try {
            Resource myResource = new ClassPathResource("data/template.json");
            myTemplates = objectMapper.readValue(myResource.getInputStream(),
                new TypeReference<List<Map<String, String>>>() {
                });
        } catch (IOException e) {
            myTemplates = Collections.emptyList();
        }

        for (Map<String, String> templateData : myTemplates) {
            Templates template = Templates.builder().folders(myFolder)
                .title(templateData.getOrDefault("title", ""))
                .description(templateData.getOrDefault("description", ""))
                .content(templateData.getOrDefault("content", ""))
                .build();

            myFolder.getTemplates().add(template);
        }

        try {
            Resource resource = new ClassPathResource("data/git_template.json");
            gitTemplates = objectMapper.readValue(resource.getInputStream(),
                new TypeReference<List<Map<String, String>>>() {
                });
        } catch (IOException e) {
            gitTemplates = Collections.emptyList();
        }

        for (Map<String, String> templateData : gitTemplates) {
            Templates template = Templates.builder().folders(gitFolder)
                .title(templateData.getOrDefault("title", ""))
                .description(templateData.getOrDefault("description", ""))
                .content(templateData.getOrDefault("content", ""))
                .build();

            gitFolder.getTemplates().add(template);
        }

        newUser.getFolders().add(myFolder);
        newUser.getFolders().add(gitFolder);

        return userRepository.save(newUser);
    }
```
</details>

### 문제 해결

GET [302] - REDIRECTION | 348ms(평균) 403ms(최고) 227ms(최저)

`평균 응답시간: 832ms -> 348ms`
`최고 응답시간: 1.34s -> 403ms`
`최저 응답시간: 321ms -> 227ms`

1. 변경이 없고 모든 신규 가입자가 공유하는 템플릿 JSON 데이터를 애플리케이션 구동 시점에 1회만 읽어 힙 메모리에 캐싱
2. 유저 정보 Redis 캐싱으로 DB 접근 빈도 감소
3. 로그인 핵심 로직 외 부가 로직은 비동기 이벤트(@Async + ThreadPoolExecutor) 처리 

`데이터 플로우`

1. 유저정보 Redis 캐시 조회
   - 캐시 히트: 유저 정보 변경사항 체크
      - 변경사항 없음
      - 변경사항 있음: DB 프록시 객체/캐시 업데이트
   - 캐시 미스: DB 조회/유저정보 캐시 비동기 업데이트
      - 기존 유저: 변경사항 확인 후 DB 업데이트하고 비동기 이벤트 발행
      - 신규 유저: 신규 유저 생성 DB 저장 커밋 후 비동기 이벤트 발행, 로컬 캐시에서 폴더/템플릿 조회 후 초기 데이터 생성

<details>
<summary>
수정 코드
</summary>

```java

// config/RedisConfig.cacheManager()
    // 자동 캐싱설정

// cache/CacheInitializer
    // 캐시 초기화, 초기 JSON 데이터 캐싱

// service/CachingDataService
    // 유저 정보 찾기
    @Cacheable(value = "user", key = "#githubId")
    public UserDTO findUserByGithubId(String githubId) {
        Optional<Users> users = userRepository.findByGithubId(githubId);

        Users user = users.orElseThrow(() ->
            new RuntimeException("유저 찾을 수 없음: " + githubId));

        return UserDTO.builder()
            .userId(user.getId())
            .githubId(user.getGithubId())
            .name(user.getName())
            .avatarUrl(user.getAvatarUrl())
            .htmlUrl(user.getHtmlUrl())
            .build();
    }

    // 유저 정보 비동기 redis 저장 
    @Async
    public void updateUserCacheAsync(String githubId, Users user) {
        Cache cache = cacheManager.getCache("user");
        if (cache != null) {
            cache.put(githubId, user);
        }
    }

// service/UserService.saveUser() 리팩토링
    @Transactional
    public void saveUser(String githubId, String name, String htmlUrl, String avatarUrl, String principalName) {
        // 캐시 조회
        UserDTO cachedUser = null;
        try {
            cachedUser = cachingDataService.findUserByGithubId(githubId);
        } catch (RuntimeException e) {
            // 캐시 미스
        }

        // 캐시 히트
        if (cachedUser != null) {
            // 변경사항 체크 후 업데이트
            if (!Objects.equals(cachedUser.getName(), name) || !Objects.equals(cachedUser.getAvatarUrl(), avatarUrl)) {
                Users userToUpdate = userRepository.getReferenceById(cachedUser.getUserId());
                userToUpdate.setName(name);
                userToUpdate.setAvatarUrl(avatarUrl);
                Users savedUser = userRepository.save(userToUpdate);

                // 캐시 업데이트(이벤트 발행)
                eventPublisher.publishEvent(new UserUpdatedEvent(this, UserDTO.fromEntity(savedUser)));
            }
            return;
        }

        // 캐시 미스
        Optional<Users> userOpt = userRepository.findByGithubId(githubId);

        // 기존 사용자
        if (userOpt.isPresent()) {
            Users user = userOpt.get();
            boolean isUpdated = false;

            // 변경사항 체크
            if (!Objects.equals(user.getName(), name)) {
                user.setName(name);
                isUpdated = true;
            }
            if (!Objects.equals(user.getAvatarUrl(), avatarUrl)) {
                user.setAvatarUrl(avatarUrl);
                isUpdated = true;
            }
            if (!Objects.equals(user.getPrincipalName(), principalName)) {
                user.setPrincipalName(principalName);
                isUpdated = true;
            }

            // 변경사항 있으면 업데이트
            if (isUpdated) {
                user = userRepository.save(user);
            }
            // 캐시 업데이트(이벤트 발행)
            eventPublisher.publishEvent(new UserUpdatedEvent(this, UserDTO.fromEntity(user)));

            // 새로운 사용자
        } else {
            Users newUser = Users.builder()
                .githubId(githubId)
                .name(name)
                .htmlUrl(htmlUrl)
                .avatarUrl(avatarUrl)
                .principalName(principalName)
                .build();
            Users savedUser = userRepository.save(newUser);

            // 새 사용자 이벤트 발행(초기 데이터 생성)
            eventPublisher.publishEvent(new UserCreatedEvent(this, savedUser));

            // 캐시 업데이트(이벤트 발행)
            eventPublisher.publishEvent(new UserUpdatedEvent(this, UserDTO.fromEntity(savedUser)));
        }
    }

// event/UserCreatedEvent
@Getter
public class UserCreatedEvent extends ApplicationEvent {

    private final Users user;

    public UserCreatedEvent(Object source, Users user) {
        super(source);
        this.user = user;
    }
}

// listener/UserEventListener
    // 새 사용자 데이터 생성
    @Async
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void handleUserCreatedEvent(UserCreatedEvent event) {
        Users user = event.getUser();
        log.info("새 데이터 생성: {}", user.getGithubId());

        try {
            // JSON 파일에서 템플릿 데이터 로드
            List<Map<String, String>> myTemplates = cachingDataService.getMyTemplates();
            List<Map<String, String>> gitTemplates = cachingDataService.getGitTemplates();

            Folders myFolder = Folders.builder()
                .users(user)
                .title("내 템플릿")
                .build();

            Folders gitFolder = Folders.builder()
                .users(user)
                .title("깃 허브")
                .build();

            for (Map<String, String> templateData : myTemplates) {
                Templates template = Templates.builder().folders(myFolder)
                    .title(templateData.getOrDefault("title", ""))
                    .description(templateData.getOrDefault("description", ""))
                    .content(templateData.getOrDefault("content", "")).build();
                myFolder.getTemplates().add(template);
            }

            for (Map<String, String> templateData : gitTemplates) {
                Templates template = Templates.builder().folders(gitFolder)
                    .title(templateData.getOrDefault("title", ""))
                    .description(templateData.getOrDefault("description", ""))
                    .content(templateData.getOrDefault("content", "")).build();
                gitFolder.getTemplates().add(template);
            }

            user.getFolders().add(myFolder);
            user.getFolders().add(gitFolder);

            userRepository.save(user);

            log.info("새 데이터 생성 완료: {}", user.getGithubId());

        } catch (Exception e) {
            log.error("새 데이터 생성 오류: {}", user.getGithubId(), e);
        }
    }
```

</details>

## 노트 생성

### 문제 확인

`사용자 조회 + 노트 생성 + 텍스트 엔티티 생성: 순차 처리, 불필요한 DB 조회 중복`

POST [200] - /api/note/create/{userName} | 204ms(평균) 338ms(최고) 151ms(최저)

<details>
<summary>
기존 코드
</summary>

```java
// NoteService
    public NoteDTO createNote(String userName, String noteName) {
        Users user = userRepository.findByGithubId(userName)
            .orElseThrow(() -> new RuntimeException("유저를 찾을 수 없습니다."));

        Notes newNote = Notes.builder()
            .users(user)
            .noteName(noteName)
            .build();

        Notes savedNote = noteRepository.save(newNote);

        Texts text = Texts.builder()
            .notes(savedNote)
            .markdownText("")
            .build();
        textRepository.save(text);

        NoteDTO note = NoteDTO.builder()
            .noteId(savedNote.getId())
            .noteName(savedNote.getNoteName())
            .createdAt(savedNote.getCreatedAt())
            .updatedAt(savedNote.getUpdatedAt())
            .build();

        return note;
    }
```

</details>

### 문제 해결

POST [200] - /api/note/create/{userName} | 134ms(평균) 295ms(최고) 85.7ms(최저)

`평균 응답시간: 204ms -> 134ms`
`최고 응답시간: 338ms -> 295ms`
`최저 응답시간: 151ms -> 85.7ms`

1. 반복적인 사용자 조회 캐싱
2. cascade 설정으로 한 번에 저장(DB 호출 감소)
2. 노트와 텍스트 엔티티 생성을 하나의 트랜잭션으로 관리

<details>
<summary>
수정 코드
</summary>

```java
// NoteService.createNote() 리팩토링
    @Transactional
    public NoteDTO createNote(String githubId, String noteName) {
        Users user = cachingDataService.findUserByGithubId(githubId);

        Notes newNote = Notes.builder()
            .users(user)
            .noteName(noteName)
            .build();

        Texts text = Texts.builder()
            .notes(newNote)
            .markdownText("")
            .build();

        newNote.setTexts(text);

        Notes savedNote = noteRepository.save(newNote);

        return NoteDTO.builder()
            .noteId(savedNote.getId())
            .noteName(savedNote.getNoteName())
            .createdAt(savedNote.getCreatedAt())
            .updatedAt(savedNote.getUpdatedAt())
            .build();
    }
```

</details>