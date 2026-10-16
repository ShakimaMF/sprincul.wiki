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
- Each `data-on-*` attribute becomes an ordinary listener on its element. Events bubble through nested handlers and `e.stopPropagation()` works the same as with `addEventListener`, and the listener stays with the element if a library moves it elsewhere on the page.
- `data-on-*` attributes stay in the DOM, so CSS selectors and tests can find them, and remounting the same markup restores its handlers.
- Content added after the model mounts gets its handlers once it's [wired](Wiring-Dynamic-Content), or on its own inside a [`data-watch`](Wiring-Dynamic-Content#watching-an-element) element.

## Handler arguments

Every handler receives two arguments. The first is the element the `data-on-*` attribute is on, and the second is the native `Event`.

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

## Native `on*` attributes

Native attributes such as `onclick` and `oninput` are ordinary inline script that the browser runs on its own. Since 0.6.0, Sprincul no longer connects them to model methods. To move over, rename each one to its `data-on-*` form. For example, `onclick="save"` becomes `data-on-click="save"`.

For events between models (`$emit`/`$listen`) and listeners on `document` or `window` that clean up after themselves, see [Model Events](Model-Events).

See also: [Data Bindings](Data-Bindings).
