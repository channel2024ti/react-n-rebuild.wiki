# React.memo 란?

> React.memo는 Memoization(메모이제이션) 기법으로 동작하며, 고차 컴포넌트 (HOC)이다.
>
> 💡Memoization? 메모이제이션은 비용이 많이 드는 함수 호출의 결과를 저장하고 동일한 입력이 다시 발생할 때 캐시된 결과를 반환하여 컴퓨터 프로그램의 속도를 높이는데 사용되는 최적화 기술

- props가 변경되지 않았다면 자식 컴포넌트는 리렌더링 되지 않는다.
- props가 복잡한 객체인 경우 React.memo는 얕은 비교만 한다.
- 다른 비교를 원하면 React.memo의 두 번째 인자로 비교할 수 있는 함수를 넘긴다.

## React.memo를 사용하는 경우

- 함수형 컴포넌트인 경우
- 컴포넌트가 같은 props로 자주 렌더링 되는 경우
- 무겁고 복잡한 연산이 있는 경우

## React.memo 사용 방법
```jsx
import React from 'react';

const Lists = React.memo( ({todoData, setTodoData}) => {
	const handleEnd = (result) => {...}
	
	return (
		<div...>
	);
});

export default Lists;
```

# useMemo란?

- 렌더링 최적화를 위한 React Hook으로 메모이즈 된 값을 리턴한다.
- 인자로 함수와 의존성 배열을 받는다.
- 의존성 배열 인자 중에 하나라도 변경되면 함수를 재실행한다.
- 만약 의존성 배열이 변경되지 않았다면 컴포넌트는 리렌더링 되지 않는다.
- 의존성 배열에 아무것도 전달하지 않으면 렌더링 할 때마다 새로운 값을 반환한다.

## React.memo와 useMemo의 공통점

- props가 변하지 않으면 리렌더링 되지 않고 이전의 메모이즈 된 결과를 반환한다.

## React.memo와 useMemo의 차이점

- React.memo는 고차 컴포넌드, useMemo는 리액트 훅이다.
- React.memo는 클래스형, 함수형 컴포넌트 모두 사용 가능 하지만 useMemo는 함수형 컴포넌트에서만 사용 가능하다.

## useMemo 사용 방법
```jsx
function Component({a, b}) {
	const result = useMemo(() => compute(a, b), [a, b]);
	
	return <div>{result}</div>
}
```





