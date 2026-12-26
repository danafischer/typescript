# Section 17: Decorators

## Lessons learned

- A decorator adds metadata or changes behavior associated with a class or class member. The `@` syntax applies it.
- In the legacy TypeScript model, decorators can target classes, methods, properties, accessors and parameters.
- Decorator factories accept options and return a decorator. This makes the same decorator reusable with different settings.
- Angular uses decorators such as `@Component`, `@Injectable` and `@Input` to provide framework metadata.
- For legacy decorators, expressions are evaluated top to bottom and stacked decorators are applied bottom to top. Parameter decorators are applied before the corresponding method decorator. Instance members are processed before static members, and class decorators after members.
- Enable legacy decorators with `experimentalDecorators` in `tsconfig.json`. `emitDecoratorMetadata` is optional and emits type metadata for supported declarations, often used with `reflect-metadata`.

## Small examples

A class decorator factory

```ts
function Label(label: string) {
  return function (target: Function): void {
    console.log(label, target.name);
  };
}

@Label("Report")
class ReportService {}
```

A method decorator

```ts
function LogMethod(
  target: object,
  key: string | symbol,
  descriptor: PropertyDescriptor
): void {
  console.log("Method:", key);
}

class Printer {
  @LogMethod
  print(): void {
    console.log("Printing");
  }
}
```

Legacy configuration in `tsconfig.json`

```json
{
  "compilerOptions": {
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

The standard decorators supported by TypeScript 5 and later have different signatures and behavior. They do not support parameter decorators. These examples use the legacy model.

## Learning with AI

I used the discussion to review decorator types, execution order and configuration. The examples helped me connect decorator factories with the metadata used in Angular.
