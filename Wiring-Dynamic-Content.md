# Wiring new content into a live model

`wire()` is a method on a live model that binds the `data-bind-*` and `data-on-*` attributes in newly added HTML using that model's own callbacks, the same way its initial markup was bound. This is useful when you add content inside a model that's already running, such as rows that each show a quantity or have a Remove button, without mounting a whole new model. Call `this.wire(element)` from within the model itself. For an element whose contents change often, [`data-watch`](#watching-an-element) does the wiring for you, and [`unwire()`](#releasing-content-with-unwire) releases wired content once you're done with it.

## Wiring added content

When you add content to a running model, add it to the page and then wire it. Wiring the container that holds the new items binds all of them in one call, which is simpler and faster than wiring each item:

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

## Rebuilding wired content

When a model rebuilds content it wired, such as a list it renders again whenever its items change, call `this.wire(element)` again on the same element once the new content is in place. It binds the rows that are new and releases the rows that are gone:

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
		this.wire(list);
	}

	showQty(el) {
		/* ... */
	}
}
```

Rows that stay in place keep their bindings, and their callbacks only run again on the next change to their state. That also lets a binding callback rebuild the container it was handed and wire it the same way:

```js
class Cart extends SprinculModel {
	// <ul data-bind-items="renderItems"></ul>
	renderItems(list) {
		list.replaceChildren(...this.state.items.map((item) => this.#row(item)));
		this.wire(list);
	}
}
```

## Watching an element

For an element whose contents change often, such as a list the model renders from its state, add `data-watch`. Sprincul wires the content added anywhere inside it and releases the content removed from it, without a `wire()` call:

```html
<div data-model="Cart">
	<ul data-watch data-bind-items="renderItems"></ul>
	<template data-ref="row">
		<li><span class="name"></span> <button data-on-click="removeItem">Remove</button></li>
	</template>
</div>
```

```js
class Cart extends SprinculModel {
	renderItems(list) {
		list.replaceChildren(
			...this.state.items.map((item) => {
				const row = this.$ref("row").content.firstElementChild.cloneNode(true);
				row.dataset.id = item.id;
				row.querySelector(".name").textContent = item.name;
				return row;
			}),
		);
	}

	removeItem(el) {
		const id = el.closest("[data-id]").dataset.id;
		this.state.items = this.state.items.filter((item) => item.id !== id);
	}
}
```

Sprincul only autowires content inside elements opted in to watching through the data-watch attribute. The attribute is all it takes, which means a container created later is watched as soon as it has data-watch, and removing the attribute stops the watching. Server-rendered content inside a watched element is released once it’s replaced, the same as content added later, and a row moved within the element keeps its bindings.

Watching specifically covers elements being added to and removed from a watched element. The watcher does not pick up Sprincul attributes added later to content already in the DOM. Typically, you wouldn’t add the element without the attributes, but in case you do, you’d need to wire up the element explicitly for its bindings and listeners to get registered. If the content added is its own model root, mount it instead or use a [custom element](Custom-Elements) for auto-mounting behavior.

## Releasing content with `unwire()`

When you're done with wired content, such as a panel you're removing for good, call `this.unwire(element)` to release the bindings and listeners `wire()` registered for it. You can call it before or after removing the content:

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
