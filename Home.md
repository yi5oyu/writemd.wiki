# WriteMD 문서

## 시작하기

- **[로컬 실행 설정](로컬-설정)** - 개발 환경 설정

## 주요 기능 구현

- **[네트워크 인프라 구축](네트워크-인프라-구축)** - 2중 NAT -> Cloudflare Tunnel 전환
- **[MCP 서버](MCP-서버)** - Java Spring boot (Spring AI) 기반 MCP 서버 vs Python FastAPI (FastMCP) 기반 MCP 서버
- **[Spring AI](Spring-AI를-사용한-LLM-API-통신)** - Spring AI 프레임워크 분석, SSE 실시간 AI 채팅/MCP 통신
- **[AI 채팅](AI-채팅)** - SSE 실시간 비동기 스트리밍

## 성능최적화

- **[API 응답시간 개선](API-응답시간-개선)** - 단일 사용자 API 응답시간 측정/개선
- **[Redis 캐싱](Redis-캐싱)** - K6 부하 테스트를 통한 Redis 캐싱, JVM/DB 병목 분석
- **[DB 인덱스](DB-인덱스)** - DB 쿼리 분석, 인덱스 분석/등록 성능 개선
- **[리팩토링](리팩토링)** - 코드 개선, N+1 쿼리 해결, 배치 처리, 캐싱 적용
- **[K6 부하 테스트](K6-부하-테스트)** - 3단계 부하 테스트를 통한 스레드풀/커넥션풀 최적화
- **[Redis Stream](Redis-Stream)** - Redis Stream 활용한 노트 수정 API 개선

## etc

- **[이미지](이미지)**
- **[모니터링](모니터링)** - 최초 배포 시스템 모니터링 설정/측정
- **[API](API)** - Swagger