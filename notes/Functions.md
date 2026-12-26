# Section 6: Functions

Personal notes from Section 6 and Assignment 6.

## Lessons learned

- Functions group reusable logic. Type parameters and return values explicitly when useful. Use `void` when no value is returned.
- `name?: string` makes a parameter optional. `name = "Guest"` provides a default when omitted or passed as `undefined`.
- Functions can be passed as arguments or returned from other functions. Anonymous functions can be stored in variables.
- Overloads define allowed call signatures. One implementation handles the supported types, often using `typeof` to distinguish them.
- `...numbers: number[]` collects any number of numeric arguments into an array. A rest parameter must be last.

## Small examples

```typescript
function add(a: number, b = 0): number {
  return a + b;
}
const apply = (fn: typeof add) => fn(2, 3);
console.log(apply(add)); // 5
```

```typescript
function product(...numbers: number[]): number {
  return numbers.reduce((result, n) => result * n, 1);
}
console.log(product(2, 3, 4)); // 24
```

## Assignment 6

Calculate the average of three scores and assign a grade with an `if / else` ladder.

```typescript
function calculateGrade(math: number, physics: number, chemistry: number): void {
  const average = (math + physics + chemistry) / 3;
  let grade: string;
  if (average < 70) {
    grade = "C";
  } else if (average < 90) {
    grade = "B";
  } else {
    grade = "A";
  }
  console.log(`Average: ${average}, Grade: ${grade}`);
}
calculateGrade(85, 90, 95); // Average: 90, Grade: A
```

Check boundary values such as 70 and 90. Compile in VS Code with `tsc.cmd assignment6.ts` and inspect the JavaScript output.

## Learning with AI

In the AI role play, I explained optional and default parameters, callbacks, returned functions, anonymous functions, overloads and rest parameters. Explaining when to use each helped me review the concepts before Assignment 6.
