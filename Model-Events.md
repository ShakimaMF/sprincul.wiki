# Model Events

Models talk to each other with plain DOM events. A nested model announces something with `$emit`, and a model containing it reacts with `$listen`. Native events are unchanged: keep using `data-on-click`, `data-on-input` and the rest (see [Events](Events)).

```html
<div data-model="ZoneEditor">
	<div data-model="ModulePicker">…</div>
</div>
```

```ts
class ModulePicker extends SprinculModel {
	choose(module) {
		this.$emit("pick", { module });
	}
}

class ZoneEditor extends SprinculModel {
	afterInit() {
		this.$listen("pick", (e) => this.addModule(e.detail.module));
	}
}
```

## `$emit(type, detail?, options?)`

Dispatches a bubbling `CustomEvent` from the model's root and returns it.

- It's a plain DOM event, so code outside Sprincul (scripts, custom elements) can listen for it, and it shows in devtools.
- Emit with `{ cancelable: true }` to let a listener veto it, then check `defaultPrevented` on the returned event.
- Pass `{ composed: true }` for models inside a shadow root.
- Use names that don't collide with native events (`pick`, not `change`); dev mode warns when one does.
- Give events lowercase names, with hyphens between words, such as `cart-updated`. That way [`data-on-*`](Events) attributes can listen for them too. Dev mode warns about any uppercase letters.

## `$listen(type, handler)` / `$listen(target, type, handler, options?)`

`addEventListener`, removed automatically when the model is destroyed. The short form listens on the model's root, where events from nested models bubble to. The long form listens anywhere, which makes it the leak-free way to listen on `document` or `window`:

```ts
this.$listen(document, "keydown", (e) => {
	if (e.key === "Escape") this.close();
});
```

The handler is called with the model as `this`. `$listen` returns a function that removes the listener early, and a `signal` in its options removes it when that signal aborts too.

## `$signal`

An `AbortSignal` that aborts when the model is destroyed, after `beforeDestroy()` settles. `$listen` uses it, and you can pass it to anything else that should stop with the model:

```ts
fetch(url, { signal: this.$signal });
Sprincul.store.subscribe("theme", (theme) => this.applyTheme(theme), { signal: this.$signal });
```

With `$listen` and `$signal`, most models no longer need a `beforeDestroy()` just to undo listeners, fetches, and subscriptions.

See also: [Refs](Refs#reaching-nested-and-parent-models) for calling a nested or parent model's methods directly, [Global Store](Global-Store) for state shared by models far apart.
