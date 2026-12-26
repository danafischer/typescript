# Section 10: Classes

Personal notes from Section 10 and Assignment 9.

## Lessons learned

- A class defines properties and methods. Unlike an interface, it exists at runtime.
- The constructor initializes an instance created with `new`. Use `this` inside the class and dot notation to access properties or call methods.
- `for...in` lists enumerable keys. Use `typeof` to identify functions and skip them. `instanceof` checks whether an object belongs to a class.
- A class can use `implements` to check an interface contract. Missing required properties or methods cause a TypeScript error.

## Small example

```typescript
interface Displayable {
  display(): void;
}

class Passenger implements Displayable {
  constructor(public name: string) {}
  display(): void {
    console.log(this.name);
  }
}

const passenger = new Passenger("Alex");
passenger.display();
console.log(passenger instanceof Passenger); // true
```

## Assignment 9

Create an organizer, event and venue. Initialize their properties with constructors and call each display method.

```typescript
class Organizer {
  constructor(public id: number, public name: string) {}
  display(): void {
    console.log(this.id, this.name);
  }
}

class Event {
  constructor(
    public id: number, public name: string,
    public description: string, public startTime: string,
    public endTime: string
  ) {}
  display(): void {
    console.log(this.id, this.name, this.description, this.startTime, this.endTime);
  }
}

class Venue {
  constructor(
    public id: number, public name: string,
    public description: string, public address: string
  ) {}
  display(): void {
    console.log(this.id, this.name, this.description, this.address);
  }
}

const organizer = new Organizer(1, "Tech Team");
const event = new Event(2, "Workshop", "TypeScript basics", "09:00", "12:00");
const venue = new Venue(3, "Vienna Center", "Conference room", "Vienna");

organizer.display();
event.display();
venue.display();
```

## Learning with AI

I reviewed constructors, `this`, `new` and `implements` in the AI role play. The discussion helped me check my understanding of missing interface members and compile-time errors.
