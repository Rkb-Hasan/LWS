# Remount vs Re-render — An Anatomy

> A re-render keeps the body and rewrites the plan. A remount replaces the body.
> This page dissects one component, label by label, so you can see exactly which parts survive each event and which parts don't.

---

## Plate 1: The specimen and its parts

Take a single `<Counter />` on a page. Under the skin it has five layers, plus an identity tag.

```
  [1] FUNCTION    function Counter() { ... }
        │         the blueprint: one piece of code, shared by every Counter
        │
        ▼  React creates one living copy for each place on the page
  [2] INSTANCE    the living component
        │
        ├── [3] SLOTS    state, refs ... (the shelf: React's memory for this instance)
        │
        ▼  each render, the function runs and returns...
  [4] ELEMENTS    plain JS objects describing the UI (a photograph, rebuilt every render)
        │
        ▼  commit
  [5] DOM NODES   the real <button>, <p> ... (the body the browser shows)

  [6] IDENTITY TAG   type + position in the tree + key
```

What each part is:

- **[1] The function** is just code. It's the same for every Counter on the page, and it doesn't hold any data.
- **[2] The instance** is the living thing React creates for one place in the tree. It's what "mounted" means.
- **[3] The slots** hold the instance's state and refs. Each instance has its own row.
- **[4] The elements** are plain objects built by `createElement` during the render. They are thrown away and rebuilt each time.
- **[5] The DOM nodes** are the real thing on the screen.
- **[6] The identity tag** is how React decides "is this the same instance as last time?"

Keep this picture. Everything below is a question about which of these parts get replaced.

---

## Plate 2: The identity tag

React has no names for instances. After each render, to decide whether it's looking at the same specimen or a new one, it checks three things:

1. **Type:** is it the same component (or the same element type, like `div`)?
2. **Position:** is it in the same place in the tree?
3. **Key:** if a key was given, is it the same key?

> Same type + same position + same key → **the same instance** → state and refs are preserved.
> Anything different → **a different specimen** → the old one is destroyed and a new one is created.

That is the whole difference between a re-render and a remount. Every example later on is this rule applied to a situation.

---

## Plate 3: Dissecting a re-render

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  const clicksRef = useRef(0);

  return <button onClick={() => setCount(count + 1)}>Clicked {count}</button>;
}
```

You click the button. Here is what happens to each part:

- **[1] Function:** called again.
- **[2] Instance:** the **same** instance. Nothing was created or destroyed.
- **[3] Slots:** kept. The `useState` call reads slot 0 and gets the updated count, and `useRef` reads slot 1 and gets the same box.
- **[4] Elements:** a brand-new set is built from the new state.
- **[5] DOM nodes:** React compares the new elements with the old ones and patches only what differs, here the button's text. The button itself stays.
- **[6] Identity:** unchanged, which is why everything above survived.

A re-render is the cheap, everyday event: a fresh plan on the same body.

---

## Plate 4: Dissecting a remount

A remount is really two events in a row: an **unmount** (the old instance dies), then a **mount** (a new one is born).

Now imagine the identity tag changes, for example the `<Counter />` is removed and later added back:

- **[1] Function:** same code, called again, but for a different instance.
- **[2] Instance:** the old one is **destroyed**. A new one is created.
- **[3] Slots:** the old row is **thrown away**, state and refs both. The new row starts empty, so `useState(0)` and `useRef(...)` use their initial values again.
- **[4] Elements:** built fresh.
- **[5] DOM nodes:** the old nodes are **removed**, and new ones are created and inserted. Anything the browser was holding on those nodes (typed text, focus, scroll position, a playing video) is gone.
- **[6] Identity:** changed. That is the cause.

A remount is the heavy event: a new specimen replaces the old.

---

## Plate 5: Side by side

```
                  RE-RENDER                  REMOUNT
                  ─────────                  ───────
function          runs again                 runs again
instance          SAME                       NEW (old one destroyed)
state and refs    kept                       reset to initial values
elements          rebuilt                    rebuilt
DOM nodes         patched in place           removed, then created fresh
typed text        kept                       lost
cost              light                      heavier
cause             state or props changed     identity tag changed
```

Notice the function runs again in both cases. The question is never "did it run?" but "did the instance live on?"

---

## Plate 6: What causes a remount

Each cause below is a way of changing the identity tag.

### Cause 1: the component is added or removed

```jsx
{show && <Counter />}
```

Flip `show` to `false` and the instance is unmounted, and its state is gone. Flip it back and a new instance mounts with `count = 0`. Compare this with hiding using CSS, where the instance stays alive and keeps its state:

```jsx
<div style={{ display: show ? "block" : "none" }}>
  <Counter />
</div>
```

### Cause 2: a different type at the same position

```jsx
{isPaused ? <p>Paused</p> : <Counter />}
```

Both branches occupy the same spot, but `<p>` and `<Counter />` are different types. Switching between them destroys one and creates the other, so the counter resets each time.

The same happens with a changed wrapper:

```jsx
{isFancy ? <div><Counter /></div> : <section><Counter /></section>}
```

The `Counter` is the same, but its parent changed from `div` to `section`. That changes its place in the tree, so it's a new identity.

### Cause 3: the key changes

```jsx
<Chat key={contact.id} contact={contact} />
```

Select a different contact and the key changes, so React treats it as a different specimen. The half-typed message for the previous contact disappears with the old instance.

### Cause 4: a component defined inside another component

```jsx
function Parent() {
  const [text, setText] = useState("");

  function Child() {                    // a NEW function on every render of Parent
    return <input />;
  }

  return (
    <>
      <input value={text} onChange={e => setText(e.target.value)} />
      <Child />
    </>
  );
}
```

Each render of `Parent` creates a brand-new `Child` function. To React, a new function is a different type, so `Child` is unmounted and remounted on every keystroke. Whatever you typed into `Child`'s input is lost each time `Parent` re-renders. The fix is to define components at the top level of the file.

---

## Plate 7: When the identity stays the same

The reverse cases are just as important, because they explain why state sometimes survives when you didn't expect it.

**The same component in both branches of a ternary, at the same position**

```jsx
{isFancy ? <Counter isFancy={true} /> : <Counter isFancy={false} />}
```

Same type, same position, no key, so this is the **same instance** and its state is preserved. Only the props change. If you want a reset here, add different keys.

**Two instances in different positions**

```jsx
<Counter />
<Counter />
```

Different positions, so two separate instances with two separate rows of slots. Clicking one never affects the other.

**Reordering items without keys**
Without keys, React identifies list items by position, so state sticks to the slot rather than to the item. That's why list items need stable keys.

---

## Plate 8: Using remounts on purpose

**Resetting a form when its subject changes**

```jsx
<ProfileForm key={userId} userId={userId} />
```

Changing the key throws away every piece of state and every DOM node in one move, with no extra code. It also avoids the clumsier approach of resetting each state variable by hand.

**Keeping state alive when something is hidden**
If you don't want to lose state when hiding a component, don't unmount it. Either hide it with CSS, or lift the state into a parent that stays mounted.

---

## Plate 9: Pathologies (common mistakes)

**Defining a component inside another component**
Typed text vanishes every render, as in Cause 4. Move the component out to the top level.

**Using a random key**

```jsx
<Counter key={Math.random()} />      // a new identity every render: remounts every time
```

Keys should be stable. Change them only when you mean "this is a different thing now."

**Using the array index as a key in a list that changes**
State sticks to the position, not the item, so after inserting at the top, items show each other's state.

**Wrapping a component in a different element conditionally**

```jsx
{isActive ? <div><Form /></div> : <Form />}   // Form remounts every time isActive flips
```

The position in the tree changed, so the form is a new instance and its state is lost.

**Assuming that "my function ran again" means "I remounted"**
The function runs on every render. A remount only happens when the instance is replaced.

**Expecting refs to survive a remount**
Refs, like state, live in the slots. A remount discards them.

---

## Quick recall

- Re-render: the function runs again, the instance lives on, and slots (state and refs) are kept. Elements are rebuilt and the DOM is patched in place.
- Remount: an unmount followed by a mount. The instance is destroyed, the slots are thrown away, and the DOM nodes are removed and recreated.
- The identity tag decides which one happens: type + position + key.
- Remount causes: adding or removing the component, a different type at the same position, a changed key, and a component defined inside another component.
- The same component in the same position, even across the branches of a ternary, is the same instance.
- Changing a key on purpose is a clean way to reset everything.
- The function runs on both events. The difference is whether the instance survived.

---

## Dissection questions

1. Name the six labeled parts of a component from Plate 1. Which ones survive a re-render, and which ones survive a remount?
2. What three things make up the identity tag?
3. In `{isPaused ? <p>Paused</p> : <Counter />}`, what happens to the counter's state each time you toggle, and why?
4. In `{isFancy ? <Counter isFancy /> : <Counter />}`, does the state reset when `isFancy` flips? Why or why not?
5. A `Child` component is defined inside `Parent`. You type into `Child`'s input and then type into `Parent`'s input. What happens to the text in `Child`, and why? Use the words re-render and remount.
6. How can you reset every state variable in a form with a single prop change?
7. Why does `<Counter key={Math.random()} />` defeat the purpose of state?
8. If you want a hidden panel to keep its state, which two approaches avoid a remount?
9. A component function ran twice in the console. Does that prove it was remounted? Why not?
