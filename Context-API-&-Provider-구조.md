# Context란?

- 컴포넌트간의 데이터를 전달하는 또 다른 방법
- 중간 컴포넌트에 Props 전달할 필요 없음, 필요한 컴포넌트에서만 사용 가능
- 전역적인 값 관리 가능
- 단방향 읽기만 가능, setState기능은 없음
- 기존의 Props가 가지고 있던 단점을 해결할 수 있음(Props Drilling)
    - 기존의 Props
        
        ⇒ 부모에서 자식으로만 데이터 전달
        
        ⇒ 데이터를 연달아 전달해야 하기 때문에 Props Drilling 발생
        
        *Props Drilling : 깊숙한 하위 컴포넌트까지 데이터를 전달하기 위해 중간에 필요 없는 컴포넌트들도 Props를 계속 받아서 내려주는 것
        
- 일종의 데이터 보관소(객체)
<img width="530" height="310" alt="image" src="https://github.com/user-attachments/assets/287c9590-e997-4a33-aa7c-3c1422d785e5" />

## Context 사용 방법

1. Context를 생성한다
    - 데이터를 하위의 컴포넌트의 전달하는것이 주 목적이므로 리렌더링 될 때마다 다시 생성될 필요가 없음 ⇒ 컴포넌트 바깥에 생성한다.
```jsx
const UserContext = createContext(null);
```

2. Provider로 값을 공급한다.
    - contextProvider가 감싸는 모든 하위 컴포넌트는 props를 사용하지 않아도 value로 전달되는 값을 사용할 수 있다.
```jsx
function App() {
  const user = { name: "Tom", age: 23 };

  return (
    <UserContext.Provider value={user}>
      <Home />
    </UserContext.Provider>
  );
}
```

3. useContext(Context.Provider에서 내려온 값을 읽는 훅)로 값을 읽는다.
    - useContext는 읽기 전용이기때문에 그 값을 변경하려면  Provider쪽의 state를 관리해야 한다.
    - Provider가 상위에 없을 경우에는 createContext()의 기본값을 반환한다.
```jsx
function Home() {
  const user = useContext(UserContext);
  //provider가 상위에 없을 경우 1번의 createContext값인 null 반환

  return <div>{user.name}</div>;
}
```

# 추가 사용 예시
```jsx
//App.jsx (최상위 컴포넌트)
import { useState, useRef, useReducer, useCallback, createContext } from "react";
...

export const TodoContext = createContext();

function App() {
  ...

  return (
    <>
      <div className="App">
        <Header />
        <TodoContext.Provider 
          value={{//전달할 값
            todos, onCreate, onUpdate, onDelete,
          }}
        >
          <Editor />
          <List />
        </TodoContext.Provider>
      </div>
    </>
  );
}

export default App;
```

```jsx
//하위 컴포넌트 - Editor.jsx
import { useState, useRef, useContext } from "react";
import { TodoContext } from "../App"; 
//상위 컴포넌트에서 만든 TodoContext import

const Editor = () => {
  const { onCreate } = useContext(TodoContext); 
  //onCreate만 사용함 구조분해할당
  ...
  return (
    ...
  );
};

export default Editor;
```

```jsx
//하위 컴포넌트 - List.jsx
import { useState, useMemo, useContext } from "react";
import { TodoContext } from "../App";

const List = () => {
  const { todos } = useContext(TodoContext);
  ...

  return (
    <div className="List">
      ...
      <div className="todos_wrapper">
        {filteredTodos.map((todo) => {
          return <TodoItem key={todo.id} {...todo} />; 
          //props로 넘겨주던 것들 삭제
        })}
      </div>
    </div>
  );
};

export default List;
```

```jsx
//하위 컴포넌트 - TodoItem.jsx
import { memo, useContext } from "react";
import { TodoContext } from "../App";

const TodoItem = ({ id, isDone, content, date }) => {
  const { onUpdate, onDelete } = useContext(TodoContext);
...
  return (
    ...
  );
};

export default memo(TodoItem);
```

<img width="1011" height="516" alt="image" src="https://github.com/user-attachments/assets/630527d8-02b4-4053-b2c7-14ddcab221ec" />

## Context 사용시 주의사항

- context를 사용하면 컴포넌트 재사용이 어려울 수 있다.
- 단순히 props drilling을 피하기 위해서라면 Component Composition(컴포넌트 합성)을 권장
- value가 바뀌면 Provider 아래 컴포넌트가 전부 리렌더링된다.
- Provider가 중첩되면 추적이 어려워진다.
- 리스트 필터링 상태, 검색어, input값 등 자주 바뀌는 값은 context사용을 피한다.
    
    ⇒ context로 만들면 Provider 하위 전체가 리렌더링되어 성능이 저하될 수 있음.

## Context 사용이 적합한 경우

- 로그인한 사용자 정보(user)
- 테마 정보(light/dark)
- 언어 설정
- 글로벌 config (전역 환경 설정)
- 인증 토큰, organization ID 등
    
    ⇒ "자주 변하지 않는 전역 값"