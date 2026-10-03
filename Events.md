# Events

Events connect a user interaction on an element to a method on the model, the reverse direction of a data binding: instead of state driving the DOM, the DOM drives a method call. This is useful anywhere a model needs to react to something the user does, such as a click or a keystroke. Use native `on<event>` attributes such as `onclick`, `oninput`, and `onchange`. Sprincul converts them into event listeners on your model instance, removes the inline attributes, and passes the native `Event` object to your handler.

```html
<input oninput="handleInput" /> <button onclick="save">Save</button>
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

For events between models (`$emit`/`$listen`) and listeners on `document` or `window` that clean up after themselves, see [Model Events](Model-Events).

See also: [Data Bindings](Data-Bindings).
