# Dynamically Creating Steps

Current Status: **Supported**

## What is it?

One of the powerful features of `ember-steps` is being able to create a step from a set of data. Note that this is different than treating your steps as a set of data, which you can read more about [[here|steps-as-data]].

An example of what I mean can be found here:

```javascript
import Ember from 'ember';

export default Ember.Controller.extend({
  data: Ember.A([
    { name: 'foo', text: 'Foo' },
    { name: 'bar', text: 'Bar' }
  ])
});
```

```hbs
{{#step-manager currentStep=(unbound data.firstObject.name) as |w|}}
  {{#each data as |item|}}
    {{#w.step name=(unbound item.name)}}
      <h1>{{item.text}}</h1>
    {{/w.step}}
  {{/each}}

  <button {{action w.transition-to-next}}>
      Next
  </button>
{{/step-manager}}
```

## Adding Steps after Initial Render

`ember-steps` _does_ support adding new steps after the initial render. For example, if you add a new step to `data` after the initial render, the new step will be inserted into the manager after the existing ones.

## Changing or Removing Steps

`ember-steps` _does not_ support changing steps or removing them, as the internal state machine would have to be modified to support these actions. This is planned for a later release.

## Caveats

There are two important things to note when creating steps from a step of data:

1. You must provide the `currentStep` to the `step-manager`
    * Important because the `step-manager` must know where to show by default.  Usually, this can be inferred by analyzing the template at build time, but when you're creating steps dynamically, there's no what to know ahead of time what the name of the step will be.
2. You must provide the step name to the step as an `unbound` value
    * Important because currently, there is no way to update the name of a step after initialization.  This is because of the state machine that drives the `transition-to-next` action, which maps the sequence of steps by name. In the future I may add support for dynamic step names, but I have a feeling the use case for that is probably pretty small.

## Example Code

* The [`step-manager` tests][step-manager-tests] have a few examples of using data to dynamically create steps

[step-manager-tests]: https://github.com/alexlafroscia/ember-steps/blob/master/tests/integration/step-manager/component-test.js
