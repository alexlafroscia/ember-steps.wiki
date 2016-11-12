# Using Steps as Data

Current Status: **Not Supported**

## What is it?

There are cases where you might want to treat your steps as data that you can then utilize elsewhere in your template.  For example, you might want to create a set of "progress dots" below your steps to signal where the user is in a wizard.  Ideally, you could create the dots dynamically, like so:

```hbs
{{#step-manager as |w|}}
  {{#w.step}}
    <h1>Step One</h1>
  {{/w.step}}

  {{#w.step}}
    <h1>Step Two</h1>
  {{/w.step}}

  {{#w.step}}
    <h1>Step Three</h1>
  {{/w.step}}

  <button {[action w.transition-to-next}}>
    Next
  </button>

  <div class="progress-dots">
    {{#each w.steps as |step|}}
      <div class="dot {{if (eq step.name w.currentStep) 'active'}}"></div>
    {{/each}}
  </div>
{{/step-manager}}
```

**Note:** The above example _does not work_; it represents what I wish we could do, and the API that I will be striving toward.

This would be great, because the step manager could drive not only showing and hiding the active step, but also showing the right number of "progress dots" below the steps _and_ adding the `active` class to represent where in the wizard the user currently is.

## Why is this not supported?

Unfortunately, it's not possible to do this right now in Ember without causing a deprecation warning, and it will be altogether impossible in future Ember versions. The problem comes down to Ember's run loop and the fact that the data itself, the available steps, is created at _render time_.

For the `step-manager` to provide an array of steps to the template, it would need to yield them to the internal context of the component, so that you can access them off the `w` variable.  However, the steps are registered at render time, so the set of events would look something like this:

1. The `step-manager` is initialized and provides an empty array of steps to the template
2. The `render` step happens, so the `step` components are initialized.  Their initialization registers them with the `step-manager`.
3. The `step-manager`, having received new steps, updates the array of steps that it provides to the template
4. That array of steps has been updated more than once in a single `render` cycle, which causes performance issues and a deprecation warning.

Step 4 here is the problem; Ember doesn't really handle the idea of the rendering updating a value that then causes a re-render, and rightfully so. So, until there is a good way to do this, `ember-steps` is not going to support it at all.

## How could we fix this?

There are a few options here:

1. Ember adds some kind of option to pre-render a component, so that the `step-manager` can learn about it's child components, build the array of `steps` and then provide it to the template in a way that it won't be updated during `render`
2. Create some kind of way for the `step-manager` to be given its steps as a data structure, instead of defining them in the template. However, I really don't like the UX of this solution so I'm not going to do it
3. Really fancy build-time stuff, to read the template and provide the data to the `step-manager` as a data structure without the user having to do this manually.

I'm not sure any of these things will ever happen, but I'm going to try to figure it out because I think this feature is really important.

## More Information

There is a Github Issue tracking progress on this feature [here][github-issue].

[github-issue]: https://github.com/alexlafroscia/ember-steps/issues/8
