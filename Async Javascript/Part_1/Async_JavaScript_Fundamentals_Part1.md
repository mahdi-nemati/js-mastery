# Async JavaScript Fundamentals (Part 1)

## JavaScript is Single-Threaded

JavaScript has a single Call Stack. Only one piece of JavaScript code can execute at a time.

```js
function a() {
  b();
}

function b() {
  c();
}

function c() {
  console.log("Hello");
}

a();
```

Execution Order:

```text
Global
↓
a
↓
b
↓
c
```

---

## Why Async Exists

Some operations take time and should not block the Call Stack:

- Timers (`setTimeout`, `setInterval`)
- Network requests (`fetch`)
- DOM events (`click`, `keydown`)
- File system operations (Node.js)

These operations are delegated to the runtime environment (Browser or Node.js).

---

## JavaScript Runtime Components

```text
Call Stack
    ↓
Browser APIs / Node APIs
    ↓
Task Queue
    ↓
Event Loop
```

---

## Call Stack

The Call Stack is where JavaScript executes functions.

```js
console.log("A");
console.log("B");
console.log("C");
```

Output:

```text
A
B
C
```

---

## Browser APIs

JavaScript itself does not implement:

```js
setTimeout()
fetch()
addEventListener()
```

These APIs are provided by the Browser or Node.js runtime.

Example:

```js
setTimeout(() => {
  console.log("Done");
}, 1000);
```

JavaScript registers the timer and immediately continues execution.

---

## Task Queue

When an async operation completes, its callback is placed into the Task Queue.

```text
Browser API
     ↓
Task Queue
```

The callback is ready to run, but it does not execute immediately.

---

## Event Loop

The Event Loop continuously checks:

1. Is the Call Stack empty?
2. Does the Task Queue contain tasks?

If both conditions are satisfied, it moves the next task into the Call Stack.

Pseudo-code:

```js
while (true) {
  if (callStack.isEmpty()) {
    pushNextTask();
  }
}
```

---

## Important Mental Model

Incorrect:

```text
setTimeout(fn, 1000)
=
Execute fn after exactly 1000ms
```

Correct:

```text
Wait at least 1000ms
↓
Move callback to Task Queue
↓
Execute only when Call Stack becomes empty
```

---

## Example 1

```js
console.log("1");

setTimeout(() => {
  console.log("3");
}, 0);

console.log("2");
```

Output:

```text
1
2
3
```

Explanation:

1. `1` is printed.
2. Timer is registered.
3. `2` is printed.
4. Script finishes.
5. Event Loop moves callback into the Call Stack.
6. `3` is printed.

---

## Example 2

```js
console.log("A");

setTimeout(() => {
  console.log("B");
}, 0);

setTimeout(() => {
  console.log("C");
}, 0);

console.log("D");
```

Output:

```text
A
D
B
C
```

Reason:

```text
Task Queue = FIFO
(First In First Out)
```

The callback for `B` enters the queue before the callback for `C`.

---

## Example 3

```js
console.log("A");

setTimeout(() => {
  console.log("B");
}, 1000);

console.log("C");

while (true) {}
```

Output:

```text
A
C
```

`B` is never printed.

Reason:

```text
Call Stack never becomes empty.
```

The callback remains stuck in the Task Queue forever.

---

## Callbacks

Callbacks were the original way to handle asynchronous operations.

```js
getUser(id, (user) => {
  console.log(user);
});
```

---

## Callback Hell

```js
getUser(id, (user) => {
  getPosts(user.id, (posts) => {
    getComments(posts[0].id, (comments) => {
      getLikes(comments[0].id, (likes) => {
        console.log(likes);
      });
    });
  });
});
```

Problems:

- Deep nesting
- Difficult error handling
- Hard maintenance
- Inversion of control

---

## Inversion of Control

When passing a callback:

```js
doSomething(callback);
```

You hand control of execution to another piece of code.

You must trust that it:

- Executes the callback
- Executes it exactly once
- Handles errors correctly

---

## Common Misconceptions

### ❌ JavaScript executes async operations

✅ Browser or Node.js executes them.

---

### ❌ `setTimeout(fn, 0)` executes immediately

✅ The callback is only scheduled.

---

### ❌ Event Loop is a queue

✅ Event Loop is a coordination mechanism.

---

### ❌ Callback executes as soon as timer finishes

✅ Callback first enters the Task Queue and waits for an empty Call Stack.

---

## Senior Engineer Mental Model

Always visualize:

```text
Call Stack
      ↓
Browser APIs
      ↓
Task Queue
      ↓
Event Loop
      ↓
Call Stack
```

Everything in Async JavaScript builds on top of this cycle.

---

## Next Topics

- Microtask Queue
- Promises
- Async/Await
- Promise Utilities
- Concurrency Patterns

The next major concept is understanding the difference between:

```text
Task Queue
vs
Microtask Queue
```

This is the foundation for understanding Promises and modern asynchronous JavaScript.
