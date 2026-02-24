# template-react

A React starter template with a modern, opinionated stack for building scalable web applications.

## Stack

| Tool | Purpose |
|------|---------|
| [React 19](https://react.dev) | UI library |
| [TypeScript](https://www.typescriptlang.org) | Type safety |
| [Vite 7](https://vite.dev) + [SWC](https://swc.rs) | Build tool & Fast Refresh |
| [Tailwind CSS v4](https://tailwindcss.com) | Utility-first styling |
| [@tanstack/router](https://tanstack.com/router) | Type-safe file-based routing |
| [@tanstack/react-query](https://tanstack.com/query) | Async state & data fetching |
| [ESLint](https://eslint.org) + [Prettier](https://prettier.io) | Linting & formatting |

## Getting Started

```bash
# Install dependencies
pnpm install

# Start the development server
pnpm dev

# Start with network access (for mobile/device testing)
pnpm dev:host
```

## Scripts

| Command | Description |
|---------|-------------|
| `pnpm dev` | Start development server |
| `pnpm dev:host` | Start development server exposed on the network |
| `pnpm build` | Type-check and build for production |
| `pnpm preview` | Preview the production build locally |
| `pnpm lint` | Run ESLint |

## Project Structure

```
src/
├── routes/         # File-based routes (auto-discovered by @tanstack/router)
│   ├── __root.tsx  # Root layout
│   ├── index.tsx   # / route
│   └── about.tsx   # /about route
├── main.tsx        # Application entry point
├── index.css       # Global styles
└── routeTree.gen.ts  # Auto-generated route tree (do not edit manually)
```

## Routing

Routes are defined as files under `src/routes/`. The `@tanstack/router-plugin` for Vite watches for new route files while the dev server is running, automatically scaffolds the boilerplate, and updates `src/routeTree.gen.ts`.

To add a new route:

1. Start the dev server (`pnpm dev`)
2. Create a new file under `src/routes/` — e.g. `src/routes/dashboard.tsx`
3. @tanstack/router will scaffold the file and register the route in `routeTree.gen.ts` automatically

## Data Fetching

`@tanstack/react-query` is set up and ready to use. The `QueryClient` is configured in `main.tsx`.

```tsx
import { useQuery } from '@tanstack/react-query'

function MyComponent() {
  const { data, isPending } = useQuery({
    queryKey: ['todos'],
    queryFn: () => fetch('/api/todos').then(res => res.json()),
  })

  if (isPending) return <div>Loading...</div>
  return <ul>{data.map(todo => <li key={todo.id}>{todo.title}</li>)}</ul>
}
```

## Styling

Tailwind CSS v4 is integrated via the `@tailwindcss/vite` plugin — no separate config file needed. Use utility classes directly in your components.
