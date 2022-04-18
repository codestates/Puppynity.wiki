[팀원 사진]

Haeun
Role: Team Member
Position: BE(Back-End)
Stack: Nodejs, Bcrypt, Cheerio, Express, Mongoose, MongoDB, MongoDB Atlas, Node-schedule, Redis, Passport
👩‍💻 Contribution
(토글)
Common
API 문서 작성
BackEnd & 전체 SR 정리
BackEnd 기능 Flowchart 작성
팀 발표 Script 작성
Server
Setting
전체 Controllers & Routers 설치
로컬, 배포 서버와 DB 연결
Admin
전체 승인 기고글 조회 (및 관련 함수 구현)
관리자 권한 생성 (Passport)
Admin config 생성
관리자 권한 확인 함수 생성
관리자 토큰 유효성 검사 함수 생성
Admin 용 Local, JWT Strategy 구현
모든 관리자 기능에 대한 권한 검사
관리자 로그인 기능 구현 (관리자 권한 확인 후 토큰 발급)
관리자 로그아웃 기능 구현 (토큰 삭제)
유저의 기고글 요청사항 (게시, 수정, 삭제) 승인/삭제 기능 구현
기고글 Status Code 확인 후 승인 또는 삭제 여부에 맞춰 변환
유저가 수정 요청한 기고글 내용 확인하는 개별 기고글 view 기능 구현
Cache
Redis 인스턴스 생성 및 서버 연결
Caching 설계도 작성
메모리 policy 설정
캐시 유효시간 12시간 / 24시간 설정
Articles Cache
캐싱을 위한 최근 2주 기사 데이터 조회 함수 구현
기존 캐시 삭제 이후 신규 캐시 등록 함수 구현
전체 기사 캐시 존재 여부 함수 구현
개별 기사 캐시 존재 여부 함수 구현
개별 기사 캐시 조회수 업데이트 함수 구현
Contributions Cache
캐싱을 위한 전체 승인 기고글 조회 함수 구현
기존 캐시 삭제 이후 신규 캐시 등록 함수 구현
전체 기고글 캐시 존재 여부 함수 구현
개별 기고글 캐시 존재 여부 함수 구현
개별 기고글 캐시 등록 함수 구현
개별 기고글 캐시 조회수 업데이트 함수 구현
Contributions
기고글 상태에 따른 status code 구상
새로운 기고글 게시 요청 구현
등록한 기고글 삭제 요청 구현
등록한 기고글 수정 요청 구현
유저가 본인의 기고글 수정 내역 확인하는 개별 View 기능 구현
Crawler
크롤링 대상 사이트 (3개) 조사 및 robost.txt 확인
크롤링 키워드 (10개) 구상
3개 IT 매체의 기사 수집 크롤러 구현
보안뉴스
It World
Coding World News
최근 24시간 이내 기사 수집 크롤링 함수 구현
최근 48시간 이내 기사 수집 크롤링 함수 구현
Node-schedule 를 활용한 기사 크롤링 자동화 (월-토 오전 6시)
Email
구독자 이메일 와이어프레임 제작
Node-schedule 를 활용한 이메일 발송 자동화 (월-토 오전 7시)
Magazine
전체 기사와 승인된 기고글 일부 (6개) 조회 기능 구현
전체 승인된 기고글 조회 기능 구현
개별 기사 View 기능 구현
클릭 발생 시마다 조회수 +1
개별 기고글 View 기능 구현
관리자, 이용자 권한 차등 부여하는 미들웨어 구현
관리자 권한 부여되었을 때는 조회수 증가 x
일반 이용자일 때는 조회수 +1
MyPage
회원가입한 사용자의 정보 및 등록한 기고글 전체 조회 기능 구현
정보 수정 요청 시 유저 정보 변경 기능 구현
비밀번호 해시값 비교 검사 및 해싱
구독 정보 변경
성별, 직무, 사용 언어 변경
닉네임 변경 (중복 여부 check)
Unsubscribe
이미 구독한 회원의 구독해지 기능 구현
구독 해지하기 클라이언트 컴포넌트 추가
Users
passport 객체, 토큰 payload 설정 (user id, email, subscription 데이터 포함)
회원탈퇴 시 등록된 기고자명 'anonymous' 로 변경
Visual
통계 데이터 캐싱 여부 확인하는 미들웨어 구현
그래프 x/y 축 수정
Articles 통계
전체 기간 기사 조회수 TOP 5
당일 수집된 기사 키워드 TOP 5
최근 한 달 수집된 기사 키워드 TOP 5
전체 기간 기사 키워드 TOP 5
Users 통계
회원가입한 유저 성별 집계
회원가입한 유저 세대별 집계
회원가입한 유저별/성별 분포도
회원가입한 유저 직무 TOP 5
회원가입한 유저 사용 프로그래밍 언어 TOP 5
DB
MongoDB Atlas 설치 및 연결 : 배포용, 개발용
DB Schema 설계 : 9개 Collections
DB Models 생성 : 8개 Models
DB Options 정리 : 7개 세부 Field
DB Seed Data 생성 및 추가 :
Admin 1 개
Articles 120 개
Contributions 15 개
Newsletter 3 개
Subscribers 4 개
Users 64 개
ExpiresIn 설정
모든 기사 6개월 이후 자동 삭제 설정
삭제된 기고글 한 달 이후 자동 삭제 설정