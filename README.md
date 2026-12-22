# LoRa 랜덤 채팅

인터넷 없이 LoRa 무선 통신만으로, 접속한 보드끼리 **무작위로 짝을 지어 1:1로 대화**하는 프로그램입니다.

3인 수업 프로젝트이며, 설계는 팀원 한 명과 함께 하고 **구현은 제가 전담**했습니다. (2023년)

동작 모습: [데모 영상](<데모 영상.mp4>) · 설계: [설명 자료](<Project 설명 자료.pdf>)

## 동작 방식

보드 하나가 관리자, 나머지가 사용자입니다. 관리자는 짝만 지어 주고, 대화는 두 보드가 직접 주고받습니다.

```mermaid
sequenceDiagram
    participant A as 사용자 A
    participant M as 관리자
    participant B as 사용자 B
    A->>M: 매칭 요청
    B->>M: 매칭 요청
    Note over M: 대기열을 섞어 2명씩 짝지음
    M->>A: 상대 ID = B
    M->>B: 상대 ID = A
    A->>B: 메시지
    B->>A: ACK
    A->>B: exit
    Note over A,B: 채팅 종료, Enter를 누르면 다시 매칭
```

- **매칭 조건**: 4명이 모이면 바로, 2~3명이면 5초를 기다린 뒤 시작합니다. 인원이 홀수면 마지막 사용자는 대기열에 남습니다.
- **재전송(ARQ)**: ACK가 오지 않으면 최대 3번 다시 보내고, 그래도 실패하면 연결이 끊긴 것으로 처리합니다.

## 상태 머신

사용자 보드의 L3 상태입니다.

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> MATCHING: Enter 입력, 매칭 요청
    MATCHING --> CHATTING: 상대 ID 수신
    CHATTING --> CHATTING: 메시지 송수신
    CHATTING --> ENDCHAT: exit 또는 연결 끊김
    ENDCHAT --> MATCHING: Enter 입력, 다시 매칭 요청
```

## 코드 구조

| 위치 | 내용 |
|---|---|
| [code_manager/manager](code_manager/manager) | 관리자: 대기열, 무작위 매칭 |
| [code_user/user](code_user/user) | 사용자: 매칭 요청, 채팅, 종료 |
| `L3_*` | 매칭과 채팅 로직 |
| `L2_*` | ACK, 타이머, 재전송 |
| `mbed/`, `lib/` | Mbed 라이브러리와 하위 통신 계층 |

## 기술

C++, Mbed, STM32 NUCLEO-F446RE, LoRa

## 실행

GCC ARM 툴체인이 필요합니다. 관리자와 사용자 폴더에서 각각 `make`로 빌드하고, `BUILD/myProtocol.bin`을 보드에 복사합니다. 시리얼 터미널에서 관리자의 ID는 `0`, 사용자는 서로 다른 번호로 지정합니다.
