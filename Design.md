## Colors

<img width="450" alt="Palette" src="https://github.com/user-attachments/assets/83076384-56cb-4fa9-b719-42954037e4b1" />


| Name | Hex |
|---|---|
|Default|#00ff41|
|Dim|#008f11|
|Muted|#1a4d1a|
|Accent|#00ffe7|
|Error|#ff3131|


```css
  --color-black: #080808;
  --color-default: #00ff41;
  --color-danger: #ff3131;
  --color-accent: #00ffe7;
  --color-dim: #008f11;
  --color-muted: #1a4d1a;
  --color-glow: #39ff14;
```


## Components

> Cette documentation décrit les composants réutilisables de `src/components`.

### Import

```tsx
import {
  Alert,
  AuthForm,
  Avatar,
  Btn,
  Container,
  Heading,
  Input,
  Label,
  List,
  StatCard,
  StatItem,
  StatDivider,
  Text,
} from "./components";
```

### Alert

Affiche un message d'information, succès, warning ou erreur.

#### Props

- `variant?: "info" | "success" | "warning" | "error"` (default: `"info"`)
- `tag?: string` (remplace le tag affiché: `INFO`, `OK`, etc.)
- `hidable?: boolean` (default: `false`, affiche un bouton `Close`)
- `onHide?: () => void` (appelé quand l'utilisateur ferme l'alerte)
- Toutes les props HTML d'un `div` (ex: `className`, `id`, `data-*`)

#### Exemple

```tsx
<Alert variant="success">Profil mis a jour.</Alert>
<Alert variant="error" hidable onHide={() => console.log("hidden")}>
  Une erreur est survenue
</Alert>
```

### AuthForm

Formulaire d'authentification complet (email + password).

#### Props

- `mode?: "login" | "register"` (default: `"login"`)
- `error?: string` (erreur externe affichée dans une `Alert`)
- `onSubmit?: (data: { email: string; password: string }) => void`

#### Comportement

- Validation locale: email et mot de passe requis, format email valide
- Affiche une erreur locale si la validation echoue

#### Exemple

```tsx
<AuthForm
  mode="register"
  onSubmit={({ email, password }) => {
    console.log(email, password);
  }}
/>
```

### Avatar

Affiche une image de profil ou l'initiale du username.

#### Props

- `username: string` (obligatoire)
- `src?: string | null` (image)
- `size?: "sm" | "md" | "lg" | "xl"` (default: `"md"`)
- `className?: string`

#### Tailles

- `sm`: 32px
- `md`: 48px
- `lg`: 64px
- `xl`: 96px

#### Exemple

```tsx
<Avatar username="jerome" />
<Avatar username="jerome" src="/avatar.jpg" size="lg" />
```

### Btn

Bouton réutilisable avec variantes et tailles.

#### Props

- `variant?: "primary" | "secondary" | "ghost" | "danger"` (default: `"primary"`)
- `size?: "sm" | "md" | "lg"` (default: `"md"`)
- Toutes les props HTML d'un `button` (`type`, `disabled`, `onClick`, `className`, etc.)

#### Exemple

```tsx
<Btn variant="primary">Valider</Btn>
<Btn variant="secondary" size="sm">Annuler</Btn>
<Btn variant="danger" disabled>Supprimer</Btn>
```

### Container

Bloc visuel réutilisable avec variantes de style et label optionnel.

#### Props

- `variant?: "default" | "panel" | "terminal"` (default: `"default"`)
- `label?: string` (petit tag en haut du container)
- Toutes les props HTML d'un `div`

#### Exemple

```tsx
<Container variant="panel" label="stats">
  <Text>Contenu</Text>
</Container>
```

### Heading

Titre réutilisable (`h1` à `h4`) avec style terminal.

#### Props

- `level?: 1 | 2 | 3 | 4` (default: `1`)
- Toutes les props HTML d'un titre (`className`, etc.)

#### Exemple

```tsx
<Heading level={1}>Leaderboard</Heading>
<Heading level={3}>Section</Heading>
```

### Input

Champ texte réutilisable avec variantes et gestion d'erreur visuelle.

#### Props

- `variant?: "default" | "ghost"` (default: `"default"`)
- `label?: string` (label integre au composant)
- `error?: string` (message d'erreur affiché sous l'input)
- Toutes les props HTML d'un `input` (`type`, `value`, `onChange`, `placeholder`, `disabled`, etc.)

#### Exemple

```tsx
<Input
  label="Email"
  type="email"
  placeholder="you@example.com"
  value={email}
  onChange={(e) => setEmail(e.target.value)}
/>

<Input label="Password" type="password" error="Champ obligatoire" />
```

### Label

Label texte simple pour associer un libelle a un champ.

#### Props

- `htmlFor?: string`
- Toutes les props HTML d'un `span`/`label` (`className`, etc.)

#### Exemple

```tsx
<Label htmlFor="email">Email</Label>
```

### List

Liste générique pour afficher un tableau d'éléments avec un rendu personnalisé.

#### Props

- `items: T[]` (chaque item doit contenir `id: string | number`)
- `renderItem: (item: T, index: number) => React.ReactNode`
- `className?: string`

#### Notes

- Chaque element est encapsule automatiquement dans un `Container`.

#### Exemple

```tsx
type User = { id: number; name: string; score: number };

const users: User[] = [
  { id: 1, name: "Ada", score: 1200 },
  { id: 2, name: "Linus", score: 980 },
];

<List
  items={users}
  renderItem={(user) => (
    <div className="flex justify-between">
      <span>{user.name}</span>
      <span>{user.score}</span>
    </div>
  )}
/>
```

### StatCard

Composants pour afficher des statistiques en bloc.

#### StatCard Props

- `label?: string`
- `children: ReactNode`

#### StatItem Props

- `label: string`
- `value: string | number`
- `accent?: boolean` (met la valeur en couleur accent)

#### StatDivider

- Pas de props

#### Exemple

```tsx
<StatCard label="statistics">
  <StatItem label="Rank" value="#42" accent />
  <StatDivider />
  <StatItem label="Avg WPM" value="98" />
  <StatDivider />
  <StatItem label="Played" value="26" />
</StatCard>
```

### Text

Texte réutilisable avec variantes visuelles, tailles et balise HTML personnalisable.

#### Props

- `variant?: "default" | "dim" | "muted" | "accent" | "error" | "prompt"` (default: `"default"`)
- `size?: "xs" | "sm" | "base"` (default: `"sm"`)
- `as?: "p" | "span" | "label" | "li"` (default: `"p"`)
- Toutes les props HTML standard de l'element rendu

#### Exemple

```tsx
<Text>Texte par defaut</Text>
<Text variant="muted" size="xs">Texte secondaire</Text>
<Text as="span" variant="accent">Accent</Text>
<Text variant="prompt">Commande prete</Text>
```

## Layout

### Import

```tsx
import { PageLayout, PageWithSidebar } from "./layout";
```

### PageLayout

Conteneur de page simple en colonne avec padding et espacement.

#### Props

- `children: ReactNode` (obligatoire)
- `maxWidth?: string` (optionnel, ex: `"max-w-sm"`, `"max-w-3xl"`)

#### Comportement

- Si `maxWidth` est fourni, le contenu est centré horizontalement avec largeur limitée.
- Sans `maxWidth`, le contenu prend toute la largeur disponible.

#### Exemple

```tsx
<PageLayout>
	<h1>Dashboard</h1>
	<p>Contenu principal</p>
</PageLayout>

<PageLayout maxWidth="max-w-3xl">
	<h1>Profil</h1>
	<p>Section centrée</p>
</PageLayout>
```

### PageWithSidebar

Layout à deux zones: contenu principal + sidebar.

#### Props

- `children: ReactNode` (contenu principal)
- `sidebar: ReactNode` (contenu de la sidebar)

#### Comportement

- Mobile: affichage en colonne.
- `sm` et plus: affichage en ligne avec une sidebar de largeur fixe (`sm:w-64`).
- L’ordre visuel est ajusté automatiquement entre mobile et desktop.

#### Exemple

```tsx
<PageWithSidebar
	sidebar={
		<div>
			<h3>Menu</h3>
			<ul>
				<li>Profil</li>
				<li>Historique</li>
			</ul>
		</div>
	}
>
	<h1>Play</h1>
	<p>Contenu de la page</p>
</PageWithSidebar>
```

## Bonnes pratiques

- Préférer l'import depuis `src/components/index.ts`.
- Utiliser `className` pour des ajustements ponctuels sans dupliquer les composants.
- Garder ces composants "presentational" et mettre la logique dans les pages/features.
