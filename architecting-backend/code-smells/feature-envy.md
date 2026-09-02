# Feature Envy - Detection Guide

## Signs of Detection
- Methode qui accede principalement aux attributs d'un autre objet
- Nombreux appels de getters sur le meme objet
- Logique qui semble appartenir a une autre classe
- Methode qui connait trop les details internes d'un autre objet
- Chainage excessif de methodes (train wreck)
- Plus d'interet pour les donnees externes que locales

## Thresholds
- **2-3 getters** : Vigilance
- **4-5 getters du meme objet** : Refactoring recommande
- **Chainage > 2 niveaux** : Refactoring urgent

## Review Checklist
- [ ] Methode appelle principalement des getters d'un autre objet ?
- [ ] Logique qui calcule/transforme les donnees d'un autre objet ?
- [ ] Chainage de methodes (a.getB().getC().getD()) ?
- [ ] Methode qui connait la structure interne d'un autre objet ?
- [ ] Plus de references a un objet externe qu'a l'objet courant ?
- [ ] Violation du principe "Tell Don't Ask" ?

## Recommended Refactoring
- **Move Method** : Deplacer la methode dans la classe dont elle utilise les donnees
- **Extract Method puis Move Method** : Si la methode fait plusieurs choses, extraire d'abord la partie envieuse
- **Hide Delegate** : Creer une methode dans la classe cible pour encapsuler la logique
- **Tell Don't Ask** : Demander a l'objet de faire l'action au lieu de demander ses donnees
