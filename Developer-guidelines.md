## Général

> ⚠️ Avant de modifier du code existant, comprends son contexte et son intention. Une correction locale peut introduire une régression globale.

- Lire le module concerné, la PR associée et les impacts potentiels
- Si l'impact n'est pas clair, ouvrir une issue de discussion avant d'implémenter
- Préférer des PR petites et ciblées

## Workflow Git

### Branches

- `main` — code stable et déployable
- `feat/<nom-court>` — nouvelle fonctionnalité
- `fix/<nom-court>` — correction de bug
- `chore/<nom-court>` — maintenance technique / docs / tooling

### Règles

- Aucun push direct sur `main`
- PR obligatoire pour merger sur `main`
- 1 review minimum avant merge
- Commits atomiques et messages explicites
- Merge recommandé: **Squash and merge**

### Commandes

#### 1) Se synchroniser

```bash
git switch main
git pull --rebase origin main
```

#### 2) Créer une branche de travail

```bash
git switch -c feat/auth-front
# ou
git switch -c fix/auth-error-message
```

#### 3) Travailler et committer

```bash
git status
git add <file>
git commit -m "feat(auth): <description>"
```

#### 4) Resynchroniser la branche avec `main`

```bash
git fetch origin
git rebase origin/main
```

En cas de conflit:

```bash
git status
# corriger les fichiers en conflit
git add <file>
git rebase --continue
```

#### 5) Pousser la branche

```bash
git push -u origin HEAD
```

#### 6) Ouvrir une PR

Décrire: contexte, changements, impacts, tests effectués

### Convention de messages de commit

Format recommandé:

```text
type(scope): message court
```

Exemples:

- `feat(auth): add jwt refresh endpoint`
- `fix(api): handle missing avatar gracefully`

## Frontend

### Séparer la vue de la logique

Le frontend suit le pattern **Container / Presentational** :

```
components/
  MatchRoom/
    MatchRoom.tsx          ← Container : logique, état, appels socket/API
    MatchRoom.view.tsx     ← View : rendu pur, reçoit des props, aucun effet de bord
    MatchRoom.types.ts     ← Types partagés entre les deux
```

**Règle :** un composant "view" ne doit jamais appeler `fetch`, `socket`, ou gérer d'état local complexe. Il reçoit des données et émet des callbacks.

### Composants modulaires et réutilisables

Un composant doit pouvoir fonctionner indépendamment de son contexte d'utilisation.

**Checklist avant de créer un composant :**
- Est-ce qu'il peut être utilisé dans un autre contexte sans modification ?
- Ses props sont-elles clairement typées avec TypeScript ?
- Est-ce qu'il gère une seule responsabilité ?

**À faire :**
```tsx
// ✅ Composant autonome, piloté par props
<ProgressBar value={42} max={100} label="Progression" />
```

**À éviter :**
```tsx
// ❌ Composant qui va chercher lui-même des données globales
const ProgressBar = () => {
  const { currentMatch } = useGameStore() // couplage fort
  ...
}
```

## Backend

- Un module par domaine fonctionnel (`AuthModule`, `UsersModule`, `GameModule`…)
- La logique métier va dans le **Service**, pas dans le Controller
- Les Guards (`JwtAuthGuard`) protègent les routes — ne pas oublier le décorateur sur les endpoints privés
- Les DTOs valident tous les inputs entrants — ne jamais faire confiance aux données du client
- Ne jamais utiliser `$queryRaw` avec des données non sanitisées