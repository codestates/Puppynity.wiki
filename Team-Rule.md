## ✅ General 

### Communication Guide

- 의견을 제시할 때 두괄식으로 설명하기
- 명령조('-하세요','-해요')는 지양하고, '혹시', '괜찮을까요?', '어떨까요?' 와 같은 쿠션어 사용하기
- 조정이 필요할 경우 모든 구성원의 합의하에 결정하기
- 의견이 반반으로 갈릴 경우 중요도, 태스크 카드 일정을 고려하여 우선순위 정하기  
 ( 너무 시간이 오래 걸릴경우 팀장이 의견 종합하여 결정하기 )
- 서로 감정이 상하거나 서운한 부분은 담아두지 않고 즉시 이야기 하기

### Issue Sharing Guide

- 맡은 task에 대해 ```1시간``` 동안 고민, 구글링 해도 안되면 같은 Position 팀원에게 공유하기
- ```1시간``` 동안 같은 Position 팀원과 공유해서 안되면 팀원 전체에게 공유해 문제 해결하기


### Daily schedule

* '50분 작업,10분 휴식'을 원칙으로, 상황에 따라 유동적으로 휴식

|시간|일정 내용|	세부|
|:--:|:--:|:--:|
|09:00	|standup	|전 날 추가 작업한 부분, 그 날 할 일 공유|
|09:30	|develop	|오전 작업|
|12:00	|lunch	|
|13:00	|meeting	|오전 이슈, 팔로업(선택 사항)|
|13:30	|develop	|오후 작업|
|17:00	|devlog	|PR 검토 후 merge, 각자 issue card 작성 |
|17:00	|code review|devlog 기반 공유|
|18:00|	dinner	|
|20:30	|develop|[월, 화, 목] 20:30 ~ 22:30 야간 협업|  

### Issue Template

- Issue 제목
```
[TASK] 이슈 내용 요약
```

- Issue 내용 
  - Group
    - `client`, `server` 중 명시 
  - Type
    - `feature`: 기능 추가 
    - `bug`: 버그 수정 
    - `delete`: 기능 삭제
  - Detail 
    - 작업 내용 요약 기재 
  - TODO
    - 진행할 작업 기능 단위로 나열 
  - 예상 소요 시간
    - `3H`, `3.5H` 시간 단위로 기재
- Label
  - 예상 소요 시간: `E: 1h`
  - 그룹: `client`, `server`
  - 긴급도: `High`, `Middle`, `Low`

## ✅ Git

### Git Rule
- .gitignore에 node_modules, .env, package-lock.json 기재하기
  - https 적용시 인증서도 목록에 추가
- feature에서 분기되는 브랜치의 경우 feature/<기능|컴포넌트> 형식으로 작성하기
- dev에서 feature 생성 후 feature에서 작업하기
- 오전 미팅, 오후 코드 리뷰할 때, 작업 내용 공유하고 merge 진행
- [upstream] dev에 merge할 때, Pull Request 하기 (직접 push X)
- merge 후, 로컬과 원격에 있는 feature 브랜치 삭제하기


### Git Workflow

#### Leader
1. 초기 레포지토리를 받아 local에 클론하기
2. master 브랜치에서 초기 세팅하기
3. 그대로 dev 브랜치 생성하기
4. 초기 레포지토리의 dev에 푸시 후 master 브랜치에 merge하기

#### Member
1. fork 후 로컬에 clone하기
2. 로컬에서 dev 브랜치를 기반으로 feature 브랜치 생성하기
3. feature 브랜치에서 완성되면 [origin]에 해당 브랜치 푸시하기
4. P/R을 upstream dev 브랜치로 요청하기
5. (업데이트가 있을 때) [upstream]dev -> [local]dev pull하여 최신 정보 동기화하기

### Commit

#### 올바른 커밋 메세지 작성 예
```js
[ADD] client main page  // Front-end 커밋 예시
```
```js
[ADD] server login auth  // Back-end 커밋 예시
```

#### Commit Message Rule
- [Commit Type] + <client> or <server> + <작업 내용> 순서로 작성하기
- Commit Type 제외한 나머지 부분은 명사 사용하기(동명사, 관사 사용하지 말기)
- 줄 바꿈을 통해서 제목과 본문을 구분하기

#### Commit Type 

|Type	|Description	|
|:--:|:--:|
|FIX	|올바르지 않은 동작을 수정	|
|ADD	|코드나 테스트, 예제, 문서 등의 추가	|
|REMOVE	|코드의 삭제|	
|USE	|특별히 무언가를 사용해 구현	|
|REFACTOR	|코드 리팩터링	|	
|IMPROVE	|호환성, 테스트 커버리지, 성능, 검증 기능, 접근성 등 향상	|
|REVISE	|문서의 개정	|
|RENAME	|폴더, 파일, 함수, 변수 이름 변경|

### Pull Request
- 작업중, 리뷰 가능 여부 명시 
    - 제목 맨 앞에 아직 코드를 작성 중일 때에는 `[WiP]` 표기 (Work in Progress)

- PR 제목 예시
  ```
  [Client] / #88 / edit: readme
  ```
- PR 본문 예시 
```
### PR 타입(하나 이상의 PR 타입을 선택해주세요)
-[ ] 기능 추가
-[ ] 기능 삭제
-[ ] 버그 수정
-[ ] 의존성, 환경 변수, 빌드 관련 코드 업데이트

### 반영 브랜치
ex) feat/login -> dev

### 변경 사항
ex) 로그인 시, 구글 소셜 로그인 기능을 추가했습니다.

### 테스트 결과
ex) 베이스 브랜치에 포함되기 위한 코드는 모두 정상적으로 동작해야 합니다.  
결과물에 대한 스크린샷, GIF, 혹은 라이브 데모가 가능하도록 샘플API를 첨부할 수도 있습니다.
```

## ✅ Stack Version

- npm (8.5.0)
- node (16.14.2)
- Front-end
  - React (17.x.x)
    - typescript (4.6.3)
    - react-router-dom (6.x.x)
    - styled-components (5.3.5)
    - redux (4.2.0)
    - axios (0.26.1)


- Back-end
    - typescript (4.6.3)
    - bcrypt (5.0.1)
    - cookie-parser (1.4.6)
    - cors (2.8.5)
    - dotenv (16.0.0)
    - express (4.17.3)
    - helmet (5.0.2)
    - jsonwebtoken (8.5.1)
    - morgan (1.10.0)
    - multer (1.4.4)
    - mysql2 (2.3.3)
    - sequelize (6.18.0)
    - sequelize-cli (6.4.1)
    - nodemon (2.0.15)
    - cheerio (1.0.0-rc.10
    - express-generator (4.16.1)
    - body-parser (1.20.0)


## ✅ Code Style

### Prettier format
```js
{
  "singleQuote": true,
  "semi": true,
  "useTabs": false,
  "tabWidth": 2,
  "trailingComma": "all",
  "printWidth": 120,
  "arrowParens": "always",
  "endOfLine": "auto"
}
```

