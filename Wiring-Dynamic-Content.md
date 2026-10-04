# Wiring new content into a live model

`wire()` is a method on a live model that binds newly added HTML using that model's own callbacks, the same way its initial markup was bound. This is useful when you add plain content inside a model that's already running, such as new list items, cards, or rows, and want its `data-bind-*`/`on*` attributes picked up without mounting a whole new model. Call `this.wire(element)` from within the model itself; it's not to be confused with `mount()`, which is for wiring up a new `[data-model]` root.

```html
<div data-model="Cart">
	<ul></ul>
</div>
```

```js
class Cart extends SprinculModel {
	renderItems(items) {
		const list = this.$el.querySelector("ul");

		items.forEach((item) => {
			const li = document.createElement("li");
			li.setAttribute("data-bind-qty", "showQty");
			li.setAttribute("onclick", "removeItem");
			list.appendChild(li);
		});

		// One call wires every new <li> at once.
		this.wire(list);
	}

	showQty(el) {
		/* ... */
	}

	removeItem(e) {
		/* ... */
	}
}
```

- `wire()` walks the entire element (and its descendants) you pass it, so wiring a shared container after adding several items at once is both correct and more efficient than calling it per item.
- `wire()` is **bind-only**: it skips nested `[data-model]` roots (and anything inside them) in the content you pass it. If the new fragment contains its own model root, `mount()` that separately.
- Call it from `beforeInit()` or later, not from the constructor: the model's core isn't available yet during construction. See [Core availability](Lifecycle-and-Hydration#core-availability). In practice you'll typically call `wire()` from a method the model calls itself, right after adding the new content.
- Calling `wire()` again on an element that's already bound is a no-op for that element: its `data-bind-*`/`on*` attributes are left as-is rather than re-bound.
- Content on the page outside this model is left alone, since it belongs to whichever model contains it. Dev mode warns when that happens.

## Wiring before appending

`wire()` also takes content that isn't on the page yet: a `DocumentFragment` or a detached element. Build it, wire it, and append it in one go:

```js
class Cart extends SprinculModel {
	renderItems(items) {
		const rows = document.createDocumentFragment();

		items.forEach((item) => {
			const li = document.createElement("li");
			li.setAttribute("data-bind-qty", "showQty");
			li.setAttribute("onclick", "removeItem");
			rows.append(li);
		});

		this.wire(rows);
		this.$el.querySelector("ul").append(rows);
	}
}
```

- Its `on*` listeners attach right away, and its binding callbacks run in the next frame, so append it before then and they'll render on the page.
- It's bound to the model that wired it, wherever you append it, so wire it with the model you're adding it to.

## Releasing content with `unwire()`

If a model rebuilds part of its own DOM on every render (replacing a row, a card, or any wired subtree rather than mutating it in place), call `this.unwire(element)` on the old content before discarding it, to release the bindings and listeners `wire()` registered for it.

```js
class Cart extends SprinculModel {
	renderItems(items) {
		const list = this.$el.querySelector("ul");

		// Release the old rows before replacing them
		this.unwire(list);
		list.innerHTML = "";

		items.forEach((item) => {
			const li = document.createElement("li");
			li.setAttribute("data-bind-qty", "showQty");
			li.setAttribute("onclick", "removeItem");
			list.appendChild(li);
		});

		this.wire(list);
	}

	showQty(el) {
		/* ... */
	}

	removeItem(e) {
		/* ... */
	}
}
```

- `unwire()` releases what `wire()` registered within `element` and its descendants. Bindings from the model's own server-rendered markup are left alone, so a callback can safely unwire the container it was handed.
- Like `wire()`, it's scoped to this model: content belonging to a nested `[data-model]` root is left untouched.
- `beforeDestroy()` still covers cleanup for the whole model instance; `unwire()` is for releasing a subtree without destroying the model itself.
- Unwire before detaching: a node removed from the DOM first is no longer part of the subtree, so it keeps its binding.
- Render fresh markup rather than re-wiring old nodes: binding consumes the `on*` attribute (see [Events](Events)), so a node wired once has no handler left to read.

A container that carries its own `data-bind-*` can rebuild itself this way, passing the element its callback was handed to both calls:

```js
class Cart extends SprinculModel {
	// <ul data-bind-items="renderItems"></ul>
	renderItems(list) {
		this.unwire(list);
		list.innerHTML = "";

		this.state.items.forEach((item) => {
			const li = document.createElement("li");
			li.setAttribute("onclick", "removeItem");
			li.textContent = item.label;
			list.appendChild(li);
		});

		this.wire(list);
	}
}
```

See also: [Mounting & Unmounting](Mounting-and-Unmounting).
