# 리액트 Hooks

- Hooks는 함수형 컴포넌트에서도 상태 관리를 할 수 있는 useState, 렌더링 직후 작업을 설정하는 useEffect 등의 기능을 제공하여 기존의 함수형 컴포넌트에서 할 수 없었던 다양한 작업을 할 수 있게 해준다.

## useState

- 가변적인 상태를 지니고 있을 수 있게 해주는 Hook

- 선언 
    - const [value, setValue] = useState(0); // value 초기값 0

- 사용
    - setValue(value + 1); // value를 1 증가시키고 다시 컴포넌트를 리렌더링


## useEffect

- 컴포넌트가 렌더링 될 때마다 특정 작업을 수행하도록 설정할 수 있는 Hook

- 선언
    - useeffect(() => {...}, []);

## useReducer

- 현재 상태와 액션 객체를 파라미터로 받아와서 새로운 상태를 반환해주는 함수
- reducer -> 현재 상태와 액션 객체를 받아와서 새로운 상태를 반환해주는 함수

- 선언
    - const [state, dispatch] = useReducer(reducer, iniatial);
    
- 사용
    - dispatch({type: 'INCREMENT'});

## useContext

- React에서 일반적인 값을 자손에게 전달하는 방식은 하향식으로 전달해야 한다. 하지만 useContext Hook을 사용하면 트리의 모든 레벨에 값을 공유하게 해 준다.

- 참고 https://react.vlpt.us/basic/22-context-dispatch.html