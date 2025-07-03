## 🕒 사건 개요

**때는 바야흐로 6월 27일 오후 8시쯤…**  
갑자기 CORS 이슈로 브라우저 요청 처리가 되지 않기 시작했다.

이를 해결하기 위해 **승원, 은세, 원준, 선영은 AI를 패며 수많은 PR을 올렸다...**

- Postman으로는 요청 성공
- **브라우저에서는 계속 CORS 에러 발생**

---

## ⚠️ 문제의 핵심

- **Request Method**: `OPTIONS`
- **Status Code**: `403 Forbidden`
- **access-control-request-headers**: `authorization`
- **origin**: `http://localhost:63342`
- **응답 헤더에 `Access-Control-Allow-Origin` 없음**

> 즉, **브라우저가 CORS preflight(OPTIONS) 요청을 보냈는데,  
서버가 403 Forbidden으로 응답**하고 CORS 허용 헤더도 없었다.

---

## 🧨 원인 정리

1. **Spring Security가 OPTIONS 요청(Preflight)을 인증 없이 허용하지 않음**
   - 인증이 필요한 API에서도 OPTIONS 요청에 인증을 요구해 403 발생

2. **Authorization 헤더가 포함된 요청은 반드시 Preflight(OPTIONS) 요청을 발생시킴**
   - 이 때 OPTIONS 요청을 명시적으로 허용해줘야 함

---

## ✅ 해결 방법

### 1. **Spring Security에서 OPTIONS 요청은 항상 permitAll()로 허용**

```java
import org.springframework.http.HttpMethod;

.authorizeHttpRequests(auth -> auth
    .requestMatchers(HttpMethod.OPTIONS, "/**").permitAll() // ⭐ 이 줄 추가
    .requestMatchers(
        "/api/auth/signup", 
        "/api/auth/login", 
        "/api/auth/verify", 
        "/my-monitor/**", 
        "/**",  
        "/favicon.ico"
    ).permitAll()
    .requestMatchers("/admin/**").hasRole("ADMIN")
    .anyRequest().authenticated()
);
```

> 🔐 `clubChain`, `defaultChain` **모두에 추가**하는 것이 안전함.

---

### 2. **CORS 설정은 이미 잘 되어 있었음**

- `allowedOriginPatterns`, `allowedMethods`, `allowedHeaders`, `allowCredentials` 등 설정 OK

---

### 3. **서버 재시작은 필수**

설정 변경 후 반드시 서버를 재시작해야 반영됨.

---

## 🏁 결론

- **OPTIONS 요청을 permitAll()로 허용하면 해결됩니다!**
- **ALB, Nginx 문제 아님** → **Spring Security 설정 문제**

---

## 참고
 - OPTIONS는 데이터 변경이 없음, 단순히 “요청해도 되는가?“만 물어보는 용도.
 - Spring에서 따로 처리하지 않으면 403 응답함, CORS 에러 발생 (Preflight 실패)

---

## ✅ 요약 한 줄

> **Spring Security에서 OPTIONS 요청을 인증 없이 허용하도록 설정하면 CORS 403 에러가 해결됩니다!**
