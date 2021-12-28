[DB 설계 노션 페이지](https://teal-grill-819.notion.site/DB-ba95757a022043e4a10dff1015fee63e)

# 비즈니스 로직 데이터 HIGHLIGHT

[시나리오](https://www.notion.so/6e05f35246b242b9968d83a6c2657133) 기반으로 필요한 테이블✅, 데이터 📌으로 highlight

- 사용자✅ 아이디(name), 비밀번호로 OAUTH 로그인
- 사용자✅ profileImage📌와 name📌이 우측 상단에 표시
- 캘린더 뷰 띠지에 각 이벤트✅ title📌 표시, hover 했을 때 title📌, beginAt📌, location📌 표시
- 이벤트✅ 생성 시 이벤트 양식에 title📌, personInCharge📌, beginAt📌, endAt📌, location📌, category📌, topic📌, details📌 기입, 기입된 데이터 기반 홍보글 생성
- 등록한✅ 이벤트 정보 확인 시 category📌, title📌, beginAt📌, 소요시간, location📌, personInCharge📌, topic📌, details📌 표시
- 내가 생성한 이벤트✅ 페이지에서 title📌, beginAt📌, endAt📌, location📌, category📌 표시

# ERD

![우리42벤트 ERD screenshot](https://teal-grill-819.notion.site/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F74114a39-c314-48f5-aa19-b06bba7354ed%2FScreen_Shot_2021-12-28_at_10.24.57_AM.png?table=block&id=08cc96a2-3416-44f4-bc7e-c2bce9ec3fa4&spaceId=88c6cab1-76dd-4c3b-99b8-beec6fbf21c2&width=1440&userId=&cache=v2)

[our42vent ERD Cloud](https://www.erdcloud.com/d/BByZMGEyvQX4SNfJ3)

# Table 해설

## event

| FIELD | TYPE | NULL/NOT NULL | COMMENT |
| --- | --- | --- | --- |
| id (PK) | `INT` | NOT NULL | auto increment, 해당 이벤트 고유 ID |
| creator | `INT` | NOT NULL | 이벤트 생성 시 이벤트 생성자 고유 id 받아와 저장 |
| title | `VARCHAR(256)` | NOT NULL | 제목<br />256 ascii /  64 characters (utf8 max bytes) |
| personInCharge | `VARCHAR(64)` | NULL | 발표자/담당자<br />64 ascii / 16 characters (utf8 max bytes)<br />인트라 ID 뿐 아니라 한글 이름 + job title 들어올 수 있기 때문에 넉넉하게 64 bytes |
| beginAt | `DATETIME` | NOT NULL | 시작 시간 |
| endAt | `DATETIME` | NOT NULL | 종료 시간 |
| location | `VARCHAR(256)` | NOT NULL | 장소<br />256 ascii /  64 characters (utf8 max bytes)<br />대한민국에서 가장 긴 주소:<br />부산광역시 강서구 녹산산단382로14번가길 10~29번지(송정동) (78 bytes)<br />넉넉하게 256 bytes |
| category | `ENUM` | NOT NULL | 카테고리<br />특정 카테고리 enum value로 식별 |
| topic | `VARCHAR(512)` | NOT NULL | 주제<br />512 ascii /  128 characters (utf8 max bytes) |
| details | `VARCHAR(4096)` | NULL | 상세 설명<br />4096 ascii /  1024 characters (utf8 max bytes)<br />꽤 긴 42swin 홍보글 (2078 byte) |
| createdAt | `DATETIME` | NOT NULL | 생성 시간 |
| modifiedAt | `DATETIME` | NOT NULL | 수정 시간<br />생성 시 생성 시간으로 초기화, 이후 생성자가 수정하면 업데이트 |

## user

| FIELD | TYPE | NULL/NOT NULL | COMMENT |
| --- | --- | --- | --- |
| id (PK) | `INT` | NOT NULL | auto increment, 해당 사용자 고유 ID |
| name | `VARCHAR(64)` | NOT NULL | 인트라 ID (e.g. ghan, yongjule)<br />64 ascii / 16 characters (utf8 max bytes) |
| profileImage | `VARCHAR(256)` | NOT NULL | 인트라 프로필 사진 링크<br />256 ascii / 64 characters (utf8 max bytes)<br />”https://cdn.intra.42.fr/users/[이미지_파일명]” |
| createdAt | `DATETIME` | NOT NULL | 첫 로그인 시간 |
| updatedAt | `DATETIME` | NOT NULL | 수정 시간<br />첫 로그인 시 첫 로그인 시간으로 초기화, user data 변경 시 업데이트 |

## myEvent

| FIELD | TYPE | NULL/NOT NULL | COMMENT |
| --- | --- | --- | --- |
| id (PK) | `INT` | NOT NULL | auto increment, myEvent로 등록된 event-user 관계 고유 ID |
| eventID | `INT` | NOT NULL | myEvent 등록 시 이벤트 고유 id 받아와 저장 |
| userID | `INT` | NOT NULL | myEvent 등록 시 사용자 고유 Id 받아와 저장 |
| notification | `INT` | NULL | 알림<br />NULL: 알림 없음<br />15: 15분 전 알림 <br />30: 30분 전 알림<br />60: 60분 전 알림 |
