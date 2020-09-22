FicusJS can be installed in a number of ways.

## CDN

We recommend using native ES modules in the browser.

```html
<script type="module">
  import { createComponent } from 'https://unpkg.com/ficusjs?module'
</script>
```

You can browse the source of the NPM package at [cdn.jsdelivr.net/npm/ficusjs](https://cdn.jsdelivr.net/npm/ficusjs/).

FicusJS is also available on [unpkg](https://unpkg.com/browse/ficusjs/).

## NPM

FicusJS works nicely with build tools such as Webpack or Rollup. If you are using a NodeJS tool, you can install the NPM package.

```sh
npm install ficusjs
```

## Available builds

FicusJS only provides ES module builds. For legacy browsers or alternative modules such as CommonJS, it is recommended to use a build tool to transpile the code.

The following builds are available.

- All (component, event and store)
- [Component](https://github.com/ducksoupdev/ficusjs/wiki/Component)
- [Event](https://github.com/ducksoupdev/ficusjs/wiki/Event)
- [Store](https://github.com/ducksoupdev/ficusjs/wiki/Store)

## Browser support

The framework is for modern browsers - those supporting the ES2015+ Javascript language.

https://caniuse.com/#feat=es6-module
