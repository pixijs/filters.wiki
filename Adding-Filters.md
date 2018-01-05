The process for adding a new filter is complicate because of all the places where examples, screenshots, documentation and code are generated. The easy way is to copy an existing filter (e.g., **filters/bloom**). _Note: do not copy the **filters/all** folder as this is the combined package for all filters._

### ☑️ Package

Make sure to update the `name`, `module` and `main` fields in the **package.json** file. The `name` should follow the format `@pixi/filter-*` where `*` is the [kebab-cased](https://en.wikipedia.org/wiki/Letter_case#Special_case_styles) name. The `module` field should be in the format `lib/filter-*.es.min.js` and the `main` field should be in the format `lib/filter-*.min.js`.

### ☑️ Typings

Update the local **types.d.ts** file to update to the API of the new filter. Also, update the **filters/all/types.d.ts** to add the same typings.

### ☑️ README's

There are three README.md files that need to be updated:

* The filter's README.md (update the module name and class name)
* The repo's README.md
* The **pixi-filters** README.md in **filters/all/README.md**

### ☑️  Source Files

When copying an existing filter, make sure to edit the **src** directory with in the filter. Make sure to edit the **index.js** the main filter file, the filter's namespace at the bottom of the main filter file (e.g. `PIXI.filters.NewFilter = NewFilter;`), and the name of the fragment file and import.

### ☑️  Documentation

Make sure that the class description, example and images match the name of the output.

### ☑️  Update "all"

* Add the new filters to the `devDependencies` of **filters/all/package.json**
* Add a new line to export filter from **filters/all/src/index.js**

### ☑️  Add To Demo

Update **tools/demo/src/filters/** to add the new filter. Add a new configuration for the demo as well as update **index.js** to add to the list. Make sure to add in alphabetical order.

### ☑️  Screenshot

The documentation and readme files contain previews of each filter. To add a new filter, edit **tools/screenshots/config.json** and add a new entry for the filter to the `images` collection. This will auto-generate a PNG file when running `npm run build`. If the filter is better shown animated, it's also possible to create a GIF animation. There are examples of both, for instance, BloomFilter (static PNG) and ShockwaveFilter (animated GIF).

### ☑️  Check the list of modified global files

```
modified:   bundle/src/index.js
modified:   bundle/package.json
modified:   bundle/types.d.ts
modified:   bundle/README.md
modified:   tools/demo/src/filters/index.js
modified:   tools/screenshots/config.json
modified:   README.md
```

### ☑️  There are maybe some new files like these
```
added:   filter/[foo-bar]/package.json
added:   filter/[foo-bar]/types.d.ts
added:   filter/[foo-bar]/README.md
added:   filter/[foo-bar]/LICENSE

added:   filter/[foo-bar]/src/[FooBarFilter].js
added:   filter/[foo-bar]/src/[foo-bar].vert
added:   filter/[foo-bar]/src/[foo-bar].frag
added:   filter/[foo-bar]/src/index.js

added:   tools/demo/src/filters/[foo-bar].js
```
* `foo bar` is your filter's name.
* `.vert` & `.frag` are not required.


