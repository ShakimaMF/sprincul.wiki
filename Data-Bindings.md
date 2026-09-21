# Data Bindings

Data bindings connect a piece of a model's state to an element in the DOM, so that whenever the state changes, Sprincul calls a method on the model to update that element. This is useful anywhere the page needs to reflect state without you writing the DOM update yourself on every change.

Sprincul reads bindings from attributes shaped like `data-bind-<prop>="<callback>"`. When `this.state.<prop>` changes, Sprincul calls `callback(element)` so your model can update the bound element directly.

> **Important:** Due to HTML's lower-casing of data attributes when building the DOM, state property names referenced in bindings must be lowercase to match the browser's lowercase representation (e.g., `this.state.btntext` not `this.state.btnText`).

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
