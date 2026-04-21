## Spring AI 1.0.0 (GA)

`Spring AI starter 의존성에 포함된 자동설정 방식을 사용할 경우 api키와 모델을 동적으로 바꿀 수 없는 문제`

```yaml
# 'org.springframework.ai:spring-ai-starter-model-openai or anthropic' 의존성을 사용할 경우
  ai:
    openai:
      api-key: ${OPENAI_API_KEY}
      chat:
        options:
          model: gpt-4o
    anthropic:
      api-key: ${ANTHROPIC_API_KEY}
      chat:
        options:
          model: claude-3-5-sonnet-20241022
```

<!--
<details>
<summary>
Spring AI 핵심 아키텍처: ChatModel, Anthropic 자동 설정 구현체
</summary>
-->

### Spring AI 주요 상속 구조

```
Model (최상위 Interface)
└─ ChatModel (Interface)
   └─ AnthropicChatModel (Class)

# 스프링 자동 설정 클래스
AnthropicChatAutoConfiguration (Class)
├─ @Bean AnthropicApi()
└─ @Bean AnthropicChatModel()
```

`모든 AI Model이 가지는 공통적인 기능인 요청/응답 정의`

```java
// 최상위 인터페이스 Model
package org.springframework.ai.model;

public interface Model<TReq extends ModelRequest<?>, TRes extends ModelResponse<?>> {
	TRes call(TReq request);
}
```

`채팅에 관련된 메서드 정의`

```java
// 하위 상속 인터페이스 ChatModel
/**
 * default call(): 단일/다중 메시지(문자열) 메서드 기본값
 * Override call(): 메시지 + 프롬프트 옵션(Temperature, Max Tokens, 사용할 Tool 목록 등)
 * default getDefaultOptions(): 모델이 제공하는 기본적으로 적용되는 설정값
 * default stream(): 실시간 응답 생성하는 메서드(Reactor)
 */
package org.springframework.ai.chat.model;

import ...;

public interface ChatModel extends Model<Prompt, ChatResponse>, StreamingChatModel {
	default String call(String message) {
		Prompt prompt = new Prompt(new UserMessage(message));
		Generation generation = call(prompt).getResult();
		return (generation != null) ? generation.getOutput().getText() : "";
	}

	default String call(Message... messages) {
		Prompt prompt = new Prompt(Arrays.asList(messages));
		Generation generation = call(prompt).getResult();
		return (generation != null) ? generation.getOutput().getText() : "";
	}

	@Override
	ChatResponse call(Prompt prompt);

	default ChatOptions getDefaultOptions() {
		return ChatOptions.builder().build();
	}

	default Flux<ChatResponse> stream(Prompt prompt) {
		throw new UnsupportedOperationException("streaming is not supported");
	}
}
```

`Claude 서버에 맞게 통신하도록 구현된 클래스`

```java
// ChatModel를 상속받는 AnthropicChatModel 클래스
/**
 * Override call(), internalCall(): 동기 방식 응답
 * - 사용자가 보낸 Prompt(Message + Options)를 병합 후 internalCall()로 전달
 * - 내부적으로 도구가 있다면 실행한뒤 재귀 호출 후 최종 응답
 * Override stream(), internalStream(): 비동기 방식 응답
 * - 데이터(청크)가 올 때마다 응답, 도구 호출시 비동기 스레드에서 실행 후 스트림 응답
 * Builder(): 내부 객체를 동적으로 생성할 수 있게 해주는 빌더 클래스
 * 그 외: Claude에 맞게 변환/파싱, 모니터링을 위한 설정
 */
package org.springframework.ai.anthropic;

import ...;

public class AnthropicChatModel implements ChatModel {

	public static final String DEFAULT_MODEL_NAME = AnthropicApi.ChatModel.CLAUDE_3_7_SONNET.getValue();
	public static final Integer DEFAULT_MAX_TOKENS = 500;
	public static final Double DEFAULT_TEMPERATURE = 0.8;
	private static final Logger logger = LoggerFactory.getLogger(AnthropicChatModel.class);
	private static final ChatModelObservationConvention DEFAULT_OBSERVATION_CONVENTION = new DefaultChatModelObservationConvention();
	private static final ToolCallingManager DEFAULT_TOOL_CALLING_MANAGER = ToolCallingManager.builder().build();

	public final RetryTemplate retryTemplate;
	private final AnthropicApi anthropicApi;
	private final AnthropicChatOptions defaultOptions;
	private final ObservationRegistry observationRegistry;
	private final ToolCallingManager toolCallingManager;
	private final ToolExecutionEligibilityPredicate toolExecutionEligibilityPredicate;
	private ChatModelObservationConvention observationConvention = DEFAULT_OBSERVATION_CONVENTION;

	public AnthropicChatModel(AnthropicApi anthropicApi, AnthropicChatOptions defaultOptions,
			ToolCallingManager toolCallingManager, RetryTemplate retryTemplate, ObservationRegistry observationRegistry) {
		this(anthropicApi, defaultOptions, toolCallingManager, retryTemplate, observationRegistry,
				new DefaultToolExecutionEligibilityPredicate());
	}

	public AnthropicChatModel(AnthropicApi anthropicApi, AnthropicChatOptions defaultOptions,
			ToolCallingManager toolCallingManager, RetryTemplate retryTemplate, ObservationRegistry observationRegistry,
			ToolExecutionEligibilityPredicate toolExecutionEligibilityPredicate) {
		...
	}

	@Override
	public ChatResponse call(Prompt prompt) {
		Prompt requestPrompt = buildRequestPrompt(prompt);
		return this.internalCall(requestPrompt, null);
	}

	public ChatResponse internalCall(Prompt prompt, ChatResponse previousChatResponse) {
		...
		return response;
	}

	private DefaultUsage getDefaultUsage(AnthropicApi.Usage usage) {
		return new DefaultUsage(usage.inputTokens(), usage.outputTokens(), usage.inputTokens() + usage.outputTokens(), usage);
	}

	@Override
	public Flux<ChatResponse> stream(Prompt prompt) {
		Prompt requestPrompt = buildRequestPrompt(prompt);
		return this.internalStream(requestPrompt, null);
	}

	public Flux<ChatResponse> internalStream(Prompt prompt, ChatResponse previousChatResponse) {
		return Flux.deferContextual(contextView -> { ... }
	}

	private ChatResponse toChatResponse(ChatCompletionResponse chatCompletion, Usage usage) {
		...
		return new ChatResponse(generations, this.from(chatCompletion, usage));
	}

	private ChatResponseMetadata from(AnthropicApi.ChatCompletionResponse result) {
		return from(result, this.getDefaultUsage(result.usage()));
	}

	private ChatResponseMetadata from(AnthropicApi.ChatCompletionResponse result, Usage usage) {
		Assert.notNull(result, "Anthropic ChatCompletionResult must not be null");
		return ChatResponseMetadata.builder()
			...
			.build();
	}

	private Source getSourceByMedia(Media media) {
		...
	}

	private String fromMediaData(Object mediaData) {
		...
	}

	private Type getContentBlockTypeByMedia(Media media) {
		...
	}

	private MultiValueMap<String, String> getAdditionalHttpHeaders(Prompt prompt) {
		...
	}

	Prompt buildRequestPrompt(Prompt prompt) {
		...
	}

	@Override
	public ChatOptions getDefaultOptions() {
		return AnthropicChatOptions.fromOptions(this.defaultOptions);
	}

	public void setObservationConvention(ChatModelObservationConvention observationConvention) {
		Assert.notNull(observationConvention, "observationConvention cannot be null");
		this.observationConvention = observationConvention;
	}

	public static Builder builder() {
		return new Builder();
	}

	public static final class Builder {
		...
	}

}

```

`스프링 자동 설정으로 빈 등록되 싱글톤 객체가 만들어짐`

```java
// application.yml에 설정된 api 키와 모델을 가져와 불변 객체(final)가 됨
/**
 * AnthropicApi: api 키로 Claude 서버와 HTTP REST 통신
 * AnthropicChatModel: AnthropicApi을 포함해 Claude 전용으로 변환
 */
package org.springframework.ai.model.anthropic.autoconfigure;

import ...;

@AutoConfiguration(after = { RestClientAutoConfiguration.class, SpringAiRetryAutoConfiguration.class,
		ToolCallingAutoConfiguration.class, WebClientAutoConfiguration.class })
@EnableConfigurationProperties({ AnthropicChatProperties.class, AnthropicConnectionProperties.class })
@ConditionalOnClass(AnthropicApi.class)
@ConditionalOnProperty(name = SpringAIModelProperties.CHAT_MODEL, havingValue = SpringAIModels.ANTHROPIC, matchIfMissing = true)
@ImportAutoConfiguration(classes = { SpringAiRetryAutoConfiguration.class, RestClientAutoConfiguration.class,
		ToolCallingAutoConfiguration.class, WebClientAutoConfiguration.class })
public class AnthropicChatAutoConfiguration {

	@Bean
	@ConditionalOnMissingBean
	public AnthropicApi anthropicApi(AnthropicConnectionProperties connectionProperties,
			ObjectProvider<RestClient.Builder> restClientBuilderProvider,
			ObjectProvider<WebClient.Builder> webClientBuilderProvider, ResponseErrorHandler responseErrorHandler) {

		return AnthropicApi.builder()
			.baseUrl(connectionProperties.getBaseUrl())
			.completionsPath(connectionProperties.getCompletionsPath())
			.apiKey(connectionProperties.getApiKey())
			.anthropicVersion(connectionProperties.getVersion())
			.restClientBuilder(restClientBuilderProvider.getIfAvailable(RestClient::builder))
			.webClientBuilder(webClientBuilderProvider.getIfAvailable(WebClient::builder))
			.responseErrorHandler(responseErrorHandler)
			.anthropicBetaFeatures(connectionProperties.getBetaVersion())
			.build();
	}

	@Bean
	@ConditionalOnMissingBean
	public AnthropicChatModel anthropicChatModel(AnthropicApi anthropicApi, AnthropicChatProperties chatProperties,
			RetryTemplate retryTemplate, ToolCallingManager toolCallingManager,
			ObjectProvider<ObservationRegistry> observationRegistry,
			ObjectProvider<ChatModelObservationConvention> observationConvention,
			ObjectProvider<ToolExecutionEligibilityPredicate> anthropicToolExecutionEligibilityPredicate) {

		var chatModel = AnthropicChatModel.builder()
			.anthropicApi(anthropicApi)
			.defaultOptions(chatProperties.getOptions())
			.toolCallingManager(toolCallingManager)
			.toolExecutionEligibilityPredicate(anthropicToolExecutionEligibilityPredicate
				.getIfUnique(DefaultToolExecutionEligibilityPredicate::new))
			.retryTemplate(retryTemplate)
			.observationRegistry(observationRegistry.getIfUnique(() -> ObservationRegistry.NOOP))
			.build();

		observationConvention.ifAvailable(chatModel::setObservationConvention);

		return chatModel;
	}
}
```

<!--
</details>
-->

## ChatClient

`application.yml, build.gradle 변경`

1. starter 의존성을 유지하는 경우

```yaml
# 스프링 자동 설정을 사용하고 싶지 않을 경우
  ai:
    anthropic:
      api-key: dummy-key-not-used
    openai:
      api-key: dummy-key-not-used
```

> 공식 문서에서 권장하는 방식

2. 경량화된 의존성 사용

```gradle
// implementation 'org.springframework.ai:spring-ai-starter-model-anthropic'
// implementation 'org.springframework.ai:spring-ai-starter-model-openai'

implementation 'org.springframework.ai:spring-ai-anthropic'
implementation 'org.springframework.ai:spring-ai-openai'
```

> 개발 당시 Spring AI 1.0.0-M7을 사용중이었기 때문에 의존성 호환성 문제 생김

---

### ChatClient를 사용한 AI 통신

 - 실시간 채팅: UX 향상을 위한 비동기 논블로킹 stream 방식(Chunk 단위 텍스트 SSE 실시간 전송)
 - 프롬프트/도구를 사용한 응답: 동기 블로킹 call 방식(메타데이터를 포함한 완전한 데이터 패키징) 

`ChatClient 인터페이스`

```java
// ChatClient 동작 흐름(Fluent API)
/**
 * create(): ChatModel을 받아 Builder로 객체 생성
 * prompt(): AI 요청 시작(인터페이스에 가장 먼저 정의됨)
 * - ChatClientRequestSpec 인터페이스에 정의된 메서드 호출 가능
 * - 타입이 ChatClientRequestSpec인 메서드(.system(), .user(), .tools() 등) 호출하면 메서드 연결 가능
 * - call() or stream() 호출에 따라 응답 방식 선택
 * call(): 동기 블로킹 통신 
 * - CallResponseSpec 인터페이스에 정의된 메서드 호출 가능
 * - 단순 문자열(.content()) or 엔티티 객체(.entity(Class<T>)) or 여러 메타데이터(토큰 등)(.chatResponse())로 반환
 * stream(): 비동기 논블로킹 통신
 * - StreamResponseSpec 인터페이스에 정의된 메서드 호출 가능
 * - 단순 문자열(.content()) or 여러 메타 데이터(.chatResponse()) or 요청 처리 상태등(.chatClientResponse()) 3개의 타입으로 감싸진 Flux로 반환
 * Flux(reactor) 라이브러리에 정의된 메서드 호출 가능
 * - 리액티브 전용 연산자를 활용해 스트림 제어
 */
package org.springframework.ai.chat.client;

import ...;

public interface ChatClient {
	static ChatClient create(ChatModel chatModel) {
		return create(chatModel, ObservationRegistry.NOOP);
	}

	static ChatClient create(ChatModel chatModel, ObservationRegistry observationRegistry) {
		return create(chatModel, observationRegistry, null);
	}

	static ChatClient create(ChatModel chatModel, ObservationRegistry observationRegistry,
			@Nullable ChatClientObservationConvention observationConvention) {
		Assert.notNull(chatModel, "chatModel cannot be null");
		Assert.notNull(observationRegistry, "observationRegistry cannot be null");
		return builder(chatModel, observationRegistry, observationConvention).build();
	}

	static Builder builder(ChatModel chatModel) {
		return builder(chatModel, ObservationRegistry.NOOP, null);
	}

	static Builder builder(ChatModel chatModel, ObservationRegistry observationRegistry,
			@Nullable ChatClientObservationConvention customObservationConvention) {
		Assert.notNull(chatModel, "chatModel cannot be null");
		Assert.notNull(observationRegistry, "observationRegistry cannot be null");
		return new DefaultChatClientBuilder(chatModel, observationRegistry, customObservationConvention);
	}

	ChatClientRequestSpec prompt();
	ChatClientRequestSpec prompt(String content);
	ChatClientRequestSpec prompt(Prompt prompt);

	Builder mutate();

	interface PromptUserSpec {
		PromptUserSpec text(String text);
		PromptUserSpec text(Resource text, Charset charset);
		PromptUserSpec text(Resource text);
		PromptUserSpec params(Map<String, Object> p);
		PromptUserSpec param(String k, Object v);
		PromptUserSpec media(Media... media);
		PromptUserSpec media(MimeType mimeType, URL url);
		PromptUserSpec media(MimeType mimeType, Resource resource);
	}

	interface PromptSystemSpec {
		PromptSystemSpec text(String text);
		PromptSystemSpec text(Resource text, Charset charset);
		PromptSystemSpec text(Resource text);
		PromptSystemSpec params(Map<String, Object> p);
		PromptSystemSpec param(String k, Object v);
	}

	interface AdvisorSpec {
		AdvisorSpec param(String k, Object v);
		AdvisorSpec params(Map<String, Object> p);
		AdvisorSpec advisors(Advisor... advisors);
		AdvisorSpec advisors(List<Advisor> advisors);
	}

	interface CallResponseSpec {
		@Nullable
		<T> T entity(ParameterizedTypeReference<T> type);
		@Nullable
		<T> T entity(StructuredOutputConverter<T> structuredOutputConverter);
		@Nullable
		<T> T entity(Class<T> type);
		ChatClientResponse chatClientResponse();
		@Nullable
		ChatResponse chatResponse();
		@Nullable
		String content();
		<T> ResponseEntity<ChatResponse, T> responseEntity(Class<T> type);
		<T> ResponseEntity<ChatResponse, T> responseEntity(ParameterizedTypeReference<T> type);
		<T> ResponseEntity<ChatResponse, T> responseEntity(StructuredOutputConverter<T> structuredOutputConverter);
	}

	interface StreamResponseSpec {
		Flux<ChatClientResponse> chatClientResponse();
		Flux<ChatResponse> chatResponse();
		Flux<String> content();
	}

	interface CallPromptResponseSpec {
		String content();
		List<String> contents();
		ChatResponse chatResponse();
	}

	interface StreamPromptResponseSpec {
		Flux<ChatResponse> chatResponse();
		Flux<String> content();
	}

	interface ChatClientRequestSpec {
		Builder mutate();
		ChatClientRequestSpec advisors(Consumer<AdvisorSpec> consumer);
		ChatClientRequestSpec advisors(Advisor... advisors);
		ChatClientRequestSpec advisors(List<Advisor> advisors);
		ChatClientRequestSpec messages(Message... messages);
		ChatClientRequestSpec messages(List<Message> messages);
		<T extends ChatOptions> ChatClientRequestSpec options(T options);
		ChatClientRequestSpec toolNames(String... toolNames);
		ChatClientRequestSpec tools(Object... toolObjects);
		ChatClientRequestSpec toolCallbacks(ToolCallback... toolCallbacks);
		ChatClientRequestSpec toolCallbacks(List<ToolCallback> toolCallbacks);
		ChatClientRequestSpec toolCallbacks(ToolCallbackProvider... toolCallbackProviders);
		ChatClientRequestSpec toolContext(Map<String, Object> toolContext);
		ChatClientRequestSpec system(String text);
		ChatClientRequestSpec system(Resource textResource, Charset charset);
		ChatClientRequestSpec system(Resource text);
		ChatClientRequestSpec system(Consumer<PromptSystemSpec> consumer);
		ChatClientRequestSpec user(String text);
		ChatClientRequestSpec user(Resource text, Charset charset);
		ChatClientRequestSpec user(Resource text);
		ChatClientRequestSpec user(Consumer<PromptUserSpec> consumer);
		ChatClientRequestSpec templateRenderer(TemplateRenderer templateRenderer);
		CallResponseSpec call();
		StreamResponseSpec stream();
	}

	interface Builder {
		Builder defaultAdvisors(Advisor... advisor);
		Builder defaultAdvisors(Consumer<AdvisorSpec> advisorSpecConsumer);
		Builder defaultAdvisors(List<Advisor> advisors);
		Builder defaultOptions(ChatOptions chatOptions);
		Builder defaultUser(String text);
		Builder defaultUser(Resource text, Charset charset);
		Builder defaultUser(Resource text);
		Builder defaultUser(Consumer<PromptUserSpec> userSpecConsumer);
		Builder defaultSystem(String text);
		Builder defaultSystem(Resource text, Charset charset);
		Builder defaultSystem(Resource text);
		Builder defaultSystem(Consumer<PromptSystemSpec> systemSpecConsumer);
		Builder defaultTemplateRenderer(TemplateRenderer templateRenderer);
		Builder defaultToolNames(String... toolNames);
		Builder defaultTools(Object... toolObjects);
		Builder defaultToolCallbacks(ToolCallback... toolCallbacks);
		Builder defaultToolCallbacks(List<ToolCallback> toolCallbacks);
		Builder defaultToolCallbacks(ToolCallbackProvider... toolCallbackProviders);
		Builder defaultToolContext(Map<String, Object> toolContext);
		Builder clone();
		ChatClient build();
	}
}
```

#### [ChatService.java](https://github.com/yi5oyu/writemd/blob/main/backend/src/main/java/com/writemd/backend/service/ChatService.java)

`동적 ChatClient 생성`

```java
// 유저에게 apikey, model, 설정등을 동적으로 받아와 ChatModel 객체 생성 후 ChatClient 초기화

    // ChatClient 초기화
    private ChatClient initializeChatClient(String aiModel, String apiKey, String model) {
        if (aiModel.equals("openai")) {
            return openai(apiKey, model, 0.7, true);
        } else if (aiModel.equals("anthropic")) {
            return claude(apiKey, model, 0.7, true);
        } else {
            throw new RuntimeException("지원하지 않는 AI 모델: " + aiModel);
        }
    }

    // openai(chatgpt) 설정
    private ChatClient openai(String apikey, String model, Double temperature, Boolean tool) {
        OpenAiApi openAiApi = OpenAiApi.builder()
            .apiKey(() -> apikey)
            .build();

        OpenAiChatOptions.Builder optionsBuilder = OpenAiChatOptions.builder()
            .model(model)
    //      .maxTokens()
            .temperature(temperature);

        if (tool) {
            optionsBuilder.toolCallbacks(toolCallbackProvider.getToolCallbacks());
        }

        OpenAiChatOptions openAiChatOptions = optionsBuilder.build();

        OpenAiChatModel openAiChatModel = OpenAiChatModel.builder()
            .openAiApi(openAiApi)
            .defaultOptions(openAiChatOptions)
            .build();

        return ChatClient.create(openAiChatModel);
    }

    // anthropic(claude) 설정
    private ChatClient claude(String apikey, String model, Double temperature, Boolean tool) {
        AnthropicApi anthropicApi = AnthropicApi.builder()
            .apiKey(apikey)
            .build();

        AnthropicChatOptions.Builder optionsBuilder = AnthropicChatOptions.builder()
            .model(model)
            .temperature(temperature)
            .maxTokens(1000);

        if (tool) {
            optionsBuilder.toolCallbacks(toolCallbackProvider.getToolCallbacks());
        }

        AnthropicChatOptions anthropicChatOptions = optionsBuilder.build();

        AnthropicChatModel anthropicChatModel = AnthropicChatModel.builder()
            .anthropicApi(anthropicApi)
            .defaultOptions(anthropicChatOptions)
            .build();

        return ChatClient.create(anthropicChatModel);
    }
```

1. .stream() 비동기 논블로킹 통신 

`SSE 통신으로 Chunk 단위로 데이터 전송해 자연스러운 AI 채팅 기능 구현`

```java
/**
 * ChatClient 생성: initializeChatClient()를 사용한 초기화
 *
 * responseStream 설정: prompt().stream().chatResponse()
 * - SSE 통신을 위한 비동기 스트림 요청
 * - 프롬프트를 포함한 응답 방식과 예외 처리
 * responseStream 메서드 체이닝
 * - doOnNext(): 데이터 조각(Chunk) 수신 이벤트 처리. SSE로 프론트엔드에 실시간 전송
 * - doOnError(): 스트림 오류 발생 이벤트 처리
 * - doOnComplete(): 스트림 정상 완료 이벤트 처리
 * - doFinally(): 스트림 종료
 * - subscribe(): 스트림 구독 (Disposable 반환)
 *
 * Disposable: 비동기 스트림 제어
 * - 클라이언트에서 채팅 중단 요청 시 화면만 멈출 뿐 서버의 백그라운드 스레드는 종료되지 않고 계속 실행되는 문제 해결
 * - 채팅 중단 요청 시 매핑된 disposable.dispose() 호출해 구독 해제, 서버의 백그라운드 스레드 점유 중단
 */

    // 스트림 중단을 위한 채팅(스트림)별 Disposable 객체 매핑
    private final Map<Long, Disposable> activeStreams = new ConcurrentHashMap<>();

    @Async
    public void chat(Long sessionId, Long userId, Long apiId, String model, String content, String processedContent, boolean enableTools) {
        // 스트림 중단를 위한 Disposable 객체 초기화
        Disposable disposable = null;
        try {
            // API 키 조회/검증
            APIDTO api = cachingDataService.findApiKey(userId, apiId);
            if (api == null) {
                sseEmitterManager.sendToSession(sessionId, "error", "API_NOT_FOUND::API 키 정보를 찾을 수 없습니다. 설정을 확인해주세요.");
                return;
            }
            String aiModel = api.getAiModel();
            String apiKey = api.getApiKey();
            // ChatClient 생성
            ChatClient chatClient = initializeChatClient(aiModel, apiKey, model);
            // 채팅 내역 조회
            List<Message> messages = chatHistory(sessionId, processedContent);
            // 스트림 설정
            Flux<ChatResponse> responseStream = chatClient.prompt(new Prompt(messages))
                .stream()
                .chatResponse()
                .onErrorResume(error -> {
                    if (error.getMessage() != null && error.getMessage().contains("message endpoint")) {
                        sseEmitterManager.sendToSession(sessionId, "error", "AI 도구 실행 오류: " + error.getMessage());
                        return Flux.empty();
                    }
                    return Flux.error(error);
                });
            // 
            // 채팅 내역 저장 객체 초기화
            StringBuilder fullResponse = new StringBuilder();
            // 응답 처리 구독 (.subscribe() 반환)
            disposable = responseStream
                // 각 chunk 처리
                .doOnNext(chatResponse -> {
                    if (activeStreams.get(sessionId) == null || activeStreams.get(sessionId).isDisposed()) {
                        log.warn("STEP 7-WARN: 스트림 처리 중 중단 감지 (sessionId: {}), 추가 처리 중단.", sessionId);
                    }
                    // 데이터 null일 경우 NullPointerException 발생 방지를 위한 빈 문자열 저장
                    String chunk = chatResponse.getResult() != null && chatResponse.getResult().getOutput() != null
                        ? chatResponse.getResult().getOutput().getText() : "";
                    if (chunk != null && !chunk.isEmpty()) {
                        fullResponse.append(chunk);
                        sseEmitterManager.sendToSession(sessionId, "message", chunk);
                    } else {
                        log.debug("STEP 7-CHUNK: 빈 응답 청크 수신 (sessionId: {})", sessionId);
                    }
                })
                // 스트림 처리 중 에러
                .doOnError(error -> {
                    String errorMessage;
                    String errorType;
                    // 에러 메시지 먼저 확인
                    String message = error.getMessage() != null ? error.getMessage().toLowerCase() : "";
                    // API 키 관련 오류 체크 (401, invalid_api_key 등)
                    if (message.contains("401") || message.contains("unauthorized") || message.contains("invalid_api_key") ||
                        message.contains("authentication_error")) {
                        errorType = "INVALID_API_KEY";
                        errorMessage = "올바르지 않은 API 키입니다. API 설정을 확인해주세요.";
                    } else if (message.contains("429") || message.contains("rate_limit")) {
                        errorType = "RATE_LIMIT_EXCEEDED";
                        errorMessage = "API 사용량 제한을 초과했습니다.";
                    } else if (message.contains("insufficient_quota")) {
                        errorType = "INSUFFICIENT_QUOTA";
                        errorMessage = "API 할당량이 부족합니다.";
                    } else if (message.contains("message endpoint")) {
                        errorType = "TOOL_EXECUTION_ERROR";
                        errorMessage = "AI 도구 실행 중 오류 발생: " + error.getMessage();
                    } else if (error instanceof NonTransientAiException) {
                        errorType = "AI_SERVICE_ERROR";
                        errorMessage = "AI 서비스 오류: " + error.getMessage();
                    } else {
                        errorType = "STREAM_ERROR";
                        errorMessage = "스트림 처리 중 내부 오류: " + error.getMessage();
                    }
                    // 에러 전달
                    sseEmitterManager.sendToSession(sessionId, "error", errorType + "::" + errorMessage);
                })
                // 스트림 정상 완료
                .doOnComplete(() -> {
                    // 완료 전달
                    sseEmitterManager.sendToSession(sessionId, "complete", "[DONE]");
                    // 대화 내용 DB 저장
                    try {
                        saveChat(sessionId, "user", content);
                        saveChat(sessionId, "assistant", fullResponse.toString());
                    } catch (Exception e) {
                        sseEmitterManager.sendToSession(sessionId, "error", "최종 응답 저장 중 오류 발생");
                    }
                })
                .doFinally(signalType -> {
                    activeStreams.remove(sessionId);
                })
                .subscribe();
            // disposable 객체 저장
            if (disposable != null && !disposable.isDisposed()) {
                activeStreams.put(sessionId, disposable);
            } else {
                log.warn("STEP 11-WARN: 스트림 구독 후 Disposable 객체가 null이거나 이미 취소됨 (sessionId: {})", sessionId);
            }
        // 채팅 중 오류 처리
        } catch (Exception e) {
            String errorMessage;
            String errorType = "GENERAL_ERROR";
            Throwable cause = e;
            NonTransientAiException nte = null;
            while (cause != null) {
                if (cause instanceof NonTransientAiException) {
                    nte = (NonTransientAiException) cause;
                    break;
                }
                cause = cause.getCause();
            }
            if (nte != null) {
                String message = nte.getMessage() != null ? nte.getMessage().toLowerCase() : "";
                if (message.contains("invalid_api_key") || message.contains("authentication_error") || message.contains("401")) {
                    errorMessage = "잘못된 API 키 또는 인증 오류입니다.";
                    errorType = "INVALID_API_KEY";
                } else if (message.contains("rate_limit_error") || message.contains("429")) {
                    errorMessage = "API 사용량 제한을 초과했습니다.";
                    errorType = "RATE_LIMIT_EXCEEDED";
                } else {
                    errorMessage = "AI 서비스 설정 또는 통신 오류: " + nte.getMessage();
                    errorType = "AI_CONFIG_ERROR";
                }
            } else {
                errorMessage = "채팅 처리 준비 중 오류 발생: " + e.getMessage();
                errorType = "INTERNAL_SETUP_ERROR";
            }
            sseEmitterManager.sendToSession(sessionId, "error", errorType + "::" + errorMessage);
        }
    }
```

2. .call() 동기 블로킹 통신 

`추가 프롬프트/MCP 도구 등 사용 AI의 전체 응답 수신`

```java
/**
 * generateDocumentAnalysis(): @Async, CompletableFuture를 사용해 톰캣 스레드는 비동기 논블로킹으로 동작
 * - 자바 Executor가 넘겨받아 백그라운드에서 처리
 * - .thenApply(): processAiResponse()가 실행 완료될 경우 결과 종합 후 반환
 * - .exceptionally(): processAiResponse()가 에러 발생할 경우 에러 반환
 *
 * processAiResponse(): AI 응답 결과 패키징
 * * .prompt().messages(messages).call().chatResponse(): 동기 블로킹으로 대화내용을 포함한 메타데이터 반환
 */

    // 단일 문서(파일) 분석
    @Async
    public CompletableFuture<Map<String, Object>> generateDocumentAnalysis(Long userId, Long apiId, String model, String content) {
        long startTime = System.currentTimeMillis();
        try {
            // API 키 조회/검증
            APIDTO api = cachingDataService.findApiKey(userId, apiId);
            if (api == null) {
                throw new IllegalArgumentException("API 키 정보를 찾을 수 없습니다.");
            }
            String aiModel = api.getAiModel();
            String apiKey = api.getApiKey();
            // ChatClient 초기화
            ChatClient chatClient = initializeChatClient(aiModel, apiKey, model);
            // 프롬프트 생성
            String prompt = gitHubPrompts.createDocumentAnalysisPrompt(content);
            // AI 응답 처리
            return processAiResponse(chatClient, prompt, aiModel)
                .thenApply(result -> {
                    long endTime = System.currentTimeMillis();
                    long analysisTime = endTime - startTime;
                    // 대화 내용, 분석 시간, 토큰 사용량 정보 추가
                    Map<String, Object> finalResult = new HashMap<>();
                    finalResult.put("content", result.get("content"));
                    finalResult.put("analysisTime", analysisTime);
                    if (result.containsKey("tokenUsage")) {
                        finalResult.put("tokenUsage", result.get("tokenUsage"));
                    }
                    return finalResult;
                })
                .exceptionally(ex -> {
                    long endTime = System.currentTimeMillis();
                    long analysisTime = endTime - startTime;
                    // 예외 발생 시 에러 메시지, 분석 시간, 토큰 사용량 추가
                    Map<String, Object> errorResult = new HashMap<>();
                    errorResult.put("error", true);
                    errorResult.put("message", getErrorMessage(ex));
                    errorResult.put("analysisTime", analysisTime);
                    errorResult.put("tokenUsage", Map.of("totalTokens", 0, "promptTokens", 0, "completionTokens", 0));
                    return errorResult;
                });
        // AI 응답 전 오류 처리
        } catch (Exception e) {
            long endTime = System.currentTimeMillis();
            long analysisTime = endTime - startTime;
            Map<String, Object> errorResult = new HashMap<>();
            errorResult.put("error", true);
            errorResult.put("message", getErrorMessage(e));
            errorResult.put("analysisTime", analysisTime);
            errorResult.put("tokenUsage", Map.of("totalTokens", 0, "promptTokens", 0, "completionTokens", 0));
            return CompletableFuture.completedFuture(errorResult);
        }
    }

    // AI 응답 결과 패키징
    private CompletableFuture<Map<String, Object>> processAiResponse(ChatClient chatClient, String prompt, String aiModel) {
        List<Message> messages = new ArrayList<>();
        messages.add(new UserMessage(prompt));
        // 텍스트와 메타데이터가 모두 포함된 ChatResponse 반환
        ChatResponse chatResponse = chatClient.prompt()
            .messages(messages)
            .call()
            .chatResponse();
        // 응답 콘텐츠 추출/포장
        String content = chatResponse.getResult().getOutput().getText();
        Map<String, Object> result = new HashMap<>();
        result.put("content", content);
        // 메타데이터(모델, 토큰사용량 등) 정보 추출/포장
        ChatResponseMetadata metadata = chatResponse.getMetadata();
        if (metadata != null) {
            if (metadata.getModel() != null) {
                result.put("model", metadata.getModel());
            }
            Usage usageInfo = metadata.getUsage();
            if (usageInfo != null) {
                Map<String, Object> usageMap = new HashMap<>();
                Integer promptTokens = usageInfo.getPromptTokens();
                Integer completionTokens = usageInfo.getCompletionTokens();
                Integer totalTokens = usageInfo.getTotalTokens();
                if (promptTokens != null) {
                    usageMap.put("prompt_tokens", promptTokens);
                    result.put("promptTokens", promptTokens);
                }
                if (completionTokens != null) {
                    usageMap.put("completion_tokens", completionTokens);
                    result.put("completionTokens", completionTokens);
                }
                if (totalTokens != null) {
                    usageMap.put("total_tokens", totalTokens);
                    result.put("totalTokens", totalTokens);
                }
                Object nativeUsage = usageInfo.getNativeUsage();
                if (nativeUsage != null) {
                    result.put("nativeUsage", nativeUsage);
                }
                result.put("tokenUsage", usageMap);
            }
            if (metadata.containsKey("finishReason")) {
                result.put("finishReason", metadata.get("finishReason"));
            }
            if (metadata.getId() != null) {
                result.put("id", metadata.getId());
            }
            // 모델별 메타데이터 추출
            if (aiModel.equals("openai") && metadata.containsKey("systemFingerprint")) {
                result.put("systemFingerprint", metadata.get("systemFingerprint"));
            } else if (aiModel.equals("anthropic") && metadata.containsKey("stopReason")) {
                result.put("stopReason", metadata.get("stopReason"));
            }
        }
        return CompletableFuture.completedFuture(result);
    }
```