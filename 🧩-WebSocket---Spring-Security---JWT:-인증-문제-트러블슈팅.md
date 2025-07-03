## ❗ 문제 상황: JwtHandshakeInterceptor 추가 이후 WebSocket 메시지 수신이 안됨

- WebSocket 연결 자체는 성공
- 그러나 **메시지 핸들러 (@MessageMapping)** 에서 인증 정보가 `null`
- `@AuthenticationPrincipal`, `SecurityContextHolder.getContext().getAuthentication()` 모두 동작하지 않음

---

## 🔍 핵심 원인: SecurityContextHolder가 메시지 처리 시 비어 있음

### 원인 정리

1. Spring Security는 `SecurityContextHolder`를 `ThreadLocal`로 관리함
2. WebSocket 핸드셰이크는 HTTP 스레드에서 실행됨 → 인증 정보 저장 O
3. STOMP 메시지 처리기는 **다른 비동기 스레드에서 실행됨** → 저장된 인증 정보 안 보임
4. 따라서 메시지 처리 시점에는 SecurityContext가 `null`

---

## ✅ 해결 방법

### 방법 1: 핸드셰이크 시 인증 객체를 WebSocket 세션에 저장

```java
attributes.put("SPRING.AUTHENTICATION", authentication);
```

### 방법 2: 메시지 수신 시 세션에서 인증 객체를 꺼내 `SecurityContextHolder`에 복원

```java
@Component
public class StompSecurityChannelInterceptor implements ChannelInterceptor {
    @Override
    public Message<?> preSend(Message<?> message, MessageChannel channel) {
        StompHeaderAccessor accessor = StompHeaderAccessor.wrap(message);
        Authentication auth = ... // attributes나 헤더에서 꺼내기
        accessor.setUser(auth);
        return MessageBuilder.createMessage(message.getPayload(), accessor.getMessageHeaders());
    }
}
```

- 이후 `@AuthenticationPrincipal`은 `accessor.getUser()` 값에 자동 바인딩됨

---

## ⚠️ 추가로 확인된 문제: 인증 객체가 authenticated=false 였음

### 원인

```java
Authentication authentication = new JwtAuthenticationToken(jwt);
// setAuthenticated(true) 하지 않음 → 인증된 객체로 간주되지 않음
```

### 해결

```java
authentication.setAuthenticated(true); // ★ 반드시 true 설정
```

---

## 🔍 전체 구조 개선 요약

| 항목 | 개선 전 | 개선 후 | 효과 |
|------|---------|---------|------|
| 토큰 추출 방식 | Authorization 헤더만 | Authorization + 쿼리 파라미터 | 모바일/브라우저 대응 ↑ |
| JWT 만료 검증 | 없음 | `jwt.getExpiresAt()` 비교 | 보안 ↑ |
| 인증 객체 저장 | SecurityContextHolder에만 | `attributes.put()`까지 저장 | 이후 접근성 ↑ |
| 인증 상태 설정 | default(false) | `setAuthenticated(true)` | 인증 처리 가능 |
| 로그 | 없음 또는 최소 | Origin, Token, Sub 등 기록 | 디버깅 ↑ |
| 메시지 인증 연동 | 불가능 | ChannelInterceptor 통해 연동 | `@AuthenticationPrincipal` 가능 |

---

## ✅ 요약 결론

- `ThreadLocal`은 스레드 간 공유되지 않음
- WebSocket 핸드셰이크와 메시지 처리는 다른 스레드
- 인증 객체를 `attributes`에 저장하고, 별도 `ChannelInterceptor`로 다시 꺼내야 한다
- 인증 객체는 반드시 `setAuthenticated(true)` 설정 필요
- 이 구조를 적용하면, `@MessageMapping` 내에서 JWT와 userId 등을 안전하게 사용할 수 있음

---

## 🔧 최종 개선 코드 요약

### JwtHandshakeInterceptor 개선 포인트

```java
Authentication authentication = new JwtAuthenticationToken(jwt);
authentication.setAuthenticated(true);
SecurityContextHolder.getContext().setAuthentication(authentication);
attributes.put("SPRING.AUTHENTICATION", authentication);
```

### ChannelInterceptor 등록

```java
@Override
public void configureClientInboundChannel(ChannelRegistration registration) {
    registration.interceptors(new StompChannelInterceptor());
}
```

이제 인증 정보가 메시지 핸들러에서도 안전하게 전달됩니다.
