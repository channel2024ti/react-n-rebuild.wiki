- JSX는 자바스크립트 확장 문법이다.
- [[Babel](https://github.com/channel2024ti/react-n-rebuild/wiki/babe)](babe)을 통해 자바스크립트로 변환된다.
- 리액트의 UI 코드 모습을 HTML 처럼 표현하여 UI 코드의 가독성을 높인다.

```html
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

<script type="text/babel">//위 라이브러리가 type="text/babel"인 스크립트 안의 코드 변환

  const element = <h1>hello world </h1>; //element 상수에 할당된 JSX
  ReactDOM.render(element, document.querySelector("#app")); 
  //해당 element를 ReactDOM.render에 전달시 가상돔 생성, #app 엘리먼트에 붙여 렌더링
  
</script>
```
```

name 이라는 변수를 선언한 후 중괄호로 감싸 JSX 안에 사용

```jsx
const name = '홍길동';
const element = <h1>안녕하세요, {name}님</h1>;
```

JavaScript 함수 호출의 결과인 formatName(user)을 <h1> 엘리먼트에 포함

```jsx
function formatName(user) {
  return user.firstName + ' ' + user.lastName;
}

const user = {
  firstName: '홍',
  lastName: '길동'
};

const element = (
  <h1>
    안녕하세요, {formatName(user)}님!
  </h1>
);
```

컴파일이 끝나면, JSX 표현식이 정규 JavaScript 함수 호출이 되고 JavaScript 객체로 인식.

즉, JSX를 if 구문 및 for loop 안에 사용하고, 변수에 할당하고, 인자로서 받아들이고, 함수로부터 반환 가능.

```jsx
function getGreeting(user) {
  if (user) {
    return <h1>안녕하세요, {formatName(user)}님!</h1>;
  }
  return <h1>안녕하세요, 반갑습니다.</h1>;
}
```

어트리뷰트에 따옴표를 이용해 문자열 리터럴을 정의 가능.

```jsx
const element = <a href="https://www.reactjs.org"> link </a>;
```

중괄호를 사용하여 어트리뷰트에 JavaScript 표현식을 삽입가능.

```jsx
const element = <img src={user.avatarUrl}></img>;
```

JSX 태그는 자식을 포함할 수 있다.

```jsx
const element = (
  <div>
    <h1>Hello!</h1>
    <h2>Good to see you here.</h2>
  </div>
);
```

기본적으로 React DOM은 JSX에 삽입된 모든 값을 렌더링하기 전에 [[이스케이프](https://stackoverflow.com/questions/7381974/which-characters-need-to-be-escaped-on-html)](https://stackoverflow.com/questions/7381974/which-characters-need-to-be-escaped-on-html) 하므로, 애플리케이션에서 명시적으로 작성되지 않은 내용은 주입되지 않는다. 모든 항목은 렌더링 되기 전에 문자열로 변환된다. 

이런 특성으로 인해 [[XSS (cross-site-scripting)](https://ko.wikipedia.org/wiki/%EC%82%AC%EC%9D%B4%ED%8A%B8_%EA%B0%84_%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8C%85)](https://ko.wikipedia.org/wiki/%EC%82%AC%EC%9D%B4%ED%8A%B8_%EA%B0%84_%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8C%85) 공격을 방지할 수 있다.

```jsx
const title = response.potentiallyMaliciousInput;
// 이것은 안전합니다.
const element = <h1>{title}</h1>;
```

Babel은 JSX를 React.createElement() 호출로 컴파일한다.

```jsx
const element = (
  <h1 className="greeting">
    Hello, world!
  </h1>
);
```

```jsx
const element = React.createElement(
  'h1',
  {className: 'greeting'},
  'Hello, world!'
);
```