# Section 5: Objects and Arrays

Personal notes from Section 5 and the VS Code exercises.

## Objects

- Objects store related data as key-value pairs. Access properties with dot notation (`employee.name`) or brackets (`employee["name"]`).
- `for...in` iterates over enumerable property keys. Use `employee[key]` to read the value. In TypeScript, `keyof typeof employee` can describe the known keys.
- Object destructuring extracts properties into variables, for example `const { id, name, salary } = employee`.

## Arrays

- Use `string[]` or `number[]` to specify element types. Access elements by index starting at 0.
- `for` with `i < array.length` visits each element. `for...of` gives values directly.
- `push()` adds to the end and `pop()` removes and returns the last element. Both change the array.
- `slice()` returns a portion without changing the original. `splice()` removes or inserts elements in the original array.
- `join()` and `toString()` convert elements to text. `join()` lets you choose the separator.
- Array destructuring assigns elements by position, for example `const [first, second] = items`. Order matters.

## Practice

- Assignment 4 used an employee object, `for...in` and object destructuring.
- Assignment 5 used a typed vaccine array, `push()`, a loop and array destructuring.
- In VS Code, `tsc.cmd assignment4.ts` compiles the file to JavaScript. The browser console can show output when the generated script is loaded by `index.html`.

## Small examples

```typescript
const employee = { id: 101, name: "John Doe", salary: 75000 };
const { name, salary } = employee;
console.log(name, salary); // John Doe 75000
```

```typescript
const vaccines: string[] = ["Johnson & Johnson", "Pfizer"];
vaccines.push("Moderna");
const [first, second, third] = vaccines;
console.log(third); // Moderna
```

## Learning with AI

AI helped me turn the exercises into short examples and clarify how destructuring works. I can check the output in the browser console and compare it with my expectations.
