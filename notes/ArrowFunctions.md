# Section 7: Arrow Functions

Personal notes from Section 7 and Assignment 7.

## Lessons learned

- Arrow functions use `=>` and can be stored in variables.
- Type parameters and return values as needed. A single expression returns its value automatically. A block body needs `return` to return a value.
- Arrow functions use lexical `this` from the surrounding scope.
- Functions can be stored in arrays. In a loop, use `let` for the counter if each function should capture its own iteration value.

```typescript
const hello = (name: string): string => `Hello ${name}`;
const multiply = (a: number, b: number): number => a * b;
console.log(multiply(5, 8)); // 40
```

```typescript
const functions: (() => number)[] = [];
for (let i = 0; i < 3; i++) {
  functions.push(() => i);
}
console.log(functions.map(fn => fn())); // [0, 1, 2]
```

## Assignment 7

Check whether a number is prime using an arrow function. Stop when a divisor is found. Numbers below 2 and non-integers are not prime.

```typescript
const checkPrime = (n: number): void => {
  if (!Number.isInteger(n) || n < 2) {
    console.log(`${n} is not prime`);
    return;
  }
  for (let i = 2; i < n; i++) {
    if (n % i === 0) {
      console.log(`${n} is not prime`);
      return;
    }
  }
  console.log(`${n} is prime`);
};

checkPrime(7);  // 7 is prime
checkPrime(10); // 10 is not prime
```

## Learning with AI

AI helped turn the assignment into an arrow function and explain why `return` stops the loop when a divisor is found. Check cases such as 1, 2 and 10 in the console.
