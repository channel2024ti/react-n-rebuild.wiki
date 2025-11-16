# Code Splitting (`React.lazy`, `Suspense`)
> 코드 스플리팅(Code Splitting) 은 웹 어플리케이션의 초기 로딩 속도를 개선하기 위해 코드를 여러 개의 청크로 나누는 기법이다. 필요할 때만 해당 코드 청크를 불러오도록 하여 사용자 경험을 향상시킬 수 있다.

## React.lazy

리액트에서 기본적인 React.lazy를 사용하여 코드 스플리팅이 가능하다. 아래 예시는 React.lazy()로 컴포넌트를 필요할 때 로딩하도록 하고, Suspense를 함께 사용하여 로딩 중일 때 보여줄 UI를 설정한다.
```jsx
import React, { Suspence } from "react";

const LazyComponent = React.lazy(() => import("./MyComponent"));

function App() {
	return (
		<div>
			<Suspense fallback={<div>로딩 중...</div>}>
				<LazyComponent/>
			</Suspense>
		</div>
	);	
}
```