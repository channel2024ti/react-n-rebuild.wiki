# React 커스텀 훅 (Custom Hook)

## 훅(Hook) 복습

- `useState`, `useEffect` 등은 React가 제공하는 기본 훅
- 컴포넌트 내에서 반복되는 로직을 훅으로 분리하면 **재사용 가능**

## 커스텀 훅이란?

- React 훅을 조합하여 만든 **재사용 가능한 함수**
- 함수 이름은 반드시 `use`로 시작해야 함 (`useTodo`, `useFetch` 등)
- 컴포넌트 로직을 깔끔하게 유지할 수 있음
    - 같은 패턴이 반복될때 로직 재사용 가능

## 장점

1. 여러 컴포넌트에서 공통 로직 재사용
2. 코드 중복 감소
3. 가독성 ↑
4. 함수 단위로 테스트 가능

## 커스텀 훅 만들때 유의사항

- UI 요소 포함하지 말 것
- 데이터/상태/로직만 담기
- 불필요한 리렌더링 줄이기(useCallback, useMemo)
- 한 훅은 “하나의 역할만” 담당 (단일 책임 원칙)

## 실습 예제: 로컬 스토리지 상태 관리

- 로컬스토리지에 저장하는 `useLocalStorage` 훅 만들기
```jsx
import { useState, useEffect } from "react";

function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    const saved = localStorage.getItem(key);
    return saved ? JSON.parse(saved) : initialValue;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}

export default useLocalStorage;

```

- 활용 예제: Todo 앱에 적용
```jsx
import useLocalStorage from "./useLocalStorage";

function TodoApp() {
  const [todos, setTodos] = useLocalStorage("todos", []);
  const [input, setInput] = useState("");

  const addTodo = () => {
    if (!input.trim()) return;
    setTodos([...todos, input]);
    setInput("");
  };

  const removeTodo = (idx) => {
    setTodos(todos.filter((_, i) => i !== idx));
  };

  return (
    <div>
      <h2>Todo List</h2>
      <input value={input} onChange={(e) => setInput(e.target.value)} />
      <button onClick={addTodo}>추가</button>

      <ul>
        {todos.map((todo, idx) => (
          <li key={idx}>
            {todo} <button onClick={() => removeTodo(idx)}>X</button>
          </li>
        ))}
      </ul>
    </div>
  );
}

export default TodoApp;

```
`useLocalStorage`를 사용하면 todos 상태가 자동으로 로컬스토리지와 동기화된다.