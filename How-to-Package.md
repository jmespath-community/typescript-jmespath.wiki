To publish a new version, complete the following steps:

First ensure you have committed all the code.
Then run unit-tests:

```sh
git pristine && npm run install && npx jest --coverage
```

Update the package version:

```sh
npm update <minor|patch>
```

Produce and publish the package:

```sh
npm run build
npm pack
npm publish <package.json>
```