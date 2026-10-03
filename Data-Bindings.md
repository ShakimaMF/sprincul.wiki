# Data Bindings

Data bindings connect a piece of a model's state to an element in the DOM, so that whenever the state changes, Sprincul calls a method on the model to update that element. This is useful anywhere the page needs to reflect state without you writing the DOM update yourself on every change.

Sprincul reads bindings from attributes shaped like `data-bind-<prop>="<callback>"`. When `this.state.<prop>` changes, Sprincul calls `callback(element)` so your model can update the bound element directly.

> **Naming:** HTML lowercases attribute names, so `<prop>` follows the same rule as `dataset`: a dash followed by a lowercase letter becomes that letter uppercased. `data-bind-button-text` binds `this.state.buttonText`, and `data-bind-buttontext` binds `this.state.buttontext`.

```html
<section data-model="Profile">
	<p data-bind-name="showName"></p>
	<p data-bind-email="showEmail"></p>
</section>
```

```js
import { SprinculModel } from "sprincul";

export default class Profile extends SprinculModel {
	beforeInit() {
		// Initialize state
		this.state.name = "--";
		this.state.email = "--";
	}

	/** @param {HTMLElement} el */
	showName(el) {
		el.textContent = this.state.name;
	}

	/** @param {HTMLElement} el */
	showEmail(el) {
		el.textContent = this.state.email;
	}

	async fakeFetch() {
		return new Promise((resolve) => {
			const result = () => resolve({ name: "Jane Doe", email: "jane@email.com" });
			setTimeout(result, 2000);
		});
	}

	async updateUI() {
		const { name, email } = await this.fakeFetch();
		this.state.name = name;
		this.state.email = email;
	}

	async afterInit() {
		await this.updateUI();
		console.log("UI Updated");
	}
}
```

See also: [Computed Properties](Computed-Properties), [Lifecycle & Hydration](Lifecycle-and-Hydration).
