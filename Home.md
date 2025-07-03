## UI : 로그인 후 해당 계정이 가입한 클럽 리스트에서 특정 클럽 선택 시 해당 클럽의 채팅방 리스트 화면으로 이동
<img width="705" alt="image" src="https://github.com/user-attachments/assets/d494637d-a6d4-4582-aa45-2e19d81bd55c" />

## UI : 특정 채팅방 선택 시 채팅방 화면으로 이동 - 채팅방 메세지 조회, 멤버 목록 조회, 메세지 전송 기능
<img width="705" alt="image" src="https://github.com/user-attachments/assets/ca2568c2-570c-4e83-ae51-963a4ad49415" />
<img width="705" alt="image" src="https://github.com/user-attachments/assets/fa0b0707-98a5-4bea-9c40-d7b5ba623c8b" />

## 전체적인 플로우
![image](https://github.com/user-attachments/assets/44822a38-1547-48fd-bdbf-e41dfb984096)

## 전체적인 클래스 구조
![image](https://github.com/user-attachments/assets/6bc749bd-2ea9-41dc-81d3-6981e490dd23)

---

## 📁 chat 폴더 구조 및 역할

- **controller/**  
  - REST, WebSocket 엔드포인트 제공 (API 진입점)
- **service/**  
  - 비즈니스 로직, 외부 API 연동, 메시지 브로드캐스트 등
- **pubsub/**  
  - Redis Pub/Sub 연동 (메시지 발행/구독)
- **repository/**  
  - JPA/MongoDB 기반 데이터 접근 계층
- **entity/**  
  - 도메인 모델 (채팅방, 메시지, 실패 메시지 등)
- **enums/**  
  - 채팅 도메인 Enum 정의
- **kafka/**  
  - Kafka Producer/Consumer, DLQ 처리
- **dto/**  
  - 요청/응답 DTO
- **config/**  
  - WebSocket, Redis 등 환경설정

---

## 📂 controller

### ChatController
- **역할**: REST API (채팅방 생성/조회/입장/멤버조회/메시지조회)
- **주요 메소드**
  - `createChatRoom` : 채팅방 생성
  - `getChatRooms` : 채팅방 리스트 조회
  - `joinChatRoom` : 채팅방 입장
  - `getMessages` : 채팅 메시지 조회
  - `getUserInRoom` : 채팅방 멤버 조회

### ChatWSController
- **역할**: WebSocket 메시지 엔드포인트
- **주요 메소드**
  - `sendMessage` : 채팅 메시지 전송 (WebSocket)

---

## 📂 service

### ChatService / ChatServiceImpl
- **역할**: 채팅 비즈니스 로직, 메시지 브로드캐스트, 알림, 외부 API 연동
- **주요 메소드**
  - `broadcastMessage` : 메시지 유효성 검증, 알림 발송, Redis Pub/Sub 발행
  - `createChatRoom` : 채팅방 생성
  - `findChatRoomByClubAndRole` : 채팅방 리스트 조회
  - `getMessages` : 채팅 메시지 조회
  - `join` : 채팅방 입장 처리
  - `leave` : 채팅방 퇴장 처리
  - `getUserInRoom` : 채팅방 멤버 조회

### GetInfoFromExternal / GetInfoFromExternalImpl
- **역할**: 외부 API 연동 (유저/클럽 정보)
- **주요 메소드**
  - `getUserInfo` : 외부 API에서 유저 정보 조회
  - `getUserIdFromSub` : JWT sub로부터 userId 추출

---

## 📂 pubsub

### RedisPublisher
- **역할**: Redis Pub/Sub 메시지 발행
- **주요 메소드**
  - `publish` : Redis 채널로 메시지 발행

### RedisSubscriber
- **역할**: Redis Pub/Sub 메시지 구독, WebSocket 브로드캐스트, Kafka 전송
- **주요 메소드**
  - `onMessage` : Redis 메시지 수신, WebSocket 브로드캐스트, Kafka 전송

---

## 📂 kafka

### KafkaChatProducer
- **역할**: Kafka로 메시지 발행
- **주요 메소드**
  - `sendMessage` : Kafka 토픽에 메시지 전송

### KafkaChatConsumer
- **역할**: Kafka 메시지 소비, MongoDB 저장
- **주요 메소드**
  - `consume` : Kafka 메시지 소비
  - `processMessage` : 메시지 중복 체크, MongoDB 저장

### KafkaChatDlqConsumer
- **역할**: Kafka DLQ(Dead Letter Queue) 메시지 재처리, 영구보관, 알림
- **주요 메소드**
  - `consumeDlqMessage` : DLQ 메시지 재처리
  - `handleMaxRetryExceeded` : 최대 재시도 초과 처리(영구보관/알림)
  - `handleJsonParseError` : 파싱 에러 처리
  - `handleRetryFailure` : 재시도 실패 처리

---

## 📂 entity

### ChatLog
- **역할**: 성공 메시지 로그 (MongoDB)
- **주요 필드**: roomId, userId, nickname, message, type, createdAt

### FailedMessage
- **역할**: 실패 메시지 영구보관 (MongoDB)
- **주요 필드**: originalMessage, retryCount, errorType, errorMessage, lastRetryAt, failedAt, messageId, roomId, userId, status, notes

### ChatRoom, ChatRoomUser
- **역할**: 채팅방, 채팅방 멤버 도메인

---

## 📂 repository

- **ChatLogRepository** : ChatLog 저장/조회
- **FailedMessageRepository** : FailedMessage 저장/조회
- **ChatRoomRepository** : ChatRoom 저장/조회
- **ChatRoomUserRepository** : ChatRoomUser 저장/조회

---

## 📂 enums

- **ClubRole** : 클럽 내 역할(OWNER, ADMIN, MEMBER)
- **MessageType** : 메시지 타입(ENTER, TALK, LEAVE)
- **RoomType** : 채팅방 타입(MANAGER, MEMBER)

---

## 📂 config

- **WebSocketConfig** : WebSocket/STOMP 설정
- **RedisConfig** : Redis Pub/Sub 설정
- **RestTemplateConfig** : 외부 API 호출용 RestTemplate 설정
- **StompChannelInterceptor** : WebSocket 인증 인터셉터
- **WebConfig** : CORS 등 웹 설정

---
