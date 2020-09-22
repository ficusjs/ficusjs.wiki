# Getting started

The easiest way to try out FicusJS is using a hello world example.

Create an `index.html` file and copy the following between the `<body>` tags.

```html
<hello-world></hello-world>

<script type="module">
import { render as renderer, html } from 'https://unpkg.com/lit-html?module'
import { createComponent } from 'https://unpkg.com/ficusjs?module'

createComponent('hello-world', {
  renderer,
  handleClick (e) {
    window.alert('You clicked!')
  },
  mounted () {
    console.log('has mounted')
  },
  render () {
    return html`<div>
<p>Test component</p>
<button type="button" @click="${this.handleClick}">Click me!</button>
</div>`
  }
})
</script>
```

Alternatively, fork this Codepen to see it in action - https://codepen.io/ducksoupdev/pen/GRZPqJO