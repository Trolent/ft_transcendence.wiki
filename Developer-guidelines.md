## General

> ⚠️ Avant de modifier du code existant, prends le temps de comprendre pourquoi il a été écrit ainsi. Une modification mal ciblée peut casser des comportements ailleurs.

- Lis le contexte (fichier, module, PR associée) avant de toucher quoi que ce soit
- Si tu n'es pas sûr de l'impact, demande ou ouvre une issue d'abord
- Préfère une petite PR ciblée à une grosse PR qui touche à tout

## Workflow Github

### Branches
- `main` — code stable et déployable uniquement
- `dev` — branche d'intégration
- `feat/<nom>` — nouvelle feature
- `fix/<nom>` — correction de bug

### Règles
- **1 review obligatoire** avant de merger sur `main`
- Pas de push direct sur `main` — toujours passer par une Pull Request
- Les PR doivent être ouvertes sur `dev` ou `main` selon la maturité

### Ouvrir une PR
1. Crée ta branche depuis `dev` : `git checkout -b feat/mon-feature`
2. Commits clairs et atomiques (une chose par commit)
3. Ouvre une PR avec une description de ce que tu as fait et pourquoi
4. Demande une review à un membre de l'équipe
5. Adresse les commentaires avant de merger

### Merger
- Utiliser **Squash and merge** pour garder un historique propre sur `main`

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

### Composants modulaires et réutilisable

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