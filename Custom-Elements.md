# Custom Elements

A model can have its own custom element. Set the `customElement` option to a tag name, and registering the model defines the element for you. Each `<counter-element>` then mounts a `Counter` when it's added to the page and unmounts it when it's removed, with no `init()` or `mount()` call and nothing to clean up by hand.

```js
import { Sprincul, SprinculModel } from "sprincul";

class Counter extends SprinculModel {
	static options = { customElement: "counter-element" };

	beforeInit() {
		this.state.count = 0;
	}

	increment() {
		this.state.count++;
	}

	decrement() {
		this.state.count--;
	}

	showCount(el) {
		el.textContent = this.state.count;
	}
}

Sprincul.register("Counter", Counter);
```

```html
<counter-element>
	<button data-on-click="decrement">-</button>
	<span data-bind-count="showCount"></span>
	<button data-on-click="increment">+</button>
</counter-element>
```

The element is the model's root, so `this.$el` is the custom element itself. It works wherever the element comes from: the initial page, `innerHTML`, a fetched fragment, or another library's render. However it leaves the page, its model's `beforeDestroy()` runs and its bindings and listeners are released. Moving it to a new parent keeps the same model.

The name must contain a hyphen, as every custom element name does. A name that can't be defined, or is already defined, logs a warning and the model is registered without it.

## Options

The element mounts the model with its other `static options`, falling back to the page-wide defaults from `Sprincul.setOption()` (see [Initialization options](Mounting-and-Unmounting#initialization-options)). Options passed to `init()` don't apply to custom elements, even ones it mounts. With `devMode`, `element.model` returns the mounted instance for debugging; otherwise it's `undefined`.

```js
class Counter extends SprinculModel {
	static options = { customElement: "counter-element", devMode: true };
}
```

## Talking to the model

Nothing outside the model holds its instance, so other code talks to it through events on the element (see [Model Events](Model-Events)). `$listen(type, handler)` listens on the model's own element, so dispatching an event there reaches it, and `$emit()` bubbles out to the page:

```js
class Player extends SprinculModel {
	static options = { customElement: "video-player" };

	beforeInit() {
		this.$listen("player:play", (e) => this.play(e.detail));
	}

	afterInit() {
		this.$emit("player:ready");
	}

	play(clip) {
		/* ... */
	}
}
```

```js
document.addEventListener("player:ready", (e) => {
	e.target.dispatchEvent(new CustomEvent("player:play", { detail: "intro" }));
});
```

Related models reach it with [`$child()` and `$parent()`](Refs#reaching-nested-and-parent-models), as with any nested model.

## Mixing with `data-model`

A page made only of custom elements doesn't need `init()`. On a page that also has `data-model` elements, `init()` mounts those and skips custom elements, since they mount themselves. Both kinds still mount children first, so a parent's `afterInit()` can reach a nested model of either kind with [`$child()`](Refs#reaching-nested-and-parent-models).

Sprincul binds the element's light DOM: children inside a shadow root aren't scanned.

## Writing your own element

To control the element yourself, for example to give it a shadow root or extra methods, mount and unmount the model from its own callbacks instead of setting the `customElement` option:

```js
class CounterElement extends HTMLElement {
	#model = null;

	connectedCallback() {
		if (this.#model) return;
		this.#model = Sprincul.mount(this, Counter);
	}

	disconnectedCallback() {
		// Wait a microtask: a moved element is disconnected and reconnected in the same task
		queueMicrotask(() => {
			if (this.isConnected || !this.#model) return;
			Sprincul.unmount(this);
			this.#model = null;
		});
	}
}

customElements.define("counter-element", CounterElement);
```

Define it from a `<script type="module">`, which runs after the document is parsed. Defined earlier, `connectedCallback()` fires on the opening tag, before its children exist.

See also: [Mounting & Unmounting](Mounting-and-Unmounting), [Lifecycle & Hydration](Lifecycle-and-Hydration), [Performance](Performance#benchmarks).
