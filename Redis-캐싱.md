## API key 레디스 캐싱 K6 부하테스트

1. 테스트 환경
 - 1000명 가상 유저 중 0~500명 동시 접속
 - 톰캣 스레드풀 300, DB 커넥션 풀 30

2. 결과

단계 | 서버/DB 상태 | Redis | 처리량 (RPS) | 총 요청 수 | p(95) | .json
-- | -- | -- | -- | -- | -- | --
 1 | 초기 실행 | X | 346 req/s | 41,564 건 | 1421 ms | [summary_redis_test1(x-1).json]()
 2 | Warm Up | X | 577.4 req/s | 69,358 건 | 906 ms | [summary_redis_test1(x-2).json]()
 3 | Warm Up | X | 596 req/s | 71,576 건 | 902 ms | [summary_redis_test1(x-3).json]()
 4 | 초기 실행 | O | 559 req/s | 67,165 건 | 805 ms | [summary_redis_test1(o-1).json]()
 5 | Warm Up | O (Warm Up) | 777 req/s | 93,422 건 | 539 ms | [summary_redis_test1(o-2).json]()
 6 | Warm Up | O (FLUSHDB) | 774 req/s | 93,090 건 | 535 ms | [summary_redis_test1(o-3).json]()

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

### 레디스 적용 전

<img width="2258" height="631" alt="image" src="https://github.com/user-attachments/assets/e75adf0c-a526-4204-ae1d-38c849b67128" />

#### 1. 애플리케이션/DB 초기 실행 (레디스 x)

- 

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

- 웜업만으로도 전체 시스템 성능(RPS)을 60% 이상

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

#### 4. 애플리케이션/DB 초기 실행 (레디스 o)

- 느렸던 초반과 빨랐던 후반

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

- Redis가 데이터를 1~2ms 만에 찾아줌, was 스레드풀 병목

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

- 웜업된 DB(버퍼 풀)가 메모리에서 데이터를 1~2ms 만에 레디스 캐싱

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