# Sveltekit Setup
> SvelteKit is a framework for building web applications of all sizes, with a beautiful development experience and flexible filesystem-based routing.
## Setup Sveltekit project
to create the project in the base directory

```
npm create svelte@latest MyBlog
Need to install the following packages:
  create-svelte@2.0.0-next.184
Ok to proceed? (y) y

create-svelte version 2.0.0-next.184

Welcome to SvelteKit!

This is release candidate software; expect bugs and missing features.

Problems? Open an issue on https://github.com/sveltejs/kit/issues if none exists already.

√ Where should we create your project?
  (leave blank to use current directory) ...
√ Directory not empty. Continue? ... yes
√ Which Svelte app template? » Skeleton project
√ Add type checking with TypeScript? » Yes, using TypeScript syntax
√ Add ESLint for code linting? ... No / Yes
√ Add Prettier for code formatting? ... No / Yes

Your project is ready!
✔ Typescript
  Inside Svelte components, use <script lang="ts">
✔ ESLint
  https://github.com/sveltejs/eslint-plugin-svelte3
✔ Prettier
  https://github.com/sveltejs/prettier-plugin-svelte#options
```
install sveltekit dependencies
```
npm install
```
start the dev server
```
npm run dev -- --open
```
open your browser and navigate to `http://localhost:5173`

you should see something like this:

![sveltekit Welcome Page](images/sveltekit_web.png)