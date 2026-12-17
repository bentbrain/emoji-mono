# Emoji Mono

A small collection of single-purpose emoji animations. Each site sends an
emoji bouncing around the viewport and switches to another skin-tone variant
whenever it hits an edge.

The monorepo consolidates the original standalone Hand Shake and Middle Finger
experiments so they can share the animation, layout, styling and tooling.

## Apps

- `apps/hand-shake` cycles through the 20 mixed-skin-tone handshake emoji
  combinations.
- `apps/middle-finger` cycles through the five middle-finger skin-tone
  variants.

## Shared packages

- `@repo/astro-shared` holds the shared Astro config (Tailwind CSS through
  `@tailwindcss/vite`), the page layout and the `EmojiDisplay` component that
  runs the bouncing animation.
- `@repo/tailwind` holds the shared Tailwind CSS theme.
- `@repo/typescript-config` holds the shared TypeScript configuration.
- `@repo/ui` holds the `cn()` class-name helper.

## Stack

- Astro
- TypeScript
- Tailwind CSS
- Turborepo
- Bun workspaces

## Local development

Use Node.js 22.23.4 or newer and Bun 1.4.5. Install the workspace dependencies:

```sh
bun install
```

Run every app in development mode:

```sh
bun run dev
```

Or run one app at a time:

```sh
bunx turbo dev --filter=hand-shake
bunx turbo dev --filter=middle-finger
```

Hand Shake uses Astro's default port, `4321`. Middle Finger uses `4322`.

The animation runs in the browser and follows viewport resizing. The sites
need no backend and no environment variables.

## Build and check

```sh
bun run build
bun run check-types
bun run knip
bun run test
```

`bun run build` writes each site's static output to `apps/<app>/dist`.
`bun run test` checks that built output, so run the build first. The tests
load each page's animation script in a simulated browser and check that the
emoji stays inside the viewport, changes variant on a bounce and stays in
bounds after a resize.

To serve a built site locally, run `bun run preview` inside its app
directory.

CI runs `bun install --frozen-lockfile`, then knip, the type check, the build
and the tests on every pull request and on pushes to `main`.

## Other scripts

- `bun run format` formats TypeScript and Markdown files with Prettier.
- `bun run clean:workspaces` removes each workspace's build output, caches and
  `node_modules`.
- `bun run clean` removes the root `node_modules`.
