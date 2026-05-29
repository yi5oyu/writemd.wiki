`AI 채팅 다이어그램`

![ai채팅](https://github.com/user-attachments/assets/5ba037e8-c475-41a9-a3e0-b70ecae70fc3)

`AI 채팅 로그`

<img width="1292" height="1000" alt="image" src="https://github.com/user-attachments/assets/708e0365-38ae-47dd-b3df-000ff95aee80" />


## 1. 노트 대화ID 생성

`톰캣 스레드: 0.0-8888-exec-1`

```
1. Redis JWT 인증 정보 조회
2. NoteController.createSession() 호출
 - 노트 대화ID 포함한 ConversationDTO 반환
```

<details>
<summary>
NoteController
</summary>

```java
public class NoteController {
    @PostMapping("/{noteId}")
    public ConversationDTO createSession(@PathVariable Long noteId, @RequestBody Map<String, Object> requestPayload) {
        return chatService.createSession(noteId, (String) requestPayload.get("title"));
    }
}
```

</details>

## 2. 채팅 요청/비동기 대기 -> SSE 연결 요청 or SSE 연결 -> 채팅 요청

`톰캣 스레드(채팅 요청): 0.0-8888-exec-5 `     
`톰캣 스레드(SSE 연결): 0.0-8888-exec-7` 

> 0.0-8888-exec-6: 과거 대화 내역 조회

```
[채팅 요청이 먼저 들어올 경우]
1. Redis JWT 인증 정보 조회
2. ChatController.chat() 호출
3. ChatManager.processChatRequest() 호출
 - ConcurrentHashMap에 CompletableFuture 생성하고 콜백 등록 후 스레드 해제
 -> SSE 연결 요청

[SSE 연결 요청이 먼저 들어올 경우]
1. Redis JWT 인증 정보 조회
2. ChatController.streamChat() 호출
3. sseEmitter 객체 등록/추가
3. ChatManager.triggerPendingChat() 호출
 - 채팅 요청이 아직 들어오지 않음. 스레드 해제
 -> 채팅 요청
```

> [!NOTE]  
> **장애 격리**    
> 엔드포인트 SSE 연결(GET)과 API 요청(POST) 분리    
>    
> **비동기 콜백**    
> 네트워크 상황에 따라 채팅 요청이 SSE 연결보다 서버에 먼저 도착하는 경우 채팅 로직을 실행하지 않고 CompletableFuture를 사용한 비동기 콜백 활용 

<details>
<summary>
ChatController, ChatManager, SseEmitterManager
</summary>

```java
public class ChatController {
    // ...
    @PostMapping("/{userId}/{sessionId}/{apiId}")
    public ResponseEntity<String> chat(@PathVariable Long userId, @PathVariable Long sessionId, @PathVariable Long apiId, @RequestBody Map<String, Object> requestPayload) {
        String content = (String) requestPayload.get("content");
        String processedContent = (String) requestPayload.get("processedContent");
        String model = (String) requestPayload.get("model");

        if (content == null || content.isBlank()) {
            return ResponseEntity.badRequest().body("content 없음");
        }
        if (processedContent == null || processedContent.isBlank()) {
            processedContent = content;
        }

        try {
            chatManager.processChatRequest(sessionId, userId, apiId, model, content, processedContent);
            return ResponseEntity.accepted().body("채팅 시작. SSE 연결 중...");
        } catch (Exception e) {
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body("채팅 시작 실패: " + e.getMessage());
        }
    }

    @GetMapping(value = "/stream/{sessionId}", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public SseEmitter streamChat(@PathVariable Long sessionId) {
        SseEmitter emitter = new SseEmitter(300_000L);

        try {
            log.info("SSE 객체 등록(sseEmitterManager)");
            sseEmitterManager.addEmitter(sessionId, emitter);

            chatManager.triggerPendingChat(sessionId);

            emitter.send(SseEmitter.event()
                .name("connect")
                .data("connected_session_" + sessionId));
        } catch (Exception e) {
            log.error("{}연결 등록 실패", sessionId, e);
            emitter.completeWithError(new RuntimeException("SSE 연결 등록 실패 " + sessionId));
            return emitter;
        }

        try {
            sseEmitterManager.sendToSession(sessionId, "connect", "세션에 SSE 연결 시작" + sessionId);
            log.info("연결 시작 {}:", sessionId);
        } catch (Exception e) {
            log.warn("연결 시작 실패 {}", sessionId, e);
        }
        return emitter;
    }
}

public class ChatManager {
    private final ChatService chatService;
    private final SseEmitterManager sseEmitterManager;
    private final Map<Long, CompletableFuture<Void>> connectionWaiters = new ConcurrentHashMap<>();

    public void processChatRequest(Long sessionId, Long userId, Long apiId, String model, String content, String processedContent) {
        CompletableFuture<Void> sseReadyFuture = connectionWaiters.computeIfAbsent(
            sessionId, k -> new CompletableFuture<>()
        );

        sseReadyFuture.orTimeout(30, TimeUnit.SECONDS)
            .thenRun(() -> {
                log.info("SSE 연결 확인. LLM 처리 시작 (sessionId: {})", sessionId);
                chatService.chat(sessionId, userId, apiId, model, content, processedContent);
            })
            .exceptionally(ex -> {
                log.warn("SSE 연결 요청 타임아웃. 제거 (sessionId: {})", sessionId);
                connectionWaiters.remove(sessionId);
                return null;
            });

        if (sseEmitterManager.getEmitter(sessionId) != null) {
            triggerPendingChat(sessionId);
        } else {
            log.info("SSE 미연결 상태. 대기열 등록 완료 (sessionId: {})", sessionId);
        }
    }

    public void triggerPendingChat(Long sessionId) {
        CompletableFuture<Void> sseReadyFuture = connectionWaiters.remove(sessionId);

        if (sseReadyFuture != null && !sseReadyFuture.isDone()) {
            log.info("대기 중인 채팅 요청 트리거 (sessionId: {})", sessionId);
            sseReadyFuture.complete(null);
        }
    }
}

@Component
public class SseEmitterManager {
    private final Map<Long, SseEmitter> emitters = new ConcurrentHashMap<>();
    private final Map<String, SseEmitter> namedEmitters = new ConcurrentHashMap<>();
    private final AtomicInteger activeEmitters = new AtomicInteger(0);

    public void addEmitter(Long sessionId, SseEmitter emitter) {
        SseEmitter existingEmitter = this.emitters.put(sessionId, emitter);
        if (existingEmitter != null) {
            log.warn("기존 Emitter {}. 이전 연결을 완료 처리", sessionId);
            try {
                existingEmitter.complete();
            } catch (Exception e) {
                log.debug("기존 Emitter 완료 처리 중 오류 {}: {}", sessionId, e.getMessage());
            }
        } else {
            activeEmitters.incrementAndGet();
        }

        log.info("Emitter 추가됨 {}. 현재 활성 Emitter 수: {}", sessionId, activeEmitters.get());

        emitter.onCompletion(() -> {
            log.info("Emitter 완료됨 {}", sessionId);
            this.removeEmitterInternal(sessionId, emitter, "completion");
        });

        emitter.onTimeout(() -> {
            log.warn("Emitter 타임아웃 {}", sessionId);
            this.removeEmitterInternal(sessionId, emitter, "timeout");
        });

        emitter.onError(e -> {
            log.error("Emitter 오류 발생 {}: {}", sessionId, e.getMessage());
            this.removeEmitterInternal(sessionId, emitter, "error");
        });
    }
   
    // ...
}
```

</details>

## 3. AI 스트리밍

`익스큐터 스레드: task-async-1`      
`Netty 스레드: reactor-http-epoll-4`        
`Reactor 스레드: boundedElastic-1`     
`스케줄러 스레드: scheduler-2`    

```
1. SSE 연결 요청 -> ChatService.chat() 호출 후 스레드 반환
 - 0.0-8888-exec-7 -> task-async-1
2. API 키 검증 -> 채팅 내역 조회 -> 스트림 설정 -> sseEmitter 추가 후 task-async-1 스레드 반환
3. LLM API의 데이터(청크) 수신 후 SseEmitter로 데이터 전송 반복
 - 채팅 완료까지 Netty 이벤트 루프로 논블로킹으로 반복
4. [스트리밍 중 하트비트] Nginx 타임아웃 방지를 위한 더미 데이터 전송
 - 스케줄러 스레드가 30초 주기로 더미 데이터 전송해 연결 유지/유령 세션 감지/제거
5. AI 채팅 기록 JPA로 DB 저장 후 sseEmitter 해제
 - 동기 JPA 사용하는 I/O 블로킹 작업은 Reactor 스레드가 처리 후 해제
```

> [!NOTE]  
> **SseEmitter 객체 락**    
> 스트리밍 청크 전송 스레드와 하트비트 스레드가 동일 객체에 동시 접근해 발생할 수 있는 충돌/에러를 세션별 동기화(synchronized)로 차단   

<details>
<summary>
AsyncConfig, ChatService, SseEmitterManager 
</summary>

```java
@Configuration
@EnableAsync
public class AsyncConfig implements AsyncConfigurer {
    @Override
    @Bean(name = "taskExecutor")
    @Primary
    public Executor getAsyncExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(10);
        executor.setMaxPoolSize(20);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("task-async-");

        // TaskDecorator 설정(SecurityContext 전파)
        executor.setTaskDecorator(new SecurityContextTaskDecorator());
        // 메인 스레드 위임
        executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());

        executor.initialize();
        return executor;
    }

    @Bean(name = "taskScheduler")
    public ThreadPoolTaskScheduler taskScheduler() {
        ThreadPoolTaskScheduler scheduler = new ThreadPoolTaskScheduler();
        scheduler.setPoolSize(10);
        scheduler.setThreadNamePrefix("scheduler-");

        scheduler.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());

        scheduler.setWaitForTasksToCompleteOnShutdown(true);
        scheduler.setAwaitTerminationSeconds(60);

        scheduler.initialize();
        return scheduler;
    }

    @Bean
    public ScheduledExecutorService scheduledExecutorService(ThreadPoolTaskScheduler taskScheduler) {
        return taskScheduler.getScheduledExecutor();
    }

    @Override
    public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler() {
        return (throwable, method, params) -> {
            System.err.println("비동기 메서드 예외 발생: " + method.getName());
            throwable.printStackTrace();
        };
    }
}

@Async
    public void chat(Long sessionId, Long userId, Long apiId, String model, String content, String processedContent) {
        log.info("STEP 1: 채팅 처리 시작 (sessionId: {}, userId: {}, apiId: {}, model: {})", sessionId, userId, apiId, model);

        Disposable disposable = null;
        try {
            log.info("STEP 2: API 키 조회 시작 (userId: {}, apiId: {})", userId, apiId);
            APIDTO api = cachingDataService.findApiKey(userId, apiId);
            if (api == null) {
                log.error("STEP 2-2: API 키를 찾을 수 없음, 채팅 중단 - apiId: {}", apiId);
                sseEmitterManager.sendToSession(sessionId, "error", "API_NOT_FOUND::API 키 정보를 찾을 수 없습니다. 설정을 확인해주세요.");
                return;
            }

            String aiModel = api.getAiModel();
            String apiKey = api.getApiKey();
            log.info("STEP 2: API 키 조회 완료 (aiModel: {})", aiModel);

            ChatClient chatClient = initializeChatClient(aiModel, apiKey, model);

            log.info("STEP 4: 채팅 내역 조회 시작 (sessionId: {})", sessionId);
            List<Message> messages = chatHistory(sessionId, processedContent);
            log.info("STEP 4: 채팅 내역 조회 완료 (메시지 수: {})", messages.size());

            log.info("STEP 6: 스트림 설정 시작");
            Flux<ChatResponse> responseStream = chatClient.prompt(new Prompt(messages)).stream()
                .chatResponse().onErrorResume(error -> {
                    log.error("STEP 6-ERROR: 스트림 오류 발생: {}", error.getMessage());
                    if (error.getMessage() != null
                        && error.getMessage().contains("message endpoint")) {
                        log.error("STEP 6-ERROR: 도구 실행 오류 감지 (sessionId: {}): {}", sessionId, error.getMessage());
                        sseEmitterManager.sendToSession(sessionId, "error", "AI 도구 실행 오류: " + error.getMessage());
                        return Flux.empty();
                    }
                    return Flux.error(error);
                });
            log.info("STEP 6: 스트림 설정 완료");

            StringBuilder fullResponse = new StringBuilder();
            log.info("STEP 7: 응답 처리 시작");

            disposable = responseStream
                .doOnNext(chatResponse -> {
                    log.debug("STEP 7-CHUNK: 응답 청크 수신");
                    if (activeStreams.get(sessionId) == null || activeStreams.get(sessionId).isDisposed()) {
                        log.warn("STEP 7-WARN: 스트림 처리 중 중단 감지 (sessionId: {}), 추가 처리 중단.", sessionId);
                    }

                    String chunk = chatResponse.getResult() != null && chatResponse.getResult().getOutput() != null
                        ? chatResponse.getResult().getOutput().getText() : "";
                    if (chunk != null && !chunk.isEmpty()) {
                        log.debug("STEP 7-CHUNK: 청크 내용: {} (길이: {})",
                            chunk.length() > 20 ? chunk.substring(0, 20) + "..." : chunk, chunk.length());
                        fullResponse.append(chunk);
                        sseEmitterManager.sendToSession(sessionId, "message", chunk);
                    } else {
                        log.debug("STEP 7-CHUNK: 빈 응답 청크 수신 (sessionId: {})", sessionId);
                    }
                })
                .doOnError(error -> {
                    log.error("STEP 7-ERROR: AI 스트리밍 중 오류 (sessionId: {}): {}", sessionId, error.getMessage(), error);

                    String errorMessage;
                    String errorType;

                    // 에러 메시지 먼저 확인
                    String message = error.getMessage() != null ? error.getMessage().toLowerCase() : "";

                    // API 키 관련 오류 체크 (401, invalid_api_key 등)
                    if (message.contains("401") || message.contains("unauthorized")
                        || message.contains("invalid_api_key")
                        || message.contains("authentication_error")) {
                        errorType = "INVALID_API_KEY";
                        errorMessage = "올바르지 않은 API 키입니다. API 설정을 확인해주세요.";
                        log.error("STEP 7-ERROR: API 키 오류 감지");

                    } else if (message.contains("429") || message.contains("rate_limit")) {
                        errorType = "RATE_LIMIT_EXCEEDED";
                        errorMessage = "API 사용량 제한을 초과했습니다.";
                        log.error("STEP 7-ERROR: 사용량 제한 초과");

                    } else if (message.contains("insufficient_quota")) {
                        errorType = "INSUFFICIENT_QUOTA";
                        errorMessage = "API 할당량이 부족합니다.";
                        log.error("STEP 7-ERROR: 할당량 부족");

                    } else if (message.contains("message endpoint")) {
                        errorType = "TOOL_EXECUTION_ERROR";
                        errorMessage = "AI 도구 실행 중 오류 발생: " + error.getMessage();
                        log.error("STEP 7-ERROR: 도구 실행 오류");

                    } else if (error instanceof NonTransientAiException) {
                        errorType = "AI_SERVICE_ERROR";
                        errorMessage = "AI 서비스 오류: " + error.getMessage();
                        log.error("STEP 7-ERROR: NonTransientAiException 발생");

                    } else {
                        errorType = "STREAM_ERROR";
                        errorMessage = "스트림 처리 중 내부 오류: " + error.getMessage();
                        log.error("STEP 7-ERROR: 기타 내부 오류 발생");
                    }

                    sseEmitterManager.sendToSession(sessionId, "error", errorType + "::" + errorMessage);
                })
                .doOnComplete(() -> {
                    log.info("STEP 8: AI 스트리밍 완료 (sessionId: {}, 총 응답 길이: {})", sessionId, fullResponse.length());
                    sseEmitterManager.sendToSession(sessionId, "complete", "[DONE]");
                    // DB 저장
                    try {
                        log.info("STEP 9: DB 저장 시작");
                        saveChat(sessionId, "user", content);
                        saveChat(sessionId, "assistant", fullResponse.toString());
                        log.info("STEP 9: 채팅 기록 저장 완료 (assistant) (sessionId: {})", sessionId);
                    } catch (Exception e) {
                        log.error("STEP 9-ERROR: 최종 응답 DB 저장 실패 (sessionId: {}): {}", sessionId, e.getMessage(), e);
                        sseEmitterManager.sendToSession(sessionId, "error", "최종 응답 저장 중 오류 발생");
                    }
                }).doFinally(signalType -> {
                    log.info("STEP 10: 스트림 종료됨 (Signal: {}, sessionId: {})", signalType, sessionId);
                    activeStreams.remove(sessionId);
                    log.info("STEP 10: activeStreams에서 제거 완료 (sessionId: {})", sessionId);
                }).subscribe();

            if (disposable != null && !disposable.isDisposed()) {
                activeStreams.put(sessionId, disposable);
                log.info("STEP 11: 새 스트림 구독 시작 및 activeStreams에 추가됨 (sessionId: {})", sessionId);
            } else {
                log.warn("STEP 11-WARN: 스트림 구독 후 Disposable 객체가 null이거나 이미 취소됨 (sessionId: {})", sessionId);
            }

        } catch (Exception e) {
            log.error("STEP ERROR: 채팅 처리 중 예외 발생 (sessionId: {}): {}", sessionId, e.getMessage(), e);

            String errorMessage;
            String errorType = "GENERAL_ERROR";

            Throwable cause = e;
            NonTransientAiException nte = null;
            while (cause != null) {
                if (cause instanceof NonTransientAiException) {
                    nte = (NonTransientAiException) cause;
                    log.error("STEP ERROR: NonTransientAiException 발견: {}", nte.getMessage());
                    break;
                }
                cause = cause.getCause();
            }

            if (nte != null) {
                String message = nte.getMessage() != null ? nte.getMessage().toLowerCase() : "";
                log.error("STEP ERROR: 상세 오류 메시지: {}", message);

                if (message.contains("invalid_api_key") || message.contains("authentication_error")
                    || message.contains("401")) {
                    errorMessage = "잘못된 API 키 또는 인증 오류입니다.";
                    errorType = "INVALID_API_KEY";
                    log.error("STEP ERROR: API 키 또는 인증 오류 감지");
                } else if (message.contains("rate_limit_error") || message.contains("429")) {
                    errorMessage = "API 사용량 제한을 초과했습니다.";
                    errorType = "RATE_LIMIT_EXCEEDED";
                    log.error("STEP ERROR: 사용량 제한 초과 오류 감지");
                } else {
                    errorMessage = "AI 서비스 설정 또는 통신 오류: " + nte.getMessage();
                    errorType = "AI_CONFIG_ERROR";
                    log.error("STEP ERROR: AI 서비스 설정 또는 통신 오류 감지");
                }
            } else {
                errorMessage = "채팅 처리 준비 중 오류 발생: " + e.getMessage();
                errorType = "INTERNAL_SETUP_ERROR";
                log.error("STEP ERROR: 일반 내부 오류 감지");
            }

            log.info("STEP ERROR: 사용자에게 오류 전송 (type: {}, message: {})", errorType, errorMessage);
            sseEmitterManager.sendToSession(sessionId, "error", errorType + "::" + errorMessage);
        }

        log.info("STEP FINAL: 채팅 메소드 종료 (sessionId: {})", sessionId);
    }
}

@Component
public class SseEmitterManager {
    private final Map<Long, SseEmitter> emitters = new ConcurrentHashMap<>();
    private final Map<String, SseEmitter> namedEmitters = new ConcurrentHashMap<>();
    private final AtomicInteger activeEmitters = new AtomicInteger(0);

    public void sendToNamedSession(String emitterId, String eventName, Object data) {
        SseEmitter emitter = namedEmitters.get(emitterId);
        if (emitter == null) {
            log.warn("활성 Named Emitter 없음 - 이벤트 전송 불가 {}, {}", eventName, emitterId);
            return;
        }
        
        synchronized (emitter) {
            try {
                emitter.send(event().name(eventName).data(data));
                log.debug("Named 이벤트 전송 성공 {}, {}", eventName, emitterId);
            } catch (IOException | IllegalStateException e) {
                log.warn("Named 이벤트 전송 실패 {}, {}, {}. Emitter 제거 시도.", eventName, emitterId, e.getMessage());
                removeNamedEmitterInternal(emitterId, emitter, "전송 실패");
            } catch (Exception e) {
                // 기타 예외 처리
                log.error("Named 이벤트 전송 중 예상치 못한 오류 {}, {}, {}", eventName, emitterId, e.getMessage(), e);
                removeNamedEmitterInternal(emitterId, emitter, "전송 에러");
            }
        }
    }
   
    // ...
}
```

</details>
