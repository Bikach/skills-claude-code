# Claude Code Skills - Dossier Collaboratif

Bienvenue dans ce projet collaboratif de **Skills pour Claude Code** ! 

## Qu'est-ce qu'un Skill ?

Un Skill est un dossier contenant des instructions, scripts et ressources que Claude peut charger automatiquement quand c'est pertinent pour votre tâche. Les Skills permettent de spécialiser Claude sur vos workflows spécifiques.

### Caractéristiques principales

- **Composable** : Les skills se combinent ensemble. Claude identifie automatiquement ceux dont il a besoin et coordonne leur utilisation.
- **Portable** : Un skill fonctionne partout - dans les applications Claude, Claude Code et l'API.
- **Efficace** : Claude ne charge que les informations nécessaires, gardant le système rapide.
- **Puissant** : Les skills peuvent contenir du code exécutable pour les tâches où la programmation est plus fiable que la génération de tokens.

## Comment ça marche ?

Pendant une tâche, Claude scanne les skills disponibles pour trouver les correspondances. Quand un match est trouvé, il charge uniquement les fichiers minimaux nécessaires. Pensez aux skills comme des **matériels d'onboarding personnalisés** qui vous permettent de condenser votre expertise et de faire de Claude un spécialiste de ce qui compte le plus pour vous.

## Utilisation dans Claude Code

- **Installation** : Les skills s'installent via des plugins depuis la marketplace `anthropics/skills`
- **Chargement automatique** : Claude les charge automatiquement quand ils sont pertinents
- **Partage en équipe** : Partagez vos skills via le contrôle de version avec votre équipe
- **Installation manuelle** : Vous pouvez aussi les ajouter manuellement à `~/.claude/skills`

## Contribuez !

Ce projet est collaboratif. N'hésitez pas à proposer de nouveaux skills, améliorations ou bonnes pratiques pour enrichir la communauté.

## Contenu du dépôt

### Skills

| Skill | Description |
|-------|-------------|
| `architecting-backend` | Architecture hexagonale, DDD, SOLID, clean code et détection de code smells côté backend |
| `domain-driven-design` | Référence DDD stratégique et tactique : bounded contexts, agrégats, value objects, domain events |
| `react-clean-architecture` | Clean Architecture pour React Web (TypeScript + Vite) : Core / Infrastructure / UI, ports & adapters, Result pattern |
| `react-conventions` | Conventions de code React et React Native avec TypeScript : nommage, props, hooks, accessibilité, performance |
| `security-guardian` | Audit de sécurité applicative : OWASP Top 10, authentification, autorisation, cryptographie, gestion des secrets |

### Commandes

| Commande | Description |
|----------|-------------|
| `/commit` | Crée un commit git en suivant les Conventional Commits, avec l'ID de ticket extrait de la branche |
| `/inspect` | Lance une inspection qualité sur les fichiers modifiés non commités (rapport noté sur 10) |

### Installation

```bash
# Skills
cp -r architecting-backend domain-driven-design react-clean-architecture \
      react-conventions security-guardian ~/.claude/skills/

# Commandes
cp commands/*.md ~/.claude/commands/
```
