## 코드 컨벤션

#### 문장이 종료될 때 세미콜론을 붙인다.
```javascript
const [value, setValue] = useState('');
```
#### 들여쓰기는 공백 2칸으로 한다.
```javascript
function foo(){
  console.log('test');
}
```
#### 주석은 설명하련느 구문에 맞춰 들여쓰기한다.
```javascript
// Good
function someFunction() {
  ...
  // statement에 관한 주석
  statements
}
```
#### 연산자 사이에는 공백을 추가해 가독성을 높인다.
```javascript
a+b+c+d // bad
a + b + c + d // good
```
#### 콤마 다음에 값이 올 경우 공백을 추가하여 가독성을 높인다.
```javascript
var arr = [1,2,3,4]; //bad
var arr = [1, 2, 3, 4]; //good
```

## 커밋 컨벤션
- 커밋 유형은 영어 소문자로 작성한다.

    | 커밋 유형 | 의미 |
    | --- | --- |
    | feat | 새로운 기능 추가 |
    | fix | 버그 수정 |
    | docs | 문서 수정 |
    | style | 코드 formatting, 세미콜론 누락, 코드 자체의 변경이 없는 경우 |
    | refactor | 코드 리팩토링 |
    | test | 테스트 코드, 리팩토링 테스트 코드 추가 |
    | chore | 패키지 매니저 수정, 그 외 기타 수정 ex) .gitignore |
    | design | CSS 등 사용자 UI 디자인 변경 |
    | comment | 필요한 주석 추가 및 변경 |
    | rename | 파일 또는 폴더 명을 수정하거나 옮기는 작업만인 경우 |
    | remove | 파일을 삭제하는 작업만 수행한 경우 |
    | !BREAKING CHANGE | 커다란 API 변경의 경우 |
    | !HOTFIX | 급하게 치명적인 버그를 고쳐야 하는 경우 |
    | setting | 기본 세팅 변경의 경우 |
    
- 깃모지를 이용하여 의미를 추가한다.
ex) 🎉, 🐛, 🔥 ...

- 커밋 메시지는 한글로 작성하여 내용 전달을 쉽게한다.
- 본문에는 변경 내용과 이유를 설명한다.
- 제목의 끝에는 .을 붙이지 않는다.
- 본문에 여러 항목이 있다면, 글머리 기호를 통해 가독성을 높인다.
```
- 변경 내용1
- 변경 내용2
```

## 깃 브랜치 관리
깃 브랜치는 다음과 같이 추가하고 사용한다.
```shell
# 개발 브랜치 fe-dev
git checkout fe-dev

# 작업 브랜치
git branch fe-feat/home
git checkout fe-feat/home

# push할 때
git push origin fe-feat/home # 이후 fe-dev에 pr을 보낸다.

# pr 시 충돌 발생
git checkout fe-dev
git pull origin fe-dev
git checkkout fe-feat/home
git merge fe-dev # 이후 로컬에서 충돌 해결
git push origin fe-feat/home
```

## 폴더 구조
```shell
src
 ┣ app
 ┣ components
 ┃ ┣ ui
 ┃ ┗ Components.tsx
 ┣ data
 ┣ features
 ┣ hooks
 ┃ ┗ customHooks.ts
 ┣ layouts
 ┃ ┣ Aside
 ┃ ┣ Footer
 ┃ ┣ Header
 ┃ ┣ Main
 ┃ ┗ Nav
 ┣ pages
 ┃ ┣ 404
 ┃ ┣ Ask
 ┃ ┣ Login
 ┃ ┣ Main
 ┃ ┣ Register
 ┃ ┗ Template
 ┣ styles
 ┣ App.tsx
 ┗ index.tsx
```