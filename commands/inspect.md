---
description: Lance l'inspection qualité sur les fichiers modifiés non commités (user)
---

Lance l'agent quality-inspector pour inspecter le code modifié non commité et produire un rapport de qualité noté sur 10.

L'agent va vérifier :
- Respect de la demande initiale (3 pts)
- Absence de modifications hors scope (2 pts)
- Tests passent (2 pts)
- Absence de code mort (1.5 pts)
- Absence de code smells (1.5 pts)

Utilise le Tool Task avec subagent_type='quality-inspector' pour lancer l'inspection.
