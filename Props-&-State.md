### props 활용법

- 자식이 부모의 state 가져다 쓰고 싶을 때는 props를 사용한다.
- 자식에서 부모로 전송은 안된다.
- 자식끼리 전송도 안된다.
- 컴포넌트가 많아지면 props 쓰는게 귀찮아진다.

부모 → 자식 state 전송하는 법

1. <자식 컴포넌트 작명={state이름}>
2. props 파라미터 등록 후 props.작명 사용

```jsx
function App (){
  let [글제목, 글제목변경] = useState(['남자코트 추천', '강남 우동맛집', '파이썬독학']);
  return (
    <div>
      <Modal 글제목={글제목}></Modal>
    </div>
  )
}

function Modal(props){
  return (
    <div className="modal">
      <h4>{ props.글제목[0] }</h4>
      <p>날짜</p>
      <p>상세내용</p>
    </div>
  )
}
```

- state는 App에 안 만들고 하위 컴포넌트에 만들어도 된다. 하지만 자식 → 부모로 props가 안되기 때문에 최상위 컴포넌트에 만드는 게 편하다.

```jsx
import { useState } from 'react'
import reactLogo from './assets/react.svg'
import viteLogo from '/vite.svg'
import './App.css'

function App() {
  let post = '강남 우동 맛집';
  let [글제목, 글제목변경] = useState(['남자 코트 추천', '강남 우동맛집', '파이썬독학']);
  let [따봉, 따봉변경] = useState([0, 0, 0]);
  let [modal, setModal] = useState(false);
  let [title, setTitle]= useState(0);

  return (
    <>
      <div className="App">
        <div className='black-nav'>
          <h4>블로그임</h4>
        </div>

        <button onClick={()=> {
          let copy = [...글제목];
          copy[0] = '여자 코트 추천';
          글제목변경(copy);
        }}>글수정</button>

      </div>
      {/* <div className="list">
        <h4>{ 글제목[0] }  <span onClick={()=> { 따봉변경(따봉+1)} }> 👍 </span> { 따봉 } </h4>
        <p>2월 17일 발행</p>
      </div>
      <div className="list">
        <h4>{ 글제목[1] }</h4>
        <p>2월 17일 발행</p>
      </div>
      <div className="list">
        <h4 onClick={()=> setModal(!modal)}>{ 글제목[2] }</h4>
        <p>2월 17일 발행</p>
      </div> */}

      {

        글제목.map(function(title, i){
          return(

            <div className="list" key={i}>
                <h4>{ title } <span onClick={()=> {
                  let copy = [...따봉];
                  copy[i] += 1;
                  따봉변경(copy)
                }}> 👍 </span> { 따봉[i] }</h4>
                <h4 onClick={()=> {
                  setModal(true)
                  setTitle(i);
                }}>{ 글제목[i] } </h4>
                <p>2월 17일 발행</p>
            </div>
          )

        })

      }

      <button onClick={()=>{setTitle(0)}}>0번 글제목</button>
      <button onClick={()=>{setTitle(1)}}>1번 글제목</button>
      <button onClick={()=>{setTitle(2)}}>2번 글제목</button>

      {
        modal == true ? <Modal title={title} 글제목변경={글제목변경} 글제목={글제목}/> : null
      }

    </>
  )
}

function Modal(props){
  return (
      <div className="modal">
        <h4>{props.글제목[props.title]}</h4>
        <p>날짜</p>
        <p>상세내용</p>
        <button onClick={()=> {
          props.글제목변경(['여자 코트 추천', '강남 우동맛집', '파이썬독학']

          )
        }}>글수정</button>
      </div>

  )

}

export default App

```

### State

```jsx
// App.jsx(or App.js)
return (
		<div></div>
		<div></div>
		
		//위와 같이 병렬로 태그 2개 이상 기입금지
)
```

- 중요한 데이터는 변수 말고 state에 담는다.
    - import { useState }
    - useState(보관할 자료)
    - let [작명 a, 작명 b ]
        - 작명 a는 state에 보관했던 자료가 나옴
        - 작명 b는 state 변경 도와주는 함

```jsx
import { useState } from 'react';

function App(){
	let post = '강남 우동 맛집';
	let [a, b] = useState('남자 코트 추천');   // 실제로는 ['남자 코트 추천', 함수]
	let [글제목, b] = useState(['남자 코트 추천', '강남 우동맛집', '파이썬독학']);
	
	return (
		 <div className="App">
        
        <div className='black-nav'>
          <h4>{ a }</h4>  // 남자 코트 추천
        </div>
        <div className="list">
	        <h4>{ 글제목[0] }</h4> // 남자 코트 추천
	        <p>2월 17일 발행</p>
	      </div>
	      <div className="list">
	        <h4>{ 글제목[1] }</h4> // 강남 우동맛집
	        <p>2월 17일 발행</p>
	      </div>
	      <div className="list">
	        <h4>{ 글제목[2] }</h4> // 파이썬독학
	        <p>2월 17일 발행</p>
		    </div>
		    
	    </div>
	)
}
```

- state는 언제 써야하는가?
    - 변동시 자동으로 html에 반영되게 만들고 싶으면 state를 활용한다.

- state 값 변경하는 법

```jsx
function App() {
  let post = '강남 우동 맛집';
  let [글제목, b] = useState(['남자 코트 추천', '강남 우동맛집', '파이썬독학학']);
  let [따봉, 따봉변경] = useState(0);
	
	//여기에 함수 만들어서 써도 됨
	function 따봉변경(){
		~
	}

  return (
    <>
      <div className="App">
        <div className='black-nav'>
          <h4>블로그임</h4>
        </div>
      </div>
      <div className="list">
        <h4>{ 글제목[0] }  
        
        //onclick 함수 변경
        <span onClick={()=> { 따봉변경(따봉+1)} }> 👍 </span> { 따봉 } </h4>
        <span onClick={()=> {()=> { 따봉변경(따봉+1) } } }> 👍 </span> { 따봉 } 
        <span onClick={function(){따봉변경(따봉+1)}}> 👍 </span> { 따봉 } 
        
        
        <p>2월 17일 발행</p>
      </div>
      <div className="list">
        <h4>{ 글제목[1] }</h4>
        <p>2월 17일 발행</p>
      </div>
      <div className="list">
        <h4>{ 글제목[2] }</h4>
        <p>2월 17일 발행</p>
      </div>
    </>
  )
}
```

- state에 담긴 array, object 변경
    - array, object의 내용을 수정하고자 한다면 copy본을 만들어서 수정하는 것이 좋다.
    - 원본을 보관해야 나중에 원본이 필요해지면 쓸 수 있기 때문에
    - 하지만 밑의 코드는 동작하지 않는다.

```jsx
# 1번

function App(){
  
  let [글제목, 글제목변경] = useState( ['남자코트 추천', '강남 우동맛집', '파이썬 독학'] );  
  
  return (
    <button onClick={ ()=>{ 
      let copy = 글제목;
      copy[0] = '여자코트 추천';
      글제목변경(copy)
    } }> 수정버튼 </button>
  )
}
```

- 밑의 코드는 동작한다.

```jsx
#2번

function App(){
  
  let [글제목, 글제목변경] = useState( ['남자코트 추천', '강남 우동맛집', '파이썬 독학'] );  
  
  return (
    <button onClick={ ()=>{ 
      let copy = [...글제목];
      copy[0] = '여자코트 추천';
      글제목변경(copy)
    } }> 수정버튼 </button>
  )
}
```

- state변경함수 동작 원리
    - state 변경함수를 쓸 때 기존 state === 신규state 이렇게 먼저 검사한다.
    - 같으면 state 변경은 하지 않는다.
- 1번 코드에서 state와 copy는 같다고 나온다.
    - 이유는 let arr = [1, 2, 3]; 이라고 한다면 [1, 2, 3]은 RAM이라는 가상공간에 저장이 되고 arr 변수에는 이 자료가 어디있는지 가리키는 화살표만 담고 있다.(내용을 담고 있는게 아니다.)
    
    ```jsx
    let data1 = [1,2,3];
    let data2 = data1;  //복사
    data2[0] = 1000;  //data2 내부 변경
    console.log(data2 === data1)   //true (같음)
    ```
    
    - 만약 data1의 내용을 수정한다고 하면 data2도 동일하게 변경되어서 나온다.
- 그러면 […~] 에서 …의 원리는 무엇인가
    - spread operator 라고 하는 문법인데 array나 object 자료형 왼쪽에 붙일 수 있고 ‘괄호를 지워주세요’라는 뜻이다.
    
    ```jsx
    let data1 = [1,2,3];
    let data2 = [...data1]; //shallow copy 혹은 deep copy
    console.log(data1 === data2) //false (다름)
    ```
    
    - data2는 완전 독립적인 array복사본이기 때문에 data1과 다르다고 나온다.