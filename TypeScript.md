# TypeScript Tips

Sprincul's `state` is untyped by default, since it's a plain object your model populates at runtime. This is useful to fix if you're working in TypeScript and want type checking and autocomplete on `this.state` rather than treating it as `any`. If you prefer TypeScript, extend `SprinculModel` with a typed `state`:

```ts
import { SprinculModel } from "sprincul";

interface MyState {
	count: number;
	name: string;
}

class MyModel extends SprinculModel {
	state!: MyState;

	beforeInit() {
		// Initialize state
		this.state.count = 0;
		this.state.name = "Hello World";
	}

	afterInit() {
		// Optional lifecycle hook
	}

	beforeDestroy() {
		// Optional cleanup hook
	}
}
```
