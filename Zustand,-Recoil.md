# Zustand란?

- 리덕스보다 가볍고 쉬운 상태관리 라이브러리
- immer 없이도 직접 state 변경 가능
- selector로 불필요한 리렌더 최소화
- React 외부에서도 사용 가능
- 상태 구조를 자유롭게 만들 수 있음
   - 직관적 상태관리, 빠른 개발에 용이

## Zustand 사용 방법

1. 설치
```jsx
npm install zustand
```

2. 기본적인 zustand Stroe 만들기
```jsx
import { create } from 'zustand';
										
const useCounterStore = create((set) => ({ //set으로 상태 업데이트
  count: 0, //state
	
	//action
  increase: () => set((state) => ({ count: state.count + 1 })),
  decrease: () => set((state) => ({ count: state.count - 1 })),
}));
```

3. store 사용하기(컴포넌트)
- Redux처럼 Provider 필요 없음
```jsx
function Counter() {
  const { count, increase, decrease } = useCounterStore();

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={increase}>+1</button>
      <button onClick={decrease}>-1</button>
    </div>
  );
}
```

4. 필요한 값만 가져오기(Selector)
- 필요한 값만 가져오면 해당 값이 바뀔때에만 리렌더링
- 전체를 가져오면 컴포넌트 전체가 리렌더링
```jsx
const count = useCounterStore((state) => state.count);
const increase = useCounterStore((state) => state.increase);
```

# Recoil이란?

- 페이스북(메타)가 만든 React 상태 관리 라이브러리
- react의 useState를 전역으로 확장한 느낌
- 상태를 Atom 단위로 나눔
- 필요에 따라 파생상태(selector) 사용
- Redux보다 간단하고 Zustand보다 구조적
- 렌더링 최적화를 프레임워크에서 자동으로 해줌
   - 복잡한 의존 관계의 상태, 중대형 앱에 강함

## Recoil 핵심 개념

- atom : 전역 상태(state) 하나. useState와 비슷
- selector :  atom을 기반으로 계산된 상태
- RecoilRoot : Recoil 상태를 앱 전체에서 사용 가능하게 하는 최상위 컴포넌트

## Recoil 사용 방법

1. 설치
```jsx
npm install recoil
```

2. RecoilRoot로 앱 감싸기
```jsx
import { RecoilRoot } from 'recoil';
import App from './App';

function Root() {
  return (
    <RecoilRoot>
      <App />
    </RecoilRoot>
  );
}
```

3. Atom 만들기
```jsx
import { atom } from 'recoil';

export const counterState = atom({
  key: 'counterState', // 고유 이름
  default: 0,          // 초기값
});
```

4. Atom 읽고 쓰기(컴포넌트 내)
```jsx
import { useRecoilState } from 'recoil';
import { counterState } from './store';

function Counter() {
  const [count, setCount] = useRecoilState(counterState);
  //counterState라는 이름의 atom을 count변수에 저장

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>+1</button>
      <button onClick={() => setCount(count - 1)}>-1</button>
    </div>
  );
}
```

5. Selector 사용(파생 상태-기존 상태에서 계산해서 만든 새로운 값)
- countState가 바뀌면 자동으로 doubledCounter도 갱신
```jsx
import { selector } from 'recoil';
import { counterState } from './store';

export const doubledCounter = selector({
  key: 'doubledCounter',
  get: ({ get }) => get(counterState) * 2, //1. atom 상태 가져오기
});
```

사용:
```jsx
import { useRecoilValue } from 'recoil';
import { doubledCounter } from './store';

const value = useRecoilValue(doubledCounter); 
//2. doubledCounter 갱신 count*2
```

## RTX vs Zustand vs Recoil

항목 | Redux Toolkit | Zustand | Recoil
-- | -- | -- | --
구조 | store(전역) + slice + reducer | create() 하나로 store | atom 단위 상태
Provider 필요 | ✅ (React-Redux Provider) | ❌ | ✅ (RecoilRoot)
액션/리듀서 필요 | ✅ slice/action 사용 | ❌ 함수(set) 직접 호출 | ❌ useRecoilState/selector 사용
코드량 | 많음 | 적음 | 적당
비동기 처리 | createAsyncThunk 필요 | async 함수 가능 | selector async 가능
리렌더 최적화 | useSelector + memo 필요 | selector로 fine-grain 가능 | atom 단위로 자동 fine-grain
학습 난이도 | 중급 | 초급 | 초중급
장점 | 구조적, TypeScript 친화적, 대규모 앱 적합 | 간단, 직관적, 코드 적음, 빠름 | React와 자연스러움, atom 단위 fine-grain, 파생 상태 계산 용이
단점 | 보일러플레이트 많음 | 구조가 느슨해 규모 큰 앱에서 관리 어려움 | atom이 많아지면 관리 복잡, Redux만큼 큰 커뮤니티 없음

