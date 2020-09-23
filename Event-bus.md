FicusJS provides a function for creating a fast, lightweight publish/subscribe event bus.

For communication between components without triggering a re-render, the event bus object provides a topic-based publish/subscribe API.

**The event bus will be created as a singleton - this ensures only one instance exists.**

## Example

Import the `createEvents` function into your Javascript main file:

**main.js**

```js
import { createEvents } from 'https://unpkg.com/ficusjs?module'
```

Create a new event bus instance:

**main.js**

```js
const events = createEvents()
```

## `createEvents` function

Once you have created your events instance using `createEvents`, simply pass it to each component:

```js
// A new component
createComponent('my-component', {
  events,
  ...
})
```

## `getEvents` function

The `getEvents` function is a quick way to retrieve the events instance.

```js
// import the function
import { getEvents } from 'https://unpkg.com/ficusjs?module'

// use it within a component
createComponent('my-component', {
  events: getEvents(),
  ...
})
```

## Subscribe

To be notified when a particular event will be published, use the `subscribe` method to register a callback function.
This method returns a function which can be invoked later for unsubscription.

```js
const unsubscribe = events.subscribe('myTopic', data => {
  // handle the event with the data passed
})

// Unsubscribe later
unsubscribe()
```

## Publish

When you want to notify subscribers, you need to `publish` an event:

```js
events.publish('myTopic', data)
```

## Creating components with events

Once you have created your events instance, simply pass it to each component.

Subscriptions based on lifecycle hooks will be automatically handled within the component.
You need to provide the initial topic subscription and then once established, subscriptions
will be handled automatically when the component fires the removed or updated lifecycle hook.

```js
const events = createEvents()

// A new component
createComponent('my-component', {
  renderer,
  events,
  handleEvent (data) {
    /* handle event here */
  },
  mounted () {
    this.events.subscribe('my-event', this.handleEvent)
  },
  render () {
    /* handle render here */
  }
})
```
