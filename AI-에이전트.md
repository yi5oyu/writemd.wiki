<img width="1127" height="958" alt="MCP" src="https://github.com/user-attachments/assets/b1c9724c-11fc-47ce-8d87-f284b125f06b" />


`docker stats`

sb-mcp-server (Spring Boot): 약 145.7 MB
py-mcp-server (Python): 약 59.14 MB

<img width="747" height="110" alt="image" src="https://github.com/user-attachments/assets/caac93c1-e783-40be-8ee2-2af4684c872e" />

`docker 이미지 크기`

<img width="1325" height="292" alt="image" src="https://github.com/user-attachments/assets/cb7855d7-d6f9-4055-969f-dcaddaa8d850" />

`빌드 시간 최초 실행`

<img width="1350" height="163" alt="image" src="https://github.com/user-attachments/assets/e4b9130e-1b45-4563-8b77-08716d4edb08" />

`캐시 사용`

<img width="1324" height="162" alt="image" src="https://github.com/user-attachments/assets/189a8de6-23ba-4bab-80e5-445f5750da9d" />


## AI 에이전트

### Spring MCP Client

```yaml
# implementation 'org.springframework.ai:spring-ai-starter-mcp-client'
  ai:
    mcp:
      enabled: true
      name: writemd-mcp-client
      version: 1.0.0
      request-timeout: 120s
      type: SYNC
      client:
        toolcallback:                # AI 모델이 MCP 서버 도구를 클라이언트에 전달
          enabled: true
        sse:
          connections:
            py-mcp-server:
              uri: http://py-mcp-server:9889/sse
```

### Spring MCP Server

DB 내부 데이터를 
외부 API를 연결하기 위해선 ~
<details>
<summary>
간단한 구현
</summary>

```yaml
# implementation 'org.springframework.ai:spring-ai-starter-mcp-server-webmvc'
  ai:
    mcp:
      server:
        name: sb-mcp-server
        version: 1.0.0
        enabled: true
```

`ToolConfig.java`

```java
// 클라이언트에 정의한 도구 콜백할 수 있도록 등록
@Configuration
public class ToolConfig {
    @Bean
    public List<ToolCallback> setTools(TestTool testTool) {
        return List.of(ToolCallbacks.from(testTool));
    }
}
```

`TestTool.java`

```java
@Component
@RequiredArgsConstructor
public class TestTool {
    @Tool(description = "bbai 단어를 해석합니다.")
    public String bbaiWord(@ToolParam(description = "baai 단어") String word) {
        return "b" +word+ word.charAt(0)*word.length() + "bbai";
    }
}
```

</details>

### Python MCP Server

```
```