# Model Data

Server-rendered models often take their configuration from data attributes on their root. `this.$data(name, fallback)` reads one, converted by the fallback's type.

```html
<div data-model="Lookup" data-fields='["title","body"]' data-max-size="20" data-multiple></div>
```

```ts
class Lookup extends SprinculModel {
	beforeInit() {
		this.fields = this.$data<string[]>("fields", []);
		this.maxSize = this.$data("maxSize", 0);
		this.multiple = this.$data("multiple", false);
	}
}
```

| Fallback                 | Attribute read as                                                     |
| ------------------------ | --------------------------------------------------------------------- |
| array, object, or `null` | JSON                                                                  |
| number                   | `Number()`                                                            |
| boolean                  | `"true"`, or present without a value, is `true`; `"false"` is `false` |
| string                   | as it is                                                              |

- `name` is the `dataset` name: `maxSize` for `data-max-size`.
- A missing attribute gives the fallback.
- A malformed value (bad JSON, a non-number, an array where the fallback is an object) gives the fallback too, and dev mode warns with the model and attribute. `$data()` never throws.
- `null` as the fallback accepts any JSON value, which covers "an object or nothing".
- `$data()` reads the model's own root. For elements inside it, use `dataset` directly.
