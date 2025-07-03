## ✅ 현재 CI/CD 구조 요약 (Before)

### 📦 구성요소

| 구성         | 설명 |
|--------------|------|
| Jenkins EC2  | GitHub webhook → 빌드 실행 → SSH로 챗 서버 접속 |
| Chat EC2     | 소스 코드 git clone → docker-compose up으로 실행 |
| Docker       | EC2 내에서 직접 build 후 container 실행 |
| 배포 방식    | Jenkins → SSH → docker-compose up --build 직접 실행 |
| 보안         | 빌드 EC2의 SSH 키를 Chat EC2에 등록함 |

---

## 🔄 전환 목표: 코드 배포 ❌ → 이미지 배포 ✅

**“EC2에 소스코드가 아니라, 빌드된 Docker 이미지만 전달하는 구조로 변경”**

---

## ✅ 전환 후 CI/CD 구조 (After, 추천 방식)

- **Jenkins EC2**
    - GitHub push 트리거
    - Docker build → Docker tag → Docker push to ECR

- **Chat EC2**
    - docker-compose.yml에 `image: <ECR URL>` 명시
    - Jenkins가 SSH 접속해서 `docker-compose pull && up -d` 실행

---

## ✅ 최종 구조 요약

| 항목               | Before                          | After                              |
|--------------------|----------------------------------|-------------------------------------|
| 코드 전달 방식     | Jenkins → SSH → git pull        | Jenkins → ECR 이미지 Push           |
| EC2 역할           | 빌드 + 실행                     | 실행 전용                          |
| docker-compose     | `build:` 포함                   | `image:` 사용                       |
| 장점               | 빠르게 구현 가능                | 안정적, 보안 강화, 운영자/개발자 분리 가능 |

---
