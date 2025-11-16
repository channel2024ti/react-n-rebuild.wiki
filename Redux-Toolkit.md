# Redux란?

- 전역 상태 관리 라이브러리
    - 리액트에서 많이 사용되지만 JS 어디서든 사용 가능
- Redux 사용하면 컴포넌트들이 props 없이 state 공유 가능

## Redux Toolkit

- 설계가 복잡한 Redux를 쉽게 쓰도록 공식에서 만든 필수 도구
- RTK를 사용하는 것이 표준
- 비동기/불변성/액션 관리 모두 자동화
- package.json 에서 react와 react-dom 이 18.1 버전 이상이어야 Redux 사용 가능

```JavaScript
npm install @reduxjs/toolkit react-redux
```

## RTK(Redux Toolkit) 사용 흐름

1. slice 만들기 (state(상태) + reducer(변경함수) + action 자동 생성됨)
2. store에 slice 등록하기
3. Provider로 앱 감싸기
4. 컴포넌트에서 useDispatch(값 변경)/useSelector(값 읽기) 사용하기

## Redux 기본 사용 방법

1. store.jsx 파일생성
    - state를 보관할 store 생성
```jsx
// store.jsx
import { configureStore } from '@reduxjs/toolkit'

export default configureStore({
    reducer:{
        
    }
})
```

2. App에 Store 연결
    - main.jsx 에서 <Provider store={store}> 넣기
    - store.jsx에 있는 모든 state를 App 이하 어느곳에서든 사용 가능
    - Provider로 감싸면 앱 전체가 Redex store 사용 가능
```jsx
//main.jsx

import { Provider } from "react-redux";
import { store } from "./store";

  <Provider store={store}>  
    <StrictMode>
      <BrowserRouter>
        <App />
      </BrowserRouter>
     </StrictMode>
  </Provider>
```

```jsx
//store.jsx

import { configureStore, createSlice } from '@reduxjs/toolkit'

//1.
//useState와 같은 역할
//state 하나를 slice라고 부름
//createSlice로 state, reducer, action 자동 생성
let user = createSlice({
    name : 'user',
    initialState : 'kim'

})

let stock = createSlice({
    name : 'stock',
    initialState : [10, 11, 12]

})

export default configureStore({
    reducer : {
        //2. 여기에 등록해야 가능. 뒤에 reducer 붙여야한다.
        user : user.reducer,
        stock : stock.reducer,
    }

})
```

3. 컴포넌트에서 값 읽기(useSelector)
```jsx
// Cart.jsx

import {Table} from 'react-bootstrap';
import {useSelector} from 'react-redux';

function Cart(){

    //3.Redux store 가져와줌
    let stock = useSelector((state)=> {
        return state.stock
    })
    //let stock = useSelector((state) => state.stock)

    let user = useSelector((state)=> {
        return state.user
    })
    //let user = useSelector((state) => state.user)
return(
    <div>
      <h4>유저 정보</h4>
      <p>이름: {user.name}</p>
      ...
        <tbody>
          {stock.map((item, i) => (
            <tr key={i}>
              <td>{i + 1}</td>
              <td>{item}</td>      {/* stock 값 표시 */}
              
            </tr>
          ))}
        </tbody>
			...
    </div>
)
}
export default Cart
```

## Redux의 state 변경하는 법(useDispatch)

- useDispatch는 React 컴포넌트 안에서 Redex  store에 액션을 보내는 dispatch 함수를 가져오는 훅
- 리덕스는 state를 직접 바꾸지 못하기 때문에 dispatch를 사용한다.
- state 수정해주는 함수를 만들고 원할 때 그 함수를 실행해달라고 store.jsx에 요청
1. state 수정해주는 함수 만들기
```jsx
// store.jsx

let user = createSlice({
    name : 'user',
    initialState : 'kim',
    reducers : {
        changeName(state){
            return 'john' + state
        }
    }
})

// reducers로 해야됨
// 안에 함수 만들기
// state는 initialState의 값을 뜻함

export let { changeName } = user.actions

// 만든 함수 export
// export let { 함수1, 함수2 ... } = user.actions   여러개도 가능
```

2. 만든 함수 import 해서 사용
```jsx
// store.jsx

import {useDispath, useSelector} from 'react-redux';

//함수 import
import { changeName } from "./../store.js";


function Cart(){

    let stock = useSelector((state)=> {
        return state.stock[0]
    })

    let user = useSelector((state)=> {
        return state.user
    })

    let cart = useSelector((state) => {
        return state.cart
    })
    // useDispatch 사용 - store.jsx에 요청보내주는 함수
    let dispatch = useDispatch()
    
return(
    <div>
		    {user}의 장바구니
        <Table>
           ...
            <tbody>
                {
                    cart.map((a, i)=>
                        <tr key={i}>
                            <td>1</td>
                            <td>{cart[i].name}</td>
                            <td>{cart[i].count}</td>
                            <td>
                            /*함수 사용 */
                                <button onClick={()=>{
                                    dispatch(changeName())
                                }}>
                                +
                                </button>

                            </td>
                        </tr>
                    )
                }
            </tbody>
        </Table> 
    </div>
)
}

export default Cart

```

## Redux state가 array/object인 경우 변경하는 법
```jsx
// store.jsx

let user = createSlice({
    name : 'user',
    initialState : {name :'kim', age : 20},
    reducers : {
	    /* return 사용하지 않고 직접 수정 가능 */
        changeName(state){
            state.name = 'park'
        },
        /*payload 붙여야함 */
        addAge(state, action){
            state.age = state.age + action.payload
        }
    }
})
export let { changeName, addAge } = user.actions
```

```jsx
// cart.jsx

import {Table} from 'react-bootstrap';
import {useDispatch, useSelector} from 'react-redux';
import { changeName, addAge } from "./../store.jsx";
function Cart(){

    
    let stock = useSelector((state)=> {
        return state.stock[0]
    })
    //let stock = useSelector((state) => state.stock)

    let user = useSelector((state)=> {
        return state.user
    })

    let cart = useSelector((state) => {
        return state.cart
    })

    let dispatch = useDispatch()
return(
    <div>
        {user.name}의 {user.age}살 장바구니
        /* action.payload 파라미터 넣어줌 */
        <button onClick={()=>{
            dispatch(addAge(10))
        }}>age 추가</button>
        <Table>
					  ...
            <tbody>
                {
                    cart.map((a, i)=>
                        <tr key={i}>
                            <td>1</td>
                            <td>{cart[i].name}</td>
                            <td>{cart[i].count}</td>
                            <td>
                                <button onClick={()=>{
                                    dispatch(changeName())
                                }}>
                                +
                                </button>

                            </td>
                        </tr>
                    )
                }
            </tbody>
        </Table> 
    </div>
)
}
export default Cart
```
