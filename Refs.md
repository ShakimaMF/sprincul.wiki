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
- Refs are looked up when you read them, so markup added with `innerHTML`, `cloneNode`, a `<template>`, or `wire()` is found the same way, and removed elements are never returned.
- A ref takes a single name. A name with whitespace never matches, and dev mode warns about it.
- Names are attribute values, so they keep their case: `data-ref="groupTitle"` pairs with `this.$ref("groupTitle")`.
- Refs are scoped to the model: elements inside a nested `[data-model]` belong to that model. A `data-ref` on a nested model's root belongs to the parent, so the parent can reach its child's element. Inside the child, `this.$ref()` doesn't see its own root's ref; dev mode warns if you try.
