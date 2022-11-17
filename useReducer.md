Learn how to manage complex states in function components.

Managing complex states# 
The useReducer() Hook is an alternative solution for useState() and allows us to manage more complex states. 

The reducer function is called by executing a dispatch function, that in turn receives an action. The action is an object which always has a type property and often a payload property attached. From this action and the previous state, the reducer function can then create the new state. We can summarize this in the following form:
`(oldState, action) => newState`

The useReducer() Hook has the following form:
const [state, dispatch] = useReducer(reducerFunc, initialState, initFunc);

`import React, { useReducer } from 'react';

const initialState = {
  count: 0,
};

const reducerFunction = (state, action) => {
  switch (action.type) {
    case 'INCREMENT':
      return { count: state.count + 1 };
    case 'DECREMENT':
      return { count: state.count - 1 };
    default:
      throw new Error('Unknown action');
  }
};

const Counter = () => {
  const [state, dispatch] = useReducer(reducerFunction, initialState);

  return (
    <div>
      <h1>{state.count}</h1>
      <button onClick={() => dispatch({ type: 'INCREMENT' })}>+</button>
      <button onClick={() => dispatch({ type: 'DECREMENT' })}>-</button>
    </div>
  );
};

export default Counter;`

