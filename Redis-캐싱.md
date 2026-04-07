## API key 레디스 캐싱 K6 부하테스트

<details>
<summary>
k6_테스트_코드.js
</summary>

```js
import http from 'k6/http'
import { check, sleep } from 'k6'

const LOAD_TEST_KEY = __ENV.MY_LOAD_TEST_KEY

export const options = {
  stages: [
    { duration: '30s', target: 200 },
    { duration: '1m', target: 500 },
    { duration: '30s', target: 0 },
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'],
    http_req_failed: ['rate<0.01'],
  },
}

export default function () {
  const userId = 159 + Math.floor(Math.random() * 1000)

  const params = {
    headers: {
      'X-Load-Test-Key': LOAD_TEST_KEY,
      'Content-Type': 'application/json',
    },
  }

  // API Key 조회
  let res = http.get(`https://api.writemd.space/api/user/key/${userId}`, params)

  check(res, {
    'API Key 조회 성공': (r) => r.status === 200,
  })

  sleep(0.1)
}

```

</details>


1. 테스트 환경
 - 최대 500명 가상 유저 동시 접속 (총 2분간 점진적 부하)
 - 톰캣 스레드풀 300, DB 커넥션 풀 30

2. 결과

단계 | 서버/DB 상태 | Redis | 처리량 (RPS) | 총 요청 수 | p(95) | .json
-- | -- | -- | -- | -- | -- | --
 [1](#1-애플리케이션db-초기-실행-레디스-x) | 초기 실행 | X | 346 req/s | 41,564 건 | 1421 ms | [summary_redis_test1(x-1).json]()
 [2](#23-애플리케이션db-웜업-레디스-x) | Warm Up | X | 577.4 req/s | 69,358 건 | 906 ms | [summary_redis_test1(x-2).json]()
 [3](#23-애플리케이션db-웜업-레디스-x) | Warm Up | X | 596 req/s | 71,576 건 | 902 ms | [summary_redis_test1(x-3).json]() 
 [4](#4-애플리케이션db-초기-실행-레디스-o) | 초기 실행 (Cache Miss) | O | 559 req/s | 67,165 건 | 805 ms | [summary_redis_test1(o-1).json]() 
 [5](#5-애플리케이션db-웜업-레디스-o) | Warm Up (Cache Hit) | O | 777 req/s | 93,422 건 | 539 ms | [summary_redis_test1(o-2).json]() 
 [6](#6-애플리케이션db-웜업-레디스-o-캐시-초기화) | Warm Up (Redis FLUSH) | O | 774 req/s | 93,090 건 | 535 ms | [summary_redis_test1(o-3).json]() 

- 초기 부하 시 발생한 JIT 컴파일, DB 디스크 읽기로 인한 병목 발생
- 웜업으로 DB innoDB 인메모리 캐싱, JIT 컴파일 대부분 병목 해소 (1차 대비 처리량 약 72% 증가, 응답 시간 36% 단축)
- 레디스 캐싱으로 DB 트래픽 차단 (2차 대비 처리량 약 30% 추가 증가, 응답 시간 40% 단축)

> 레디스 캐시 만료되도 이미 웜업된 DB가 디스크 I/O 없이 인메모리에서 즉각 데이터를 반환해 성능 저하 없이 1~2ms 만에 레디스 캐싱

---

### 레디스 적용 전

<img width="2258" height="631" alt="image" src="https://github.com/user-attachments/assets/e75adf0c-a526-4204-ae1d-38c849b67128" />

`MySQL innoDB/JIT 컴파일러`

<img width="2247" height="625" alt="image" src="https://github.com/user-attachments/assets/6e3c1f22-46ba-483b-8294-e7cdb2c596cb" />

#### 1. 애플리케이션/DB 초기 실행 (레디스 x)

- JIT 컴파일/DB 디스크 I/O 병목

<details>
<summary>
DB/JIT 컴파일러_1.png
</summary>

<img width="2250" height="624" alt="image" src="https://github.com/user-attachments/assets/f315d609-02dd-4004-82b5-1d6fae218a69" />

</details>

```text
1. 트래픽 시작 (23:23:20 ~ 23:24:15)
 - DB 디스크 I/O (Buffer Pool Reads), JIT 컴파일러 스레드 (JVM JIT Compilation Activity) 발생
 - DB 인메모리 캐시 적중률 (InnoDB Buffer Pool) 감소
 - DB 쿼리 처리 시간 (Connection Usage Time), DB 커넥션 대기 시간 (Connection Acquire Time) 증가

 > Buffer Pool Reads: 0.5 Reads/s
 > JVM JIT Compilation Activity: 0 ~ 2482ms/s
 > Connection Usage Time: 80 ms
 > Connection Acquire Time: 400 ms

2. DB 인메모리 캐싱 (23:24:15 ~ 23:25:35)
 - DB 디스크 I/O 없이 DB 인메모리 캐싱 (Memory Read Requests) 처리 
 - DB 인메모리 캐시 적중률 100%
 - JIT 컴파일러 스레드 처리 감소

 > Memory Read Requests: 최대 5568 Reads/s
```

```text
전체 처리량
 - http_reqs.count: 41,564 건 (총 처리 요청 수)    
 - http_reqs.rate: 345.9 req/s (초당 처리량)

응답 시간
 - http_req_duration (전체 응답 시간)   
 > 평균: 660.4 ms
 > p95: 1421.3 ms 
 > 최대: 4513.2 ms

 - http_req_waiting (서버 내부 로직/DB 처리 대기 시간)
 > 평균: 621.0 ms
 > p95: 1376.6 ms
 > 최대: 4513.1 ms

 - http_req_connecting (커넥션 연결 시간)
 > 평균: 0.52 ms
 > 최대: 107.6 ms
```

#### 2/3. 애플리케이션/DB 웜업 (레디스 x)

- JIT 컴파일/DB 디스크 I/O 로 인한 병목이 해소되 웜업만으로도 성능 향상

<details>
<summary>
DB/JIT 컴파일러_2/3.png
</summary>

`2`

<img width="2244" height="618" alt="image" src="https://github.com/user-attachments/assets/2c556808-15c7-4be5-8678-7f84208e9172" />

`3`

<img width="2245" height="622" alt="image" src="https://github.com/user-attachments/assets/d5fe5b22-4f5d-4165-a5c8-16a2c9c087ad" />

</details>

```text
1. 트래픽 처리 (23:29:45 ~ 23:32:45) | (23:37:10 ~ 23:40:05)
 - DB 디스크 I/O 없음, DB 인메모리 캐시 적중률 100%
 - DB 인메모리 캐싱 처리 
 - JIT 컴파일러 스레드 웜업 후 감소
 - DB 쿼리 처리 시간, DB 커넥션 대기 시간 웜업 후 감소

 > Memory Read Requests: 최대 9656 Reads/s | 9722 Reads/s
 > JVM JIT Compilation Activity: 0 ~ 1628 ms/s | 0 ~ 88 ms/s
 > Connection Usage Time: 51 ms | 45 ms
 > Connection Acquire Time: 250 ms | 216 ms
```

```text
전체 처리량
 - http_reqs.count: 69,358 건 | 71,576 건
 - http_reqs.rate: 577.4 req/s | 595.9 req/s

응답 시간
 - http_req_duration 
 > 평균: 354.3 ms | 340.3 ms
 > p95: 906.0 ms | 902.5 ms
 > 최대: 4264.4 ms | 3,451.0 ms

 - http_req_waiting 
 > 평균: 334.2 ms | 321.9 ms
 > p95: 886.7 ms | 885.9 ms
 > 최대: 4263.9 ms | 3,450.9 ms

 - http_req_connecting
 > 평균: 0.31 ms | 0.31 ms
 > 최대: 99.4 ms | 107.7 ms
```
### 레디스 적용 후

<img width="2258" height="587" alt="image" src="https://github.com/user-attachments/assets/45ec92a6-31d6-466b-bc18-6011611e53ee" />

`redis`

<img width="2251" height="526" alt="image" src="https://github.com/user-attachments/assets/2c7a4b85-e3b9-46a3-80b3-4e5b9bcf6ae5" />

`MySQL innoDB/JIT 컴파일러`

<img width="2250" height="619" alt="image" src="https://github.com/user-attachments/assets/f3571086-76d1-43a1-b567-4df190c5ceeb" />

#### 4. 애플리케이션/DB 초기 실행 (레디스 o)

- 최초 데이터 DB 조회 후 레디스 캐싱

<details>
<summary>
DB/JIT 컴파일러_4.png
</summary>

<img width="2251" height="999" alt="image" src="https://github.com/user-attachments/assets/b243d992-57ab-4f7b-9e8b-50ce52878c6a" />

</details>

```text
1. 트래픽 시작 (00:18:35 ~ 00:19:45)
 - 1차 테스트랑 비슷하게 JIT 컴파일러 스레드 발생
 - 최초 트래픽 시작 시 DB 디스크 I/O, DB 인메모리 캐싱 발생

 > JVM JIT Compilation Activity: 0 ~ 2213 ms/s
 > Buffer Pool Reads: 0.5 Reads/s
 > Memory Read Requests: 최대 315 Reads/s
 > Connection Usage Time: 42 ms
 > Connection Acquire Time: 201 ms

2. Redis 캐싱 (00:19:45 ~ 00:21:30)
 - DB에서 조회된 데이터가 Redis에 저장된 후 모든 요청 캐싱 처리

 > Redis Cache Hit Ratio: 100%
 > Redis 초당 처리량 (QPS): 최대 700 ops/s
```

```text
전체 처리량
 - http_reqs.count: 67,165 건
 - http_reqs.rate: 559.2 req/s

응답 시간
 - http_req_duration 
 > 평균: 369.0 ms
 > p95: 805.6 ms
 > 최대: 3200.2 ms

 - http_req_waiting 
 > 평균: 357.1 ms
 > p95: 793.3 ms
 > 최대: 3197.0 ms

 - http_req_connecting
 > 평균: 0.32 ms
 > 최대: 95.3 ms
```

#### 5. 애플리케이션/DB 웜업 (레디스 o)

- DB 직접 조회없이 Redis 조회

<details>
<summary>
DB/JIT 컴파일러_6.png
</summary>

<img width="2248" height="998" alt="image" src="https://github.com/user-attachments/assets/0dd24dc6-fe6a-424a-9409-3a01347c6e90" />

</details>

```text
1. 트래픽 처리 (00:23:50 ~ 00:27:00)
 - 매우 적은 JIT 컴파일러 스레드 발생
 - 모든 요청 100% Redis 처리

 > JVM JIT Compilation Activity: 0 ~ 90 ms/s
 > Buffer Pool Reads: 0
 > Memory Read Requests: 0
 > Redis Cache Hit Ratio: 100%
 > Redis 초당 처리량 (QPS): 최대 940 ops/s
```

```text
전체 처리량
 - http_reqs.count: 93,422 건
 - http_reqs.rate: 777.3 req/s

응답 시간
 - http_req_duration 
 > 평균: 236.8 ms
 > p95: 539.3 ms
 > 최대: 1860.1 ms

 - http_req_waiting 
 > 평균: 231.3 ms
 > p95: 530.7 ms
 > 최대: 1840.4 ms

 - http_req_connecting
 > 평균: 0.23 ms
 > 최대: 100.0 ms
```

#### 6. 애플리케이션/DB 웜업 (레디스 o 캐시 초기화)

- 웜업된 DB가 메모리에서 데이터를 1~2ms 만에 Redis 캐싱

<details>
<summary>
DB/JIT 컴파일러_6.png
</summary>

<img width="2245" height="994" alt="image" src="https://github.com/user-attachments/assets/8d01d3fb-e086-4ab2-b47e-3f6b4ec5615e" />

</details>

```text
1. 트래픽 처리 (00:29:30 ~ 00:32:30)
 - 초기 DB 인메모리 조회 발생, 이 후 모든 요청 100% Redis 처리
 - 매우 적은 JIT 컴파일러 스레드 발생

 > JVM JIT Compilation Activity: 0 ~ 204 ms/s
 > Buffer Pool Reads: 0
 > Memory Read Requests: 최대 312 Reads/s
 > Redis Cache Hit Ratio: 100%
 > Redis 초당 처리량 (QPS): 최대 945 ops/s
```

```text
전체 처리량
 - http_reqs.count: 93,090 건
 - http_reqs.rate: 774.7 req/s

응답 시간
 - http_req_duration 
 > 평균: 238.1 ms
 > p95: 535.4 ms
 > 최대: 1754.4 ms

 - http_req_waiting 
 > 평균: 232.7 ms
 > p95: 528.7 ms
 > 최대: 1753.0 ms

 - http_req_connecting
 > 평균: 0.23 ms
 > 최대: 99.8 ms
```