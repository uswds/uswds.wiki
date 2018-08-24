via https://github.com/uswds/uswds/issues/1950

There's an undocumented (and untested!) way to change the `usa-` class prefix that the v1.2 JS pays attention to, and you have to do it with a bundling tool:

```js
require('uswds/src/js/config').prefix = 'nasa';
require('uswds');
```

What this should do is set the `prefix` in [this module](https://github.com/18F/web-design-standards/blob/develop/src/js/config.js), which, when it's later [referenced by components](https://github.com/18F/web-design-standards/blob/develop/src/js/components/accordion.js#L8), will evaluate to the updated value.

It's kind of ugly, and there is probably a nicer API to expose. For instance, it would be nice to just be able to do this:

```js
require('uswds').configure({
  prefix: 'nasa'
});
```

But this isn't possible currently because the components are loaded immediately and synchronously. It might be possible if you move [these lines](https://github.com/18F/web-design-standards/blob/b0dc9e081db636266b04b0d6aa49010b614ec8be/src/js/start.js#L10-L13) into the `domready()` callback, which should always evaluate asynchronously because the library [calls `setTimeout(fn, 0)`](https://github.com/ded/domready/blob/master/src/ready.js#L27) even when the DOM is already loaded. This should work:

```js
'use strict';
const domready = require('domready');
const assign = require('object-assign');

/**
 * The 'polyfills' define key ECMAScript 5 methods that may be missing from
 * older browsers, so must be loaded first.
 */
require('./polyfills');

const uswds = require('./config');
// configure({prefix: 'xyz'}) sets uswds.prefix and returns uswds
uswds.configure = conf => assign(uswds, conf);

domready(() => {
  const components = require('./components');
  const target = document.body;
  for (let name in components) {
    const behavior = components[ name ];
    behavior.on(target);
  }
});

module.exports = uswds;
```

## Override the CSS prefix

Of course, what's still missing is the ability to override the `usa-` prefix in the CSS class names, so this might be jumping the gun. That would require a big search-and-replace, for instance:

```scss
.usa-accordion,
.usa-accordion-bordered {
  // ...
}
```

...assuming the following in `core/_variables.scss`:

```scss
$uswds-prefix: 'usa' !default;
```

...becomes: 

```scss
.#{$uswds-prefix}-accordion,
.#{$uswds-prefix}-accordion-bordered {
  // ...
}
```

This is a potential solution for #690.