# Lifecycle & Hydration

Lifecycle hooks are methods a model can implement to run its own code at specific points during initialization or teardown. This is useful when you need to seed state before the UI reacts to it, hydrate from an API, or clean something up before a model disappears. A model can implement any of three optional hooks, each called at a different point in its life:

| Hook                   | Fires                                                                                   | Waited on?                                                                     | Typical use                                                                                                                                                                                  |
|------------------------|-----------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `beforeInit(defaults)` | Before bindings are attached, during `init()`/`mount()`'s scan of that element          | Yes, bindings wait for it                                                      | Seed state, add computed properties. `defaults` holds each bound element's server-rendered content; see [Hydrating from server-rendered defaults](#hydrating-from-server-rendered-defaults). |
| `afterInit()`          | After bindings and event listeners are attached, same scan                              | No, `onReady`/cloak removal don't wait for it to resolve                       | Hydrate state from an API, connect to external stores, kick off async work                                                                                                                   |
| `beforeDestroy()`      | Right before teardown (`unmount()`/`unmountAll()`/`destroy()`/`destroyAll()`), independent of scanning | Yes, Sprincul's own cleanup (bindings, listeners, computed props) waits for it | Clean up anything you started or subscribed to yourself: a `Sprincul.store.subscribe()` call, a timer, a socket                                                                              |

`this.$el` and `this.state` are still fully intact inside `beforeDestroy()`, since it runs before Sprincul's own internal cleanup.

Keep an async `beforeDestroy()` bounded. Its nested models wait for it, and so does the promise `unmountAll()`/`destroyAll()` returns, so one that never settles keeps them all alive. Give whatever it awaits a timeout, such as `fetch(url, { signal: AbortSignal.timeout(5000) })`. `this.$signal` won't do it here: it aborts only after `beforeDestroy()` settles. For the same reason, don't await a teardown that includes the model itself (`unmount(this.$el)`, `destroyAll()`) from inside its own `beforeDestroy()`: it waits on that same `beforeDestroy()` and never settles.

## Core availability

A model's core isn't available yet during construction: it's assigned right before `beforeInit` fires, so any code that runs earlier (your constructor, or any field initializer) can't use it. In practice this means [`wire()`](Wiring-Dynamic-Content) and [`addComputedProp()`](Computed-Properties) will throw if called from the constructor; call them from `beforeInit()` or later (any lifecycle hook, a `data-bind-*`/`on*` callback, or an async continuation) instead.

## Cloaking

Add `data-cloaked` to hide elements until initialization completes:

- **Model-level**: `<div data-model="Profile" data-cloaked>` uncloaks after that model's `afterInit` hook **completes** (waits for async operations)
- **Page-level**: `<body data-cloaked>` uncloaks immediately after **all** models' `afterInit` hooks are **called** (doesn't wait for them to complete)
- You provide the CSS; Sprincul removes the attribute at the appropriate time.
- **Best Practice:** When possible, initialize state from your server in `beforeInit` using the `defaults` provided. Otherwise, for models with heavy initialization (API calls, data processing), use model-level cloaking to prevent showing incomplete UI.

```html
<style>
	[data-cloaked] {
		display: none;
	}
</style>
<!-- Per-model cloaking -->
<div data-model="Profile" data-cloaked>…</div>
<!-- Page-level cloaking -->
<body data-cloaked>
	<div data-model="Profile">…</div>
	<div data-model="Settings">…</div>
</body>
```

## Hydrating from server-rendered defaults

Server-rendered HTML often already contains the value a bound element should start with. A profile card, for example, might render a user's name and bio straight from the backend before any JavaScript runs:

```html
<div data-model="Profile">
	<h2 data-bind-name="showName">Ada Lovelace</h2>
	<p data-bind-bio="showBio">Mathematician and writer.</p>
</div>
```

Rather than re-fetching that data or leaving your model's initial state empty until `afterInit` runs, Sprincul captures each bound element's server-rendered content and passes it to `beforeInit`, keyed by state property, so you can seed state from it directly:

```js
class Profile extends SprinculModel {
	beforeInit(defaults) {
		this.state.name = defaults.name?.text ?? "";
		this.state.bio = defaults.bio?.text ?? "";
	}

	showName(el) {
		el.textContent = this.state.name;
	}

	showBio(el) {
		el.textContent = this.state.bio;
	}
}
```

Each entry in `defaults` is captured before any binding callback has run, and has this shape:

| Property               | Maps to                                                                                |
|-------------------------|-----------------------------------------------------------------------------------------|
| `text`                  | the element's `textContent`                                                             |
| `html`                  | the element's `innerHTML`                                                               |
| `input.value`           | the element's `value`, if it's a form control (`undefined` otherwise)                   |
| `input.checked`         | whether it's checked, for a checkbox/radio input (`undefined` otherwise)                |
| `input.selectedValues`  | every selected option's value, for a `<select multiple>` (`undefined` otherwise)        |

Sprincul doesn't know ahead of time which of these a given binding needs, so it captures all of them and leaves the choice to your model. For a checkbox/radio, use `input.checked` rather than `input.value` to know whether it started checked. For a multi-select, use `input.selectedValues` instead of `input.value`, which only reflects the first selected option:

```js
class Preferences extends SprinculModel {
	beforeInit(defaults) {
		this.state.subscribed = defaults.subscribed?.input.checked ?? false;
		this.state.tags = defaults.tags?.input.selectedValues ?? [];
	}

	showSubscribed(el) {
		el.checked = this.state.subscribed;
	}

	showTags(el) {
		Array.from(el.options).forEach((option) => (option.selected = this.state.tags.includes(option.value)));
	}
}
```

See also: [Mounting & Unmounting](Mounting-and-Unmounting), [Data Bindings](Data-Bindings).
