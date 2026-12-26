# Section 15: Modules

Personal notes from the modules lessons.

## Lessons learned

- ES modules organize code into files with explicit imports and exports. TypeScript supports this syntax and can emit CommonJS or ES modules depending on configuration.
- Named exports use `export` and are imported with braces. Use `as` to rename an import.
- `import * as C` brings exported members into a namespace.
- A module can have one default export. Import it without braces using a local name of your choice. Named exports can be imported alongside it.
- Classes and interfaces can also be exported. A class can be instantiated with `new`. Interfaces are used for type checking.

## Function example

`calc.ts`

```typescript
export function add(x: number, y: number): number {
  return x + y;
}
export function sub(x: number, y: number): number {
  return x - y;
}
```

`calc-user.ts`

```typescript
import { add as sum, sub } from "./calc";

console.log(sum(2, 3)); // 5
console.log(sub(10, 5)); // 5
```

Alternatively, use `import * as C from "./calc"` and call `C.add(2, 3)`.

## Class and default export

`calculator.ts`

```typescript
export default class Calculator {
  add(x: number, y: number): number { return x + y; }
  sub(x: number, y: number): number { return x - y; }
}
```

`calculator-user.ts`

```typescript
import Calculator from "./calculator";

const calc = new Calculator();
console.log(calc.add(2, 3)); // 5
```

## Running the example

With a CommonJS build, compile `calc.ts` and `calc-user.ts` using `tsc.cmd calc.ts calc-user.ts --module commonjs`, then run `node calc-user.js` in the project folder. The Node package configuration must also treat the output as CommonJS.

## Learning with AI

I reviewed the different import and export forms through the calculator examples. AI can help explain missing export errors and check whether an import matches a named or default export.
