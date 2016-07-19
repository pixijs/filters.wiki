### Steps for Publishing

1. Bump the version in **package.json** and **bower.json**
2. Push the latest builds to the **publish** branch `npm run deploy`
3. [Create a release](https://github.com/pixijs/pixi-filters/releases/new) in GitHub and point to **publish** branch
4. Run `npm publish` to push the latest version to NPM