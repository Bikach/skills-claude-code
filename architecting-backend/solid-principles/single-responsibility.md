# Single Responsibility Principle - Detection Guide

## Signs of Violation
- Classe avec un nom generique (Manager, Handler, Service, Util)
- Methodes qui n'ont pas de cohesion entre elles
- Changements metier differents impactent la meme classe
- Classe difficile a nommer de facon concise
- Nombreuses dependances (> 5-7)
- Tests qui necessitent beaucoup de setup different
- Classe utilisee pour des raisons differentes
- Methodes independantes utilisant des sous-ensembles d'attributs

## Thresholds
- **2 responsabilites** : Vigilance
- **3 responsabilites** : Refactoring recommande
- **4+ responsabilites** : Refactoring urgent
- **> 5-7 dependances** : Alerte

## Review Checklist
- [ ] Classe a-t-elle un nom precis et concis ?
- [ ] Toutes les methodes sont-elles cohesives ?
- [ ] Une seule raison metier de changer ?
- [ ] Cohesion elevee entre les attributs et methodes ?
- [ ] Dependances limitees (< 5-7) ?
- [ ] Tests focalises sur un seul aspect ?

## Recommended Refactoring
- **Extract Class** : Creer une classe par responsabilite identifiee
- **Move Method** : Deplacer les methodes vers les classes appropriees
- **Facade Pattern** : Si besoin de coordination, creer une facade qui delegue
- **Delegate Pattern** : Deleguer chaque responsabilite a un collaborateur
