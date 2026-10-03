# Refs

Mark an element with `data-ref="<name>"` to read it from its model without a query selector.

```html
<form data-model="Signup">
	<input data-ref="email" />
	<ul>
		<li data-ref="error"></li>
		<li data-ref="error"></li>
	</ul>
</form>
```

```ts
class Signup extends SprinculModel {
	afterInit() {
		this.$ref<HTMLInputElement>("email")?.focus();
	}

	clearErrors() {
		this.$refs("error").forEach((li) => (li.textContent = ""));
	}
}
```

- `this.$ref(name)` returns the first matching element, or `null`.
- `this.$refs(name)` returns every matching element in document order, or `[]`.
- Both take an optional element type, e.g. `this.$ref<HTMLInputElement>("email")`.
- Refs are available from `beforeInit()` on, including in binding callbacks.
- Refs are scoped to the model: elements inside a nested `[data-model]` belong to that model. A `data-ref` on a nested model's root belongs to the parent, so the parent can reach its child's element.
- An element removed from the model's markup is no longer returned.

## Dynamic content

`wire()` registers refs in the content it binds, and `unwire()` releases them. Refs from the model's own server-rendered markup stay registered. See [Wiring Dynamic Content](Wiring-Dynamic-Content).
