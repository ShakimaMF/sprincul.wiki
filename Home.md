<p align="center">
  <img alt="sprincul" src="https://github.com/user-attachments/assets/6f5aa8ea-5ba8-4878-8114-65d1bc94c1bf" />
  <br />
  <b>Sprincul:</b> Lightweight, browser-side reactivity for HTML.
  <br />
</p>

## About

Sprincul is a lightweight, browser-side JS framework for adding reactivity to HTML. It focuses on enhancing existing markup using HTML attributes that map directly to your JavaScript classes.

New here? Start with [Getting Started](Getting-Started) for how it works, installation, and a walkthrough of your first model.

## Pages

- [Getting Started](Getting-Started) - how it works, installation, and a quick start walkthrough
- [Data Bindings](Data-Bindings) - connect `this.state` to the DOM with `data-bind-<prop>`
- [Events](Events) - bind events to model methods with `data-on-click`, `data-on-input`, and so on
- [Model Events](Model-Events) - `$emit`, `$listen`, and `$signal` for talking between models and cleaning up automatically
- [Refs](Refs) - read elements with `data-ref`, `$ref()`, and `$refs()`
- [Model Data](Model-Data) - read typed config from the model root's data attributes with `$data()`
- [Computed Properties](Computed-Properties) - derived state with `addComputedProp`
- [Mounting & Unmounting](Mounting-and-Unmounting) - `init()`, `mount()`, `unmount()`, `destroyAll()`, and their options
- [Wiring Dynamic Content](Wiring-Dynamic-Content) - `this.wire()` for content added inside a live model
- [Custom Elements](Custom-Elements) - the `customElement` option gives a model its own element that mounts and cleans up after itself
- [Lifecycle & Hydration](Lifecycle-and-Hydration) - `beforeInit`, `afterInit`, `beforeDestroy`, cloaking, and hydrating from server-rendered defaults
- [Global Store](Global-Store) - the shared key/value store across models
- [Reactivity & Batching](Reactivity-and-Batching) - how DOM updates are batched
- [Performance](Performance) - benchmarks and tips for keeping models fast
- [TypeScript](TypeScript) - typing `this.state`
- [Troubleshooting](Troubleshooting) - common questions and gotchas
