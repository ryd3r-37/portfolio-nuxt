# Nuxt Minimal Starter

Look at the [Nuxt documentation](https://nuxt.com/docs/getting-started/introduction) to learn more.

## Setup

Make sure to install dependencies:

```bash
# npm
npm install

# pnpm
pnpm install

# yarn
yarn install

# bun
bun install
```

## Development Server

Start the development server on `http://localhost:3000`:

```bash
# npm
npm run dev

# pnpm
pnpm dev

# yarn
yarn dev

# bun
bun run dev
```

## Production

Build the application for production:

```bash
# npm
npm run build

# pnpm
pnpm build

# yarn
yarn build

# bun
bun run build
```

Locally preview production build:

```bash
# npm
npm run preview

# pnpm
pnpm preview

# yarn
yarn preview

# bun
bun run preview
```

Check out the [deployment documentation](https://nuxt.com/docs/getting-started/deployment) for more information.

## Project Requirements Setup

This revised version adds reusable Vue components, page SEO metadata, a custom 404 page, DaisyUI, and Lucide icons while keeping the existing dark/red portfolio design.

### 1. Install the additional packages

Run these commands from the project folder:

```bash
npm install -D daisyui@^4.12.24
npm install lucide-vue-next
```

DaisyUI 4 is used because this project already uses Tailwind CSS 3.4.19. Do not install DaisyUI 5 unless you first migrate the project to Tailwind CSS 4.

### 2. Start the project

```bash
npm install
npm run dev
```

Open the local URL shown in the terminal.

### 3. Check the requirements

- **Page Components:** see `app/components/PortfolioSidebar.vue`, `PortfolioBackground.vue`, `PortfolioFooter.vue`, and `ContentCard.vue`. These are reused by the portfolio pages.
- **Tailwind and DaisyUI:** see `tailwind.config.cjs` and the DaisyUI `btn` classes in the sidebar and error page.
- **SEO and Meta Info:** each of the four files in `app/pages/` contains both `useHead()` and `useSeoMeta()`.
- **Custom 404:** see `app/error.vue` and `app/pages/[...slug].vue`. To test it, open a made-up route such as `/this-page-does-not-exist`.
- **Icon bonus:** Lucide icons are used in the sidebar and error page through `lucide-vue-next`.

The optional further-integration bonus (New Relic, Leaflet, or Apache ECharts) is not included in this revision.
