---
description: Créer un commit git en respectant les conventions
---

Crée un commit git CONCIS en suivant les conventions Conventional Commits,
avec l'ID de ticket extrait du nom de la branche courante.

## Limites de caractères (STRICTES)

| Partie | Limite |
|--------|--------|
| Titre (1ère ligne) | **72 caractères max** (ticket inclus) |
| Description fonctionnelle | **2-3 lignes max** (~150 caractères) |
| Tâches techniques | **3-5 items max**, ~50 caractères chacun |

## Instructions

1. Récupérer le nom de la branche courante: `git rev-parse --abbrev-ref HEAD`
2. Extraire l'ID du ticket depuis le nom de la branche:
   - Chercher un pattern `[A-Z]+[0-9]+-[0-9]+` (ex: `ITC5686-585`, `ABC-123`)
   - Essayer dans l'ordre: segment après `/`, segment avant `-`, n'importe où dans le nom
   - Exemples:
     - `feat/ITC5686-585-refactor-page` → `ITC5686-585`
     - `ITC5686-585-refactor` → `ITC5686-585`
     - `bugfix/ABC-123_fix_login` → `ABC-123`
   - Si aucun ticket détecté, demander à l'utilisateur ou utiliser `[NO-TICKET]`
3. Analyser les fichiers modifiés avec `git status` et `git diff`
4. Comprendre le contexte fonctionnel:
   - Si tu as suffisamment d'informations, rédige une description fonctionnelle concise
   - Sinon, demande: "What is the functional need these changes address?"
5. Créer un message de commit EN ANGLAIS suivant le format:
   ```
   type(scope): [TICKET] short title

   Why: [1-2 sentences explaining the business need]

   What:
   - [Task 1]
   - [Task 2]
   - [Task 3]
   ```
6. Types: feat, fix, docs, style, refactor, test, chore
7. Être CONCIS: privilégier la clarté à l'exhaustivité
8. Ne JAMAIS ajouter de signature Claude ou Co-Authored-By
9. Exécuter: `git add . && git commit -m "message"`

## Exemples

Branche `feat/ITC5686-585-refactor-my-projects`:
```
refactor(my-projects): [ITC5686-585] extract ViewModel hook

Why: Separate view from logic to improve testability and coverage.

What:
- Create useMyProjectsPage hook
- Extract MyProjectsView passive component
- Add unit tests for hook and view
```

Branche `fix/ABC-123_broken_login`:
```
fix(auth): [ABC-123] handle 401 on expired token

Why: Users were stuck on white screen after session expiry.

What:
- Redirect to /login on 401
- Clear local cache
- Add snackbar feedback
```
