# Computed Properties

A computed property is a value derived from other state props that recalculates automatically whenever the state it depends on changes. This is useful when a piece of state is really just a calculation over other state values, such as a total or a formatted label, so you don't have to recompute and reassign it by hand on every change.

You can register derived values with `addComputedProp(name, fn, dependencies)`.

```html
<div data-model="Totals">
	<label for="price">Price</label>
	<input id="price" name="price" type="number" value="10" data-on-input="setPrice" />
	<label for="qty">Quantity</label>
	<input id="qty" name="qty" type="number" value="2" data-on-input="setQty" />
	<p>Total: <span data-bind-total="showTotal"></span></p>
</div>
```

```js
import { SprinculModel } from "sprincul";

export default class Totals extends SprinculModel {
	beforeInit() {
		// Initialize state and add computed props
		this.state.price = 10;
		this.state.qty = 2;
		this.addComputedProp("total", () => this.state.price * this.state.qty, ["price", "qty"]);
	}

	/** @param {HTMLInputElement} el */
	setPrice(el) {
		this.state.price = Number(el.value || 0);
	}

	/** @param {HTMLInputElement} el */
	setQty(el) {
		this.state.qty = Number(el.value || 0);
	}

	/** @param {HTMLElement} el */
	showTotal(el) {
		el.textContent = String(this.state.total);
	}
}
```

- Computed properties are available on `this.state.<computedPropName>` like any other state field.
- Dependencies are required, so only relevant computations rerun.
- Dependency changes are batched with other state updates to keep UI updates synchronized.
- Call `addComputedProp()` from `beforeInit()` or later, not from the constructor: the model's core isn't available yet during construction. See [Core availability](Lifecycle-and-Hydration#core-availability).

See also: [Data Bindings](Data-Bindings), [Reactivity & Batching](Reactivity-and-Batching).
