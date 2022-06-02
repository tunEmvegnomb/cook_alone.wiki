<html>
<body>
<!--StartFragment--><h1>⭐Django 웹 프로젝트 아이디어</h1>
<h2><code>먼저! 추천 시스템에 사용될 데이터를 찾아 놓고 프로젝트를 결정하자!</code></h2>
<h3>기존 웹 VER.2(유력)</h3>
<ul>
<li>1인가구 레시피 사이트 프론트엔드 소스를 뜯어와서 리뷰하고, 플라스크 → 장고 변환!</li>
<li>프론트엔드에 쏟을 시간을 최대한으로 줄일 수 있다!</li>
<li>기존에 작업한 미완의 프로젝트를 완성하는 것은 의미가 크다!</li>
</ul>
<h3>범죄자 신상공개 웹 : 그출알</h3>
<ul>
<li>그놈의 출소일이 알고 싶다</li>
</ul>
<h3>거북이반 커뮤니티 : 거뮤니티(유력)</h3>
<ul>
<li>로그인, 회원가입 부터 질문게시판 잡담게시판 등의 POST CRUD</li>
<li>유저 레벨 : 꼬부기부터 거북왕까지</li>
<li>추천시스템?</li>
<li>거북이 유저가 문제를 리포팅하면 같이 풀기(꼬부기 물대포 발사!)</li>
<li>못풀면 이상해씨 이모티콘을 붙여서 강조!</li>
<li>진짜 서비스가 된다면 캠퍼 전체가 컨트리뷰터?</li>
<li>실제 피드백을 받고 사용하는 실질적인 사이트로 좋은 포폴이 될것</li>
<li>거북이반의 스택오버플로우가 되자!</li>
<li></li>
</ul>
<p>거뮤니티</p>
<ul>
<li>시작할때 관심있는 IDE 선택</li>
<li>관심있는 언어 선택</li>
<li>태그기능을 이용해 맞춤형 글 보여주기</li>
<li></li>
</ul>
<p><a href="https://www.kaggle.com/datasets/stackoverflow/pythonquestions">Python Questions from Stack Overflow</a></p>
<h3>실시간 회의 웹</h3>
<ul>
<li>실시간으로 여러개의 회의방을 제어하기(게더)</li>
<li>회의록을 만들어 PDF로 다운로드</li>
<li>IRC 실시간 채팅을 활용한 웹</li>
<li>추가기능으로 음성녹음, 음성인식 모델(너무 어렵지만!)</li>
</ul>
<h3>부트캠프 추천 웹</h3>
<ul>
<li>개발공부 추천 사이트</li>
<li>다양한 의견과 피드백이 있는 커뮤니티</li>
</ul>
<hr>
<h1>📌  프로젝트 :  혼자서도 잘해요리</h1>
<hr>
<p><strong>녹음 : 김태인</strong></p>
<h2>목적</h2>
<ul>
<li>Django를 사용한 회원기능, CRUD 기능구현</li>
<li>가지고있는 리소스를 활용하여 기획 및 사용 개발스택으로 변형하기</li>
<li>만개의 레시피 클론코딩</li>
<li>레시피 추천 서비스 구현하기</li>
</ul>
<h2>ver.1.0.(2일차~8일차)</h2>
<h3>🧙  레이아웃</h3>
<ol>
<li>회원가입 페이지</li>
<li>로그인 페이지</li>
<li>리스트 페이지 + 메인 페이지</li>
<li>업로드 페이지</li>
<li>디테일 페이지</li>
</ol>
<h3>🌈  플로우</h3>
<ol>
<li>처음에 리스트페이지 진입할 때 로그인을 받지 않음</li>
<li>업로드, 댓글, 좋아요를 누르는 기능을 작동 시킬때 로그인을 받음</li>
<li>리스트페이지에서 특정 레시피 이미지를 클릭해 디테일페이지로 이동(id값을 받아서 이동/&lt;id&gt;)</li>
<li>디테일페이지에서 댓글 기능 구현</li>
<li>리스트페이지에서 검색기능 구현</li>
</ol>
<h3>📜  ERD</h3>


유저정보 | 자료형
-- | --
PK | Object
user_id | Charfield
user_pw | Charfield


<!--EndFragment-->
</body>
</html># ⭐Django 웹 프로젝트 아이디어

## `먼저! 추천 시스템에 사용될 데이터를 찾아 놓고 프로젝트를 결정하자!`

### 기존 웹 VER.2(유력)

- 1인가구 레시피 사이트 프론트엔드 소스를 뜯어와서 리뷰하고, 플라스크 → 장고 변환!
- 프론트엔드에 쏟을 시간을 최대한으로 줄일 수 있다!
- 기존에 작업한 미완의 프로젝트를 완성하는 것은 의미가 크다!

### 범죄자 신상공개 웹 : 그출알

- 그놈의 출소일이 알고 싶다

### 거북이반 커뮤니티 : 거뮤니티(유력)

- 로그인, 회원가입 부터 질문게시판 잡담게시판 등의 POST CRUD
- 유저 레벨 : 꼬부기부터 거북왕까지
- 추천시스템?
- 거북이 유저가 문제를 리포팅하면 같이 풀기(꼬부기 물대포 발사!)
- 못풀면 이상해씨 이모티콘을 붙여서 강조!
- 진짜 서비스가 된다면 캠퍼 전체가 컨트리뷰터?
- 실제 피드백을 받고 사용하는 실질적인 사이트로 좋은 포폴이 될것
- 거북이반의 스택오버플로우가 되자!
- 

거뮤니티

- 시작할때 관심있는 IDE 선택
- 관심있는 언어 선택
- 태그기능을 이용해 맞춤형 글 보여주기
- 

[[Python Questions from Stack Overflow](https://www.kaggle.com/datasets/stackoverflow/pythonquestions)](https://www.kaggle.com/datasets/stackoverflow/pythonquestions)

### 실시간 회의 웹

- 실시간으로 여러개의 회의방을 제어하기(게더)
- 회의록을 만들어 PDF로 다운로드
- IRC 실시간 채팅을 활용한 웹
- 추가기능으로 음성녹음, 음성인식 모델(너무 어렵지만!)

### 부트캠프 추천 웹

- 개발공부 추천 사이트
- 다양한 의견과 피드백이 있는 커뮤니티

---

# 📌  프로젝트 :  혼자서도 잘해요리

---

**녹음 : 김태인**

## 목적

- Django를 사용한 회원기능, CRUD 기능구현
- 가지고있는 리소스를 활용하여 기획 및 사용 개발스택으로 변형하기
- 만개의 레시피 클론코딩
- 레시피 추천 서비스 구현하기

## ver.1.0.(2일차~8일차)

### 🧙  레이아웃

1. 회원가입 페이지
2. 로그인 페이지
3. 리스트 페이지 + 메인 페이지
4. 업로드 페이지
5. 디테일 페이지

### 🌈  플로우

1. 처음에 리스트페이지 진입할 때 로그인을 받지 않음
2. 업로드, 댓글, 좋아요를 누르는 기능을 작동 시킬때 로그인을 받음
3. 리스트페이지에서 특정 레시피 이미지를 클릭해 디테일페이지로 이동(id값을 받아서 이동/<id>)
4. 디테일페이지에서 댓글 기능 구현
5. 리스트페이지에서 검색기능 구현

### 📜  ERD

| 유저정보 | 자료형 |
| --- | --- |
| PK | Object |
| user_id | Charfield |
| user_pw | Charfield |

| 레시피 | 자료형 |
| --- | --- |
| PK | Object |
| recipe_form | FormField |
| recipe_author(FK-user) | Object |
| created_at | Datefield |
| updated_at | Datefield |

| 좋아요 | 자료형 |
| --- | --- |
| PK | Object |
| like_me(FK-user) | Object |
| like_recipe(FK-recipe) | Object |
| created_at | Datefield |
| updated_at | Datefield |

| 댓글 | 자료형 |
| --- | --- |
| PK | Object |
| comment_me(FK-user) | Object |
| comment_recipe(FK-recipe) | Object |
| comment_content | Charfield |
| created_at | Datefield |
| upadted_at | Datefield |