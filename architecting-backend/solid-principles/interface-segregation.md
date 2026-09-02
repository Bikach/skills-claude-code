# Interface Segregation Principle - Detection Guide

## Signs of Violation
- Interface avec nombreuses methodes (> 5-7)
- Implementations qui lancent NotImplementedException
- Methodes vides ou avec implementation par defaut
- Clients qui n'utilisent qu'une partie de l'interface
- Changements dans l'interface impactent des clients non concernes
- Commentaires "non applicable" sur des methodes
- Interfaces nommees de facon generique (IService, IManager)

## Thresholds
- **5-7 methodes** : Vigilance
- **8-10 methodes** : Review recommandee
- **> 10 methodes** : Separation urgente
- **1 NotImplemented** : Violation certaine

## Review Checklist
- [ ] Interface a > 5-7 methodes ?
- [ ] Implementations avec NotImplemented ?
- [ ] Methodes vides ou par defaut ?
- [ ] Clients utilisent toutes les methodes ?
- [ ] Interface represente plusieurs roles ?
- [ ] Changements impactent clients non concernes ?
- [ ] Interfaces nommees de facon generique ?

## Recommended Refactoring
- **Split Interface** : Separer en plusieurs interfaces cohesives
- **Role Interfaces** : Creer une interface par role/responsabilite
- **Interface Composition** : Client depend de multiples petites interfaces
- **Extract Interface** : Extraire sous-ensemble de methodes en nouvelle interface
