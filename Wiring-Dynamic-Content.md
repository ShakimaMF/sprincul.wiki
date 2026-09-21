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

See also: [Mounting & Unmounting](Mounting-and-Unmounting).
