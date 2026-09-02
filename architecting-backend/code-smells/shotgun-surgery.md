# Shotgun Surgery - Detection Guide

## Signs of Detection
- Changement simple qui touche de nombreux fichiers
- Logique dupliquee dans plusieurs classes
- Responsabilite fragmentee
- Changements systematiquement groupes
- Oublis frequents lors des modifications
- Refactorings en cascade
- Grep necessaire pour trouver tous les endroits a changer

## Thresholds
- **3-4 fichiers** : Vigilance
- **5-7 fichiers** : Refactoring recommande
- **> 7 fichiers** : Refactoring urgent

## Review Checklist
- [ ] Changement simple qui touche > 3 classes ?
- [ ] Logique similaire/identique dans plusieurs endroits ?
- [ ] Modifications toujours groupees ?
- [ ] Besoin de chercher tous les endroits a modifier ?
- [ ] Risque d'oubli lors des changements ?
- [ ] Duplication de code detectee ?
- [ ] Responsabilite fragmentee identifiee ?

## Recommended Refactoring
- **Move Method/Field** : Regrouper les elements disperses dans une seule classe
- **Inline Class** : Si une classe ne fait plus grand chose apres deplacements
- **Extract Class** : Creer une classe dediee pour la responsabilite fragmentee
- **Introduce Parameter/Field** : Centraliser les donnees utilisees partout
- **Extract Superclass/Interface** : Factoriser le comportement commun
