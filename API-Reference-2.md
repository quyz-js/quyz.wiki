## API Reference

### `afterEach(fn)`
Runs a function after each test in the context its finished. If a function is `async`, `afterEach` will be called after the promise resolves.
If the function is `async`, it will be resolved before moving to the next test.

```js

// the callback will run after 'async test 1', 'test 2', 'test 3'

afterEach(async ()=>{
    await someAsyncOperation()
    console.log("after");
});

test("async test 1", async () => {});
test("test 2", () => {});
test("test 3", () => {});
```
```js
// the callback will run after test1 and test2, but not after any of the grouped tests.

afterEach(()=>{
    console.log("after");
});

test("test 1", () => {});

describe("grouped", () => {
    test("grouped test 1", () => {});
    test("grouped test 2", () => {});
});

test("test 2", () => {});
```

Note: If the `bubbleHooks` option is set to `true`, `beforeEach` and `afterEach` will be called after each test in it's own context **and any tests in child contexts**. <br>
Example:
```js
// the callback will run after test1 and test2, and after each of the grouped tests.

afterEach(()=>{
    console.log("after");
});

test("test 1", () => {});

describe("grouped", () => {
    test("grouped test 1", () => {});
    test("grouped test 2", () => {});
});

test("test 2", () => {});
```

### `beforeEach(fn)`
### `configure(options)`
### `describe(title, fn)`
### `it(title, fn`