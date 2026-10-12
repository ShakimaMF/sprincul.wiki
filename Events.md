# Events

Events connect a user interaction on an element to a method on the model, the reverse direction of a data binding: instead of state driving the DOM, the DOM drives a method call. This is useful anywhere a model needs to react to something the user does, such as a click or a keystroke. Add a `data-on-<event>` attribute naming the method to call. Sprincul turns it into an event listener on your model instance and passes the native `Event` object to your handler.

```html
<input data-on-input="handleInput" /> <button data-on-click="save">Save</button>
```

```js
import { SprinculModel } from "sprincul";

export default class Foo extends SprinculModel {
	/** @param {InputEvent} e */
	handleInput(e) {
		/* ... */
	}

	save() {
		/* ... */
	}
}
```

The event name is everything after `data-on-`, exactly as written, so custom events with hyphens work too: `data-on-item-added="refresh"` listens for `item-added`.

`data-on-*` attributes stay in the DOM once bound, so CSS selectors and tests can still find them, and remounting or re-wiring the same markup restores its listeners.

## Strict Content Security Policy

`data-on-*` is an ordinary data attribute, so the browser never runs it, and it works under a strict CSP (no `'unsafe-inline'` in `script-src`).

## Native `on*` attributes

> **Deprecated:** Since 0.5.0, binding native attributes to model methods is deprecated in favor of `data-on-*`. It still works for now, and the first one bound logs a warning. To move over, rename each one to its `data-on-*` form (`onclick="save"` becomes `data-on-click="save"`). To opt in early, call `Sprincul.setOption("processNativeEvents", false)` (or set it per call or model, see [Initialization options](Mounting-and-Unmounting#initialization-options)); Sprincul then leaves native attributes to the browser as ordinary inline script.

While the transitional `processNativeEvents` option is on (the default), native attributes such as `onclick` and `oninput` bind to model methods like `data-on-*` does. Sprincul removes each one once it's bound, so the browser can't run it too.

```html
<input oninput="handleInput" /> <button onclick="save">Save</button>
```

If an element has both `on<event>` and `data-on-<event>` for the same event, `data-on-<event>` is used and the `on<event>` attribute is removed without being bound, so the handler runs once. In `devMode` Sprincul logs a warning when this happens.

For events between models (`$emit`/`$listen`) and listeners on `document` or `window` that clean up after themselves, see [Model Events](Model-Events).

See also: [Data Bindings](Data-Bindings).
