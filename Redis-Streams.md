
<img width="1836" height="369" alt="image" src="https://github.com/user-attachments/assets/50bc8044-d54f-430e-98ec-e2b6faddac67" />

<img width="2120" height="336" alt="image" src="https://github.com/user-attachments/assets/7778873b-88d7-4e15-95d0-3b2fc93057d5" />



<!--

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