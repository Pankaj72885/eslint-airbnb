# Project Linter and Formatter Setup Guide

This guide provides a comprehensive setup for ESLint (code quality) and Prettier (code formatting) for a modern vanilla JavaScript project using `pnpm`.

The configuration is heavily commented to explain every choice, making it easy to understand and customize for your specific needs.

## Table of Contents

1.  [Project Initialization](#1-project-initialization)
2.  [Install Dependencies](#2-install-dependencies)
3.  [Configure ESLint](#3-configure-eslint)
4.  [Configure Prettier](#4-configure-prettier)
5.  [Create Ignore Files](#5-create-ignore-files)
6.  [Add package.json Scripts](#6-add-packagejson-scripts)
7.  [Usage](#7-usage)
8.  [Recommended: VS Code Integration](#8-recommended-vs-code-integration)
9.  [File Summary](#9-file-summary)

---

## 1. Project Initialization

First, create a project directory and initialize it with `pnpm` to create a `package.json` file.

```bash
mkdir my-project
cd my-project
pnpm init
```

## 2. Install Dependencies

Install all the necessary development dependencies with a single command.

```bash
pnpm add -D eslint prettier eslint-config-airbnb-base eslint-plugin-import eslint-config-prettier eslint-plugin-prettier
```

## 3. Configure ESLint

Create a file named `.eslintrc.cjs` in your project's root. This file contains all the rules for your code quality.

#### File: `.eslintrc.cjs`

```javascript
// .eslintrc.cjs

// Using `module.exports` because this is a CommonJS module file.
module.exports = {
  // `env` specifies the environments your code will run in.
  // This defines global variables that are available in those environments.
  env: {
    // `browser: true` adds browser global variables like `window`, `document`, etc.
    browser: true,
    // `node: true` adds Node.js global variables and Node.js scoping.
    node: true,
    // `es2021: true` adds all ECMAScript 2021 globals and automatically sets
    // the `parserOptions.ecmaVersion` property to 12.
    es2021: true,
  },

  // `extends` is an array of base configurations to extend.
  // The configurations are applied in order, with later ones overriding earlier ones.
  extends: [
    // 'eslint:recommended' is a set of rules that ESLint's team recommends for everyone.
    // It catches common problems and best practices.
    "eslint:recommended",

    // 'airbnb-base' provides a strict, modern, and widely-used set of rules from Airbnb.
    // It's excellent for enforcing high-quality, consistent code.
    "airbnb-base",

    // 'plugin:prettier/recommended' is a special configuration that does two things:
    // 1. Integrates Prettier with ESLint by running it as an ESLint rule (`eslint-plugin-prettier`).
    // 2. Disables any ESLint rules that might conflict with Prettier (`eslint-config-prettier`).
    // IMPORTANT: This must always be the LAST item in the `extends` array.
    "plugin:prettier/recommended",
  ],

  // `parserOptions` allows you to specify the JavaScript language options you want to support.
  parserOptions: {
    // `ecmaVersion: 'latest'` tells ESLint to use the most recent ECMAScript version.
    ecmaVersion: "latest",
    // `sourceType: 'module'` allows for the use of ES Modules (import/export syntax).
    sourceType: "module",
  },

  // `rules` is where you can override or add specific ESLint rules.
  // The value can be 'off' (0), 'warn' (1), or 'error' (2).
  rules: {
    // This rule enforces using `const` for variables that are never reassigned.
    "prefer-const": "error",

    // This warns about variables that are declared but never used.
    // 'warn' is often preferred over 'error' during development.
    "no-unused-vars": "warn",

    // It's common to use `console.log` during development.
    // This rule changes the `no-console` error from Airbnb's config to a warning.
    // You might want to change this to 'error' for production builds.
    "no-console": "warn",
  },
};
```

## 4. Configure Prettier

Create a `.prettierrc.js` file in your project's root. Using a `.js` file allows us to add comments to explain each option.

#### File: `.prettierrc.js`

```javascript
// .prettierrc.js

// Using `module.exports` for a JS configuration file.
module.exports = {
  // `printWidth` specifies the line length that the printer will wrap on.
  printWidth: 80,

  // `tabWidth` specifies the number of spaces per indentation-level.
  tabWidth: 2,

  // `useTabs` specifies whether to indent lines with tabs instead of spaces.
  // `false` is the modern standard to ensure consistent spacing across all editors.
  useTabs: false,

  // `semi` specifies whether to print semicolons at the ends of statements.
  // `true` is safer and more common in many style guides.
  semi: true,

  // `singleQuote` specifies whether to use single quotes instead of double quotes.
  // `true` is a popular choice for modern JavaScript.
  singleQuote: true,

  // `trailingComma` specifies where to print trailing commas.
  // 'all' - Trailing commas wherever possible. This is great for cleaner Git diffs.
  trailingComma: "all",

  // `bracketSpacing` specifies whether to print spaces between brackets in object literals.
  // `true` -> `{ foo: bar }`
  bracketSpacing: true,

  // `arrowParens` controls the inclusion of parentheses around a sole arrow function parameter.
  // 'always' - Always include parens. Example: `(x) => x`
  arrowParens: "always",

  // `endOfLine` controls the line ending style.
  // 'lf' - Line Feed only (\n), common on Linux and macOS.
  // 'auto' - Maintain existing line endings.
  endOfLine: "lf",
};
```

## 5. Create Ignore Files

These files prevent ESLint and Prettier from checking unimportant or auto-generated files. Create both in your project root.

#### File: `.eslintignore`

```
# Ignore the folder where all dependencies are installed.
node_modules

# Ignore the folder where build output is typically placed.
dist
```

#### File: `.prettierignore`

```
# Ignore dependency folders.
node_modules

# Ignore build output folders.
dist

# It's good practice to ignore lock files as they are auto-generated.
package-lock.json
pnpm-lock.yaml

# Ignore configuration files.
.prettierrc.js
.eslintrc.cjs
```

## 6. Add package.json Scripts

Add these scripts to your `package.json` to easily run the tools from your terminal.

#### File: `package.json`

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "lint": "eslint . --ext .js",
    "lint:fix": "eslint . --ext .js --fix",
    "format": "prettier --write ."
  },
  "keywords": [],
  "author": "",
  "license": "ISC"
}
```

## 7. Usage

Run these commands in your terminal to check and fix your code.

```bash
# Check for ESLint errors and warnings
pnpm lint

# Automatically fix all fixable ESLint errors
pnpm lint:fix

# Format all files in the project with Prettier
pnpm format
```

## 8. Recommended: VS Code Integration

For the best development experience, configure your editor to format and lint automatically on save.

1.  **Install Extensions**: In VS Code, install the `ESLint` and `Prettier - Code formatter` extensions.
2.  **Create Settings File**: Create a folder named `.vscode` in your project root and add a `settings.json` file inside it.

#### File: `.vscode/settings.json`

```json
{
  // Automatically format the entire file when you save it.
  "editor.formatOnSave": true,

  // Sets Prettier as the default formatter for all files.
  "editor.defaultFormatter": "esbenp.prettier-vscode",

  // This runs ESLint's auto-fix command on save.
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  }
}
```

## 9. File Summary

Here are all the configuration files created in this guide:

| File                    | Purpose                                                                 |
| ----------------------- | ----------------------------------------------------------------------- |
| `.eslintrc.cjs`         | Configures all ESLint rules for code quality and error checking.        |
| `.prettierrc.js`        | Configures all Prettier rules for code formatting and style.            |
| `.eslintignore`         | Specifies files and directories for ESLint to ignore.                   |
| `.prettierignore`       | Specifies files and directories for Prettier to ignore.                 |
| `.vscode/settings.json` | Recommends editor settings for automatic formatting and fixing on save. |

---
