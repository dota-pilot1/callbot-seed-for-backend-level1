# 🤖 CallBot Seed for Backend Level 1

> Spring Boot + JWT + 권한관리 시스템이 완성된 백엔드 시드 프로젝트

## ✨ 구현된 주요 기능

### 🔐 인증/인가 시스템
- **JWT 토큰 기반 인증** (로그인/회원가입)
- **Spring Security 연동**
- **DB 기반 동적 권한 관리** (Role & Authority)
- **세분화된 API 접근 제어** (`@PreAuthorize`)

### 🏗️ 아키텍처
- **DDD(Domain Driven Design) 구조**
- **패키지별 역할 분리** (Auth, Member, Admin 도메인)
- **Repository 패턴**
- **Service Layer 분리**

### 📚 API & 문서화
- **Swagger UI** 자동 생성 (`/swagger-ui/index.html`)
- **OpenAPI 3.0 스펙**
- **RESTful API 설계**

### 🛠️ 개발 편의성
- **자동 데이터 초기화** (기본 권한/역할)
- **환경별 설정 분리** (dev/prod)
- **상세한 문서화** (`docs/` 폴더)

## 🚀 빠른 시작

### 1. 프로젝트 클론
```bash
git clone https://github.com/dota-pilot1/callbot-seed-for-backend-level1.git
cd callbot-seed-for-backend-level1
```

### 2. 데이터베이스 설정
```bash
# Docker로 PostgreSQL 실행
docker run -d \
  --name postgres-callbot \
  -e POSTGRES_DB=chatdb \
  -e POSTGRES_USER=chatuser \
  -e POSTGRES_PASSWORD=chatpass \
  -p 5432:5432 \
  postgres:15
```

### 3. 애플리케이션 실행
```bash
./gradlew bootRun
```

### 4. API 테스트
- **Swagger UI**: http://localhost:8080/swagger-ui/index.html
- **Health Check**: http://localhost:8080/actuator/health

## 🎯 기본 사용법

### 회원가입
```bash
POST /api/auth/signup
{
  "email": "user@test.com",
  "password": "password123",
  "name": "테스트 사용자"
}
```

### 로그인
```bash
POST /api/auth/login
{
  "email": "user@test.com", 
  "password": "password123"
}
```

### 관리자 기능 (ADMIN 권한 필요)
```bash
# 사용자 역할 변경
PATCH /api/admin/users/{userId}/role
Authorization: Bearer {jwt-token}

# 시스템 상태 조회  
GET /api/admin/system/status
Authorization: Bearer {jwt-token}
```

## 📦 기술 스택

- **Java 21**
- **Spring Boot 3.5.5**
- **Spring Security** (JWT 인증)
- **Spring Data JPA** (Hibernate)
- **PostgreSQL** (Database)
- **SpringDoc OpenAPI** (Swagger)
- **Gradle** (Build Tool)

## 🏗️ 프로젝트 구조

```
src/main/java/com/example/chatbot/
├── auth/                           # 인증 도메인
│   ├── application/                # 비즈니스 로직
│   ├── infrastructure/             # JWT, Repository
│   └── interfaces/                 # Controller, DTO
├── member/                         # 회원 도메인
│   ├── application/                
│   ├── infrastructure/             
│   └── interfaces/                 
├── admin/                          # 관리자 도메인
├── config/                         # 설정 클래스
└── docs/                           # 프로젝트 문서
```

## 🔧 환경 설정

### application.yml
```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/chatdb
    username: chatuser
    password: chatpass
  
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true

jwt:
  secret: mySecretKeyForJwtTokenGenerationThatIsLongEnoughForHS256
  expiration: 86400000  # 24시간
```

## 📚 상세 문서

- [개발환경 설정 가이드](docs/setup/DEVELOPMENT_SETUP.md)
- [DDD 패키지 구조 설명](docs/architecture/DDD_PACKAGE_STRUCTURE.md)
- [로그인 구현 가이드](docs/implementation/LOGIN_IMPLEMENTATION_GUIDE.md)
- [API 문서화 가이드](docs/api/API_DOCUMENTATION.md)

## 🔐 기본 권한 시스템

### 역할 (Roles)
- **USER**: 일반 사용자
- **ADMIN**: 관리자

### 권한 (Authorities)  
- **MANAGE_USERS**: 사용자 관리 (탈퇴, 역할 변경)
- **MANAGE_SYSTEM**: 시스템 관리

### 권한 매핑
- **USER 역할**: 기본 API 접근
- **ADMIN 역할**: MANAGE_USERS + MANAGE_SYSTEM

## 🎯 다음 단계 (Level 2 예정)

- **WebSocket 실시간 통신**
- **Redis 캐시/세션 관리**
- **AI 챗봇 연동**
- **파일 업로드/다운로드**
- **이메일 인증 시스템**

## 🤝 기여하기

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 라이센스

이 프로젝트는 MIT 라이센스를 따릅니다. 자유롭게 사용하세요!

---

**⭐ 유용하다면 Star를 눌러주세요!**