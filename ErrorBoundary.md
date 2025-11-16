# ErrorBoundary

> ErrorBoundary란 자바스크립트 오류를 자식 컴포넌트 트리의 어느 곳에서는 잡아내고, 그 오류를 기록하며, 충돌한 컴포넌트 트리 대신 대체 UI를 표시하는 React 컴포넌트이다. 
(cf. 자바스크립트의 catch {} 블록과 유사)

```jsx
class ErrorBoundary extends React.Component {
	constructor(props) {
		super(props);
		this.state = {hasError: false};
	}
	
	static getDerivedStateFromError(error) {
		// 다음 렌더링에서 폴백 UI가 보이도록 상태를 업데이트 한다.
		return {hasError: true};
	}
	
	componentDidCatch(error, errorInfo) {
		// 에러 리포팅 서비스에 에러를 기록할 수도 있다.
		logErrorToMyService(error, errorInfo);
	}
	
	render() {
		if (this.state.hasError) {
			//폴백 UI를 커스텀하여 렌더링할 수 있다.
			return <h1>Something went wrong.</h1>
		}
		
		return this.props.children;
	}
	
}

이 후에는 아래와 같이 일반 컴포넌트로 사용할 수 있다.

<ErrorBoundary>
	<MyWidget/>
</ErrorBoundary>
```

