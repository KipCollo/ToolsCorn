# State

State is an object that holds data over time and determines how a component renders and behaves. It is private and fully controlled by the component itself.Component's memory.Updating component state triggers React to re-render the component.State is preserved throughout re-renders.
State is managed within a component and can be changed, while props are passed to a component from its parent and cannot be modified directly by the component receiving them.

State allows developers to:-

- Update the component's view by re-rendering it.
- Persist local variables between renders.

`Difference between State and Props`:

| Props                                                                           | State                                                                |
| ------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Props are read-only.                                                            | State changes can be asynchronous.                                   |
| Props allow to pass data from one component to other components as an argument. | State holds information about the components.                        |
| Props can be accessed by the child component.                                   | State cannot be accessed by child components.                        |
| Props are used to communicate between components.                               | States can be used for rendering dynamic changes with the component. |
| Stateless component can have Props.                                             | Stateless components cannot have State.                              |
| Props are external and controlled by whatever renders the component.            | The State is internal and controlled by the React Component itself.  |

## State Management

State manageement is deciding when to create pieces of state, what types of state are necessary, where to place each piece of state, and how data flows through the app.
State Management is the implementation of a design pattern to synchronize the state of the application throghout all components of the application.
State management solutions includes:- React API:- useState and useReducer,context API,Redux,MobX,VueX,Recoil,Zustand,Hookstate,Akita.

_Types of state_ -

- `Local state` - State needed only by one or few components.State that is defined in a component and only that component and child components have access to it(by passing via props).
- `Global state` - State that many components might need. Shared state that is accessible to every component in the entire application.Defined by Context API, Redux.

**_Sharing state with sibling component_** - Data can only flow down to children(via props), not sideways to siblings.The solution is lifting state up.The sate is lifted up to the closest common parent.By lifting state up, we share one piece of state with multiple components in different positions in the component tree.
Child-to-parent communication(inverse data flow)- child updating parent state(data flowing up)

```js
function App() {
  const [items, setItems] = useState([]);

  function handleAddItems(item) {
    setItems((items) => [...items, item]);
  }
  return (
    <div>
      <Form onAddItems={handleAddItems} />
      <PackingList items={items} />
    </div>
  );
}

function PackingList({ items }) {
  return (
    <div className="list">
      <ul>
        {items.map((item) => (
          <Item item={item} key={item.id} />
        ))}
      </ul>
    </div>
  );
}

function Form({ onAddItems }) {
  const [description, setDescription] = useState("");
  const [quantity, setQuantity] = useState(0);

  function handleSubmit(e) {

    const newItem = { description, quantity, packed: false, id: Date.now() };
    onAddItems(newItem);
  }
  return (
      <select
        onChange={(e) => setQuantity(Number(e.target.value))}
        value={quantity}
      >
        {Array.from({ length: 20 }, (_, i) => i + 1).map((num) => (
          <option value={num} key={num}>
            {num}
          </option>
        ))}
      </select>
      <input
        type="text"
        placeholder="Item..."
        value={description}
        onChange={(e) => setDescription(e.target.value)}
      />

  );
}
```

**_Derived State_** - It is state computed from another existing piece of state or from props.

```js
const [cart, setCart] = useState([]);
const numItems = cart.length;
const totalPrice = cart.reduce((acc, cur) => acc + cur.price, 0);
```

## State in Class-based components

```js
class Counter extends Component {
  state = {count: 0};

  handleState = () => {
    this.setState({count: this.state.count + 1})
  }


  render(){
    <h2>{this.state.}</h2>
  }
}
```

## Hooks

Hooks were introduced in React 16.8 and they let us use React's features-like managing your component's state and or performing an after effect when certain changes occur in state(s) without writing a class.Hooks are functions that allow you to use state and other React features without writing a class. They were introduced in React 16.8 to provide a simpler and more readable way to write React components.
Hooks are special built-in functions that allows us to "hook" into React internals:

- Creating and accessing state from Fiber tree.
- Registering side effects in Fiber tree.
- Manual DOM selections.

Always start with `use`.Enable easy reusing of non-visual logic: We can compose multiple hooks into our own custom hooks.

Hooks have some rules: They must be used only at the top level of a function component, hooks must be called in the same order every time the component renders, and they cannot be called conditionally.
Only call hooks from React functions.

_State Hooks_ - State lets a component “remember” information like user input. For example, a form component can use state to store the input value, while an image gallery component can use state to store the selected image index.
To add state to a component, use one of these Hooks:

- `useState` declares a state variable that you can update directly.It is used to add state to functional components. It returns a stateful value and a function to update that value. By calling the update function, the component can trigger a re-render with the updated state.
- `useReducer` declares a state variable with the update logic inside a reducer function.It is used to manage state in functional components using the reducer pattern. It is an alternative to useState() and is suitable for managing more complex state or state transitions. It returns the current state and a dispatch function to update the state.
- `useOptimistic` lets you show a different state while an async action is pending.

_Context Hooks_ - Context lets a component receive information from distant parents without passing it as props. For example, your app’s top-level component can pass the current UI theme to all components below, no matter how deep.

`useContext` reads and subscribes to a context.It allows functional components to access context values without nesting multiple layers of components or using render props.

_Ref Hooks_ - Refs let a component hold some information that isn’t used for rendering, like a DOM node or a timeout ID. Unlike with state, updating a ref does not re-render your component. Refs are an “escape hatch” from the React paradigm. They are useful when you need to work with non-React systems, such as the built-in browser APIs.

- `useRef` - declares a ref. You can hold any value in it, but most often it’s used to hold a DOM node.It is used to create a mutable reference that persists across component renders. It returns a mutable object with a current property that can be used to store values or reference DOM nodes or other React elements.
- `useImperativeHandle` - lets you customize the ref exposed by your component. This is rarely used.

_Effect Hooks_ - Effects let a component connect to and synchronize with external systems. This includes dealing with network, browser DOM, animations, widgets written using a different UI library, and other non-React code.

`useEffect` connects a component to an external system.The hook is used to perform side effects in functional components. It allows you to run code after the component has rendered and handle actions such as data fetching, subscriptions, or manually updating the DOM.
Effects are an “escape hatch” from the React paradigm. Don’t use Effects to orchestrate the data flow of your application. If you’re not interacting with an external system, you might not need an Effect.

There are two rarely used variations of useEffect with differences in timing:

- `useLayoutEffect` fires before the browser repaints the screen. You can measure layout here.
- `useInsertionEffect` fires before React makes changes to the DOM. Libraries can insert dynamic CSS here.

You can also separate events from Effects:

`useEffectEvent` creates a non-reactive event to fire from any Effect hook.

_Performance Hooks_ - A common way to optimize re-rendering performance is to skip unnecessary work. For example, you can tell React to reuse a cached calculation or to skip a re-render if the data has not changed since the previous render.
To skip calculations and unnecessary re-rendering, use one of these Hooks:

`useMemo` lets you cache the result of an expensive calculation.useMemo is used to memoize values, caching the result of expensive calculations and avoiding recomputation.It is useful for optimizing performance in scenarios where calculations are computationally expensive.It returns a memoized version of the callback function that only changes if one of the dependencies has changed. It is useful for optimizing performance in scenarios where functions are passed as props.
`useCallback` lets you cache a function definition before passing it down to an optimized component.It is used to memoize functions, preventing unnecessary re-creation of functions on re-renders.

Sometimes, you can’t skip re-rendering because the screen actually needs to update. In that case, you can improve performance by separating blocking updates that must be synchronous (like typing into an input) from non-blocking updates which don’t need to block the user interface (like updating a chart).

To prioritize rendering, use one of these Hooks:

`useTransition` lets you mark a state transition as non-blocking and allow other updates to interrupt it.
`useDeferredValue` lets you defer updating a non-critical part of the UI and let other parts update first.

_Other Hooks_ - These Hooks are mostly useful to library authors and aren’t commonly used in the application code.

`useDebugValue` lets you customize the label React DevTools displays for your custom Hook.
`useId` lets a component associate a unique ID with itself. Typically used with accessibility APIs.
`useSyncExternalStore` lets a component subscribe to an external store.
`useActionState` allows you to manage state of actions.

**useState** - `useState` is a React hook that lets you add a state variable to your components. Calling useState returns an array with two elements: the current state value and a function to update the state.By calling the update function, the component can trigger a re-render with the updated state.
useState is a Hook,it's called only at the top level of your component or your own hooks.It can't be called inside loops or conditions,if you need to,extract a new component and move state into it.

In Strict Mode,React will call your initializer function twice in order to help you find accidental impurities.

```js
const [state, setState] = useState(initialState);
```

- Usage:

1. Adding state to a component
2. Updating state based on previous state.
3. Updating objects and arrays in state
4. Avoiding recreating initial state
5. Resetting state with key
6. Storing info from previous renders

Example:

```js
import { useState } from "react";

function MyComponent() {
  const [age, setAge] = useState(21);
  const [name, setName] = useState({ name: "Collo" });
  const [todos, setTodos] = usestate(() => createTodos());
}
```

- `Parameters`: - initialState:- The value you want the state to be initially.It can be value of any type,but there is special behaviour for functions.This argument is ignored after initial render.If you pass a function as initialState,it will be treated as an initializer function.It should be pure,shoud take no arguments and should return a value of any type.React will call your initializer function when initializing the component,and store its return value as the initial state.

- `Returns`: useState returns an array with two values:-
  1.  The current state,which during first render it will match initialState you passed.
  2.  set function that lets you update state to a diff value and trigger a re-render.

_Set Functions_:-The set function returned by useState lets you update the state to a diff value and trigger a re-render.You can pass next state directly,or a function that calculates it from previous state.It does not have a return value.If you pass a function as nextState, it will be treated as an updater function.It must be pure, should take the pending state as its only argument, and should return the next state.React will put your updater function in a queue and re-render your component..During the next render, React will calculate the next state by applying all of the queued updaters to the previous state.

```js
const [name, setName] = useState("Coolins");

function handleClick() {
  setName(() => "Kosgei");
}
```

- The set function only updates the state variable for the next render.If you read the state variable after calling the set function you will still get the old value that was on the screen before your call.
- If the new value you provide is identical to current state, as determined by an Object.is comparison, React will skip re-rendering the components and its children.This is an optimization.
- React batches state updates.It updates the screen after all the event handlers have run and called their set functions.This prevents multiple re-renders during a single event.In the rare case that you need to force React to update the screen earlier, for example to access the DOM, you can use `flushSync`.
- Calling the set function during rerendering is only allowed from within the currently rendering component.React will discard its output and immediately attempt to render it again with the new state.This pattern is rarely neede, but you can use it to store information from previous renders.
- In Strict Mode, React will call your updater function twice in order to help you ind accidental ipurities.This is development-only behaviour and does not affect production.

_Updating objects and arrays in state_ - You can put objects and arrays into state. In React, state is considered read-only, so you should replace it rather than mutate your existing objects. For example, if you have a form object in state, don’t mutate it.
Replace the whole object by creating a new one:

```js
setForm({
  ...form,
  firstName: "Taylor",
});
```

**useReducer** - Is an alternative way of setting state, ideal for complex state and related pieces of state.Stores related piecees of state in a state object.
useReducer needs `reducer functions`: function containing all logic to update state.Decouples state logic from component.reducer is pure function that takes current state and action, and returns next state.
`action` is an object that describes how to update state.
`dispatch` fucntion is function to trigger state updates, by sending actions from event handlers to the reducer.

```jsx
const [state, dispatch] = useReducer(reducer, initialArg, init?)
```

State management with useState is not enough in certain situations:

1. When components have a lot of state variables and state updates, spread across amny event handlers all over the component.
2. When multiple state updates need to happen at the same time(as a reaction to same event like starting a game).
3. When updating one piece of state depends on one or multiple other pieces of state.

Call useReducer at the top level of your component to manage its state with a reducer.

```jsx
function MyComponent() {
  const [state, dispatch] = useReducer(reducer, { age: 42 });
  // ...
}
```

_dispatch function_ - The dispatch function returned by useReducer lets you update the state to a different value and trigger a re-render. You need to pass the action as the only argument to the dispatch function:

```jsx
function handleClick() {
  dispatch({ type: "incremented_age" });
  // ...
}
```

`Parameters` - `action`: The action performed by the user. It can be a value of any type. By convention, an action is usually an object with a type property identifying it and, optionally, other properties with additional information.
React will set the next state to the result of calling the reducer function you’ve provided with the current state and the action you’ve passed to dispatch.dispatch functions do not have a return value.

The dispatch function only updates the state variable for the next render. If you read the state variable after calling the dispatch function, you will still get the old value that was on the screen before your call.
If the new value you provide is identical to the current state, as determined by an Object.is comparison, React will skip re-rendering the component and its children. This is an optimization. React may still need to call your component before ignoring the result, but it shouldn’t affect your code.

React batches state updates. It updates the screen after all the event handlers have run and have called their set functions. This prevents multiple re-renders during a single event. In the rare case that you need to force React to update the screen earlier, for example to access the DOM, you can use flushSync.

_reducer function_ - A reducer function is declared like this:

```jsx
function reducer(state, action) {}
```

Then you need to fill in the code that will calculate and return the next state. By convention, it is common to write it as a switch statement. For each case in the switch, calculate and return some next state.

```jsx
function reducer(state, action) {
  switch (action.type) {
    case "incremented_age":
      return { name: state.name, age: state.age + 1 };
    case "changed_name":
      return { name: action.nextName, age: state.age };
    default:
      throw Error("Unknown action: " + action.type);
  }
}
```

Actions can have any shape. By convention, it’s common to pass objects with a type property identifying the action. It should include the minimal necessary information that the reducer needs to compute the next state.

```jsx
import React, { useReducer } from "react";

// Define the initial state
const initialState = {
  count: 0,
  name: "",
  isEditing: false,
};

// Define the reducer function
const reducer = (state, action) => {
  switch (action.type) {
    case "INCREMENT":
      return { ...state, count: state.count + 1 };
    case "DECREMENT":
      return { ...state, count: state.count - 1 };
    case "TOGGLE_EDIT":
      return { ...state, isEditing: !state.isEditing };
    case "SET_NAME":
      return { ...state, name: action.payload };
    default:
      return state;
  }
};

// Component
const UseReducerDemo = () => {
  const [state, dispatch] = useReducer(reducer, initialState);

  const handleIncrement = () => dispatch({ type: "INCREMENT" });
  const handleDecrement = () => dispatch({ type: "DECREMENT" });
  const handleToggleEdit = () => dispatch({ type: "TOGGLE_EDIT" });
  const handleNameChange = (e) =>
    dispatch({ type: "SET_NAME", payload: e.target.value });

  return (
    <div>
      <h1>UseReducer Demo</h1>
      <div>
        <h2>Count: {state.count}</h2>
        <button onClick={handleIncrement}>Increment</button>
        <button onClick={handleDecrement}>Decrement</button>
      </div>
      <div>
        <h2>Name: {state.name}</h2>
        <button onClick={handleToggleEdit}>
          {state.isEditing ? "Stop Editing" : "Edit Name"}
        </button>
        {state.isEditing && (
          <input
            type="text"
            value={state.name}
            onChange={handleNameChange}
            placeholder="Enter your name"
          />
        )}
      </div>
    </div>
  );
};

export default UseReducerDemo;
```

## useContext

## Writing Custom Hooks

Building your own Hooks lets you extract component logic into reusable functions.
