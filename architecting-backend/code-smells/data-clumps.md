# Data Clumps - Detection Guide

## Signs of Detection
- Memes 3-4 parametres dans plusieurs methodes
- Groupes d'attributs toujours initialises/utilises ensemble
- Parametres passes ensemble d'une methode a l'autre
- Commentaires groupant des attributs lies
- Prefixes ou suffixes communs (userFirstName, userLastName, userEmail)
- Validation/transformation groupee de plusieurs champs

## Thresholds
- **2-3 occurrences** : Vigilance
- **4+ occurrences** : Refactoring recommande
- **Signature > 4 parametres** : Refactoring urgent

## Review Checklist
- [ ] 3+ parametres apparaissent ensemble regulierement ?
- [ ] Attributs toujours initialises ensemble ?
- [ ] Parametres passes en groupe entre methodes ?
- [ ] Prefixes/suffixes communs sur attributs lies ?
- [ ] Validation groupee de plusieurs champs ?
- [ ] Relation conceptuelle evidente entre les donnees ?
- [ ] Changements simultanes de plusieurs attributs ?

## Recommended Refactoring
- **Introduce Parameter Object** : Creer un objet regroupant les parametres lies
- **Preserve Whole Object** : Passer l'objet entier plutot que ses attributs
- **Extract Class** : Creer une nouvelle classe pour les attributs groupes
- **Replace Data Value with Object** : Transformer le groupe en Value Object
