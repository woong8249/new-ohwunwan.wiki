

# 1️⃣ Schedule

|시간|일정 내용|
|:-:|:-:|
|13:00 ~ 13:30|미팅|
|13:30 ~ 18:00|작업|
|18:00 ~ 19:30|식사|
|19:00 ~ 20:00|미팅|
|20:00 ~ 00:00|작업|

<br>

# 2️⃣ Code Convention
### 1) Front End

<br>

### 2) Back End

<br>

# 3️⃣ Module version
### 1) npm(v8.15.0)
### 2)node(v16.17.0)

<br>

# 4️⃣ Git
## 1.Commit
### 1) commit type
|Commit Type|Description|
|:-:|:-:|
|FEAT|새로운 기능 추가 관련작업|
|FIX|버그를 고친 경우|
|DOCS|문서를 수정한 경우|
|STYLE|코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우|
|REFACTOR|프로덕션 코드 리팩토링|
|CHORE|빌드 테스트 업데이트, 패키지 매니저를 설정하는 경우(프로덕션 코드 변경 X)|

### 2) commit message type
|단어|내용|
|:-:|:-|
|Add|코드나 테스트, 예제, 문서 등의 추가|
|Fix|올바르지 않은 동작을 수정|
|Update|개정이나 버전 업데이트, FIX와는 달리 UPDATE는 잘못된 것을 바로잡는 것이 아님|
|Set|변수 값을 변경하는 등의 작은 수정|
|Move|코드의 이동|
|Rename|이름 변경|  
|Remove|코드의 삭제|


### 3) commit message 
- [] 를통해 Commit Type을 지정해줍니다
- 한 줄만 작성해도 된다면 제목으로만 커밋을 작성한다.
- 제목을 50글자 이내로 제한합니다.
- 제목의 첫 글자는 대문자로 작성합니다.
- 제목의 끝에는 마침표를 넣지 않습니다.

### 4) example
 [FEAT] Add mypage Component <br>
 [DOCS] Update README.md<br>
 [CHORE] Add node express<br>
 [FIX] Remove unused components<br>
<br>



## 2. Branch
### 1) branch name
종류 | 브랜치 용도
-- | --
main | 제품으로 출시될 수 있는 브랜치
dev | 다음 출시 버전을 개발하는 브랜치
feature | 기능을 개발하는 브랜치
release | 이번 출시 버전을 준비하는 브랜치
hotfix | 출시 버전에서 발생한 버그를 수정 하는 브랜치
<br>


## 3. Flow

<img width="670" alt="스크린샷 2022-11-28 20 33 03" src="https://user-images.githubusercontent.com/77775371/204267721-19501ac2-8ead-4cf2-913b-a68993bda8a7.png">

[refer](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)





