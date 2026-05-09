# AGENTS.md — JitHub

## Project Overview

JitHub is a React Native mobile app (built with Expo) that lets users browse GitHub repositories. It displays repos from a configurable GitHub user (defaults to `react-native-community`), supports infinite scroll pagination, client-side search filtering, and detailed repo views with stats and language breakdowns.

## Tech Stack

- **Runtime**: React Native via Expo SDK 40 (React 16.13.1)
- **State Management**: Redux + Redux-Saga + Redux-Logger
- **Navigation**: React Navigation v5 (Stack Navigator)
- **HTTP**: Axios
- **Icons**: @expo/vector-icons (FontAwesome, Octicons, MaterialIcons)
- **Fonts**: Roboto (Bold, Regular) via expo-font
- **Linting**: ESLint with React Hooks plugin
- **Build**: Babel with babel-preset-expo

## Setup & Dev Commands

```bash
# Install dependencies
yarn install

# Start Expo dev server
yarn start

# Platform-specific
yarn ios
yarn android
yarn web
```

## Testing

No test framework is currently configured. If adding tests, use Jest (already bundled with Expo). Place test files alongside the source files they cover using the naming pattern `*.test.js` or `*.test.jsx`.

## Architecture

```
App.js                          # Entry point: Redux Provider + Navigation
src/
├── redux/                      # State management (Redux + Sagas)
│   ├── gituser/                # Current GitHub user slice
│   ├── repo-list/              # Repository list slice (paginated)
│   ├── repo-details/           # Repository details + languages slice
│   ├── store.js                # Store config (saga + logger middleware)
│   ├── root-reducer.js         # combineReducers
│   ├── root-saga.js            # Root saga (combines all feature sagas)
│   └── selectors.js            # Reusable selectors
├── views/                      # Screen-level components
│   ├── home/                   # Home screen (search + repo list)
│   └── repo-details/           # Repo details screen
└── components/                 # Reusable UI components
    ├── header/                 # App header/branding
    ├── home/
    │   ├── repo-list/          # FlatList wrapper with pagination
    │   └── repo-card/          # Individual repo card
    ├── repo-details/
    │   ├── repo-stat/          # Single stat (stars/forks/watchers)
    │   ├── repo-stat-list/     # Stats container
    │   ├── repo-language/      # Single language bar
    │   └── repo-language-list/ # Languages container
    ├── loader/                 # ActivityIndicator spinner
    ├── error/                  # Error message display
    └── my-button/              # Custom button
```

## Code Style & Conventions

### File Naming
- **kebab-case** for files and folders: `repo-card.component.jsx`, `repo-card.styles.jsx`
- Each component has a paired `.component.jsx` and `.styles.jsx` file
- Redux slices have `.actions.js`, `.reducer.js`, and `.sagas.js` files

### Component Style
- Functional components with React Hooks (`useState`, `useEffect`)
- Redux hooks: `useDispatch`, `useSelector`
- Navigation hook: `useNavigation`
- Styles in separate files using `StyleSheet.create()`

### Redux Conventions
- Action types are string constants in SCREAMING_SNAKE_CASE
- Async pattern: `*_REQUESTED` → `*_SUCCESS` / `*_FAILED`
- Action creators are camelCase functions
- Sagas handle all async side effects (API calls)
- State updates use spread operator for immutability

### State Shape
```javascript
{
  gitUser: { currentUser: "react-native-community" },
  repoList: { data: [], allLoaded: false, loading: false, error: false },
  repoDetails: { details: {}, languages: [], loading: false, error: false }
}
```

## Data Flow

1. Component dispatches an action (e.g., `setRepoList(url, perPage)`)
2. Redux-Saga intercepts the `*_REQUESTED` action
3. Saga calls GitHub API via Axios
4. On success: dispatches `*_SUCCESS` with response data
5. On failure: dispatches `*_FAILED` with error flag
6. Reducer updates state
7. Component re-renders via `useSelector`

## API Integration

All API calls go through Redux-Saga using Axios. Endpoints used:

| Endpoint | Purpose |
|----------|---------|
| `GET /users/{user}/repos?per_page=N&page=N` | List repos (paginated) |
| `GET /repos/{user}/{repo}` | Repo details |
| `GET {repo.languages_url}` | Language breakdown |

No authentication is used (public GitHub API).

## Navigation

Two screens in a Stack Navigator:
- **Home** → displays repo list with search bar
- **RepoDetails** → displays repo stats and languages

Navigation params: `{ repoName: string }` passed to RepoDetails.

## Commit Message Conventions

This project follows the [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) specification.

### Format

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### Types

| Type | When to use |
|------|-------------|
| `feat` | A new feature (correlates with MINOR in SemVer) |
| `fix` | A bug fix (correlates with PATCH in SemVer) |
| `docs` | Documentation-only changes |
| `style` | Changes that do not affect code meaning (whitespace, formatting) |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `perf` | Performance improvement |
| `test` | Adding or updating tests |
| `build` | Changes to the build system or dependencies |
| `chore` | Maintenance tasks that don't modify src or test files |

### Scopes

Use the feature area as scope when it adds clarity:

- `feat(navigation):` — navigation changes
- `fix(redux):` — state management fixes
- `style(repo-card):` — styling changes to a specific component
- `docs(agents):` — documentation updates

### Breaking Changes

Append `!` after the type/scope or add a `BREAKING CHANGE:` footer:

```
feat!: drop support for Expo SDK 39

BREAKING CHANGE: minimum Expo SDK version is now 40
```

### Examples

```
feat(home): add pull-to-refresh on repo list
fix(saga): handle network timeout in repo details fetch
docs: add AGENTS.md with project conventions
refactor(redux): extract action type constants
chore: upgrade axios to latest patch version
```

## PR Guidelines

- Branch from `master` and open a PR back to `master`
- PR title should follow the same conventional commit format (e.g., `feat(home): add search history`)
- Include a short summary of changes and what was tested in the PR description
- Ensure linting passes before requesting review

## Security Considerations

- The GitHub API is used without authentication tokens. Unauthenticated requests are rate-limited to 60 requests/hour per IP. Do not add API tokens to source code.
- If auth tokens are ever needed, use environment variables and add `.env` to `.gitignore`.
- This app uses Expo managed workflow. Avoid installing packages that require native linking or ejecting.

## Guidelines for AI Agents

- Follow existing kebab-case file naming and `*.component.jsx` / `*.styles.jsx` pattern
- New features should use functional components with hooks
- Use Redux-Saga for any new async operations (not thunks)
- Keep action types as plain strings (no constants file exists)
- Styles go in separate `.styles.jsx` files using `StyleSheet.create()`
- Components are split into `views/` (screens) and `components/` (reusable UI)
- The app uses Expo managed workflow — avoid native module changes that require ejecting
- GitHub API is used without auth tokens; be mindful of rate limits
- Always use conventional commit messages when committing changes
- Run `yarn start` to verify the app launches without errors after making changes
