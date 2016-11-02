> ⚠️ 📓 **This is a draft proposal!** 📓 ⚠️ 

## Goals:

### Make components more modular

In Sass/SCSS environments:

```scss
// declare any custom variables
@import 'custom-variables';
// e.g. define a custom class prefix
$uswds-class-prefix: 'fda';
@import 'uswds/all';
```

```scss
// or, just import individual components!
// each of these should @import its dependencies as needed
@import 'uswds/components/button';    // => .fda-button { }
@import 'uswds/components/accordion'; // => fda-accordion { }
```

In JavaScript bundles:

```js
// bundle all of the components
require('uswds');
```

```js
// import all of the components with a custom class/element prefix
require('uswds/components')('fda');
```

```js
// or, BYO polyfill(s)
require('document-register-element');
// and define your own <fda-accordion> custom element (v1 API)
customElements.define(
  'fda-accordion',
  require('uswds/elements/accordion')
);
```

### Define a self-documenting directory layout
This should make sense in GitHub, package managers (npm), Fractal (or Jekyll,
etc.), and as a static download (zip).


## Layout
In general:

* Every directory should contain a `README.md` that explains what is in here
  and how to use it. These may be used to generate documentation in Fractal.
* Any component that can be imported in Sass should use the
  `{component}/_{component}.scss` naming scheme, so you can import a component
  individually with `@import 'uswds/components/accordion/accordion';`.
* Any component that exposes a JavaScript API should have either an `index.js`
  _or_ a `{component}.js` and a `package.json` that sets
  `{"main": "./{component}.js"}`. These make it possible to import the component
  via `require('uswds/components/accordion')`.
* Components' inclusion in Fractal should be an **opt-in** feature activated by
  the presence of a `{component}.config.yml` and (engine-specific) template.

```sh
uswds/
├── dist/ # ....................... generated files go here
├── package.json # ................ npm spec
├── README.md # ................... for github *and* Fractal
├── assets/
|    ├── fonts/
|    |    ├── font-a.eot
|    |    ├── font-a.ttf
|    |    ├── font-a.woff
|    |    ├── font-a.woff2
|    |    └── README.md
|    ├── images/
|    └── README.md
├── abstracts/ # .................. just SCSS for now, but maybe for JS too?
|    ├── _functions.scss
|    ├── _mixins.scss
|    ├── _variables.scss
|    └── README.md
├── components/
|    ├── _all.scss
|    ├── component             # .... directory layout for all components
|    |   ├── _{component}.scss # .... `@import 'uswds/components/foo/foo';`
|    |   ├── index.js          # .... `require('uswds/components/foo');`
|    |   ├── {component}.config.yml # Fractal config
|    |   ├── template.*        # .... Fractal template (e.g. Nunjucks)
|    |   ├── ({component}.css) # .... generated for Fractal + downloads
|    |   ├── ({component}.js)  # .... "
|    |   └── README.md
|    ├── index.js # ............... `require('uswds/components')('usa');`
|    └── README.md
├── vendor/
|    ├── _all.scss
|    ├── _normalize.scss
|    ├── bourbon/
|    ├── neat/
|    └── README.md
├── uswds.scss
├── uswds.js
└── README.md
```
