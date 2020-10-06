## Team Rules

### Issue sharing format

#### Title - [Group] 위치 + 제목
+ [Group]
  + **작업 주체 또는 이슈 핸들링** 주체 명시
  + `back`, `front`, `all` 중 선택

+ 이슈 관련/발생 지점 명시
  + eg. **client** / 로그아웃 기능 구현 완료되었습니다.
  + eg. **server** / 로그인 페이지에서 계속 404 오류가 발생합니다.

#### Body(issue template과 동일합니다)

> ### Check List
> - [ ] 우선 순위 매우 높음(해당되는 경우 Urgent 라벨 적용해주세요)
> - [ ] 버그 관련(해당되는 경우 Bug 라벨 적용해주세요)
> - [x] Group, Location, Estimated Time, Consumed Time 라벨 적용
> - [x] 모듈 버전 및 작업 환경 확인
> - [x] 동일 포지션 팀원 공유 여부
> 
> ### Issue
> #### Type: `feature`, `request`, `SR` 중 선택
> 1. feature, SR type일 경우
>   - `in progress(진행 중)`, `complete(완료)`, `add(추가)`, `update(수정)`, `fix(디버깅)`, `correct(오류 수정)`, `delete(삭제)` 중 선택
>   - 기능 및 위치 등 작성
> 2. request type일 경우
>   - 문제 발생 지점
>   - 요청 내용
>   - 희망 데드라인 등 작성
> 
> ### Estimated Time
> - ##### `0.5h` - `1.0h` - `1.5h` - `2.0h` - `2.5h` - `3.0h` - `3.0h + α` 중 선택
>
> #### \- _started at 2020.00.00 00:00_ (실제 작업 시작한 시간 작성)
>
<br/><br/>
### Label categories
+ C: consumed time(C: 00h)
+ E: estimated time(E: 00h)
+ G: group(front, back, all)
+ L: location(client, server, database, github)
+ R: request related(bug - 버그, duplicate - 중복, invalid - 재현 불가, wontfix - 작업 대상 아님)
+ T: type(feature, request, SR)
+ X: others(그 외 미분류 포함)
<br/><br/>
### PR format - [Group] \<Action\> : \<File Name\>
+ Group: `front`, `back`, `all` 중 선택
+ 작업 완료된 경우
  + Action - `complete(완료), add(추가), update(수정), fix(디버깅), correct(오류 수정), delete(삭제)` 중 선택
  + File Name - `'file name(index.js)'`
+ 작업 진행 중일 경우
  + In progress: `'file name'`
<br/><br/>
### Commit message format
+ title:
  + `complete(완료), add(추가), update(수정), fix(디버깅), correct(오류 수정), delete(삭제)` + `'file name'`
  + OR `'file name'` + `in progress(진행 중)`
+ message(not mandatory):
  + `content/component`: description(무엇을 + 이유)
<br/><br/>
### Branch name format
+ `feature` / `component` / 0000(month/date)
+ `issue` / `issue_number` / 0000(month/date)
<br/><br/>
### 변수명
+ Camel Case (eg. clientLogin)
<br/><br/>
### 파일 & 생성자명
+ Pascal Case (eg. ClientSide)
<br/><br/>
### Node & npm Version
+ Node: 12.18.4
+ npm: 6.14.6
<br/><br/>
### lint & prettier
+ recommended & v5.6
<br/><br/>
### Tools
+ Notion
+ Github - including Projects & Wiki
+ Slack
+ Figma
+ dbiagram
+ GitBook
+ Draw.io
<br/><br/>