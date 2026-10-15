# Events

Events connect a user interaction on an element to a method on the model, the reverse direction of a data binding: instead of state driving the DOM, the DOM drives a method call. This is useful anywhere a model needs to react to something the user does, such as a click or a keystroke. Add a `data-on-<event>` attribute naming the method to call, and Sprincul calls it when the event happens.

```html
<input data-on-input="handleInput" /> <button data-on-click="save">Save</button>
```

```js
import { SprinculModel } from "sprincul";

export default class Foo extends SprinculModel {
	/** @param {HTMLInputElement} el */
	handleInput(el) {
		/* ... */
	}

	save() {
		/* ... */
	}
}
```

- Everything after `data-on-` is the event name, and that includes custom events. `data-on-item-added="refresh"` calls `refresh()` whenever an `item-added` event happens. Since browsers lowercase attribute names, give your custom events lowercase names as well (see [Model Events](Model-Events#emittype-detail-options)).
- Sprincul reads the attribute each time the event happens, which means changing or removing an attribute takes effect on the next event.
- `data-on-*` attributes stay in the DOM, so CSS selectors and tests can find them, and remounting the same markup restores its handlers.

## Handler arguments

Every handler receives two arguments. The first is the element the `data-on-*` attribute is on, and the second is the native `Event`.

Sprincul listens for events on the model's root element, which makes `event.currentTarget` the model's root and `event.target` the exact element that was clicked, such as an icon inside your button.

Most handlers only need the element and can leave the event off, like [binding callbacks](Data-Bindings) do. In this list, each Remove button sits inside the row it removes, and the handler starts from the button to find the row's id:

```html
<ul>
	<li data-id="42">
		<button data-on-click="remove">
			<svg><!-- icon --></svg> Remove
		</button>
	</li>
</ul>
```

```js
class Cart extends SprinculModel {
	remove(el) {
		const id = el.closest("[data-id]").dataset.id;
		this.state.items = this.state.items.filter((item) => item.id !== id);
	}
}
```

When a handler needs the event itself, for example to stop a form from submitting or to check which key was pressed, add the second argument:

```js
class Search extends SprinculModel {
	submit(el, e) {
		e.preventDefault();
		this.search(new FormData(el).get("q"));
	}
}
```

## When more than one handler matches

Within a model, the element nearest to where the event happened that has a `data-on-*` attribute for that event is the one that handles it. Put a handler on an element when you want something to happen when that element specifically is clicked. Here, clicking a row selects it, and the row also has a Remove button:

```html
<li data-on-click="select">
	<span>Milk</span>
	<button data-on-click="remove">Remove</button>
</li>
```

Clicking **Remove** calls `remove()`, and clicking anywhere else in the row calls `select()`. Each event type is handled on its own, which means a `data-on-dblclick` on the row still runs when you double-click the button.

Some handlers belong on a container that should see every event of a type inside it, such as a dialog that closes when Escape is pressed anywhere in it, including in a search box with its own `data-on-keydown`. For those, use [`$listen`](Model-Events) in `afterInit()`. It adds a real listener to the model's root, which receives every event that bubbles up to it:

```js
class SearchDialog extends SprinculModel {
	afterInit() {
		this.$listen("keydown", (e) => {
			if (e.key === "Escape") this.close();
		});
	}
}
```

### Nested models

When one model is nested inside another, each handles the `data-on-*` attributes inside its own element, and the event keeps bubbling from one model to the next. The nested model's handler runs first:

```html
<div data-model="Page">
	<section data-on-click="track">
		<div data-model="Cart">
			<p>Your items</p>
			<button data-on-click="checkout">Checkout</button>
		</div>
	</section>
</div>
```

Clicking **Checkout** calls `checkout()` on `Cart`, and then `track()` on `Page`. Clicking anywhere else inside `Cart` calls `track()` on its own. If the click shouldn't reach `track()`, call `e.stopPropagation()` in `checkout()`.

### Events that don't bubble

A few events, such as `focus`, `blur`, `mouseenter`, and `mouseleave`, don't bubble, and only run the handler on the element they happen on. To react to focus anywhere inside a wrapper, use `focusin` and `focusout`, which do bubble:

```html
<label data-on-focusin="highlight"><input /></label>
```

## Adding content later

When a model mounts, it handles the events from every `data-on-*` attribute within it through delegation. This makes it possible to add new HTML inside the model, whether from `innerHTML`, a `<template>`, or a fetched fragment, without wiring it just to handle its events.

Wiring comes into play when the new HTML also has `data-bind-*` attributes that need to be connected to the model. In that case, call [`wire()`](Wiring-Dynamic-Content) on the newly added content.

Wiring is also how a model picks up a new event. If the new content uses an event that wasn't present when the model was initialized, call `wire()` on it to register that event. Events used in the model's own `<template>` elements count as present from the start. In this gallery, the photos loaded from the server are the first elements to use `data-on-dblclick`:

```js
class Gallery extends SprinculModel {
	async loadMore() {
		const html = await fetch("/photos?page=2").then((response) => response.text());
		this.$ref("grid").insertAdjacentHTML("beforeend", html);

		// data-on-dblclick wasn't present when Gallery was initialized
		this.wire(this.$ref("grid"));
	}
}
```

## Native `on*` attributes

Native attributes such as `onclick` and `oninput` are ordinary inline script that the browser runs on its own. Since 0.6.0, Sprincul no longer connects them to model methods. To move over, rename each one to its `data-on-*` form. For example, `onclick="save"` becomes `data-on-click="save"`.

For events between models (`$emit`/`$listen`) and listeners on `document` or `window` that clean up after themselves, see [Model Events](Model-Events).

See also: [Data Bindings](Data-Bindings).
