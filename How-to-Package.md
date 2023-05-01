To publish a new version, complete the following steps:

```sh
git pristine && npm run install && npx jest --coverage
npm run build
npm pack
npm publish <package.json>
```