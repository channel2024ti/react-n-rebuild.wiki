## 이벤트 핸들링 (`onClick`, `onChange`)
- React에서는 이벤트명을 **camelCase**로 작성
- 함수는 **괄호 없이 전달**해야 함
    
```jsx
function ButtonExample() {
  function handleClick() {
    alert("버튼이 클릭됨!");
  }
    
  return (
    <button onClick={handleClick}>
      클릭
    </button>
  );
}
```
    
- 이벤트에 함수를 연결할 때는 **함수 자체**를 전달해야 한다. (즉, `()` 붙이면 즉시 실행되니 주의)
    
```jsx
<button onClick={handleClick}>클릭</button>   // 올바름
<button onClick={handleClick()}>클릭</button> // 잘못된 사용
```
    
### 이벤트 객체 (SyntheticEvent)
   
```jsx
function InputExample() {
  const [text, setText] = useState("");
    
  function handleChange(e) {
    setText(e.target.value); // 입력한 값 가져오기
  }
    
  return (
    <div>
      <input type="text" onChange={handleChange} />
      <p>입력값: {text}</p>
    </div>
  );
}
```
    
### **이벤트 객체의 주요 속성**
    
`SyntheticEvent` 객체는 브라우저 DOM 이벤트와 동일한 속성과 메서드를 제공.
    
### **공통 속성:**
    
1. **`event.type`**:
2. 이벤트의 타입을 나타냅니다.
3. 예: `"click"`, `"change"`, `"keydown"` 등.
    
`jsx const handleClick = (event) => { console.log(event.type); // "click" };`
    
1. **`event.target`**:
2. 이벤트가 발생한 요소를 참조합니다.
    
`jsx const handleClick = (event) => { console.log(event.target); // 클릭된 요소 };`
    
1. **`event.currentTarget`**:
2. 이벤트 핸들러가 연결된 요소를 참조합니다.
    
`jsx const handleClick = (event) => { console.log(event.currentTarget); // 이벤트 핸들러가 연결된 요소 };`
    
1. **`event.preventDefault()`**:
2. 브라우저의 기본 동작을 취소합니다.
    
`jsx const handleSubmit = (event) => { event.preventDefault(); // 폼 제출 동작 취소 };`
   
1. **`event.stopPropagation()`**:
2. 이벤트 전파(버블링 또는 캡처링)를 중단합니다.
    
`jsx const handleClick = (event) => { event.stopPropagation(); // 부모 요소로 이벤트가 전달되지 않음 };`
    
1. **`event.nativeEvent`**:
2. native DOM 이벤트 객체에 직접 접근합니다.
    
`jsx const handleClick = (event) => { console.log(event.nativeEvent); // 원본 DOM 이벤트 객체 };`
    
React에서 제공하는 이벤트 객체는 다양한 이벤트 타입에 따라 세분화됩니다. 각 이벤트는 특정 속성과 메서드를 추가로 제공합니다.
    
### **주요 이벤트 타입:**
    
1. **폼 이벤트**: `onChange`, `onSubmit`, `onInput`, `onFocus`, `onBlur`.
2. **마우스 이벤트**: `onClick`, `onDoubleClick`, `onMouseEnter`, `onMouseLeave`.
3. **키보드 이벤트** `onKeyDown`, `onKeyPress`, `onKeyUp`
4. **터치 이벤트**: `onTouchStart`, `onTouchMove`, `onTouchEnd`.
5. **스크롤 이벤트**: `onScroll`.
6. **드래그 이벤트**: `onDrag`, `onDrop`.
7. **미디어 이벤트**: `onPlay`, `onPause`, `onVolumeChange`.