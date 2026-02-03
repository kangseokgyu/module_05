# 프로젝트 TODO

## Feature: 사용자 인증 (로그인/회원가입)

### DB (db-agent)

- [ ] User 모델 생성
  - [ ] 필드 정의: id, username, email, password_hash, created_at, updated_at
  - [ ] 유니크 제약조건: username, email
  - [ ] 인덱스 설정

- [ ] User CRUD 함수 생성
  - [ ] `create_user()` - 회원가입
  - [ ] `get_user_by_email()` - 이메일로 사용자 조회
  - [ ] `get_user_by_username()` - 유저명으로 사용자 조회
  - [ ] `get_user_by_id()` - ID로 사용자 조회

- [ ] DB 테스트 작성
  - [ ] User 생성 테스트
  - [ ] 유니크 제약조건 테스트
  - [ ] 사용자 조회 테스트

---

### BE (be-agent)

- [ ] 인증 관련 의존성 설치
  - [ ] `python-jose[cryptography]` - JWT 토큰
  - [ ] `passlib[bcrypt]` - 비밀번호 해싱
  - [ ] `python-multipart` - form data 처리

- [ ] Pydantic 스키마 생성 (`schemas/auth.py`)
  - [ ] `UserCreate` - 회원가입 요청
  - [ ] `UserLogin` - 로그인 요청
  - [ ] `UserResponse` - 사용자 정보 응답
  - [ ] `Token` - JWT 토큰 응답
  - [ ] `TokenData` - 토큰 페이로드

- [ ] 인증 유틸리티 함수 생성 (`utils/auth.py`)
  - [ ] `hash_password()` - 비밀번호 해싱
  - [ ] `verify_password()` - 비밀번호 검증
  - [ ] `create_access_token()` - JWT 토큰 생성
  - [ ] `decode_access_token()` - JWT 토큰 검증

- [ ] 인증 의존성 생성 (`dependencies/auth.py`)
  - [ ] `get_current_user()` - 현재 로그인한 사용자 조회

- [ ] 인증 API 엔드포인트 생성 (`routers/auth.py`)
  - [ ] `POST /api/auth/register` - 회원가입
  - [ ] `POST /api/auth/login` - 로그인
  - [ ] `GET /api/auth/me` - 현재 사용자 정보 조회

- [ ] API 테스트 작성
  - [ ] 회원가입 성공/실패 테스트
  - [ ] 로그인 성공/실패 테스트
  - [ ] 토큰 검증 테스트
  - [ ] 인증된 엔드포인트 접근 테스트

---

### FE (fe-agent)

- [ ] 인증 타입 정의 (`types/auth.ts`)
  - [ ] `User` 타입
  - [ ] `LoginRequest` 타입
  - [ ] `RegisterRequest` 타입
  - [ ] `AuthResponse` 타입

- [ ] 인증 API 함수 생성 (`lib/api/auth.ts`)
  - [ ] `login()` - 로그인 API 호출
  - [ ] `register()` - 회원가입 API 호출
  - [ ] `getCurrentUser()` - 현재 사용자 조회
  - [ ] `logout()` - 로그아웃

- [ ] 인증 상태 관리
  - [ ] Context API 또는 Zustand로 auth state 관리
  - [ ] JWT 토큰 저장/조회/삭제 (localStorage)
  - [ ] 자동 로그인 체크

- [ ] 회원가입 페이지 (`/register`)
  - [ ] 회원가입 폼 UI
  - [ ] 입력 검증 (이메일 형식, 비밀번호 강도)
  - [ ] 에러 처리 및 메시지 표시
  - [ ] 회원가입 성공 시 로그인 페이지로 리다이렉트

- [ ] 로그인 페이지 (`/login`)
  - [ ] 로그인 폼 UI
  - [ ] 입력 검증
  - [ ] 에러 처리 및 메시지 표시
  - [ ] 로그인 성공 시 홈으로 리다이렉트

- [ ] 인증 가드 구현
  - [ ] Protected routes (로그인 필요한 페이지)
  - [ ] 미인증 시 로그인 페이지로 리다이렉트
  - [ ] 인증된 사용자는 로그인/회원가입 페이지 접근 불가

- [ ] 네비게이션 바 업데이트
  - [ ] 로그인 상태에 따라 다른 메뉴 표시
  - [ ] 로그아웃 버튼
  - [ ] 사용자 정보 표시

- [ ] 컴포넌트 테스트
  - [ ] 로그인 폼 렌더링 테스트
  - [ ] 회원가입 폼 렌더링 테스트
  - [ ] 인증 가드 동작 테스트

---

## 작업 순서 (권장)

1. **DB 작업** (db-agent)
   - User 모델 및 CRUD 생성

2. **BE 작업** (be-agent)
   - 인증 로직 및 API 엔드포인트 구현

3. **FE 작업** (fe-agent)
   - UI 및 API 연동 구현

---

## 참고사항

- JWT SECRET_KEY는 환경변수로 관리
- 비밀번호는 반드시 해싱 후 저장
- HTTPS 사용 권장 (프로덕션)
- 토큰 만료시간 설정 (예: 24시간)
