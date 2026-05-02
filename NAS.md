## 스펙 

`CPU 코어 2, RAM 24 GB`

<img width="1274" height="205" alt="image" src="https://github.com/user-attachments/assets/a5b3c6ab-c5b0-4fc7-8fac-994cd262ab9b" />

`Grafana로 확인한 CPU Core Size는 4`

<img width="1127" height="241" alt="image" src="https://github.com/user-attachments/assets/f3b5c9c8-ae25-4c31-9f22-0ff11ba95ac7" />

### CPU

AMD의 SMT(Simultaneous Multi-Threading) 기술

논리적으로 각 코어가 2개의 스레드를 동시에 처리할 수 있어, 운영체제(OS)는 이를 4개의 가상 코어로 인식

## System CPU vs Process CPU

<img width="1120" height="273" alt="image" src="https://github.com/user-attachments/assets/52327ff7-b393-49fc-903e-e17c3426f39f" />

```
System CPU: OS 전체에서 사용 중인 CPU 합계(모든 프로세스)
Process CPU: Spring Boot JVM이 쓰는 CPU
```