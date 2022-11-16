## 😀 User
- ~~[GET] 닉네임 조회(중복체크)~~ 
- [GET] 회원가입 (Naver, Kakao, Google)
- [GET] 로그인 (Naver, Kakao, Google)
   - `SERVER_URL/user/login?social=${social} // social = ['naver','kakao','google']` 로 GET 요청 시 해당 페이지로 이동 
   - Redirection 문제 때문에 `axios` 가 아닌 `anchor` 태그 사용 권장.
- [GET] 로그아웃
- [DELETE] 회원탈퇴

## 🎮 Interface
- [PATCH] 캐릭터 변경
- [PATCH] 닉네임 변경
- [GET] 친구 목록 조회
- [DELETE] 친구 삭제

## 👨‍👩‍👧‍👦 공유
- [GET] 기록 공유 전체 조회
- [POST] 기록 공유 작성
- [DELETE] 기록 공유 삭제
- [POST] 좋아요 토글

