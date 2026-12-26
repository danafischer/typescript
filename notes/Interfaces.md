# Section 9: Interfaces

Personal notes from Section 9 and Assignment 8.

## Lessons learned

- An interface describes the shape of an object. Use `const book: Book` to check its required properties and types.
- Use `?` for optional properties and `extends` to reuse or expand an interface.
- Interfaces can describe methods and function signatures, including parameter and return types.
- A numeric index signature such as `[index: number]: string` describes string elements in an array. A string index signature such as `[key: string]: number` describes a dictionary of numeric values.
- Interfaces are removed when TypeScript compiles to JavaScript. They do not validate runtime data. Use `noEmitOnError: true` to prevent output on compiler errors.

## Small examples

```typescript
interface Search {
  (query: string): number;
}
const count: Search = query => query.length;
```

```typescript
interface Scores {
  [subject: string]: number;
}
const scores: Scores = { math: 85, physics: 90 };
```

## Assignment 8

Define a `Book` interface and use it to type an object.

```typescript
interface Book {
  title: string;
  ISBN: string;
  description: string;
  price: number;
}

const book: Book = {
  title: "TypeScript Basics",
  ISBN: "ISBN123456",
  description: "An introduction to TypeScript",
  price: 29.99
};
```

## Learning with AI

I used the role play to explain interfaces in my own words and review optional properties, extension, and function and array types. The discussion reinforced the difference between compile-time checks and runtime validation.
