## Indentation
 - frontend indent: 2
 - backend indent: 4

## Naming
 - Class: 대문자로 시작, camel case
 - Class file name: 대문자로 시작, camel case
 - React Components, Containers, Store: 대문자로 시작, camel case
 - other files: 소문자로 시작, camel case 
 - Functions: 소문자로 시작, camel case 
 - Constants: 전부 대문자, 언더바(_)로 구분
 - Variables
   - Javascript: 소문자로 시작, camel case(e.g. const camelCase)
   - Python: 소문자로 시작, snake case(e.g. snake_case)

## React
- Functional Component, Hooks 사용
- Redux 활용시 store state(useSelector), action dispatch(useDispatch) 사용

## JSX
- id selector는 모두 소문자로 작성 하이폰(-)으로 구분
- class selector는 아래 BEM 방식 참고
- child element 없는 JSX component 콜할 때는 self-closing tag를 활용(e.g. `<TodoList />`)

## CSS
- BEM 방식 사용(https://nykim.work/15)
- SCSS 사용(https://sass-lang.com/guide)

## Comment
1. 클래스 위에 헤더 코멘트 달아야 합니다.
2. 본인이 볼 목적으로 todo를 적을 때만 코드 옆에 적습니다.   
`class Article { // TODO:`

3. 나머지 경우에는 코드 위에 적습니다.   
/* 주석 */  
function() => { 이렇게 }



