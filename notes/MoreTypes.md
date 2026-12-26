# Section 16: More Types

Personal notes from the Map, Set, regular expression and Date lessons.

## Lessons learned

- `Map<K, V>` stores key-value pairs. Use `set()`, `get()`, `has()`, `delete()` and `clear()`. Read `size` for the number of entries.
- `keys()`, `values()` and `entries()` return iterators. Use `for...of` to loop through a map.
- `Set<T>` stores unique values. Use `add()`, `has()`, `delete()`, `clear()` and `size`.
- Regular expressions match text patterns. `test()` returns a boolean. `match()` returns match information or `null`.
- `Date` represents a point in time. `getDay()` returns the weekday (0 for Sunday), while `getDate()` returns the day of the month. `setDate()` changes the day.

## Small examples

```typescript
const scores = new Map<string, number>([["John", 90], ["Bob", 80]]);
scores.set("Alex", 95);
console.log(scores.get("John")); // 90
for (const [name, score] of scores) console.log(name, score);

const courses = new Set(["React", "Angular", "React"]);
console.log(courses.size); // 2
```

```typescript
const phone = "1234567890";
console.log(/^\d{10}$/.test(phone)); // true

const password = "Test123";
console.log(/^(?=.*[A-Z])\w{4,10}$/.test(password)); // true

const date = new Date("2025-12-23");
console.log(date.getUTCDate()); // 23
```

Use anchors when the whole input must match. These patterns are practice examples and do not provide full password security.

## Practice

Compile with `tsc.cmd` and inspect the console. If collection types are missing, check the TypeScript `target` and `lib` settings.

## Learning with AI

I reviewed the course examples for collections, validation and dates. AI can help explain pattern boundaries and check the results for alternative inputs.
