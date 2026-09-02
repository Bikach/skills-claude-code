# Long Method - Detection Guide

## Signs of Detection
- Methode > 20-30 lignes
- Plusieurs niveaux d'indentation (> 3)
- Multiples responsabilites
- Nombreuses variables locales
- Commentaires necessaires pour expliquer les sections
- Difficulte a nommer la methode de facon concise

## Thresholds
- **20-30 lignes** : Vigilance
- **30-50 lignes** : Refactoring recommande
- **> 50 lignes** : Refactoring urgent

## Review Checklist
- [ ] Methode depasse 20-30 lignes ?
- [ ] Plusieurs niveaux d'indentation ?
- [ ] Besoin de commentaires pour comprendre les sections ?
- [ ] Nom de methode generique (process, handle, execute) ?
- [ ] Multiples variables temporaires ?
- [ ] Code qui pourrait etre reutilise ailleurs ?

## Recommended Refactoring
- **Extract Method** : Extraire des sous-methodes avec des noms explicites pour chaque responsabilite
- **Compose Method Pattern** : Decomposer en methodes de meme niveau d'abstraction
- **Replace Temp with Query** : Remplacer les variables temporaires par des methodes
- **Decompose Conditional** : Extraire les conditions complexes
