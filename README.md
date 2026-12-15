# tmpl-javascript-npm-angular

KubeRocketCI template for a single-page web app built with Angular 21 (standalone components) and TypeScript, served by nginx.

## Stack

| Component       | Version                                            |
| --------------- | -------------------------------------------------- |
| Node.js (build) | 24 LTS                                             |
| Angular         | 21                                                 |
| TypeScript      | 5.9                                                |
| Builder         | `@angular/build` (esbuild)                         |
| Package manager | npm                                                |
| Tests           | `ng test` with Vitest, V8 coverage                 |
| Lint            | angular-eslint, Prettier                           |
| Runtime image   | `nginxinc/nginx-unprivileged:1.31-alpine3.23-slim` |

## Scripts

```bash
npm ci                  # install dependencies
npm start               # dev server on http://localhost:4200
npm run build           # production build to dist/my-app/browser/
npm run type-check      # tsc for app and specs
npm run lint            # ESLint
npm run format:check    # Prettier
npm test                # run the tests once
npm run test:coverage   # tests with coverage
```

## Docker

The Dockerfile copies the built `dist/my-app/browser/`, so build first. nginx listens on port 8080.

```bash
npm ci && npm run build
docker build -t tmpl-javascript-npm-angular .
docker run --rm -p 8080:8080 tmpl-javascript-npm-angular
```

## License

Apache License 2.0, see [LICENSE](LICENSE).
