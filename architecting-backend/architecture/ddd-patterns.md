# Domain-Driven Design (DDD)

> **Detailed patterns available in dedicated skill:**
> - [Strategic DDD](../../domain-driven-design/strategic/) - Bounded Context, Context Mapping, Subdomain Classification, Ubiquitous Language
> - [Tactical DDD](../../domain-driven-design/tactical/) - Entity, Value Object, Aggregate, Repository, Domain Service, Domain Event, Factory, Specification

## Quick Reference

### Building Blocks

| Pattern | Location | Key Rules |
|---------|----------|-----------|
| **Entity** | `domain/model/` | Typed ID, equals by ID, encapsulated behavior |
| **Value Object** | `domain/model/` | Immutable, equals by value, private constructor + factory |
| **Aggregate** | `domain/model/` | Single root, reference others by ID only, protect invariants |
| **Repository** | `domain/port/` | One per aggregate root, returns complete aggregates |
| **Use Case** | `domain/usecase/` | Orchestration only, delegates logic to domain |
| **Domain Service** | `domain/model/` | Stateless, pure domain logic spanning entities |
| **Gateway** | `domain/port/` | External systems, cross-context communication |

### Bounded Context Structure

```
project/
├── user-context/         # Bounded Context 1
│   └── domain/
│       ├── model/        # Entities, Value Objects, Aggregates
│       ├── port/         # Repository, Gateway interfaces
│       └── usecase/      # Application services
├── order-context/        # Bounded Context 2
└── payment-context/      # Bounded Context 3
```

## Checklist

- [ ] **Entities**: Typed ID, behavior encapsulated, not anemic
- [ ] **Value Objects**: Immutable, validation in factory, replace primitives
- [ ] **Aggregates**: Root identified, modifications through root only
- [ ] **Repository**: Interface in domain, no persistence details leaked
- [ ] **Bounded Contexts**: Isolated, communicate via Gateway/Events

## Red Flags

| Anti-pattern | Detection | Fix |
|--------------|-----------|-----|
| Anemic Domain | Entity with only getters/setters | Move logic inside entity |
| Primitive Obsession | `email: string`, `price: number` | Create Value Objects |
| God Aggregate | Aggregate loading many tables | Split into smaller aggregates |
| Leaky Repository | SQL/ORM in interface | Domain-focused methods only |
| Cross-context coupling | Direct imports between contexts | Use Gateway or Domain Events |
