# @repo/astro-shared

Shared Astro code for the emoji apps.

| Export                                             | Contents                                                                      |
| :------------------------------------------------- | :---------------------------------------------------------------------------- |
| `@repo/astro-shared/astro.config`                  | Astro config that adds Tailwind CSS through `@tailwindcss/vite`               |
| `@repo/astro-shared/layouts/Layout.astro`          | HTML page shell with the global stylesheet, `/favicon.png` and a `title` prop |
| `@repo/astro-shared/components/EmojiDisplay.astro` | Bouncing-emoji animation. Pass the variants in the `emojis` prop              |
| `@repo/astro-shared/tsconfig`                      | Astro strict TypeScript config                                                |

`EmojiDisplay` moves the emoji at 240 px per second, bounces it off the
viewport edges and shows a different random entry from `emojis` after each
bounce. It keeps the emoji inside the viewport when the window resizes.

`src/styles/global.css` imports the `@repo/tailwind` theme.

Run `bun run check-types` in this directory to type-check the package with
`astro check`.
