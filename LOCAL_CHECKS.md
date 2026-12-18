# Local verification

Run the relevant checks during development and the complete applicable suite before a release. Use the project’s existing QA and platform testing instructions.

Use Node.js 22 and install dependencies from the lockfile.

```sh
npm ci
npm run check
npm audit --audit-level=high
```

