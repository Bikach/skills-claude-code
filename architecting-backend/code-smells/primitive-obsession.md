# Primitive Obsession - Detection Guide

## Signs of Detection
- Strings pour emails, URLs, codes postaux, numeros de telephone
- Numbers pour montants, quantites, identifiants
- Booleans multiples pour representer un etat
- Validation repetee des memes types de donnees
- Logique metier dispersee
- Parametres multiples de meme type primitif
- Commentaires expliquant le format attendu

## Thresholds
- **1-2 validations** : Vigilance
- **3+ validations identiques** : Refactoring recommande
- **Logique metier sur primitif** : Refactoring urgent

## Review Checklist
- [ ] Strings utilises pour concepts metier (email, phone, etc.) ?
- [ ] Numbers pour montants, quantites avec logique metier ?
- [ ] Validation repetee des memes types de donnees ?
- [ ] Parametres multiples du meme type primitif ?
- [ ] Commentaires expliquant le format des donnees ?
- [ ] Logique de validation/transformation dispersee ?
- [ ] Possibilite de permuter des parametres sans erreur de compilation ?

## Recommended Refactoring
- **Replace Data Value with Object** : Creer un Value Object encapsulant le primitif et sa logique
- **Introduce Parameter Object** : Grouper les parametres primitifs lies
- **Replace Type Code with Class** : Remplacer les codes/enums primitifs par des classes
