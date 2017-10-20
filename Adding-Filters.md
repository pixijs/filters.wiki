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

### ☑️  Add To Examples

Update **examples/index.html** to add the new filter. There are two types of filters that can be added, whole scene filters and per-fish filters. Following the existing example for adding to one of these spots.

### ☑️  Screenshot

The documentation and readme files contain previews of each filter. To add a new filter, edit **tools/screenshots/config.json** and add a new entry for the filter to the `images` collection. This will auto-generate a PNG file when running `npm run build`. If the filter is better shown animated, it's also possible to create a GIF animation. There are examples of both, for instance, BloomFilter (static PNG) and ShockwaveFilter (animated GIF).

### ☑️  Check the list of modified global files

```
	modified:   filters/all/src/index.js
	modified:   filters/all/package.json
	modified:   filters/all/types.d.ts
	modified:   filters/all/README.md
	modified:   examples/index.html
	modified:   tools/screenshots/config.json
	modified:   README.md
```
