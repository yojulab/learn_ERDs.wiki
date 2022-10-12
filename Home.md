## ERD 란?
- 구조화된 를 저장하기 위한 데이터 설계도.
- 개체-관계 모델링(Entity-Relationship Modelling, ERM) 프로세스의 산출물을 가리켜 개체-관계 다이어그램(Entity-Relationship Diagram)
- ![DB ERD](https://wiki.accesstomemory.org/images/thumb/e/e6/Atom-ERD-2020-01-24-qa2.6.png/1200px-Atom-ERD-2020-01-24-qa2.6.png)

## ERD 필요성
- 주로 개발은 화면(인터페이스)정의서와 ERD로 개발 협업
- ![화면 정의서](https://blog.kakaocdn.net/dn/b98Mfs/btqImc4EIOM/E7mMbVo4UT6SKWxEghp91K/img.jpg)

## 정규화
- 중복된 속성을 최소화 하고, 종속관계에 있는 속성을 제거하는 과정
- 제 1차 정규형 : 반복 또는 복수 값을 갖는 속성을 제거(반복 그룹 제거)하며 모든 속성은 반드시 하나의 값을 가져야 함. 
- 제 2차 정규형 : 기본 키(Primary Key)에 종속되지 않는 속성을 제거하며 모든 속성은 반드시 기본 키 완전 함수 종속이어야 함. 
- 제 3차 정규형 : 기본 키가 아닌 일반 속성에 종속적인 속성을 제 거하며 기본 키가 아닌 모든 속성 간에는 서로 종속될 수 없음(이행종속성 제거)

### 쉽게 푸는 정규화
- 한 Cell에는 하나의 정보만 있게 하기
- 컬럼(or 대표값 컬럼 조합)에서 중복 없게 하기
- 하나의 열엔 대표값이 있게 하기
- 대표값은 숫자나 문자 합성으로 하기

## 테이블 간 연결
- 크로우즈 풋/크로우즈 핏(Crow's Foot) 노테이션에서는, 엔티티 사이의 관계를 기본적으로 엔티티를 연결하는 선
- 기호들 : "고리"(ring)은 "0", "실선"(dash)은 "1", "까마귀 발"(crow's foot)은 "다수".
- ![표현법](https://velog.velcdn.com/images%2Frimi0108%2Fpost%2Fb3d16724-1b88-4a4a-aa52-55c9c68914c6%2Fimage.png)
### 일반 연결
- 적용 업무 : 일반(정규화) 상황
- ![ERD](https://upload.wikimedia.org/wikipedia/commons/thumb/9/91/ERD-artist-performs-song.svg/370px-ERD-artist-performs-song.svg.png)

### 자기 참조 연결(Recursive Relationships)
- 적용 업무 : [조직도](https://www.klac.or.kr/images/organization_img_202202.jpg), [BOM(Bill of Material, 자재명세서)](https://mecaluxcom.cdnwm.com/blog/img/bom-bill-of-materials-bicycle.1.0.jpg), 다중 게시판, 메뉴(대/중/소) 등
- ![ERD](https://bookshelf.erwin.com/bookshelf/public_html/2021R1/Content/Resources/Images/3769.gif)

### 연결 없음
- 적용 업무 : 공통 코드
- ![](https://t1.daumcdn.net/cfile/tistory/2419B348520CD69330)
- [적용 이전](https://t1.daumcdn.net/cfile/tistory/24311034520CD86E2F) -> [적용 이후](https://t1.daumcdn.net/cfile/tistory/210C1B33520CDA3A08)

## 작성 툴
- refer : https://ko.wikipedia.org/wiki/%EA%B0%9C%EC%B2%B4-%EA%B4%80%EA%B3%84_%EB%AA%A8%EB%8D%B8
- [VSCode - vuerd](https://github.com/yojulab/learn_tools/wiki/Integrated-Development-Environment#erd-vuerd)