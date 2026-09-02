# Liskov Substitution Principle - Detection Guide

## Signs of Violation
- Verifications de type (instanceof, typeof)
- Cast de type necessaire apres recuperation
- Comportements inattendus avec sous-types
- Exceptions lancees par sous-types mais pas par la base
- Methodes qui levent NotImplementedException
- Preconditions plus strictes dans le sous-type
- Postconditions plus faibles dans le sous-type

## Thresholds
- **1 instanceof** : Vigilance
- **2+ instanceof** : Violation probable
- **NotImplemented** : Violation certaine
- **Cast necessaire** : Violation certaine

## Review Checklist
- [ ] Sous-types utilisent-ils instanceof ou cast ?
- [ ] Sous-types lancent-ils de nouvelles exceptions ?
- [ ] Sous-types ont-ils des methodes NotImplemented ?
- [ ] Preconditions identiques ou plus faibles ?
- [ ] Postconditions identiques ou plus fortes ?
- [ ] Invariants de la base preserves ?
- [ ] Comportement coherent avec la base ?

## Recommended Refactoring
- **Revoir la Hierarchie** : Verifier si l'heritage est approprie (relation "est-un" vraie)
- **Composition over Inheritance** : Utiliser la composition au lieu de l'heritage
- **Segregate Interfaces** : Separer en interfaces plus specifiques
- **Remove Inheritance** : Si la substitution n'a pas de sens, supprimer l'heritage
- **Extract Common Interface** : Creer une abstraction commune sans heritage
