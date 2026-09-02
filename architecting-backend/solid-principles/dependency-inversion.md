# Dependency Inversion Principle - Detection Guide

## Signs of Violation
- Import de classes concretes d'infrastructure dans le domaine
- Use cases qui dependent d'implementations specifiques
- Instanciation directe de dependances (new)
- Dependance sur des details techniques
- Logique metier couplee a la base de donnees
- Impossible de tester sans infrastructure reelle
- Changement d'infrastructure necessite changement du domaine

## Thresholds
- **1 import infra dans domain** : Violation
- **Instanciation directe (new)** : Violation
- **Dependance concrete** : Violation

## Review Checklist

### Domain Layer
- [ ] Pas d'import d'infrastructure ?
- [ ] Interfaces (ports) definies dans le domain ?
- [ ] Dependances injectees via abstractions ?
- [ ] Pas d'instanciation directe (new) de dependances ?
- [ ] Pas d'annotations framework (@Entity, @Column) ?

### Infrastructure Layer
- [ ] Implemente les interfaces du domain ?
- [ ] Depend du domain (via ports) ?
- [ ] Enregistre les implementations dans le conteneur DI ?

### Application Layer
- [ ] Depend des abstractions du domain ?
- [ ] Pas de dependance directe sur infrastructure ?
- [ ] Use cases testables avec mocks ?

## Recommended Refactoring
- **Extract Interface** : Creer une interface pour les dependances concretes
- **Introduce Dependency Injection** : Injecter au lieu d'instancier
- **Move Interface to Domain** : Deplacer l'interface dans le domain si elle y appartient
- **Remove Direct Instantiation** : Remplacer new par injection
