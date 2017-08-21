# Using Steps as Data

Current Status: *Supported (with caveat: no FastBoot rendering support)**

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
      <div class="dot {{if (eq step w.currentStep) 'active'}}"></div>
    {{/each}}
  </div>
{{/step-manager}}
```

## What's the caveat?

To avoid the dreaded `You modified [property] twice in a single render` assertion in more recent Ember versions, we need to ensure that we don't actually render the array on the first render. Instead, we yield nothing on the first render, and then yield the array of step names after that. To the user, there's really no visible difference, but technically the array is empty to start.

To be even more specific, this is only a problem if the array of steps is used in the DOM before the steps themselves; if all of the steps have been defined in the DOM before the array, then they've all been registered already so we're not modifying the value more than once. However, I want to ensure that the code works regardless of whether the step array is used before or after the steps.

While the problem is minuscule for browser code, this does become problematic for Fastboot code where there is only a single server-side render cycle. I'm working on solutions for this going forward (once I can get Fastboot tests working).