This is a template for creating a simple project with Rollup and TypeScript.

* ./src/index.ts
* ./rollup.config.js
* ./package.json
* ./tsconfig.json
* ./index.html

### ./src/index.ts

```ts
import * as PIXI from 'pixi.js';
import {GlowFilter} from 'pixi-filters';

const app = new PIXI.Application({
    width: 220,
    height: 220
});
document.body.appendChild(app.view);

const graphic = new PIXI.Graphics()
  .beginFill(0xff0000)
  .drawRect(10, 10, 200, 200);

graphic.filters = [new GlowFilter()];
app.stage.addChild(graphic);
```

### ./rollup.config.js

```js
import typescript from "rollup-plugin-typescript2";
import resolve from "rollup-plugin-node-resolve";
import commonjs from "rollup-plugin-commonjs";

export default {
    input: "src/index.ts",
    output: {
        file: "bundle.js",
        format: "umd"
    },
    sourcemap: true,
    plugins: [
        typescript(),
        resolve({ jsnext: true }),
        commonjs()
    ],
    globals: {
        "pixi.js": "PIXI",
        "pixi-filters": "PIXI.filters"
    },
    external: [
        "pixi.js",
        "pixi-filters"
    ]
};
```

### ./package.json

```json
{
  "name": "example",
  "private": true,
  "scripts": {
    "build": "rollup -c"
  },
  "devDependencies": {
    "@types/pixi.js": "^4.5.7",
    "pixi-filters": "^2.0.0",
    "pixi.js": "^4.0.0",
    "rollup": "^0.50.0",
    "rollup-plugin-commonjs": "^8.0.0",
    "rollup-plugin-node-resolve": "^3.0.0",
    "rollup-plugin-typescript2": "^0.7.0",
    "typescript": "^2.5.3"
  }
}
```

### ./tsconfig.json

```json
{
    "compilerOptions": {
        "moduleResolution": "es6",
        "target": "es5",
        "removeComments": true,
        "noImplicitAny": true,
        "preserveConstEnums": true,
        "sourceMap": true,
        "inlineSources": true
    },
    "include": [
        "src/**/*"
    ],
    "exclude": [
        "node_modules"
    ]
}
```

### ./index.html

```html
<!doctype html>
<html>
  <head>
    <title>Example</title>
  </head>
  <body>
    <script src="node_modules/pixi.js/dist/pixi.min.js"></script>
    <script src="node_modules/pixi-filters/lib/pixi-filters.js"></script>
    <script src="bundle.js"></script>
  </body>
</html>
```