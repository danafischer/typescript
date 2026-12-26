# Section 11: Inheritance

Personal notes from Section 11 and Assignment 10.

## Lessons learned

- `extends` lets a child class reuse accessible properties and methods from a parent class.
- `super()` calls the parent constructor. In a derived constructor, call it before accessing `this`.
- A child can add properties and methods or override an inherited method. `override` makes the intent explicit.
- Inheritance supports reuse and DRY. Check the **is-a** relationship first. A laptop is a device, for example.
- Keep shared behavior in the parent when it makes sense for the children. Avoid forcing unrelated features into the base class.

## Assignment 10

Create a touchscreen laptop with shared settings and actions. HP and Dell extend it, add their own boolean property, and override `scroll()`. Both reuse `click()`.

```typescript
class TouchscreenLaptop {
  constructor(
    public ram: number,
    public hardDisk: number,
    public processor: string
  ) {}

  scroll(): void { console.log("Scrolling"); }
  click(): void { console.log("Clicking"); }
}

class HPLaptop extends TouchscreenLaptop {
  constructor(ram: number, disk: number, cpu: string,
    public selfRecovery: boolean) {
    super(ram, disk, cpu);
  }

  override scroll(): void { console.log("Scrolling on HP"); }

  display(): void {
    console.log(this.ram, this.hardDisk, this.processor, this.selfRecovery);
  }
}

class DellLaptop extends TouchscreenLaptop {
  constructor(ram: number, disk: number, cpu: string,
    public mobileAccess: boolean) {
    super(ram, disk, cpu);
  }

  override scroll(): void { console.log("Scrolling on Dell"); }

  display(): void {
    console.log(this.ram, this.hardDisk, this.processor, this.mobileAccess);
  }
}

const hp = new HPLaptop(16, 512, "Intel i7", true);
const dell = new DellLaptop(32, 1024, "Intel i9", false);

hp.display();
hp.scroll();
hp.click();
dell.display();
dell.scroll();
dell.click();
```

## Learning with AI

I reviewed inheritance through the course examples and Assignment 10. AI helped me check the use of `super()` and method overriding and clarify why both laptops can reuse `click()`.
