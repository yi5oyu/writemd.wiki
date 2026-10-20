# Redis Stream 활용한 노트 수정 API 개선

쓰기 비율 20%의 읽기/쓰기 부하 테스트에서 노트 수정 API P95 응답 시간이 304ms(조회 201ms)로 측정  
문서 편집 과정에서 저장 요청의 응답 대기 시간 줄이기 위해 불필요한 조회와 응답 데이터 제거하고 DB 저장을 Redis Stream 기반 비동기 처리로 분리  

## 결과

`노트 수정 API 응답 시간(P95) 304ms → 140ms 개선`

```
1. 클라이언트
 - 브라우저 localStorage 로컬 저장과 디바운싱으로 연속 입력에 따른 서버 저장 요청 감소

2. API 리팩토링  
 - QueryDSL 벌크 UPDATE로 더티 체킹 SELECT 제거
 - 불필요한 응답 데이터 제거해 엔티티 JSON 직렬화와 전송 비용 감소

3. Redis Stream 사용한 Producer-Consumer 비동기 처리
 - 요청은 Stream 기록 후 응답하고 DB 저장은 Consumer가 처리해 요청 스레드의 DB 커밋 대기 제거
```

### 1. 클라이언트

```
1. localStorage 로컬 저장
 - 문서가 변경될 때마다 localStorage에 저장해 서버 저장 전에도 작성 내용 보존

2. 디바운싱 자동 저장
 - 마지막 입력 후 3분 동안 추가 입력이 없을 때만 서버 저장 요청
 - 입력할 때마다 타이머 초기화해 연속 입력을 하나의 저장 요청으로 단축

3. 수동 저장
 - Ctrl+S 로 원하는 시점에 즉시 서버 저장하고 기존 대기 중인 자동 저장 타이머 초기화
```

<details>
<summary>
useNoteAutoSave 훅
</summary>

```javascript
const TYPING_TIMEOUT = 180000 // 3분

const handleTextChange = (newText) => {
  setMarkdownText(newText)
  setIsDirty(true)
  saveToLocal(newText)                       // 키 입력마다 localStorage 저장

  if (typingTimeoutRef.current) {
    clearTimeout(typingTimeoutRef.current)   // 기존 타이머 취소
  }
  typingTimeoutRef.current = setTimeout(async () => {
    await saveToServer(newText)              // 마지막 입력 후 3분 지나면 서버 저장
  }, TYPING_TIMEOUT)
}
```
</details>

### 2. API 리팩토링

```
1. QueryDSL 벌크 UPDATE
 - 불필요한 SELECT 제거: SELECT 조회 후 UPDATE 하는 JPA 변경 감지 방식 개선 
 - 영속성 컨텍스트 우회: 엔티티 생성/스냅샷 비교 제거
 - 전체 칼럼 갱신 대신 수정된 칼럼만 부분 갱신

2. 불필요한 응답 데이터 제거
 - 엔티티 JSON 직렬화, 전송 비용 제거
```

<details>
<summary>
리팩토링
</summary>

#### 변경 전

```
1. 저장 전에 영속성 컨텍스트에 덮어 쓸 데이터 조회
2. Texts 객체 생성
3. 엔티티 수정 후 커밋 시 변경 감지해 모든 칼럼 UPDATE
4. 클라이언트가 보낸 마크다운을 JSON으로 직렬화해 응답
```

```java
// NoteService
public Texts saveMarkdownText(Long noteId, String markdownText) {
    Texts texts = textRepository.findByNotesIdWithNote(noteId)      // 데이터 조회 SELECT
        .orElse(Texts.builder()                                     // 호출마다 생성
            .notes(noteRepository.getReferenceById(noteId))
            .build());
    texts.updateMarkdownText(markdownText);                        // 엔티티 수정
    return textRepository.save(texts);                             // 커밋 시 변경 감지로 UPDATE
}

// NoteController
return ResponseEntity.ok(updatedTexts);                            // Texts 엔티티를 JSON으로 응답
```

```sql
-- findByNotesIdWithNote: fetch join
SELECT t.*, n.* FROM texts t JOIN notes n ON t.note_id = n.id WHERE n.id = ?
-- 변경 감지 UPDATE
UPDATE texts SET markdown_text = ?, note_id = ? WHERE id = ?
```

#### 변경 후

```
1. 조회 제거
2. 객체 생성 제거
3. 변경 감지 제거
4. 응답 직렬화 제거
```

```java
// NoteService
public void saveMarkdownText(Long noteId, String markdownText) {
    textRepository.updateMarkdownText(noteId, markdownText);      // QueryDSL 벌크 UPDATE
}

// TextRepositoryCustomImpl
@Override
@Transactional
public long updateMarkdownText(Long noteId, String markdownText) {
    return queryFactory
        .update(texts)                          
        .set(texts.markdownText, markdownText)  
        .where(texts.notes.id.eq(noteId))       
        .execute();                             
}

// NoteController
return ResponseEntity.noContent().build();                        
```

```sql
-- 벌크 UPDATE
UPDATE texts SET markdown_text = ? WHERE note_id = ?
```

</details>

### 3. Redis Stream 사용한 Producer-Consumer 비동기 처리

```
1. 요청과 DB 저장 분리
 - Producer: 수정 요청은 Redis Stream에 기록(XADD)한 뒤 즉시 응답해 DB 커밋 대기 제거
 - Consumer: 비동기로 메시지 읽어(XREADGROUP) DB 저장하고 커밋 완료 후 ACK(XACK)

2. 유실 방지
 - 메시지 보존: 메시지를 프로세스 밖(Redis)에 보관해 애플리케이션 재시작되더라도 원본 유지
 - 실패 재처리: 처리되지 않은 메시지는 PEL에 남고 스케줄러가 1분마다 재처리

3. 버전 관리
 - 재처리 과정에서 최신 내용 덮어쓰는 문제 막기 위해 메시지에 시간 넣어 이미 반영된 저장보다 오래된 메시지 무시
```

<img width="1836" height="369" alt="image" src="https://github.com/user-attachments/assets/50bc8044-d54f-430e-98ec-e2b6faddac67" />

---

> [!NOTE]
> **CPU 포화 구간 한계**
>
> CPU 여유가 있는 부하 구간에서는 비동기 분리로 응답 시간 단축(304ms → 140ms)
> CPU 사용률이 95% 이상인 가상 사용자 1,000명 부하에서는 Redis Stream 적용 후에도 응답 시간 개선 없음
>
> | 지표 | Stream 적용 전 | Stream 적용 후 |
> | :--- | :--- | :--- |
> | 노트 수정 (P95) | 497ms | 504ms |
> | 전체 응답 시간 (P95) | 478ms | 514ms |
>
> 서버와 DB가 CPU를 공유하는 NAS 환경에서 DB 저장을 비동기로 분리해도 전체 처리 작업량은 줄지 않음
>
> CPU에 여유가 있고 커밋 대기가 병목인 구간에서는 효과있지만 CPU 자체가 병목인 구간에서는 CPU 작업량을 줄이거나 자원을 늘려야 함

---

## 개선 과정

```
1. 캐시 전략 수정 시도 (캐시 무효화 유지)
 - 수정 시 캐시 삭제하던 방식에서 새 데이터로 직접 갱신하는 방식으로 변경 시도
 - 조회 P95는 201ms → 186ms로 개선됐지만 수정 P95는 304ms → 348ms로 느려짐
 - 수정 요청에 객체 생성/JSON 직렬화/캐시 저장 작업 추가되어 느려져 기존 캐시 무효화 방식으로 롤백

2. 비동기 처리 방식 선택 (Redis Stream)
 - @Async: 성공 응답 후 작업 도중 에러나 재시작 발생 시 데이터 유실/복구 불가 문제
 - Redis Stream: 이미 운영 중인 Redis로 메시지 보존, 재처리 가능
 - Kafka / RabbitMQ: 추가 인프라 필요, 단일 NAS 환경에서 CPU 부족

3. Redis Stream Producer-Consumer 비동기 처리
 - 요청은 Stream 기록 후 즉시 응답, DB 저장은 Consumer가 처리
 - PEL 실패 재처리, requestedAt 버전 비교, Redis 장애 시 DB에 직접 저장하는 동기 처리

4. 배치 처리 시도
 - JdbcTemplate 배치 UPDATE로 여러 메시지를 한 트랜잭션에서 처리해 커밋 횟수 감소 시도
 - 쓰기 빈도가 낮아 묶음 이득 없이 응답 시간(514ms → 583ms) 악화되어 단일 처리로 롤백
```

### 캐시 전략

기존에는 노트 수정 후 캐시 삭제해 다음 조회에서 DB 조회와 캐시 재생성 발생 줄이기 위해 수정 시 새 데이터로 캐시 직접 갱신하는 방식 시도

```
[캐시 무효화]
수정 요청 → DB UPDATE → 캐시 삭제
수정 후 첫 조회 → 캐시 미스 → DB SELECT → 캐시 저장 → 응답

[캐시 직접 갱신]
수정 요청 → DB UPDATE → 객체 복사/DTO 생성 → JSON 직렬화 → 캐시 저장
조회 요청 → 캐시 히트 → 응답
```

`캐시 직접 갱신으로 조회는 개선됐지만 수정/생성 응답 시간 느려짐`

| 지표 (P95) | 캐시 무효화 | 캐시 직접 갱신 |
| :--- | :--- | :--- |
| 노트 조회 | 201ms | 186ms |
| 노트 수정 | 304ms | 348ms |
| 노트 생성 | 456ms | 503ms |
| 전체 응답 시간 | 231ms | 229ms |

직접 갱신 방식은 쓰기 요청에 객체 생성/JSON 직렬화/Redis 저장 작업 추가  
애플리케이션과 DB가 CPU를 공유하는 NAS 환경에서 추가 작업으로 인해 쓰기 응답 지연 

전체 응답 시간 P95는 231ms -> 229ms로 차이가 작았지만 수정/생성 지연 증가되어 기존 캐시 무효화 방식 유지

---

### 비동기 처리 방식

불필요한 조회와 응답 직렬화를 제거한 뒤에도 요청 스레드가 DB UPDATE와 커밋이 끝날 때까지 대기하는 병목 문제     
요청 톰캣 스레드에서 DB 저장 분리하고 장애 시에도 작성 내용 유실되지 않는 비동기 방식 선택

`데이터 보존과 실패 재처리가 가능하고 추가 인프라 구축이 필요 없는 Redis Stream 선택`

#### @Async를 이용한 비동기 처리

수정 요청이 DB 커밋까지 기다리는 구조 자체를 수정, @Async로 요청 스레드에서 DB 저장 분리

```
[동기]   
요청 → UPDATE → 커밋 → 응답

[@Async] 
요청 → 스레드 풀 큐에 작업 등록 → 응답
            ↓
       Executor 스레드 → UPDATE → 커밋
```

동기 저장은 DB 저장 실패를 오류 응답으로 피드백 해줄 수 있지만 응답을 먼저 반환하는 비동기 방식은 이후 저장이 실패해도 사용자에게 실패를 알릴 수 없음

- **프로세스 종료 시 데이터 유실**: 대기 작업이 JVM 메모리에만 있어 비정상 종료 시 미처리 작업이 사라질 수 있음
- **저장 실패 시 복구 불가**: 저장 실패해도 예외는 응답 이후 비동기 워커 스레드에서 발생해 로그로만 남아 재시도할 원본도 없고 실패를 다시 처리할 수도 없음

클라이언트는 저장 성공 응답을 받아 저장 완료 표시하지만 DB에 반영되지 않은 상태가 되어 페이지를 새로고침하거나 다른 기기에서 노트를 열면 이전 내용 보이게 됨

**요청과 DB 저장 분리하고 미처리 작업 보존하고 실패 시 재처리할 수 있는 방식 필요**

---

#### Redis Stream

@Async만으로 부족했던 미처리 작업 보존과 실패 재처리 위해 Redis Stream 선택

```
1. 인프라
 - 인증과 캐시 용도로 이미 Redis를 운영하고 있어 추가 인프라 설정 필요없음

2. 데이터 보존
 - 힙 메모리가 아닌 Redis에 저장해 애플리케이션이 배포나 장애로 재시작해도 처리되지 않은 메시지 보존

3. 실패 재처리
 - Consumer Group으로 읽은 메시지는 처리를 마치고 ACK할 때까지 PEL(Pending Entries List)에 남음 
 - DB 저장 실패나 Consumer 종료로 ACK되지 않은 메시지는 XCLAIM으로 회수해 재처리
```

> [!NOTE]
> 메시지 큐(Kafka / RabbitMQ)
>
> 애플리케이션·DB·Redis가 CPU를 공유하는 단일 NAS 환경에서 추가 인프라로 전체 시스템 자원 경합 심해질 수 있음       
> 인증/캐시 용도로 이미 운영 중인 Redis Stream 기능을 활용해 추가 자원 소모와 관리 비용 없이 메시지 보존과 실패 재처리를 구현

---

##### Producer-Consumer 비동기 처리

응답과 DB 저장을 Producer-Consumer 구조로 분리해 DB 저장 완료 대기 시간 제거

```
1. Producer
 - 수정 요청 받아 Stream에 이벤트 발행(XADD) 후 즉시 응답
 - Redis 장애로 실패 시 DB에 직접 동기 저장

2. Consumer
 - 스케쥴러가 메시지를 읽고(XREADGROUP) 비동기로 DB 저장 후 ACK(XACK) 처리
 - ACK 전까지 메시지는 PEL에 남아 저장 도중 실패해도 메시지 보존
 - Consumer가 DB 쓰기 전담해 수정 요청이 몰려도 쓰기 커넥션은 Consumer 수만큼만 사용

3. 실패 재처리
 - 스케줄러가 1분마다 PEL 확인해 일정 시간 동안 ACK되지 않은 메시지를 회수(XCLAIM)해 재처리
 - Consumer 처리 중 에러가 발생했거나 애플리케이션 재시작으로 중단된 메시지를 회수해 유실 방지

4. 버전 관리
 - 비동기 재처리 과정에서는 오래된 메시지가 나중에 처리되거나 같은 메시지가 중복 처리될 수 있음
 - 메시지에 담긴 요청 시간(requestedAt)을 마지막으로 반영된 저장 시각과 비교해 최신 내용 덮어쓰기/중복 저장 방지
```

<details>
<summary>
주요 구현 코드
</summary>

```java
// NoteService
public void saveMarkdownText(Long noteId, String markdownText) {
    try {
        noteStreamProducer.publishSave(noteId, markdownText);
    } catch (RedisConnectionFailureException e) {
        log.warn("Redis 연결 실패. DB 직접 쓰기. noteId={}", noteId);
        textRepository.updateMarkdownText(noteId, markdownText);
    }
}

// NoteStreamProducer
public void publishSave(long noteId, String markdownText) {
    Map<byte[], byte[]> body = new LinkedHashMap<>();
    body.put("noteId".getBytes(UTF_8), String.valueOf(noteId).getBytes(UTF_8));
    body.put("markdownText".getBytes(UTF_8), (markdownText != null ? markdownText : "").getBytes(UTF_8));
    body.put("requestedAt".getBytes(UTF_8), ZonedDateTime.now(ZoneId.of("Asia/Seoul"))
            .format(DateTimeFormatter.ISO_OFFSET_DATE_TIME).getBytes(UTF_8));

    ByteRecord record = StreamRecords.newRecord().ofBytes(body)
        .withStreamKey(StreamKey.NOTE_UPDATE.getBytes(UTF_8));

    // Stream 최대 길이(MAXLEN) 제한, XADD stream:note:update MAXLEN ~ 10000 * ...
    streamRedisTemplate.execute((RedisCallback<RecordId>) conn -> conn.streamCommands()
        .xAdd(record, XAddOptions.maxlen(maxLen).approximateTrimming(true)));
}
```

```java
// NoteTextSaveConsumer
@Override
public void onMessage(MapRecord<String, String String,> message) {
    try {
        NoteTextSaveMessage msg = NoteTextSaveMessage.fromMap(message.getValue());
        String requestedAtStr = msg.requestedAt();
        String versionKey = StreamKey.NOTE_VERSION_KEY_PREFIX + msg.noteId();

        // 버전 비교: 이미 더 최신 버전이 반영되었다면 DB 저장 생략 후 ACK
        String currentVersionStr = streamRedisTemplate.opsForValue().get(versionKey);
        if (currentVersionStr != null) {
            Instant requestedTime = OffsetDateTime.parse(requestedAtStr).toInstant();
            Instant currentTime = OffsetDateTime.parse(currentVersionStr).toInstant();

            if (!requestedTime.isAfter(currentTime)) {
                streamRedisTemplate.opsForStream()
                    .acknowledge(StreamKey.NOTE_UPDATE, StreamKey.CONSUMER_GROUP, message.getId());
                return;
            }
        }

        // QueryDSL 벌크 UPDATE 수행
        textRepository.updateMarkdownText(msg.noteId(), msg.markdownText());

        // 최신 버전 갱신(TTL 7일)/ACK 처리
        streamRedisTemplate.opsForValue().set(
            versionKey, requestedAtStr, Duration.ofSeconds(StreamKey.NOTE_VERSION_TTL_SECONDS)
        );
        streamRedisTemplate.opsForStream()
            .acknowledge(StreamKey.NOTE_UPDATE, StreamKey.CONSUMER_GROUP, message.getId());

    } catch (Exception e) {
        log.error("노트 텍스트 저장 실패. messageId={}", message.getId(), e);
    }
}
```

```java
// PendingMessageReprocessor
@Scheduled(fixedDelay = 60_000)
public void reprocess() {
    // ...

    // 마지막 전달 이후 5분(CLAIM_THRESHOLD)이 경과한 미처리 메시지 필터링
    List<PendingMessage> staleMessages = pendingMessages.stream()
        .filter(msg -> msg.getElapsedTimeSinceLastDelivery().compareTo(CLAIM_THRESHOLD) > 0)
        .toList();

    // 재시도 초과 처리 (무한 재시도 방지)
    List<RecordId> deadIds = staleMessages.stream()
        .filter(msg -> msg.getTotalDeliveryCount() > MAX_DELIVERY_COUNT)
        .map(PendingMessage::getId).toList();
    if (!deadIds.isEmpty()) {
        handleDeadLetters(ops, deadIds, consumerName);
    }

    // 재시도 가능 대상(3회 이하) Consumer 재실행
    List<RecordId> retryIds = staleMessages.stream()
        .filter(msg -> msg.getTotalDeliveryCount() <= MAX_DELIVERY_COUNT)
        .map(PendingMessage::getId).toList();
    if (!retryIds.isEmpty()) {
        List<MapRecord<String, String String,>> claimed = ops.claim(
            StreamKey.NOTE_UPDATE, StreamKey.CONSUMER_GROUP,
            StreamKey.CONSUMER_NAME_PREFIX + "reprocessor",
            CLAIM_THRESHOLD, retryIds.toArray(new RecordId[0])
        );
        claimed.forEach(noteTextSaveConsumer::onMessage);
    }
}
```
</details>

---

##### JdbcTemplate 배치 처리

Consumer가 메시지마다 별도 트랜잭션으로 각각 저장하는 방식에서 여러 메시지를 한 트랜잭션으로 묶어 커밋 횟수 줄이는 방식 시도

```text
[건별 처리]
메시지 수신 → 단건 UPDATE → 커밋 → ACK (메시지마다 반복)

[배치 처리]
200ms 대기 및 메시지 수집 → JdbcTemplate batchUpdate (N건 일괄 실행) → 단일 커밋 → 일괄 ACK
```

| 지표 (P95) | 건별 처리 | 배치 처리 |
| :--- | :--- | :--- |
| 전체 응답 시간 | 514ms | 583ms |
| 노트 조회 | 457ms | 528ms |
| 노트 수정 | 504ms | 562ms |

한 번에 묶이는 메시지가 1~2개로 효과 없고 전체 응답 P95 514ms → 583ms로 느려져 실제 서비스에서는 클라이언트 디바운싱 적용으로 연속 입력 저장 요청 줄여서 동일 노트의 중복 요청을 제거하는 효과도 없다고 생각해 Producer-Consumer 비동기 처리 방식으로 롤백

<details>
<summary>주요 구현 코드</summary>

```java
// NoteBatchProcessor
@Scheduled(fixedDelayString = "${app.stream.note-update.batch-delay:200}")
public void processBatch() {
    List<MapRecord<String, String, String>> messages =
        streamRedisTemplate.opsForStream().read(
            Consumer.from(StreamKey.CONSUMER_GROUP, consumerName),
            StreamReadOptions.empty()
                .count(batchSize)
                .block(Duration.ofMillis(100)),
            StreamOffset.create(
                StreamKey.NOTE_UPDATE, ReadOffset.lastConsumed()
            )
        );

    if (messages == null || messages.isEmpty()) {
        return;
    }

    // 여러 메시지를 읽어 중복 제거 후 UPDATE/ACK
    Map<Long, MapRecord<String, String, String>> latestByNote =
        new LinkedHashMap<>();
    Map<Long, List<RecordId>> idsByNote = new LinkedHashMap<>();

    for (var message : messages) {
        long noteId = Long.parseLong(message.getValue().get("noteId"));
        latestByNote.put(noteId, message);
        idsByNote.computeIfAbsent(noteId, key -> new ArrayList<>())
            .add(message.getId());
    }

    List<Object[]> batchArgs = latestByNote.entrySet().stream()
        .map(entry -> new Object[]{
            entry.getValue().getValue().get("markdownText"),
            entry.getKey()
        })
        .toList();

    try {
        jdbcTemplate.batchUpdate(
            "UPDATE texts SET markdown_text = ? WHERE note_id = ?",
            batchArgs
        );
    } catch (Exception e) {
        // 배치 실패 시 노트별 개별 저장(성공 메시지만 ACK, 실패 PEL 유지)
        saveIndividually(latestByNote, idsByNote);
        return;
    }

    // 중복 제거된 이전 메시지까지 함께 ACK
    bulkAck(messages.stream().map(MapRecord::getId).toList());
}
```

</details>

> [!NOTE]
> **JdbcTemplate**
> 
> 조회 없이 노트마다 다른 데이터를 한 번에 UPDATE
> 
> **JPA (변경 감지)**   
> 변경 감지를 위해 기존 엔티티 조회해 영속성 컨텍스트에 로딩해야해서 SELECT 필요  
> 
> **QueryDSL 벌크 UPDATE**  
> 조회(SELECT) 없이 수정할 수 있지만 노트마다 저장하려면 execute()를 각각 호출해야해서 UPDATE 개별 실행    

<!-- 
[pub sub]
-->







<!--
<img width="2120" height="336" alt="image" src="https://github.com/user-attachments/assets/7778873b-88d7-4e15-95d0-3b2fc93057d5" />
redis-cli -h <host> -p <port> -a <password>

# 스트림 전체 상태 요약 
XINFO STREAM stream:note:update

# 해당 스트림에 붙어있는 컨슈머 그룹(note-writers) 상태 확인
XINFO GROUPS stream:note:update

# note-writers 그룹 내에서 현재 동작 중인 컨슈머(worker-*) 상태 확인
XINFO CONSUMERS stream:note:update note-writers

1. 보류(Pending) 중인 메시지 확인

XPENDING stream:note:update note-writers - + 10

모니터링

MONITOR

-->