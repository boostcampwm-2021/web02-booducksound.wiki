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

### 방
| Event | Description |
| --- | --- |
| CREATE_ROOM | 방 생성 |
| JOIN_ROOM | 방 입장 |
| LEAVE_ROOM | 방 퇴장 |
| SET_LOBBY_ROOMS | 로비방 표시 |
| SET_LOBBY_ROOM | 게임방 정보 로비에 반영 |
| DELETE_LOBBY_ROOM | 게임방 정보 삭제 |
| SET_GAME_ROOM | 게임방 정보 변경 |

### 게임
| Event | Description |
| --- | --- |
| START_GAME | 게임 시작 |
| NEXT_ROUND | 다음 라운드 |
| GAME_END | 게임 종료 |
| SEND_ANSWER | 정답 보내기 |
| RECEIVE_ANSWER | 정답 받기 |
| SKIP | 스킵 |
| ROUND_END | 라운드 종료 |
| SHOW_HINT | 힌트 표시 |

### 대기방&옵션
| Event | Description |
| --- | --- |
| GET_ROOM_PASSWORD | 게임방 비밀번호 가져오기 |
| SET_EXPULSION | 플레이어 강퇴 |
| SET_DELEGATE | 방장 이전 |
| SEARCH_URL | 유튜브 URL 검색 |
| COMPARE_PWD | 비밀번호 비교 |
| SET_PLAYER | 플레이어 상태 변경 |

### 채팅
| Event | Description |
| --- | --- |
| RECEIVE_CHAT | 채팅 메시지 받기 |
| SEND_CHAT | 채팅 메시지 보내기 |