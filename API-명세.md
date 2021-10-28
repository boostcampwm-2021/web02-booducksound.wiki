## URL

[📑 API 명세](https://docs.google.com/spreadsheets/d/1hkYKBwJsvGKt0R97B90KXuOqpwD8KcIyOTHcTGO9qLc/edit#gid=972801402)

## HTTP

Index | Method | Url | Description
-- | -- | -- | --
0 | GET | /playlist | 쿼리 스트링 조건에 따라 playlist를 필터링하여 얻음
1 | POST | /playlist | 플레이리스트 등록
2 | PUT | /playlist | 플레이리스트 수정
3 | DELETE | /playlist | 플레이리스트 삭제
4 | GET | /user | 방 접속 시 유저 데이터 얻음
5 | POST | /user | 유저 등록
6 | PUT | /user | 유저 정보 수정
7 | DELETE | /user | 회원 탈퇴
8 | POST | /signIn | 로그인 요청
9 | POST | /signUp | 회원가입 요청
10 | POST | /logOut | 로그아웃 요청
11 | POST | /resetPwd | 비밀번호 재설정
12 | GET | /checkLogin | 로그인 유무 판별
13 | GET | /like | 좋아요 누른 목록
14 | POST | /like | 좋아요 목록 추가
15 | DELETE | /like | 좋아요 목록에서 제거

## Socket

Index | Event | From | Description
-- | -- | -- | --
0 | create_room | client -> server | 방생성, 방장을 포함한 Object리스트 만들기
1 | update_room | server -> client | leave_room, join_room 발생 시 방에 입장한 모든 인원에게 update_room 전달
2 | leave_room | client -> server | 방나가기
3 | join_room | client -> server | 방입장
4 | get_rooms | server -> client | 메인페이지에서 방 목록 보여주기
5 | update_rooms | client -> server | 새로고침 클릭시, 서버로부터 최신 방모록을 갱신 받는다.
6 | update_rooms | server -> client | 최신 방 목록을 클라이언트로 전달
7 | change_option | client -> server | 방 설정 변경
8 | change_option | server -> client | 변경된 설정 클라이언트로 반송
9 | game_state | client -> server | 준비 버튼 or 시작 버튼 클릭 시 이벤트 전달
10 | chat | client -> server | 채팅 입력 시 발생
11 | chat | server -> client | chat 이벤트 받을 시 발생
12 | round_start | server -> client | 서버의 현재 시간을 클라이언트로 전달.
13 | round_end | server -> client | 라운드 종료 시 전달. 화면에 끝난 것을 표시 한 후 이벤트 전달.
14 | skip | client -> server | 스킵 버튼 클릭 시
15 | skip | server -> client | 방에 존재하는 모든 사용자가 스킵 버튼을 클릭했을 경우 발생