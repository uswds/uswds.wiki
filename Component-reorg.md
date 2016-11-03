> ⚠️ 📓 **This is a draft proposal!** 📓 ⚠️ 

## Goals:

1. **Make components more modular.**

  * In [Sass]/[SCSS] environments, via [`@import`][sass import]
  * In JavaScript "bundles", via `require()`

1. **Establish a self-documenting directory layout.**

  The layout should "make sense" in the context of GitHub, package
  managers such as [npm], static site generators ([Jekyll],
  [Fractal], etc.), and as a static download (zip). If we're
  successful, this could also increase open source contributions.


## Layout
Here, `uswds/` is the top-level project directory in git and [on
github](/18F/web-design-standards).

<pre>
uswds/
├── dist/
├── fractal/
|   ├── index.js
|   └── README.md
├── <a href="#src">src/</a>
|   ├── <a href="#srccomponents">components/</a>
|   |   ├── <a href="#srccomponentscomponent">some-component/</a>
|   |   ├── index.js
|   |   └── README.md
|   ├── abstract/
|   |   ├── _variables.scss
|   |   ├── _functions.scss
|   |   ├── _mixins.scss
|   |   └── README.md
|   ├── assets/
|   |   ├── fonts/
|   |   ├── images/
|   |   └── README.md
|   ├── vendor/
|   ├── <a href="#srcuswdsjs">uswds.js</a>
|   ├── <a href="#srcuswdsscss">uswds.scss</a>
|   └── README.md
├── <a href="#packagejson">package.json</a>
├── CONTRIBUTING.md
├── LICENSE.md
└── README.md
</pre>

In general:

  * Every directory should contain a `README.md` that explains what is in here
    and how to use it. Some of these may be used to generate documentation in
    [Fractal].

  * Every individually downloadable component will need to contain a copy of
    our `LICENSE.md`.

### `/package.json`
The top-level `package.json` file tells [npm] which other JavaScript modules
this project depends on and where to publish the package to when we mint new
releases. It can also be used to define common [tasks][npm scripts]. At the
very least, it will need to:

1. Set `"main": "src/uswds.js"` to enable `require('uswds')`, rather than
   `require('uswds/src/uswds')`.
1. Define a `"postinstall"` script that copies any relevant npm-installed
   dependency files (such the Bourbon and Neat SCSS sources) to `src/vendor`.

### `/src/`
The top-level `src` directory contains all of the "raw" source files: [SCSS],
JavaScript, images, and font assets.

### `/src/uswds.js`
This is the main "entry point" for the USWDS JavaScript, suitable for use with
browser bundling tools such as [browserify] and [webpack]. This is used to
generate `/dist/uswds.js`, and should be referenced from the `main` key in
[`package.json`](#packagejson) so that it can be [imported][javascript import]
via:

```js
var uswds = require('uswds');
```

### `/src/uswds.scss`
This is the main "entry point" for the monolithic USWDS stylesheet, suitable
for use with the [Sass][] [`@import` statement][sass import]:

```scss
@import 'uswds/uswds';
```

We may also choose to support [Eyeglass], which would require a separate
`eyeglass-exports.js` to declare where the SCSS and related assets live.

### `/src/components/`
The components directory contains a separate subdirectory for each component,
as well as the following files:

* `_all.scss` is an [SCSS][] [partial][sass partial] that will import all of
  the contained components.
* `index.js` is a JavaScript module exporting a _function_ that initializes all
  of the components with an optional HTML class and/or [custom element]
  prefix, which defaults to `usa`, as in:

  ```js
  // initialize all of the USWDS components with the `fda` prefix
  require('uswds/components')('fda');
  ```

### `/src/components/{component}/`
Each component constists of a separate directory with one or more of the
following files, where `{component}` is the name of the component:

* `README.md` is the both component's github documentation _and_ the contents
  of the component's [Fractal] "info" tab.
* `_{component}.scss` (optional) is the component's [partial][sass partial]
  [SCSS] definition, which _may only import local dependencies_, and can be
  [imported][sass import] with:

  ```scss
  @import 'uswds/components/{component}/{component}';
  ```

* `{component}.main.scss` (optional) is the component's "standalone" SCSS
  definition, which _must import any required dependencies_ from parent
  directories in order to be converted to `{component}.css`.
* `index.js` (optional) is the component's "partial" JavaScript behavior
  definition, which can be [imported][javascript import] via:

  ```js
  const Component = require('uswds/components/{component}');
  ```

* `{component}.js` (optional) is the **static** browser-ready JavaScript
  definition of this component, _not suitable for use in bundling tools_. See
  `{component}.bundle.js` below for more info on having this file generated
  automatically.

Components **must opt in** to being displayed in [Fractal] by including one or
more of the following files:

* `{component}.config.yml` (optional) is the component's
  [configuration][fractal configuration].
* `{component}.template.*` (optional) is the component's [view
  template][fractal view template], e.g. `accordion.template.njk`.
* `{component}.bundle.js` (optional) is the **standalone** JavaScript
  definition, which will be bundled into `{component}.js` automatically if it
  exists, and can be used to document any of the component's unique JS
  dependencies, or basic module usage.

#### Component downloads
Components will be made downloadable via [Fractal] with a link to an
automatically generated zip archive containing all of the relevant files. Note
that:

1. We will _not_ include SCSS sources in the downloads, since these will
   reference other files external to the component directory.
1. We _may_ need to create some sort of manifest file for components that
   require external assets, such as fonts (`typography`) or images (such as UI
   icons).

Here's an example layout of the components hierarchy with a couple of different
"types" of components:

```
uswds/src/components/
├── toggle/                     # an interactive (JS) component w/out CSS
|   ├── toggle.bundle.js        # => toggle.js
|   ├── toggle.config.yml       # Fractal configuration
|   ├── toggle.template.njk     # Fractal view template
|   ├── index.js                # ready for use in bundling tools
|   └── README.md
├── accordion/                  # an interactive (JS) component with CSS
|   ├── _accordion.scss         # partial CSS definition
|   ├── accordion.bundle.js     # => accordion.js
|   ├── accordion.config.yml    # Fractal configuration
|   ├── accordion.main.scss     # => accordion.css
|   ├── accordion.template.njk  # Fractal view template
|   ├── index.js                # ready for use in bundling tools
|   └── README.md
├── button/                     # pure CSS definition, but with Fractal docs
|   ├── _button.scss            #
|   ├── button.config.yml       # Fractal configuration
|   ├── button.main.scss        # => button.css
|   ├── button.template.njk     # Fractal view template
|   └── README.md
└── typography/                 # this will not show up in Fractal
    ├── _typography.scss        #
    ├── typography.main.scss    # => typography.css
    └── README.md
```

[Fractal]: http://fractal.build
[fractal configuration]: http://fractal.build/guide/core-concepts/configuration-files
[fractal view template]: http://fractal.build/guide/core-concepts/views
[npm]: https://docs.npmjs.com/getting-started/what-is-npm
[npm scripts]: https://docs.npmjs.com/misc/scripts
[Jekyll]: https://jekyllrb.com/
[custom element]: /shawnbot/custom-elements
[Sass]: http://sass-lang.com/
[sass import]: http://sass-lang.com/documentation/file.SASS_REFERENCE.html#import
[sass partial]: http://sass-lang.com/documentation/file.SASS_REFERENCE.html#partials
[SCSS]: http://sass-lang.com/documentation/file.SCSS_FOR_SASS_USERS.html
[browserify]: http://browserify.org
[webpack]: https://webpack.github.io/docs/tutorials/getting-started/#welcome
[javascript import]: http://fredkschott.com/post/2014/06/require-and-the-module-system/
[Eyeglass]: http://eyeglass.rocks
