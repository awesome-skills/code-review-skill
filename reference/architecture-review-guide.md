# Architecture Review Guide

An architecture design review guide to help assess whether a codebase's architecture is sound and whether its design is appropriate.

## SOLID Principles Checklist

### S - Single Responsibility Principle (SRP)

**Checkpoints:**
- Does this class/module have only one reason to change?
- Do all the methods in the class serve the same purpose?
- Could you describe this class to a non-technical person in a single sentence?

**Signals to look for during code review:**
```
⚠️ Class names contain generic words like "And", "Manager", "Handler", "Processor"
⚠️ A class exceeds 200-300 lines of code
⚠️ A class has more than 5-7 public methods
⚠️ Different methods operate on completely different data
```

**Review questions:**
- "What responsibilities does this class have? Can it be split?"
- "If requirement X changes, which methods need to change? What about requirement Y?"

### O - Open/Closed Principle (OCP)

**Checkpoints:**
- When adding new functionality, do you need to modify existing code?
- Can new behavior be added through extension (inheritance, composition)?
- Are there large if/else or switch statements to handle different types?

**Signals to look for during code review:**
```
⚠️ switch/if-else chains handling different types
⚠️ Adding new functionality requires modifying a core class
⚠️ Type checks (instanceof, typeof) scattered throughout the code
```

**Review questions:**
- "If I want to add a new type of X, which files need to change?"
- "Will this switch statement grow as new types are added?"

### L - Liskov Substitution Principle (LSP)

**Checkpoints:**
- Can a subclass be used as a complete substitute for its parent class?
- Does a subclass change the expected behavior of parent methods?
- Does a subclass throw exceptions that the parent does not declare?

**Signals to look for during code review:**
```
⚠️ Explicit type casting
⚠️ Subclass methods throw NotImplementedException
⚠️ Subclass methods are empty or only return
⚠️ Places using the base class need to check the concrete type
```

**Review questions:**
- "If I replace the parent with the subclass, does the caller's code need to change?"
- "Does this method's behavior in the subclass honor the parent's contract?"

### I - Interface Segregation Principle (ISP)

**Checkpoints:**
- Is the interface small and focused enough?
- Are implementing classes forced to implement methods they don't need?
- Do clients depend on methods they don't use?

**Signals to look for during code review:**
```
⚠️ Interface has more than 5-7 methods
⚠️ Implementing classes have empty methods or throw NotImplementedException
⚠️ Interface names are too broad (IManager, IService)
⚠️ Different clients only use a subset of the interface's methods
```

**Review questions:**
- "Are all methods of this interface used by every implementing class?"
- "Can this large interface be split into smaller, focused interfaces?"

### D - Dependency Inversion Principle (DIP)

**Checkpoints:**
- Do high-level modules depend on abstractions rather than concrete implementations?
- Is dependency injection used instead of directly instantiating objects with `new`?
- Are abstractions defined by high-level modules rather than low-level modules?

**Signals to look for during code review:**
```
⚠️ High-level modules directly `new` concrete classes from low-level modules
⚠️ Importing concrete implementation classes instead of interfaces/abstract classes
⚠️ Configuration and connection strings hard-coded in business logic
⚠️ Hard to write unit tests for a class
```

**Review questions:**
- "Can this class's dependencies be replaced with mocks during testing?"
- "If I change the database/API implementation, how many places need to change?"

---

## Architectural Anti-Patterns

### Fatal Anti-Patterns

| Anti-Pattern | Signal | Impact |
|--------|----------|------|
| **Big Ball of Mud** | No clear module boundaries; any code can call any other code | Hard to understand, modify, and test |
| **God Object** | A single class takes on too many responsibilities, knows too much, does too much | High coupling, hard to reuse and test |
| **Spaghetti Code** | Tangled control flow, goto or deep nesting, hard to trace execution paths | Hard to understand and maintain |
| **Lava Flow** | Old code no one dares touch, lacking documentation and tests | Technical debt accumulates |

### Design Anti-Patterns

| Anti-Pattern | Signal | Recommendation |
|--------|----------|------|
| **Golden Hammer** | Using the same technology/pattern for every problem | Choose the right solution for each problem |
| **Gas Factory (Over-Engineering)** | Solving simple problems with complex solutions, overusing design patterns | Follow YAGNI; start simple, then add complexity |
| **Boat Anchor** | Unused code written for "might need it in the future" | Delete unused code; write it when needed |
| **Copy-Paste Programming** | The same logic appears in multiple places | Extract a shared method or module |

### Review Questions

```markdown
🔴 [blocking] "This class has 2000 lines of code; consider splitting it into focused classes"
🟡 [important] "This logic is duplicated in 3 places; consider extracting a shared method?"
💡 [suggestion] "This switch statement could be replaced with the Strategy pattern for easier extension"
```

---

## Coupling and Cohesion Assessment

### Coupling Types (best to worst)

| Type | Description | Example |
|------|------|------|
| **Message coupling** ✅ | Passing data through parameters | `calculate(price, quantity)` |
| **Data coupling** ✅ | Sharing simple data structures | `processOrder(orderDTO)` |
| **Stamp coupling** ⚠️ | Sharing a complex data structure but using only part of it | Passing the whole User object but using only name |
| **Control coupling** ⚠️ | Passing a control flag that affects behavior | `process(data, isAdmin=true)` |
| **Common coupling** ❌ | Sharing global variables | Multiple modules reading/writing the same global state |
| **Content coupling** ❌ | Directly accessing another module's internals | Directly manipulating another class's private properties |

### Cohesion Types (best to worst)

| Type | Description | Quality |
|------|------|------|
| **Functional cohesion** | All elements complete a single task | ✅ Best |
| **Sequential cohesion** | Output becomes the input for the next step | ✅ Good |
| **Communicational cohesion** | Operations act on the same data | ⚠️ Acceptable |
| **Temporal cohesion** | Tasks executed at the same time | ⚠️ Poor |
| **Logical cohesion** | Logically related but functionally different | ❌ Bad |
| **Coincidental cohesion** | No apparent relationship | ❌ Worst |

### Metric References

```yaml
coupling metrics:
  CBO (Coupling Between Objects):
    good: < 5
    warning: 5-10
    danger: > 10

  Ce (Efferent Coupling):
    description: How many external classes it depends on
    good: < 7

  Ca (Afferent Coupling):
    description: How many classes depend on it
    high value means: Changes have a large impact, so it needs to be stable

cohesion metrics:
  LCOM4 (Lack of Cohesion of Methods):
    1: Single responsibility ✅
    2-3: May need splitting ⚠️
    >3: Should be split ❌
```

### Review Questions

- "How many other modules does this module depend on? Can that be reduced?"
- "How many other places are affected when this class changes?"
- "Do all the methods in this class operate on the same data?"

---

## Layered Architecture Review

### Clean Architecture Layer Check

```
┌─────────────────────────────────────┐
│         Frameworks & Drivers        │ ← Outermost: Web, DB, UI
├─────────────────────────────────────┤
│         Interface Adapters          │ ← Controllers, Gateways, Presenters
├─────────────────────────────────────┤
│          Application Layer          │ ← Use Cases, Application Services
├─────────────────────────────────────┤
│            Domain Layer             │ ← Entities, Domain Services
└─────────────────────────────────────┘
          ↑ Dependencies may only point inward ↑
```

### Dependency Rule Check

**Core rule: source code dependencies may only point inward**

```typescript
// ❌ Violates the dependency rule: the Domain layer depends on Infrastructure
// domain/User.ts
import { MySQLConnection } from '../infrastructure/database';

// ✅ Correct: the Domain layer defines the interface, Infrastructure implements it
// domain/UserRepository.ts (interface)
interface UserRepository {
  findById(id: string): Promise<User>;
}

// infrastructure/MySQLUserRepository.ts (implementation)
class MySQLUserRepository implements UserRepository {
  findById(id: string): Promise<User> { /* ... */ }
}
```

### Review Checklist

**Layer boundary check:**
- [ ] Does the Domain layer have external dependencies (database, HTTP, filesystem)?
- [ ] Does the Application layer operate on the database directly or call external APIs?
- [ ] Do Controllers contain business logic?
- [ ] Are there cross-layer calls (UI calling a Repository directly)?

**Separation of concerns check:**
- [ ] Is business logic separated from presentation logic?
- [ ] Is data access encapsulated in a dedicated layer?
- [ ] Are configuration and environment-related code managed centrally?

### Review Questions

```markdown
🔴 [blocking] "The Domain entity imports the database connection directly, violating the dependency rule"
🟡 [important] "The Controller contains business calculation logic; consider moving it to the Service layer"
💡 [suggestion] "Consider using dependency injection to decouple these components"
```

---

## Design Pattern Usage Assessment

### When to Use Design Patterns

| Pattern | When it fits | When it doesn't fit |
|------|----------|------------|
| **Factory** | You need to create different types of objects, and the type is determined at runtime | There is only one type, or the type never changes |
| **Strategy** | The algorithm needs to switch at runtime, with multiple interchangeable behaviors | There is only one algorithm, or it never changes |
| **Observer** | One-to-many dependency, where a state change needs to notify multiple objects | A simple direct call is enough |
| **Singleton** | A globally unique instance is genuinely needed, such as configuration management | Objects that could be passed via dependency injection |
| **Decorator** | Responsibilities need to be added dynamically, avoiding inheritance explosion | Responsibilities are fixed and don't need dynamic composition |

### Over-Design Warning Signals

```
⚠️ Patternitis warning signs:

1. A simple if/else is replaced by Strategy + Factory + Registry
2. An interface with only one implementation
3. An abstraction layer added for "might need it in the future"
4. Line count grows dramatically due to pattern application
5. Newcomers need a long time to understand the code structure
```

### Review Principles

```markdown
✅ Correct use of patterns:
- Solves a real extensibility problem
- Makes the code easier to understand and test
- Makes adding new features simpler

❌ Overuse of patterns:
- Using a pattern for the sake of using it
- Adds unnecessary complexity
- Violates the YAGNI principle
```

### Review Questions

- "What specific problem does using this pattern solve?"
- "What problems would the code have if we didn't use this pattern?"
- "Does the value this abstraction layer provides outweigh its complexity?"

---

## Scalability Assessment

### Scalability Checklist

**Functional scalability:**
- [ ] Does adding new functionality require modifying core code?
- [ ] Are extension points provided (hooks, plugins, events)?
- [ ] Is configuration externalized (config files, environment variables)?

**Data scalability:**
- [ ] Does the data model support adding new fields?
- [ ] Has the scenario of growing data volume been considered?
- [ ] Do queries have appropriate indexes?

**Load scalability:**
- [ ] Can it scale horizontally (add more instances)?
- [ ] Are there state dependencies (session, local cache)?
- [ ] Do database connections use a connection pool?

### Extension Point Design Check

```typescript
// ✅ Good extension design: use events/hooks
class OrderService {
  private hooks: OrderHooks;

  async createOrder(order: Order) {
    await this.hooks.beforeCreate?.(order);
    const result = await this.save(order);
    await this.hooks.afterCreate?.(result);
    return result;
  }
}

// ❌ Poor extension design: all behavior hard-coded
class OrderService {
  async createOrder(order: Order) {
    await this.sendEmail(order);        // hard-coded
    await this.updateInventory(order);  // hard-coded
    await this.notifyWarehouse(order);  // hard-coded
    return await this.save(order);
  }
}
```

### Review Questions

```markdown
💡 [suggestion] "If we need to support a new payment method in the future, is this design easy to extend?"
🟡 [important] "The logic here is hard-coded; consider using configuration or a Strategy pattern?"
📚 [learning] "An event-driven architecture would make this feature easier to extend"
```

---

## Code Structure Best Practices

### Directory Organization

**Organize by feature/domain (recommended):**
```
src/
├── user/
│   ├── User.ts           (entity)
│   ├── UserService.ts    (service)
│   ├── UserRepository.ts (data access)
│   └── UserController.ts (API)
├── order/
│   ├── Order.ts
│   ├── OrderService.ts
│   └── ...
└── shared/
    ├── utils/
    └── types/
```

**Organize by technical layer (not recommended):**
```
src/
├── controllers/     ← different domains mixed together
│   ├── UserController.ts
│   └── OrderController.ts
├── services/
├── repositories/
└── models/
```

### Naming Convention Check

| Kind | Convention | Example |
|------|------|------|
| Class names | PascalCase, nouns | `UserService`, `OrderRepository` |
| Method names | camelCase, verbs | `createUser`, `findOrderById` |
| Interface names | `I` prefix or no prefix | `IUserService` or `UserService` |
| Constants | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT` |
| Private properties | Underscore prefix or none | `_cache` or `#cache` |

### File Size Guidelines

```yaml
suggested limits:
  single file: < 300 lines
  single function: < 50 lines
  single class: < 200 lines
  function parameters: < 4
  nesting depth: < 4 levels

when limits are exceeded:
  - Consider splitting into smaller units
  - Prefer composition over inheritance
  - Extract helper functions or classes
```

### Review Questions

```markdown
🟢 [nit] "This 500-line file could be split by responsibility"
🟡 [important] "Consider organizing the directory structure by feature domain rather than technical layer"
💡 [suggestion] "The function name `process` isn't clear enough; consider renaming it to `calculateOrderTotal`?"
```

---

## Quick Reference Checklist

### Architecture Review 5-Minute Cheat Sheet

```markdown
□ Is the dependency direction correct? (outer layers depend on inner layers)
□ Are there circular dependencies?
□ Is the core business logic decoupled from the framework/UI/database?
□ Does it follow the SOLID principles?
□ Are there any obvious anti-patterns?
```

### Red Flag Signals (must address)

```markdown
🔴 God Object - a single class over 1000 lines
🔴 Circular dependency - A → B → C → A
🔴 Domain layer contains framework dependencies
🔴 Hard-coded configuration and secrets
🔴 External service calls without an interface
```

### Yellow Flag Signals (recommended to address)

```markdown
🟡 Coupling between objects (CBO) > 10
🟡 More than 5 function parameters
🟡 Nesting depth over 4 levels
🟡 Duplicated code block > 10 lines
🟡 An interface with only one implementation
```

---

## Recommended Tools

| Tool | Purpose | Language support |
|------|------|----------|
| **SonarQube** | Code quality, coupling analysis | TypeScript/JavaScript |
| **Madge** | Module dependency graphs | JavaScript/TypeScript |
| **ESLint** | Code standards, complexity checks | JavaScript/TypeScript |
| **CodeScene** | Technical debt, hotspot analysis | TypeScript/JavaScript |

---

## References

- [Clean Architecture - Uncle Bob](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [SOLID Principles in Code Review - JetBrains](https://blog.jetbrains.com/upsource/2015/08/31/what-to-look-for-in-a-code-review-solid-principles-2/)
- [Software Architecture Anti-Patterns](https://medium.com/@christophnissle/anti-patterns-in-software-architecture-3c8970c9c4f5)
- [Coupling and Cohesion in System Design](https://www.geeksforgeeks.org/system-design/coupling-and-cohesion-in-system-design/)
- [Design Patterns - Refactoring Guru](https://refactoring.guru/design-patterns)
