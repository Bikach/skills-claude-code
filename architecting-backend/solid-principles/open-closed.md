# Open/Closed Principle - Detection Guide

## Signs of Violation
- Modifications frequentes du meme code pour nouveaux cas
- Switch/if-else qui grandit pour chaque nouveau type
- Ajout de fonctionnalite necessite modification de classes existantes
- Tests existants casses par nouvelles fonctionnalites
- Code changeant pour des raisons d'extension
- Risque de regression a chaque ajout

## Thresholds
- **2-3 modifications** du meme code : Vigilance
- **4-5 modifications** : Considerer abstraction
- **6+ modifications** : Refactoring urgent

## Review Checklist
- [ ] Ajout de fonctionnalite necessite modification de code existant ?
- [ ] Switch/if-else sur type pour dispatcher le comportement ?
- [ ] Nouvelle variation necessite editer plusieurs classes ?
- [ ] Code utilise des abstractions pour les variations ?
- [ ] Nouveaux comportements ajoutables par implementation ?
- [ ] Code existant teste reste intouche ?

## Recommended Refactoring
- **Strategy Pattern** : Encapsuler des algorithmes interchangeables
- **Decorator Pattern** : Ajout de comportements sans modifier l'original
- **Chain of Responsibility** : Ajout de handlers sans modifier la chaine
- **Factory Pattern** : Ajout de nouveaux types sans modifier le factory
- **Template Method** : Definir le squelette, laisser les details aux sous-classes
- **Polymorphisme** : Remplacer switch/if-else par implementations d'interface
