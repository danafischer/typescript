# Section 13: Polymorphism

Personal notes from the polymorphism lesson.

## Lessons learned

- Polymorphism means a parent type can refer to instances of different child classes.
- When I call an overridden method through the parent type, the actual object's implementation runs at runtime.
- `extends` shares the base structure. `super()` initializes the parent, and `super.print()` calls the parent method.
- An array of `Employee` can hold managers, leads and developers. A loop can call `print()` on each without checking its specific class.

## Example

```typescript
class Employee {
  constructor(
    public firstName: string,
    public lastName: string,
    public designation: string
  ) {}

  print(): void {
    console.log("Employee details");
  }
}

class Manager extends Employee {
  override print(): void {
    super.print();
    console.log(`${this.firstName} ${this.lastName} - ${this.designation}`);
  }
}

class Lead extends Employee {
  override print(): void {
    super.print();
    console.log(`${this.firstName} ${this.lastName} - ${this.designation}`);
  }
}

class Developer extends Employee {
  override print(): void {
    super.print();
    console.log(`${this.firstName} ${this.lastName} - ${this.designation}`);
  }
}

const employees: Employee[] = [
  new Manager("John", "Ferguson", "Manager"),
  new Lead("Doug", "Bailey", "Lead"),
  new Developer("Alex", "Taylor", "Developer")
];

for (const employee of employees) {
  employee.print();
}
```

Compile `poly.ts` with `tsc.cmd poly.ts` and load `poly.js` in `index.html`. The browser console shows the shared heading followed by each employee's details.

## Learning with AI

I reviewed inheritance and overriding in the course example. The key distinction is that the array's declared type is `Employee[]`, while each instance determines which `print()` runs.
