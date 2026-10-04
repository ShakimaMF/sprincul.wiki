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

## Reaching nested and parent models

A ref on a nested model's root lets the parent reach that model's instance, to call its methods or read its state. The nested model can reach back with `$parent()`.

```html
<div data-model="ZoneEditor">
	<div data-model="ZoneStack" data-ref="stack">…</div>
</div>
```

```ts
class ZoneEditor extends SprinculModel {
	save() {
		const stack = this.$child<ZoneStack>("stack");
		if (!stack?.isDirty) return;
		/* ... */
	}
}
```

- `this.$child(name)` returns the model mounted on the first matching ref, or `null`.
- `this.$children(name)` returns the models mounted on every matching ref, in document order. Refs with no model mounted are skipped.
- `this.$parent()` returns the model containing this one (the nearest `[data-model]` around its root), or `null`. Nested models mount first, so it's `null` during a child's own `beforeInit()`/`afterInit()` on the first `init()`; reach the parent from event handlers and methods called later.
- Both return `null` once that model is unmounted.
- A child is returned from its construction on. If its `beforeInit()` is async, it may not have finished initializing when its parent's `afterInit()` runs.
- There's no global lookup for model instances: you hold one only if you created it (`mount()` returns it) or are a related model. Other code talks to a model through its events (see [Model Events](Model-Events)) or the [Global Store](Global-Store).
