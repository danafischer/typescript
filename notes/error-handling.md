# Section 18: Error Handling

## Lessons learned

- Runtime errors can interrupt execution when they are not handled. Handling them lets the application respond and continue when appropriate.
- Put code that may throw in a `try` block. The `catch` block handles the thrown value.
- Use `finally` for cleanup, such as closing a connection. It runs after the try/catch flow even when an error is rethrown, during normal execution.
- Use `throw new Error(message)` to report a problem explicitly. JavaScript division by zero does not itself throw, so the example checks for zero.
- Built-in error types include `TypeError` and `RangeError`. Use `instanceof` to handle specific types and rethrow unexpected errors when appropriate.
- A custom error class can extend `Error` and call `super(message)`. A distinct name can make it easier to identify in logs.

## Small examples

Handling a division error

```ts
function divide(a: number, b: number): number {
  if (b === 0) {
    throw new Error("Cannot divide by zero");
  }
  return a / b;
}

try {
  console.log(divide(10, 0));
} catch (error) {
  if (error instanceof Error) {
    console.log(error.message);
  } else {
    throw error;
  }
} finally {
  console.log("Division finished");
}

console.log(divide(20, 4));
```

Handling specific errors

```ts
function checkCount(count: number): void {
  if (!Number.isInteger(count)) {
    throw new TypeError("Count must be an integer");
  }
  if (count < 0) {
    throw new RangeError("Count must be non-negative");
  }
}

try {
  checkCount(-1);
} catch (error) {
  if (error instanceof TypeError) {
    console.log("Type error:", error.message);
  } else if (error instanceof RangeError) {
    console.log("Range error:", error.message);
  } else {
    throw error;
  }
}
```

Creating a custom error

```ts
class CustomError extends Error {
  constructor(message: string) {
    super(message);
    this.name = "CustomError";
  }
}

try {
  throw new CustomError("Invalid operation");
} catch (error) {
  if (error instanceof CustomError) {
    console.log("Caught custom error:", error.message);
  } else {
    throw error;
  }
}
```

## Learning with AI

I reviewed the try/catch examples and used the quiz and discussion to check my understanding of `throw`, `instanceof` and custom errors.
