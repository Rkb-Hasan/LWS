# Referencing Values with Refs

> A ref is storage that survives re-renders but never triggers one. State is storage plus a trigger. A ref is storage only.

---

## 1. The problem refs solve

Sometimes a component has to remember a value between renders, but changing that value shouldn't redraw the screen. The classic example is the ID of a running timer, so a Stop button can cancel it later.

- A **local variable** forgets, because it dies after every render.
- **State** remembers, but every change triggers a render the screen doesn't need.

A ref is the third option: a box that survives renders and changes silently.

---

## 2. Creating a ref

```jsx
import { useRef } from "react";

function Demo() {
  const countRef = useRef(0);       // returns { current: 0 }

  countRef.current;                 // read: 0
  countRef.current = 5;             // write: change it in place
}
```

`useRef(0)` hands you an object with a single property, `current`. You read and write that property directly. There is no setter.

---

## 3. `useRef` vs `useState`

Both live on the shelf (React's memory for each component instance) and both survive re-renders. The differences are what make each one useful.

**State**
- Has a setter, and calling it triggers a render.
- Its value is a snapshot: fixed inside one render.
- Updates are queued and appear in the next render.
- You never mutate it. You replace it with a new value.

**A ref**
- Changed by plain assignment (`ref.current = x`).
- Triggers no render.
- Updates **instantly**, in place.
- Is not a snapshot: reading `ref.current` always gives the latest value.
- You are allowed to mutate it freely.

### The instant update

```jsx
const [count, setCount] = useState(0);
const countRef = useRef(0);

function handleClick() {
  setCount(count + 1);
  console.log(count);               // old value: state is a snapshot, the update is queued

  countRef.current = countRef.current + 1;
  console.log(countRef.current);    // new value, right now: no queue, no snapshot
}
```

### Refs beat the stale-snapshot puzzle

```jsx
function handleClick() {
  setCount(count + 1);
  countRef.current = countRef.current + 1;

  setTimeout(() => {
    alert(count);                   // the old snapshot's value
    alert(countRef.current);        // the latest value
  }, 3000);
}
```

The timer callback holds on to the snapshot of the render that created it, so `count` is stale. The ref is one shared box, so reading it later gives whatever is in it now.

---

## 4. Why an object with `current`, and not just the value?

This comes from how JavaScript passes values around.

Numbers and strings are passed **by value**: you get a copy. If `useRef(0)` handed you a bare `0`, assigning to your variable would change only your copy and never the shelf.

Objects are passed **by reference**: you and React hold the very same object. So React keeps `{ current: 0 }` on the shelf and gives you that object. When you write `ref.current = 5`, you're changing the shared box. `current` is the slot you are allowed to write into.

The React docs describe `useRef` as built on state you already know:

```js
function useRef(initialValue) {
  const [ref, unused] = useState({ current: initialValue });
  return ref;
}
```

State already keeps one value across renders. `useRef` keeps an object in it and never calls the setter, so nothing ever triggers a render. (This is a teaching model. Real React stores it differently inside, but the behavior is the same.)

---

## 5. Changing a ref, and what it's for

You can modify `.current` freely. No copying is needed, which is the opposite of state. The good uses are values that don't appear on screen.

### Remembering a timer so another handler can cancel it

```jsx
function Stopwatch() {
  const [startTime, setStartTime] = useState(null);
  const [now, setNow] = useState(null);
  const intervalRef = useRef(null);

  function handleStart() {
    setStartTime(Date.now());
    setNow(Date.now());
    clearInterval(intervalRef.current);
    intervalRef.current = setInterval(() => setNow(Date.now()), 10);
  }

  function handleStop() {
    clearInterval(intervalRef.current);    // finds the ID saved by the earlier click
  }

  let secondsPassed = 0;
  if (startTime != null && now != null) {
    secondsPassed = (now - startTime) / 1000;
  }

  return (
    <>
      <h1>Time passed: {secondsPassed.toFixed(3)}</h1>
      <button onClick={handleStart}>Start</button>
      <button onClick={handleStop}>Stop</button>
    </>
  );
}
```

Why a ref and not the alternatives:
- Not a local variable: `handleStart` and `handleStop` can belong to different renders, and each render has its own separate local variable, so Stop would never find the ID.
- Not state: the ID is never shown, so a render on every change would be wasted.

### Debouncing: waiting for the user to stop typing

```jsx
const timeoutRef = useRef(null);

function handleChange(e) {
  clearTimeout(timeoutRef.current);                   // cancel the previous pending search
  timeoutRef.current = setTimeout(() => {
    search(e.target.value);
  }, 300);
}
```

The timeout ID is remembered between keystrokes without causing a single extra render.

### Counting something you never display

```jsx
const clicksRef = useRef(0);

function handleClick() {
  clicksRef.current = clicksRef.current + 1;
  alert("You clicked " + clicksRef.current + " times!");
}
```

Anything you only read inside handlers (analytics counters, "has this happened yet?" flags) fits here.

### A guard that flips instantly

```jsx
const submittingRef = useRef(false);

async function handleSubmit() {
  if (submittingRef.current) return;     // a second call in the same run sees the change
  submittingRef.current = true;
  await sendForm();
  submittingRef.current = false;
}
```

State would still show the old snapshot until the next render. A ref changes at once.

### Reading the latest value inside delayed code

As in section 3, a ref lets a timer callback see the current value instead of the snapshot it was created in.

### How to decide

If the value appears in your JSX, it must be state. If it's only used behind the scenes, in handlers, use a ref.

---

## 6. Why not just a variable holding an object?

There are two versions of that idea, and both fail.

**Declared inside the component**

```jsx
function Stopwatch() {
  const ref = { current: null };    // a brand-new object on every render
}
```

It's recreated on every call, so it forgets, like any local variable.

**Declared outside the component**

```jsx
const ref = { current: null };      // one object for everyone

function Stopwatch() { /* uses ref */ }
```

This does persist, but it is shared by **every instance** of the component. Two `<Stopwatch />` on the page would overwrite each other's interval ID, and one Stop button would stop the wrong clock. It also never goes away when a component is removed.

`useRef` gives each component instance its own box, on its own slot. It is created with the instance and discarded with it.

---

## 7. Why the ref object stays the same across renders

It's the slot machine again. Each hook call reads the next slot on the shelf.

- **Render 1:** the slot is empty, so React creates `{ current: initialValue }`, stores it, and returns it.
- **Every later render:** the counter lands on that slot, finds the object, and returns the **same object**. The initial value is ignored, because it is only used when a slot is empty.

So the box is always the same object, and only its contents (`.current`) change. That is the opposite of state objects: for state you make a new object each update, and for a ref you keep one box and write into it.

---

## 8. Why a changed ref doesn't show on screen

```jsx
const countRef = useRef(0);

function handleClick() {
  countRef.current += 1;      // silent: no render is scheduled
}

return <p>{countRef.current}</p>;
```

Click the button and nothing changes. React never watches `ref.current`, so it doesn't know anything happened. The screen only picks up the new value the next time the component renders for some other reason, such as typing into an unrelated input with its own state. During that render the JSX reads `countRef.current`, finds the latest value, and the screen catches up.

That is why displayed values belong in state: state ties the change to a render, and a ref doesn't.

---

## 9. Rules for using refs

**Don't read or write `ref.current` during rendering.** Rendering must stay pure: the same inputs should give the same output. A value that can change silently makes a render unpredictable. Use refs in event handlers (and later, in effects).

The one exception is initialization:

```jsx
const ref = useRef(null);
if (ref.current === null) {
  ref.current = new ExpensiveThing();    // set once, on the first render only
}
```

**Avoid creating something expensive in the argument:**

```jsx
const ref = useRef(new ExpensiveThing());   // runs on every render; only the first result is kept
```

The initial value is ignored after the first render, but the expression is still evaluated each time. Use the `if (ref.current === null)` pattern above instead.

**Refs reset on remount.** A re-render keeps the same box, but if the component is removed and created again, it gets a brand-new box with the initial value. (See the remount vs re-render notes.)

---

## 10. Our questions, answered

**useRef vs useState?** State is storage plus a trigger and is a per-render snapshot. A ref is storage only, changed in place, and always current.

**Why does `useRef` return `{ current }` and not just the object or value?** Because the object is shared by reference, so your writes land on the shelf. A bare value would be a copy.

**Can we modify the object, and for what?** Yes, that's the purpose. Timer and interval IDs, debounce timeouts, counters and flags you never display, and latest-value reads in delayed code.

**Is the update instant?** Yes. There's no queue and no snapshot, so the next line of code already sees the new value.

**Why not a variable with an object instead of `useRef`?** Inside the component it's recreated each render, and outside it's shared by all instances. Only `useRef` is private to one instance and persistent.

**Why doesn't the ref object change on re-render?** The same slot is read each time and returns the same object. Only `.current` changes.

**Why didn't the screen update when `ref.current` changed?** Nothing told React to render. It showed up only when another state change caused a render that read the ref.

---

## 11. Common mistakes

**Showing a ref in JSX and expecting live updates**

```jsx
<p>{countRef.current}</p>        // stale until something else triggers a render
```

**Forgetting `.current`**

```jsx
const ref = useRef(0);
ref = 5;                         // wrong: tries to replace the box
ref.current = 5;                 // right
```

**Using a ref for something the screen depends on**
If a change should update the UI, it needs to be state.

**Reading or writing `ref.current` during rendering**

```jsx
function Bad() {
  countRef.current += 1;         // changes behavior depending on how often React renders
  return <p>Hi</p>;
}
```

**Expecting a ref to be a snapshot**
A ref always shows the latest value, even in delayed callbacks. That's often the reason to use one, but it surprises people who expect it to behave like state.

**Creating something expensive inside `useRef(...)`**

```jsx
useRef(new ExpensiveThing());    // a new one is built every render and thrown away
```

**Sharing one object across instances through an outer variable**
All instances would overwrite each other. Use `useRef` for per-instance storage.

---

## Quick recall

- A ref is storage that survives re-renders and never triggers one.
- `useRef(x)` returns the object `{ current: x }`, and you change `ref.current` directly.
- The object is shared by reference, which is why `current` exists.
- Updates are instant and in place. A ref is not a snapshot.
- Good uses: timer and interval IDs, debounce timeouts, counters and flags you don't display, latest-value reads.
- Anything shown on screen should be state.
- An outer variable is shared by all instances, and an inner one is recreated each render.
- The same object comes back every render because React reads the same slot.
- Don't read or write `ref.current` during rendering, except to initialize it once.
- Refs survive re-renders and reset on remounts.

---

## Self-check questions

1. What does a ref have that state doesn't, and what does state have that a ref doesn't?
2. Why does `useRef(0)` return an object instead of just `0`?
3. After `countRef.current += 1`, what does `console.log(countRef.current)` print on the very next line? What would `console.log(count)` print after `setCount(count + 1)`?
4. Why can't a Stop button reliably use a local variable to find an interval ID created by a Start button?
5. Why is a variable declared outside the component a bad replacement for `useRef`?
6. You render `{countRef.current}` and click a button that increments it. Nothing changes. What makes it update later, and why?
7. Why shouldn't you read or write `ref.current` while rendering?
8. A timeout set in a click handler reads `count` and `countRef.current` three seconds later. Which one is stale, and why?
9. Does a ref keep its value when the component re-renders? When it remounts?
