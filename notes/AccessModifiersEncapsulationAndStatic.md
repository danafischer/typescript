# Section 12: Access Modifiers, Encapsulation and Static

Personal notes from Section 12 and Assignment 11.

## Lessons learned

- `public` is the default in TypeScript classes. `private` restricts access to the declaring class during type checking.
- `readonly` allows initialization at declaration or in the constructor and prevents later reassignment. It can be combined with `private`.
- Encapsulation keeps state private and exposes controlled access through getters and setters. A setter can validate a value before assigning it.
- `static` properties and methods belong to the class. Access them with the class name without creating an instance.

## Small examples

```typescript
class Account {
  private balanceValue = 0;
  static currency = "EUR";

  get balance(): number { return this.balanceValue; }
  set balance(value: number) {
    if (value >= 0) this.balanceValue = value;
  }
}

const account = new Account();
account.balance = 50;
console.log(account.balance, Account.currency); // 50 EUR
```

## Assignment 11

Refactor the event management classes from Assignment 9. Make all fields private and add getters and setters for each property.

- `Organizer` has `id` and `name`.
- `Event` has `id`, `name`, `description`, `startTime` and `endTime`.
- `Venue` has `id`, `name`, `description` and `address`.

IDs are numbers and the other fields are strings. The organizer shows the pattern used for all three classes.

```typescript
class Organizer {
  constructor(private _id: number, private _name: string) {}

  get id(): number { return this._id; }
  set id(value: number) { this._id = value; }
  get name(): string { return this._name; }
  set name(value: string) { this._name = value; }
}

const organizer = new Organizer(1, "Tech Team");
organizer.name = "QA Team";
console.log(organizer.name); // QA Team
```

## Learning with AI

I reviewed access modifiers and encapsulation through the course and Assignment 11. The AI discussion helped me check my understanding of `private readonly`, accessor validation and static members.
