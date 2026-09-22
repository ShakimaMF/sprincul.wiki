# Bringing HTML to Life

Mounting is how Sprincul turns marked-up HTML into a live model: it scans an element for `data-model`, wires up its bindings and event listeners, and runs its lifecycle hooks. Unmounting reverses that, releasing the bindings and listeners without removing the element from the DOM. Sprincul offers two entry points for mounting: `Sprincul.init()` for the whole page (or a scoped root) at once, and `Sprincul.mount()` for one element at a time. For content that shows up later inside an already-live model, see [Wiring Dynamic Content](Wiring-Dynamic-Content).

## Initialization options

`init()` and `mount()` share the same options, except `root`, which only makes sense for `init()`'s scan.

| Option    | Type       | Default         | Available for | What it does                                                            |
|-----------|------------|-----------------|---------------|-------------------------------------------------------------------------|
| `root`    | `Element`  | `document.body` | `init()` only | Scopes the scan to a different parent element instead of the whole page |
| `devMode` | `boolean`  | `false`         | both          | Console warnings + model instance access on the `onReady` payload       |
| `onReady` | `function` | none            | both          | Called once the model(s) from that call are wired up                    |

### `devMode`

Enables:

- Development warnings in the console when bindings or handlers are misconfigured
- Model instance exposure in the `onReady` payload (each entry gets an `instance` property alongside `name`/`element`, for direct debugging access)

> **Note:** Model instances are excluded from `onReady` payloads unless `devMode` is set, to prevent console access to internal state in production. Enable `devMode` only during development.

### `onReady`

Called once Sprincul's own wiring for bindings and event listeners are complete, and after both init hooks (`beforeInit`/`afterInit`) are **called**. Note: This callback does not **wait for either hook to complete its work** if it's async, only for `beforeInit` to be genuinely done (bindings/listeners active) before `afterInit` is called in turn. If `beforeInit` is itself async, `onReady` fires as soon as that model's scan completes, which can be before `afterInit` has been called yet for that instance; `afterInit` still won't run until `beforeInit` has resolved.

```js
// init(): onReady receives every model from that scan
Sprincul.init({
	onReady: (models) => {
		console.log(`Sprincul initialized ${models.length} models`);
		models.forEach(({ name, element }) => {
			console.log(`Model "${name}" on element:`, element);
		});
	},
});

// mount(): onReady receives just that one instance's info
Sprincul.mount(el, Counter, {
	onReady: ({ name, element }) => {
		console.log(`Model "${name}" ready on element:`, element);
	},
});
```

## Initializing the page

`Sprincul.init(options?)` scans the DOM **once** for every `data-model` element within its scope (the whole page by default), wires up bindings, computed props, and event handlers, then runs each model's lifecycle hooks. Content added after calling `init()` needs its own `mount()`/`wire()` call.

```js
import { Sprincul } from "sprincul";
import Counter from "./Counter.js";

Sprincul.register("Counter", Counter);
Sprincul.init();

// Scope the scan to part of the page, and know when it's done
Sprincul.init({
	root: document.querySelector("#app"),
	onReady: (models) => console.log(`${models.length} models ready`),
});
```

## Mounting a model

`Sprincul.mount()` wires up one element immediately. It's the explicit way to activate a `[data-model]` element that wasn't (or couldn't be) covered by `init()`'s scan: content that didn't exist yet when `init()` ran (a template re-render, a fetched HTML fragment, a third-party widget), or a page that skips `init()` entirely and only ever mounts specific widgets.

```js
// Mount using a class reference (auto-registers if not already registered)
import Counter from "./Counter.js";
const el = document.querySelector("#dynamic-counter");
const instance = Sprincul.mount(el, Counter);

// Mount using a registered model name
const instance = Sprincul.mount(el, "Counter");

// Know when this instance is wired up
Sprincul.mount(el, Counter, { onReady: ({ name, element }) => console.log(`${name} ready`) });
```

## Unmounting a model

Use `unmount()` to remove a model and release its bindings/listeners without removing its element from the DOM. Use `destroyAll()` to tear down every live instance at once, without needing to know their model names. Call `unmount()` yourself before (or as) you remove an element, and implement [`beforeDestroy()`](Lifecycle-and-Hydration) on the model for any cleanup of its own (timers, store subscriptions, etc.).

```js
// Remove one model instance and clean up its bindings/listeners
Sprincul.unmount(el);

// Remove every live model instance on the page, regardless of name
Sprincul.destroyAll();
```

If an element was already processed by `init()` or `mount()`, call `unmount()` first before mounting or initializing it again.

Render fresh markup when you remount. Binding consumes an element's `on*` attributes (see [Events](Events)), so markup left over from a previous mount has no handlers for Sprincul to read: `data-bind-*` bindings are restored, event listeners are not.

See also: [Lifecycle & Hydration](Lifecycle-and-Hydration), [Wiring Dynamic Content](Wiring-Dynamic-Content).
