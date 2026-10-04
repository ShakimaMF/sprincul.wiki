# TypeScript Tips

Sprincul's `state` is untyped by default, since it's a plain object your model populates at runtime. This is useful to fix if you're working in TypeScript and want type checking and autocomplete on `this.state` rather than treating it as `any`. Extend `SprinculModel` with a typed `state`, using `declare` so only the type changes, and type `beforeInit`'s server-rendered defaults (see [Hydrating from server-rendered defaults](Lifecycle-and-Hydration#hydrating-from-server-rendered-defaults)) with `BoundDefaults`:

```html
<div data-model="Profile">
	<h2 data-bind-name="showName">Ada Lovelace</h2>
	<input type="checkbox" data-bind-subscribed="showSubscribed" checked />
</div>
```

```ts
import { SprinculModel, type BoundDefaults } from "sprincul";

interface ProfileState {
	name: string;
	subscribed: boolean;
}

class Profile extends SprinculModel {
	declare state: ProfileState;

	beforeInit(defaults: BoundDefaults) {
		this.state.name = defaults.name?.text ?? "";
		this.state.subscribed = defaults.subscribed?.input.checked ?? false;
	}

	showName(el: HTMLElement) {
		el.textContent = this.state.name;
	}

	showSubscribed(el: HTMLInputElement) {
		el.checked = this.state.subscribed;
	}
}
```

- Without `declare`, a class field like `state!: ProfileState` replaces Sprincul's reactive `state` with `undefined` in builds that use standard class fields (`useDefineForClassFields`, the default for an ES2022 or later target).
- Each entry in `defaults` is optional, since a key exists only when the markup has a matching `data-bind-*`, so read it with `?.` and a fallback.

## Exported types

| Type                       | Describes                                                        |
| -------------------------- | ---------------------------------------------------------------- |
| `BoundDefaults`            | The `defaults` passed to `beforeInit()`, keyed by state property |
| `BoundElementDefault`      | One entry in `BoundDefaults`: `text`, `html`, and `input`        |
| `BoundElementInput`        | The form state in an entry: `value`, `checked`, `selectedValues` |
| `SprinculInitOptions`      | The options for `Sprincul.init()`                                |
| `SprinculMountOptions`     | The options for `Sprincul.mount()`                               |
| `SprinculModelInfo`        | Each entry passed to `onReady`                                   |
| `SprinculModelConstructor` | A model class, as taken by `register()` and `mount()`            |
