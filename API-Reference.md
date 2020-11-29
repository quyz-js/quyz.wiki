## API Reference

### `afterEach(fn)`
Runs a function after each test in the context its called, 

```js

// the callback will run before test1, test2, test3

afterEach(()=>{
    console.log("after");
});

test("test 1", () => {});
test("test 1", () => {});

```

### `beforeEach(fn)`
### `configure(options)`
### `describe(title, fn)`