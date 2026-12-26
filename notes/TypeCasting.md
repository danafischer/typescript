# Type Casting and Conversion

## Lessons learned

- Browser `prompt()` returns a string or `null`. The `+` operator can concatenate strings, so `"10" + 3` produces `"103"`.
- `parseInt(text, 10)` reads an integer and stops at the first invalid character. `parseFloat(text)` preserves decimals. Both can return `NaN`.
- `Number(text)` converts the whole string. Check empty input and cancellation before converting because they can become zero.
- `toString()` converts numbers, booleans and arrays to text. Array elements are comma separated by default.
- TypeScript type assertions such as `as` affect type checking and do not convert values at runtime.

## Small examples

```typescript
const input = "20.5";
console.log(parseInt(input, 10) + 3); // 23
console.log(parseFloat(input) + 3);  // 23.5

const courses = ["Angular", "React"];
const text = courses.toString(); // "Angular,React"
console.log(false.toString());   // "false"
```

## Object compatibility

TypeScript checks whether the source has the required members of the target type.

```typescript
interface Employee {
  id: number;
}

const e2 = { id: 123, name: "John" };
const e1: Employee = e2; // accepted
// e2 = e1; // error: e2 is const

let detailed = { id: 123, name: "John" };
// detailed = e1; // error: name is missing
```

Extra properties can be accepted through an existing variable. A fresh object literal may trigger an excess property error.

## Practice

Compile `numeric-casting.ts` or `object-casting.ts` with `tsc.cmd` and inspect the generated JavaScript. For browser examples, load the matching script in `index.html`.

## Learning with AI

I reviewed the course examples and compared string concatenation with numeric conversion. AI can help explain unexpected results and clarify structural type compatibility.
