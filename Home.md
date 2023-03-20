20's 주식떡상

***

파일 정리 <br>
# 프론트
* 김재윤
> client(react)측 폴더

stock-app폴더 : create react-app으로 만들어진 폴더

public폴더 : react이미지 파일들 저장되는 폴더

src폴더<br>
-> App.js : npm start하면 랜더링 되는 파일(main파일)<br>
-> index.js : root가 생성되는 파일<br>
-> random.js : 차트 랜덤값 생성하는 기능 모듈화 파일<br>
-> stockChart : 주식 차트 컴포넌트 파일<br>
<br>
.env : react환경변수 파일
* 배영혜
> 
* 정혜린
> 
> stock>react>src>Component>**JoinComponent.js** : 회원가입 항목 틀 컴포넌트 + 마이페이지 수정 항목 틀 컴포넌트<br>
> stock>react>src>Component>**LogoCP.js**: 페이지 좌측 상단 로고<br>
> stock>react>src>Join>**Join.js** : 회원가입 페이지<br>
> stock>react>src>Login after>**StartPopup.js** : 게임 시작 페이지에서 환생/현생 선택 팝업창<br>
> stock>react>src>Login after>**Start.js** : 차트보이는 게임 시작 페이지<br>
> stock>react>src>Mypage>**ImageCP.js**: 마이페이지 프로필 선택 이미지 컴포넌트<br>
> stock>react>src>Mypage>**Drop.js** : 탈퇴 팝업창<br>
> stock>react>src>Mypage>**Mypage.js** : 마이페이지<br>
> stock>react>src>Mypage>**ProfileImage.js** : 사용자 프로필 이미지 컴포넌트<br>
> stock>react>src>Mypage>**ProfilePopup.js** : 사용자 프로필 누르면 프로필 이미지 변경할 수 있는 팝업<br>

# 백엔드
* 김재윤
> server(node)측 폴더

config폴더<br>
-> config.js : 데이터베이스연결 자동화 기능<br>
<br>
contoroller폴더<br>
-> userContoroller.js : local로그인 기능 모듈화, 마이페이지 기능 모듈화<br>
<br>
model폴더<br>
-> index.js : Sequelize모델 기본 설정<br>
-> User.js : DB에 저장될 회원들 정보의 조건을 정의함<br>
<br>
passport폴더<br>
-> inedx.js : passport전략들의 중간 매개체 역할<br>
-> 나머지 Stragegy.js : 각 소셜로그인들 로그인 전략 기능(local은 우리 사이트 로그인 전략)<br>
<br>
routes폴더<br>
-> auth.js : 아이디 닉네임 중복검사 라우터, 회원가입 라우터, 그리고 local+소셜로그인들 라우터, 로그아웃 라우터<br>
-> index.js : node서버에서 /(기본)으로 요청하면 라우터 처리하는 파일<br>
-> middleware.js : 로그인이 되어있는지 확인하는 기능 모듈화<br>
<br>
.env : node환경변수 파일

app.js : node 서버가 돌아가면 이 파일이 제일 먼저 돌아간다 서버측의 메인 파일, 서버의 여러가지 설정들이 모여있음
* 이유정
> 