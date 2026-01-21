# react-setup


## Webpack Configuration
[webpack](https://www.w3schools.com/typescript/typescript_tooling.php)

If you choose Webpack, this minimal setup transpiles TypeScript, handles CSS, and servers your app with 
`webpack-dev-server`.

## TypeScript Configuration

A strict `tsconfig.json` that targets modern browsers.
The optional `baseUrl` and `paths` help with absolute imports like `@/components/Button`.

## Development Environment Setup
Configure your editor to surface lint errors, format on save,and 
debug efficiently.

## VS Code Extensions
```
Recommended extensions for VS Code:
- TypeScript +Webpack Problem Matchers -for better error reporting
- ESLint - Integrates ESLint into VS Code
- Prettier -Code formatter - For consistent code formatting
- Path IntelliSense - Autocomplete filenames
- Error Lens - Show errors inline

```
## VS Code Settings
 Use Prettier as the default formatter, fix ESLint issues on save,
 and prefer non-relative import paths.
 ## Debugging  Configuration

Launch Chrome against your dev server and run 
Node-based test debugging directly from VS Code

## Testing Setup
Jest with Testing Library is a popular setup for testing 
React + TypeScript apps.
[JEST](https://jestjs.io/)

Install Jest,TypeScript support, and React Testing Library utilities
for DOM assertions and user interactions.
