# God Class - Detection Guide

## Signs of Detection
- Nombreuses methodes (> 15-20)
- Nombreux attributs (> 10-15)
- Fichier volumineux (> 300-500 lignes)
- Nom generique (Manager, Handler, Service, Util)
- Difficile a tester sans nombreux mocks
- Changements frequents pour des raisons differentes
- Classe que "tout le monde utilise"

## Thresholds
- **300-500 lignes** : Vigilance
- **500-1000 lignes** : Refactoring recommande
- **> 1000 lignes** : Refactoring urgent

## Review Checklist
- [ ] Classe > 300-500 lignes ?
- [ ] Plus de 15-20 methodes ?
- [ ] Plus de 10-15 attributs ?
- [ ] Nom generique (Manager, Service, Handler, Util) ?
- [ ] Responsabilites multiples identifiables ?
- [ ] Changements pour des raisons metier differentes ?
- [ ] Nombreuses dependances injectees ?

## Recommended Refactoring
- **Extract Class** : Identifier les responsabilites et creer des classes dediees
- **Extract Interface** : Separer les differents roles de la classe
- **Move Method** : Deplacer les methodes vers les classes appropriees
- **Delegate Pattern** : Deleguer les responsabilites a des collaborateurs
