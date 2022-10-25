# Setup Sveltekit project
> SvelteKit is a framework for building web applications of all sizes, with a beautiful development experience and flexible folder-based routing.

to create the project in the base directory

```bash
npm create svelte@latest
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
```bash
npm install
```
## Test Sveltekit app
start the dev server
```bash
npm run dev -- --open
```
open your browser and navigate to `http://localhost:5173`

you should see something like this:

![sveltekit Welcome Page](images/sveltekit_web.png)

# Setup Tailwindcss
>Tailwind CSS is a utility-first CSS framework designed to enable users to create applications faster and easier.

instal Tailwindcss using svelte-adder
```bash
npx svelte-add@latest tailwindcss
npm install
```
## Test Tailwind 
Add a tailwind class to svelte's main page `src/routes/+page.svelte`

```html
<h1 class="bg-red-600">Welcome to SvelteKit</h1>
```
you should see something like this on the webpage:

![Svelte git red background](images/sveltekit_red_bg.png)

# Setup vitest
> Vitest is a blazing fast unit test framework powered by Vite.

Add vitest to project

```bash
npm add -D vitest
```

to run the tests add the following scripts to your `package.json`

```json
{
  "scripts": {
    "test": "vitest",
    "test:coverage": "vitest run --coverage"
  }
}
```

## Test vitest 
Add a new `test` folder in `src` and add a new file `firstTest.test.ts` to it.

```ts
import { describe, expect, it } from 'vitest'

describe('testing the tests', () => {
    it('should return true', () => {
        expect(true).toBeTruthy();
    });
});
```

now run the tests using the script we added before.

```bash
npm run test
```

you should see somehting like this:

```bash
src/test/firstTest.test.ts (1)

Test Files  1 passed (1)
     Tests  1 passed (1)
  Start at  18:55:59
  Duration  845ms (transform 387ms, setup 0ms, collect 32ms, tests 3ms)
```

# Setup Cypress
> Cypress testing is a JavaScript-based end-to-end framework for modern web test automation.

Add Cypress to project
```bash
npm install -D cypress
```

Open cypress Desktop
```bash
npx cypress open
```
or add script to `package.json`
```json
"scripts": {
	"cypress:open": "cypress open"
}
```
and run it using
```bash
npm run cypress:open
```

## Configure E2E Testing
> E2E or end-to-end testing is a methodology used for ensuring that applications behave as expected and that the flow of data is maintained for all kinds of user tasks and processes

![cypress desktop app, e2e testing](images/cypress_e2e.png)

Then cypress will configure the project to use e2e tests automatically.

![cypress e2e testing, configurations](images/cypress_e2e_configs.png)

> As component testing is not yet configured for sveltekit, we will skip component testing.

# Setup Histoire

> Histoire is a tool to generate stories applications (or "books").

Install needed dependencies
```bash
npm i -D histoire @histoire/plugin-svelte
```

Add Histoire configuration to `vite.config.ts`
```ts
import { HstSvelte } from '@histoire/plugin-svelte';

const config: UserConfig = {
	histoire: {
		plugins: [HstSvelte()]
	}
};
```
To be able to use Sveltekit's `$lib` we need to explicitly add the Sveltekit import alias to the Vite config.

So `vite.config.ts` will look like this:
```ts
import { HstSvelte } from '@histoire/plugin-svelte';
import { fileURLToPath, URL } from 'url';

const config: UserConfig = {
	histoire: {
		plugins: [HstSvelte()],
		vite: {
			resolve: {
				alias: {
					$lib: fileURLToPath(new URL('./src/lib', import.meta.url)),
				}
			}
		}
	}
};
```
> Make sure to add the `lib` folder in `src` if you didn't already.

Add Histoire scripts to `package.json`
```json
{
  "scripts": {
    "story:dev": "histoire dev",
    "story:build": "histoire build",
    "story:preview": "histoire preview"
  }
}
```
## Histoire / Tailwind support
To be able to preview tailwindcss classes in Histoire, we need to include it.

First create a `src/histoire-setup.ts` with the following content.
```ts
import './app.postcss';
```
Then add the setup script to Histoire config in `vite.config.ts`
```ts
const config: UserConfig = {
	histoire: {
		setupFile: './src/histoire-setup.ts',
	}
};
```
## Test Histoire
Add a test component in the `src/lib` folder.
```html
<div class="bg-red-600">Test story</div>
```
Create a new `src/stories` folder and add a new story `testStory.story.svelte`
```svelte
<script lang="ts">
	import type { Hst } from '@histoire/plugin-svelte';
	import TestComponents from '$lib/testComponents.svelte';

	export let Hst: Hst;
</script>

<Hst.Story>
	<TestComponents/>
</Hst.Story>
```

> Notice the story is importing Svelte component using the `$lib` path.

Now run Histoire using the `story:dev` script:
```bash
npm run story:dev
```

you should see something like this:
![Histoire](images/histoire.png)

# Setup mysql Database
Windows mysql installer https://www.mysql.com/downloads/

Start `MySql` server
```bash
'C:\Program Files\MySQL\MySQL Server 8.0\bin\mysqld.exe' --console
```

Open MySql `Shell` to create a new Database
```sql
\sql
\connect root@localhost:3306
```
Create a new `Database`
```sql
CREATE DATABASE MyBlog
```