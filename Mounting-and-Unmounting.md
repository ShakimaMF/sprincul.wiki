# Bringing HTML to Life

Mounting is how Sprincul turns marked-up HTML into a live model: it scans an element for `data-model`, wires up its bindings and event listeners, and runs its lifecycle hooks. Unmounting reverses that, releasing the bindings and listeners without removing the element from the DOM. Sprincul offers two entry points for mounting: `Sprincul.init()` for the whole page (or a scoped root) at once, and `Sprincul.mount()` for one element at a time. For content that shows up later inside an already-live model, see [Wiring Dynamic Content](Wiring-Dynamic-Content).

## Initialization options

`init()` and `mount()` share the same options, except `root`, which only makes sense for `init()`'s scan.

| Option                | Type                            | Default         | Available for | What it does                                                                                                                                              |
| --------------------- | ------------------------------- | --------------- | ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `root`                | `Element` or `DocumentFragment` | `document.body` | `init()` only | Scopes the scan to a different parent element (or a fragment not appended yet) instead of the whole page                                                  |
| `devMode`             | `boolean`                       | `false`         | both          | Console warnings + model instance access on the `onReady` payload                                                                                         |
| `processNativeEvents` | `boolean`                       | `true`          | both          | Transitional: binds native `on*` attributes to model methods (deprecated); `false` leaves them to the browser (see [Events](Events#native-on-attributes)) |
| `onReady`             | `function`                      | none            | both          | Called once the model(s) from that call are wired up                                                                                                      |

`devMode` and `processNativeEvents` can also be set for the whole page with `Sprincul.setOption()`, or for one model with `static options`. Call `setOption()` before registering or mounting models. Options passed to `init()` or `mount()` win, then a model's `static options`, then `setOption()`:

```js
// Every model on the page
Sprincul.setOption("devMode", true);

// One model
class Counter extends SprinculModel {
	static options = { devMode: true };
}
```

`setOption()` is the way to set these for [custom elements](Custom-Elements), which mount without `init()` or `mount()`.

### `devMode`

Enables:

- Development warnings in the console when bindings or handlers are misconfigured
- Model instance exposure in the `onReady` payload (each entry gets an `instance` property alongside `name`/`element`, for direct debugging access)

> **Note:** There's no global lookup for model instances: you hold one only if you created it or are a model related to it. `mount()` returns the instance to the code that mounted it, and `$child()`, `$children()`, and `$parent()` work only from inside a model (see [Reaching nested and parent models](Refs#reaching-nested-and-parent-models)). `onReady` reaches code that didn't create the models, so its payloads include instances only with `devMode`, as does `element.model` on a [custom element](Custom-Elements#options). Enable `devMode` only during development.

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

`Sprincul.init(options?)` mounts every registered `data-model` element within its scope (the whole page by default, or `root` and everything inside it), wiring up bindings, computed props, and event handlers, then running each model's lifecycle hooks.

- **Children first.** Nested models mount before the models containing them, so a parent's `afterInit()` can reach its children (see [Reaching nested and parent models](Refs#reaching-nested-and-parent-models)). Siblings mount in document order.
- **Works before appending.** `root` can be a `DocumentFragment` or a detached element. Its models mount right away, so their hooks and binding callbacks run before they're on the page; mount after appending instead when a model needs layout, such as to measure itself.
- **Safe to call again.** Elements already mounted are skipped, so `init({ root })` mounts whatever is new under `root`: call it after inserting server-rendered markup instead of mounting each model by hand.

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

// After inserting a fetched fragment, mount what it contains
panel.innerHTML = await response.text();
Sprincul.init({ root: panel });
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

Unmounting releases a model's bindings and listeners and leaves its element in the DOM. It's explicit: call one of these when you remove a model's element, before or after removing it. To have this happen on its own, give the model a [custom element](Custom-Elements).

| Method          | Tears down                                                                                                         |
| --------------- | ------------------------------------------------------------------------------------------------------------------ |
| `unmount(el)`   | The model on `el` and every model inside it. `el` doesn't need a model of its own: the reverse of `init({ root })` |
| `destroy(name)` | Every instance of the model `name`                                                                                 |
| `destroyAll()`  | Every live model, including ones whose elements have already left the page                                         |

A parent's `beforeDestroy()` settles (including any `await`) before its children are torn down, so it can still reach them. Implement [`beforeDestroy()`](Lifecycle-and-Hydration) for any cleanup of the model's own, such as timers or store subscriptions.

Each method returns a promise that resolves once every `beforeDestroy()` has settled. Await it when any model in the subtree has an async `beforeDestroy()`; otherwise its nested models are torn down after you've replaced the markup, and remounting the same elements is skipped.

```js
// Remove a model (and any models inside it)
Sprincul.unmount(el);

// Remove every model in a fetched fragment, then replace it
await Sprincul.unmount(panel);
panel.innerHTML = nextHtml;
Sprincul.init({ root: panel });

// Remount the same elements
await Sprincul.unmount(panel);
Sprincul.init({ root: panel });

// Remove every instance of one model
Sprincul.destroy("Counter");

// Remove every live model instance on the page, regardless of name
Sprincul.destroyAll();
```

### Removing an element first

Unmounting works on elements that are no longer on the page, so you can take an element off screen first and unmount it afterward. Defer the unmount past the next paint so the removal shows without waiting on Sprincul's cleanup:

```js
panel.remove();
requestAnimationFrame(() => setTimeout(() => Sprincul.unmount(panel)));
```

Unmount first instead when a `beforeDestroy()` needs its element on the page, such as to measure it or run an exit animation.

### Mounting again

If an element was already processed by `init()` or `mount()`, call `unmount()` first before mounting or initializing it again.

Remounting the same markup restores its `data-bind-*` bindings and `data-on-*` listeners. Native `on*` attributes are removed once bound (see [Events](Events#native-on-attributes)), so render fresh markup if it uses them.

See also: [Lifecycle & Hydration](Lifecycle-and-Hydration), [Wiring Dynamic Content](Wiring-Dynamic-Content), [Custom Elements](Custom-Elements).
