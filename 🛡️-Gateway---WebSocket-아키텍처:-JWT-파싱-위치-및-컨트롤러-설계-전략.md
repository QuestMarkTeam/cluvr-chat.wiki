## 1. 🔍 현재 구조의 한계

- 현재 chat 서버가 JWT를 직접 파싱하여 userId를 추출함
- **보안상 문제는 없지만**, chat 서버가 외부에서 직접 호출될 수 있다면?
  → Gateway의 인증/인가 정책이 무력화될 수 있음

---

## 2. ✅ 실전에서 가장 많이 쓰는 패턴

### 1) Gateway에서 JWT를 파싱하여 userId를 Header로 전달

- Gateway가 JWT를 파싱하여 **신뢰할 수 있는 정보(userId, role 등)**를 추출
- 이를 **HTTP Header (예: `X-User-Id`, `X-User-Role`)** 로 downstream 서비스로 전달
- **chat 서버에서는 JWT를 직접 파싱하지 않고**, 전달된 header만 신뢰하여 사용

#### 예시 흐름

**[Gateway]**

- 클라이언트 요청:  
  `Authorization: Bearer {JWT}`

- JWT 파싱 → userId 추출 → downstream 요청 시:

```
X-User-Id: 123
X-User-Role: MEMBER
```

**[Chat 서버]**

```java
@RequestHeader("X-User-Id") Long userId
```

또는

```java
public ResponseEntity<?> api(@RequestHeader("X-User-Id") Long userId) {
    // userId 사용
}
```

---

### 2) Chat 서버는 반드시 Gateway를 통해서만 접근 가능하게 구성

- Chat 서버는 **내부망** 또는 **보안그룹, 방화벽 등으로 외부 접근 차단**
- Gateway만 chat 서버로 라우팅 가능하게 구성

---

## 3. ⚙️ 실제 적용 방법 예시

### Gateway에서 Header 추가 (Spring Cloud Gateway 기준)

**`application.yml`**

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: chat-service
          uri: http://chat-service:8082
          predicates:
            - Path=/api/clubs/**
          filters:
            - name: JwtToHeader
```

### JwtToHeader 커스텀 필터 (간단 예시)

```java
public class JwtToHeaderGatewayFilter implements GatewayFilter {
    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String token = extractJwt(exchange.getRequest());
        if (token != null) {
            Claims claims = parseJwt(token);
            String userId = claims.getSubject();
            exchange.getRequest().mutate()
                .header("X-User-Id", userId)
                .build();
        }
        return chain.filter(exchange);
    }
}
```

### Chat 서버에서 Header 받기

```java
@PostMapping("/create")
public ResponseEntity<?> createChatRoom(
    @PathVariable Long clubId,
    @RequestBody CreateChatRoomRequestDto request,
    @RequestHeader("X-User-Id") Long userId
) {
    // userId 신뢰하고 사용
}
```

---

## 4. 📌 요약 정리

| 항목 | 설명 |
|------|------|
| 추천 방식 | Gateway에서 JWT 검증 → userId 추출 → Header로 전달 |
| Chat 서버 역할 | 전달된 Header만 신뢰해서 사용 |
| 장점 | Gateway를 거치지 않으면 인증 불가 (보안 ↑), Chat 서버는 인증 로직 제거 가능 |
| 보안 강화 | Chat 서버에 외부 접근 제한 필요 |

---

## 5. 📥 지금 해야 할 일

1. ✅ Gateway에서 JWT를 파싱하고 Header (`X-User-Id`)로 내려주는 로직 구현
2. ✅ Chat 서버는 Header만 읽어서 사용
3. ✅ 가능하다면 Chat 서버는 외부 접근 제한 (내부망, 보안그룹 등)

---

## 🧠 추가 조언 및 결론

- Chat 서버가 JWT를 직접 파싱하는 방식도 괜찮음 (단, 서명/만료 검증 확실히 할 것)
- 하지만 Gateway 없이 chat 서버에 직접 접근 가능하면 보안 위험
- Gateway에서 인증/인가를 책임지고, Chat 서버는 이를 전제로 동작하게 해야 시스템이 일관됨
- 실제 현업에서는 Gateway에서 검증 → Header로 전달하는 방식이 **가장 보편적**
- 반대로, JWT를 직접 파싱할 경우에도 반드시 **Gateway를 통하지 않으면 접근 불가하도록** 인프라 설계 필요

---

✅ **요약**

> Gateway에서 JWT를 검증하고 `X-User-Id` 등의 Header로 전달  
> Chat 서버는 이 Header만 신뢰하고 사용  
> Chat 서버는 외부 직접 접근 불가능하게 제한
