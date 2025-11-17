
# **README.md (Up to Current Stage)**

```md
# Turborepo Monorepo (TypeScript + npm)

This repository is a minimal monorepo built using **Turborepo 2.x**, **TypeScript**, and **npm workspaces**.  
It includes:

- A TypeScript app (`apps/web`)
- A shared TypeScript package (`packages/utils`)
- Automatic workspace linking (no publishing needed)
- Turborepo task pipeline (`tasks`) with dependency ordering

---

## Folder Structure

```

turbo-monorepo/
│
├── apps/
│   └── web/           → Main TypeScript application
│
├── packages/
│   └── utils/         → Shared TypeScript utility package
│
├── turbo.json         → Turborepo task configuration
├── package.json       → Root workspace + scripts
└── node_modules/      → Workspace-managed dependencies

````

---

## Root Setup

### Initialize the monorepo

```bash
npm init -y
npm install turbo --save-dev
````

### Add npm workspaces + scripts (root `package.json`)

```json
{
  "name": "turbo-monorepo",
  "version": "1.0.0",
  "private": true,
  "packageManager": "npm@10.8.1",
  "workspaces": [
    "apps/*",
    "packages/*"
  ],
  "scripts": {
    "dev": "turbo run dev",
    "build": "turbo run build",
    "lint": "turbo run lint"
  },
  "devDependencies": {
    "turbo": "^2.6.1"
  }
}
```

---

## 🚀 Create the `web` App (apps/web)

```bash
mkdir apps/web
cd apps/web
npm init -y
npm install typescript ts-node @types/node --save-dev
npx tsc --init
```

### Add a sample file

`apps/web/index.ts`

```ts
import { greet } from "@myorg/utils";

console.log(greet("Aryan"));
```

### Add scripts in `apps/web/package.json`

```json
"scripts": {
  "dev": "ts-node index.ts",
  "build": "tsc"
}
```

---

## Create Shared Package (packages/utils)

```bash
mkdir packages/utils
cd packages/utils
npm init -y
npm install typescript ts-node @types/node --save-dev
npx tsc --init
```

### Replace `tsconfig.json` with minimal ES module config

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "moduleResolution": "Node",
    "outDir": "dist",
    "declaration": true,
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true
  },
  "include": ["utils.ts"]
}
```

### Create the utility file

`packages/utils/utils.ts`:

```ts
export function greet(name: string) {
  return `Hello, ${name}!`;
}
```

### Update package.json for proper build output

```json
{
  "name": "@myorg/utils",
  "version": "1.0.0",
  "main": "dist/utils.js",
  "types": "dist/utils.d.ts",
  "scripts": {
    "build": "tsc"
  }
}
```

### Build the package

```bash
npm run build
```

---

## Turborepo Configuration (Root `turbo.json`)

```json
{
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**"]
    },
    "dev": {
      "dependsOn": ["^build"],
      "cache": false,
      "persistent": true
    },
    "lint": {
      "cache": false
    }
  }
}
```

### Meaning:

* `^build` → Build dependencies first (utils → web)
* `dev` runs after shared package is built
* `dist/**` declared as output folder for caching
* `persistent: true` keeps dev command running

---

## Run the Monorepo

From the **root folder**:

```bash
npm install
npm run dev
```

Expected output:

```
Hello, Aryan!
```