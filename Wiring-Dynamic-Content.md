# Wiring new content into a live model

`wire()` is a method on a live model that binds the `data-bind-*` attributes in newly added HTML using that model's own callbacks, the same way its initial markup was bound. This is useful when you add content with its own bindings inside a model that's already running, such as rows that each show a quantity, without mounting a whole new model. Call `this.wire(element)` from within the model itself. When you later rebuild that content, [`rewire()`](#rebuilding-content-with-rewire) keeps its bindings in step, and [`unwire()`](#releasing-content-with-unwire) releases them once you're done with it.

## Wiring bound content

When new content has its own `data-bind-*` attributes, add it to the page and then wire it. Wiring the container that holds the new items binds all of them in one call, which is simpler and faster than wiring each item:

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
			list.appendChild(li);
		});

		this.wire(list);
	}

	showQty(el) {
		/* ... */
	}
}
```

You'll typically call `wire()` from a method on the model, right after adding the content. It works from `beforeInit()` onward, since the model's core isn't available yet in the constructor (see [Core availability](Lifecycle-and-Hydration#core-availability)).

`wire()` binds the content that belongs to this model. A nested `[data-model]` root in the new content belongs to its own model, along with everything inside it, and you mount it separately with `mount()`. Content elsewhere on the page belongs to whichever model contains it.

Wiring also registers any event in the new content that wasn't present when the model was initialized (see [Adding content later](Events#adding-content-later)).

## Wiring before appending

`wire()` also takes content that isn't on the page yet, such as a `DocumentFragment` or a detached element. You can build it, wire it, and append it in one go:

```js
class Cart extends SprinculModel {
	renderItems(items) {
		const rows = document.createDocumentFragment();

		items.forEach((item) => {
			const li = document.createElement("li");
			li.setAttribute("data-bind-qty", "showQty");
			rows.append(li);
		});

		this.wire(rows);
		this.$el.querySelector("ul").append(rows);
	}
}
```

The content's binding callbacks run on the next frame, once you've appended it.

## Rebuilding content with `rewire()`

When a model rebuilds content it wired, such as a list it renders again whenever its items change, call `this.rewire(element)` on the same element you passed to `wire()`. It releases the bindings for the rows that are gone and wires the rows that are there now. Call it once the new content is in place:

```js
class Cart extends SprinculModel {
	renderItems(items) {
		const list = this.$el.querySelector("ul");

		const rows = items.map((item) => {
			const li = document.createElement("li");
			li.setAttribute("data-bind-qty", "showQty");
			return li;
		});

		list.replaceChildren(...rows);
		this.rewire(list);
	}

	showQty(el) {
		/* ... */
	}
}
```

A binding callback can rebuild the container it was handed and rewire it the same way. The container keeps its own binding, and its callback runs again on the next change to its state:

```js
class Cart extends SprinculModel {
	// <ul data-bind-items="renderItems"></ul>
	renderItems(list) {
		list.replaceChildren(...this.state.items.map((item) => this.#row(item)));
		this.rewire(list);
	}
}
```

## Releasing content with `unwire()`

When you're done with wired content, such as a panel you're removing for good, call `this.unwire(element)` to release the bindings `wire()` registered for it. You can call it before or after removing the content:

```js
class Dashboard extends SprinculModel {
	closePanel() {
		const panel = this.$ref("panel");
		panel.remove();
		this.unwire(panel);
	}
}
```

`unwire()` releases what wiring added. Bindings from the model's own server-rendered markup stay in place, and so does anything belonging to a nested `[data-model]` root. It's for letting go of part of a model while the model keeps running. Cleanup for the whole model belongs in `beforeDestroy()`.

## `wire()` or `mount()`?

Use `wire()` when the new content is part of a model that's already running, such as rows, cards, or fields that use that model's state and callbacks. Use [`mount()`](Mounting-and-Unmounting) when the new content is a model of its own, with its own `data-model` root and its own state. A [custom element](Custom-Elements) mounts its model as soon as it's added to the page, which means content built from custom elements needs neither call.

See also: [Mounting & Unmounting](Mounting-and-Unmounting).
