# 📑 cluvr-chat API 명세서

## 참고
- 모든 REST API는 JWT 인증 필요(Authorization: Bearer {token})
- WebSocket 연결 시에도 JWT 인증 필요(핸드셰이크 인터셉터)
- 실제 반환 구조는 항상 `data` + `result` 오브젝트로 감싸짐
- `result.status`는 HTTP status와 일치, `result.message`는 한글 메시지, `result.timestamp`는 응답 시각


## 1. 채팅방 생성

- **URL**: `POST /api/clubs/{clubId}/chat/create`
- **설명**: 클럽 내 채팅방 생성 (OWNER, ADMIN만 가능)
- **요청 Path Variable**
  - `clubId` (Long): 클럽 ID
- **요청 Body**
  ```json
  {
    "type": "MANAGER", // 채팅방 타입 (MANAGER | MEMBER)
    "name": "string",  // 채팅방 이름
    "imageUrl": "string" // (선택) 채팅방 이미지 URL
  }
  ```
- **성공 응답**
  ```json
  {
    "data": null,
    "result": {
      "status": 201,
      "code": null,
      "message": "요청 처리 성공",
      "timestamp": "2025-06-16T05:19:45"
    }
  }
  ```
- **에러 응답 예시**
  - 권한 없음 (MEMBER가 생성 시도)
    ```json
    {
      "data": null,
      "result": {
        "status": 403,
        "code": "FORBIDDEN",
        "message": "권한이 없습니다.",
        "timestamp": "2025-06-16T05:20:00"
      }
    }
    ```
  - 필수값 누락
    ```json
    {
      "data": null,
      "result": {
        "status": 400,
        "code": "BAD_REQUEST",
        "message": "필수값이 누락되었습니다.",
        "timestamp": "2025-06-16T05:20:10"
      }
    }
    ```

---

## 2. 채팅방 리스트 조회

- **URL**: `GET /api/clubs/{clubId}/chat/list`
- **설명**: 클럽 내 유저의 role에 따라 접근 가능한 채팅방 리스트 반환
- **요청 Path Variable**
  - `clubId` (Long): 클럽 ID
- **성공 응답**
  ```json
  {
    "data": [
      {
        "id": 1,
        "clubId": 1,
        "name": "room1",
        "type": "MEMBER"
      },
      {
        "id": 3,
        "clubId": 1,
        "name": "room3",
        "type": "MEMBER"
      }
    ],
    "result": {
      "status": 200,
      "code": null,
      "message": "요청 처리 성공",
      "timestamp": "2025-06-16T05:45:44"
    }
  }
  ```
- **에러 응답 예시**
  ```json
  {
    "data": null,
    "result": {
      "status": 404,
      "code": "NOT_FOUND",
      "message": "클럽을 찾을 수 없습니다.",
      "timestamp": "2025-06-16T05:46:00"
    }
  }
  ```

---

## 3. 채팅방 입장

- **URL**: `POST /api/clubs/{clubId}/chat/rooms/{roomId}/join`
- **설명**: 채팅방 입장 (입장 시 자동 입장 메시지 브로드캐스트)
- **요청 Path Variable**
  - `clubId` (Long): 클럽 ID
  - `roomId` (Long): 채팅방 ID
- **성공 응답**
  ```json
  {
    "data": null,
    "result": {
      "status": 200,
      "code": null,
      "message": "요청 처리 성공",
      "timestamp": "2025-06-16T05:50:00"
    }
  }
  ```
- **에러 응답 예시**
  ```json
  {
    "data": null,
    "result": {
      "status": 404,
      "code": "NOT_FOUND",
      "message": "채팅방을 찾을 수 없습니다.",
      "timestamp": "2025-06-16T05:50:10"
    }
  }
  ```

---

## 4. 채팅 메시지 조회

- **URL**: `GET /api/clubs/{clubId}/chat/rooms/{roomId}`
- **설명**: 해당 채팅방의 메시지 리스트 반환 (입장 시점 이후 메시지만)
- **요청 Path Variable**
  - `clubId` (Long): 클럽 ID
  - `roomId` (Long): 채팅방 ID
- **성공 응답**
  ```json
  {
    "data": [
      {
        "id": "string", // MongoDB ObjectId
        "roomId": 1,
        "userId": 1,
        "nickname": "string",
        "message": "string",
        "type": "TALK", // or "ENTER", "LEAVE"
        "createdAt": "2024-05-01T12:34:56"
      }
    ],
    "result": {
      "status": 200,
      "code": null,
      "message": "요청 처리 성공",
      "timestamp": "2025-06-16T05:55:00"
    }
  }
  ```
- **에러 응답 예시**
  ```json
  {
    "data": null,
    "result": {
      "status": 403,
      "code": "FORBIDDEN",
      "message": "해당 채팅방에 접근 권한이 없습니다.",
      "timestamp": "2025-06-16T05:55:10"
    }
  }
  ```

---

## 5. 채팅방 멤버 조회

- **URL**: `GET /api/clubs/{clubId}/chat/rooms/{roomId}/users`
- **설명**: 해당 채팅방의 멤버 리스트 반환
- **요청 Path Variable**
  - `roomId` (Long): 채팅방 ID
- **성공 응답**
  ```json
  {
    "data": [
      {
        "id": 1,
        "clubId": 1,
        "roomId": 1,
        "userId": 1,
        "nickname": "string",
        "clubRole": "OWNER", // or "ADMIN", "MEMBER"
        "joinedAt": "2024-05-01T12:34:56"
      }
    ],
    "result": {
      "status": 200,
      "code": null,
      "message": "요청 처리 성공",
      "timestamp": "2025-06-16T06:00:00"
    }
  }
  ```
- **에러 응답 예시**
  ```json
  {
    "data": null,
    "result": {
      "status": 404,
      "code": "NOT_FOUND",
      "message": "채팅방을 찾을 수 없습니다.",
      "timestamp": "2025-06-16T06:00:10"
    }
  }
  ```

---

## 6. 공통 응답 구조

- **성공**
  ```json
  {
    "data": { ... },
    "result": {
      "status": 200,
      "code": null,
      "message": "요청 처리 성공",
      "timestamp": "2025-06-16T06:00:00"
    }
  }
  ```
- **실패**
  ```json
  {
    "data": null,
    "result": {
      "status": 400,
      "code": "BAD_REQUEST",
      "message": "에러 메시지",
      "timestamp": "2025-06-16T06:00:00"
    }
  }
  ```

---

## 7. 채팅 메시지 전송 (WebSocket)

- **URL**: `/ws/chat` (STOMP)
- **설명**: WebSocket 연결 후 메시지 전송
- **메시지 송신 (클라이언트 → 서버)**
  - **Destination**: `/app/message`
  - **Payload**
    ```json
    {
      "type": "TALK", // or "ENTER", "LEAVE"
      "roomId": 1,
      "message": "string"
    }
    ```
- **메시지 수신 (서버 → 클라이언트)**
  - **Subscription**: `/sub/ws/chat/rooms/{roomId}`
  - **Payload**
    ```json
    {
      "type": "TALK",
      "roomId": 1,
      "userId": 1,
      "nickname": "string",
      "message": "string",
      "createdAt": "2024-05-01T12:34:56",
      "messageId": "string"
    }
    ```
- **에러 발생 시**
  - WebSocket은 일반적으로 에러 메시지를 별도 채널로 브로드캐스트하거나, 서버 로그/클라이언트 핸들러에서 처리

---