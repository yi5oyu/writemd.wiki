## Java Spring boot (Spring AI) MCP 서버 vs Python FastAPI (FastMCP) MCP 서버 비교

> Spring AI 1.0.0 / Python MCP 1.6.0

1. 도구 추가, 검증 차이      
 [구현 차이](#-구현-차이)           
 [빌드 시간](#-빌드-시간): 15초 → 1.1초           
2. Spring boot JVM 중복     
 [메모리 사용량](#-도커-컨테이너-실행-시-메모리-사용량): 145.7 → 59.1 MiB      
3. SDK 업데이트 주기    
 [SDK 스펙](#-SDK-스펙): SDK 1.6.0 vs 0.8      

## 구현 차이

```
Spring MCP Server
 - 외부 API 연동 도구 구현 시 의존성을 활용해 DTO와 관련 로직을 전부 작성해야함
   ToolConfig 클래스에서 빈으로 도구 클래스를 주입하고 ToolCallback 리스트를 구성해야 함
 - 내부 DB 데이터를 활용할땐 JPA나 QueryDSL으로 접근 가능

Python MCP Server
 - 외부 API 연동/AI 관련 오픈소스 많아 빠르게 구현 가능
   @mcp.tool 데코레이터 쓰면 FastMCP가 자동으로 도구 목록을 클라이언트에게 노출
```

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
        toolcallback:                # MCP 서버 도구를 클라이언트에 전달
          enabled: true
        sse:
          connections:
            py-mcp-server:
              url: http://py-mcp-server:9889/sse
```

### Spring MCP Server

<details>
<summary>
webmvc 기반 MCP 서버 구현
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
dependencies = [
    "fastapi>=0.115.0",     # HTTP 기반 비동기 API 서버 프레임워크
    "httpx>=0.28.1",        # 다른 서버로 비동기/동기 HTTP 요청 클라이언트 라이브러리
    "mcp[cli]>=1.6.0",      # 공식 MCP SDK (FastMCP)
    "pygithub>=2.6.1",      # 외부 API (GitHub) 연동 라이브러리
    "python-dotenv>=1.1.0", # .env
    "starlette>=0.46.2",    # 비동기 웹 프레임워크 (SSE)
    "uvicorn>=0.34.2",      # ASGI 웹 서버
]
```

`server.py`

```python
// SSE 엔드포인트
import os
import uvicorn
from fastapi import FastAPI, Request
from mcp_tools import mcp

app = FastAPI(title="Writemd MCP Server")

# middleware: 모든 HTTP 요청 필터링
@app.middleware("http")
async def bypass_host_validation(request: Request, call_next):
    # 헤더 덮어쓰기
    request.scope["headers"] = [
        (b"host", b"localhost:9889") if key.lower() == b"host" else (key, val)
        for key, val in request.scope["headers"]
    ]
    return await call_next(request)

app.mount("/", mcp.sse_app())

if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=9889, proxy_headers=True)
```

`mcp_tools.py`

```python
from github import Github
from mcp.server.fastmcp import FastMCP
from typing import List, Dict, Any

from git.repo import create_github_client, get_repository_tree, get_repository_tree_with_metadata

# FastMCP 서버 객체 생성
mcp = FastMCP("py-mcp-server")

# @mcp.tool 데코레이터로 AI가 인식할 수 있는 도구 명세/콜백 자동 등록
@mcp.tool(description="GitHub 레포지토리의 폴더 구조를 보여줍니다.")
def githubRepoStructure(owner: str, repo: str, branch: str = "", max_depth: int = 0, access_token: str = "") -> str:
    """
    GitHub 레포지토리 구조를 목록 형식으로 반환합니다.
    (AI는 이 Docstring과 파라미터 타입 힌트를 읽고 도구 사용법을 스스로 학습합니다)
    """
    try:
        # PyGithub 라이브러리를 사용해 복잡한 HTTP 호출 없이 즉시 API 연동
        github_client = create_github_client(access_token)
        full_repo, branch, paths = get_repository_tree(github_client, owner, repo, branch, max_depth)
        
        result = [f"{full_repo} ({branch})"]
        result.extend(paths)

        return "\n".join(result)
        
    except Exception as e:
        return f"오류가 발생했습니다: {str(e)}"

# 추가 도구들 등록...
# @mcp.tool(description=" ")

# Resource: AI가 읽어갈 수 있는 데이터 컨텍스트 제공
# @mcp.resource("github://{owner}/{repo}/readme")
# Prompt: 사용자와 AI가 자주 사용하는 템플릿 제공
# @mcp.prompt()
```

### 빌드 시간

```
mcp-server(Spring Boot): 78초(초기 빌드) | 15초(캐시 사용)       
py-mcp-server(Python): 24.4초(초기 빌드) | 1.1초(캐시 사용)
```

`docker 이미지 크기`

```
writemd-sb-mcp-server(Spring Boot): 215.5MB 
writemd-py-mcp-server(Python): 183.9MB
```

<img width="1325" height="292" alt="image" src="https://github.com/user-attachments/assets/cb7855d7-d6f9-4055-969f-dcaddaa8d850" />

`빌드 시간(최초 실행)`

<img width="1350" height="163" alt="image" src="https://github.com/user-attachments/assets/e4b9130e-1b45-4563-8b77-08716d4edb08" />

`빌드 시간(캐시 사용)`

<img width="1324" height="162" alt="image" src="https://github.com/user-attachments/assets/189a8de6-23ba-4bab-80e5-445f5750da9d" />

---


### 도커 컨테이너 실행 시 메모리 사용량

```
sb-mcp-server(Spring Boot): 약 145.7 MiB   
py-mcp-server(Python): 약 59.14 MiB
```

`docker stats`

<img width="747" height="110" alt="image" src="https://github.com/user-attachments/assets/caac93c1-e783-40be-8ee2-2af4684c872e" />

> 아무런 요청 보내지 않고 대기 상태

## SDK 스펙

- Python: FastMCP 포함한 공식 MCP Python SDK
- Java: Spring AI 스타터가 MCP Java SDK를 사용한 프레임워크

> Spring AI 1.0.0 = MCP Java SDK 0.8
> FastMCP 1.6.0 = mcp SDK 1.6.0