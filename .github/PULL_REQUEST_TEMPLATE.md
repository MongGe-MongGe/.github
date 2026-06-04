## 개요
- ex) 자체 로그인 기능 추가 및 JWT 발급 로직 구현
- ex) Vue 회원가입 폼 뷰 컴포넌트 UI 추가

## 연관 이슈
<!-- 이슈 번호 작성 - 예 #123 -->
- Resolves: #

## 변경 사항

<!-- What -->
### 1. 변경 사항 이름 

<!-- Why 왜 구현했는가 -->
ex) Cross-Domain 환경에서의 인증 처리를 위해 기존 세션을 JWT로 전환

<!-- How 어떻게 구현했는가 (주요 기술적 결정) --> 
- ex) Spring Security Crypto를 사용하여 비밀번호 단방향 암호화
- ex) `WebMvcConfigurer`를 통해 글로벌 CORS 정책 적용

...

## 리뷰 포인트
- ex) `UserServiceImpl.java`의 토큰 발급 및 예외 처리 로직이 적절한지 집중적으로 봐주세요.
- ex) 프론트엔드 API 호출 시 에러 상태 코드(401, 400)에 따른 분기 처리가 괜찮은지 확인 부탁드립니다.

## 테스트
- [x] 로그인 이후 이메일로 정상적으로 회원 정보를 검색 성공
- [ ] 로그인 성공 시 JWT 정상적으로 클라이언트로 발급

## 참고문헌
- [JJWK | Github Repository](https://github.com/jwtk/jjwt)
