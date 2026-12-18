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

- `useState` declares a state variable that you can update directly.
- `useReducer` declares a state variable with the update logic inside a reducer function.
- `useOptimistic` lets you show a different state while an async action is pending.

1. The `useState` hook is used to add state to functional components. It returns a stateful value and a function to update that value. By calling the update function, the component can trigger a re-render with the updated state.
2. The `useEffect` hook is used to perform side effects in functional components. It allows you to run code after the component has rendered and handle actions such as data fetching, subscriptions, or manually updating the DOM.
3. `useCallback` is used to memoize functions, preventing unnecessary re-creation of functions on re-renders. useMemo is used to memoize values, caching the result of expensive calculations and avoiding recomputation.
4. The `useCallback()` hook is used to memoize functions in functional components. It returns a memoized version of the callback function that only changes if one of the dependencies has changed. It is useful for optimizing performance in scenarios where functions are passed as props.
5. The `useMemo()` hook is used to memoize values in functional components. It allows you to cache the result of an expensive computation and only recalculate it when the dependencies have changed. It is useful for optimizing performance in scenarios where calculations are computationally expensive.
6. The `useRef()` hook is used to create a mutable reference that persists across component renders. It returns a mutable object with a current property that can be used to store values or reference DOM nodes or other React elements.
7. The `useReducer()` hook is used to manage state in functional components using the reducer pattern. It is an alternative to useState() and is suitable for managing more complex state or state transitions. It returns the current state and a dispatch function to update the state
8. The `useContext()` hook is used to consume values from a React context. It allows functional components to access context values without nesting multiple layers of components or using render props.
9. `useTransition`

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

- _Set Functions_:-The set function returned by useState lets you update the state to a diff value and trigger a re-render.You can pass next state directly,or a function that calculates it from previous state.It does not have a return value.If you pass a function as nextState, it will be treated as an updater function.It must be pure, should take the pending state as its only argument, and should return the next state.React will put your updater function in a queue and re-render your component..During the next render, React will calculate the next state by applying all of the queued updaters to the previous state.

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

**useReducer** - Is an alternative way of setting state, ideal for complex state and related pieces of state.Stores related piecees of state in a state object.
useReducer needs `reducer functions`: function containing all logic to update state.Decouples state logic from component.reducer is pure function that takes current state and action, and returns next state.
`action` is an object that describes how to update state.
`dispatch` fucntion is function to trigger state updates, by sending actions from event handlers to the reducer.

State management with useState is not enough in certain situations:

1. When components have a lot of state variables and state updates, spread across amny event handlers all over the component.
2. When multiple state updates need to happen at the same time(as a reaction to same event like starting a game).
3. When updating one piece of state depends on one or multiple other pieces of state.

## useContext

## Writing Custom Hooks

Building your own Hooks lets you extract component logic into reusable functions.
