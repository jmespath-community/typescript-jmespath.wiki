To publish a new version, complete the following steps:

First ensure you have committed all the code.
Then run unit-tests:

```sh
git pristine && npm install && npx jest --coverage
```

Update the package version:

```sh
npm version <minor|patch>
```

Produce and publish the package:

```sh
git pristine && npm install && npm run build
npm pack
npm publish <package.json>
```

Compute the CDN _subresource integrity_ hash for web publishing:
[https://www.srihash.org/](https://www.srihash.org/)



