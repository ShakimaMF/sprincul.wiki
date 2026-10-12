# Getting Started

Sprincul is a lightweight, browser-side JS framework for adding reactivity to HTML. It focuses on enhancing existing markup using HTML attributes that map directly to your JavaScript classes. For a feature overview and how Sprincul compares to similar tools, see the [README](https://github.com/ShakimaMF/sprincul#readme). This page covers how it works, installation, and a walkthrough of your first model.

## How it works

Each piece of interactive HTML on your page is a **model**: a container element marked with `data-model="<Name>"`, paired with a plain JavaScript class of the same name. The class holds state and the methods that react to it; the markup inside the container declares how that state connects to the page, using two kinds of attributes:

- **Bindings** (`data-bind-<prop>="<callback>"`) tell Sprincul which method to call, on which element, whenever a given piece of state changes.
- **Event attributes** (`data-on-click`, `data-on-input`, etc.): regular event listeners that run methods on the model.

<img alt="Sprincul Overview Diagram" src="https://github.com/user-attachments/assets/57b448c7-c3ba-4f09-bdca-83b5c64c519e" />

Sprincul reads this markup once, connects it to your class, wiring up data bindings and event listeners. State changes flow through your methods to update the DOM, and DOM events flow through your methods to update the state. The HTML you write is the HTML that ends up on the page, just wired up to run your code.

<img alt="Sprincul reactive loop diagram" src="https://github.com/user-attachments/assets/12a21db9-8070-47b7-afea-4722454bb1b7" />

Sprincul assumes the surrounding HTML is relatively stable once it has been read and leaves it to you to say when new content should be wired up or torn down. It deliberately **does not watch the DOM for mutations or automatically initialize content added later**. Automatic scanning on every change would hide work behind the scenes and make it harder to predict when things initialize or run, especially in apps that already manage the DOM themselves. Keeping it explicit keeps the framework's behavior transparent, without hidden magic.

## Installation

Sprincul is distributed from GitHub, pinned to a release tag. No npm package.

### In the browser via CDN

```js
// main.js
import { Sprincul } from "https://esm.sh/gh/ShakimaMF/sprincul@v0.5.0";
import Counter from "./Counter.js";

Sprincul.register("Counter", Counter);
Sprincul.init();
```

### Using a package manager

```bash
npm install github:ShakimaMF/sprincul#v0.5.0
# or
pnpm add github:ShakimaMF/sprincul#v0.5.0
# or
bun add github:ShakimaMF/sprincul#v0.5.0
```

```js
import { Sprincul } from "sprincul";
```

Swap `v0.5.0` for whichever [release tag](https://github.com/ShakimaMF/sprincul/tags) you want.

## Quick Start

### 1. Define a model

Each component is a standard JavaScript class that extends `SprinculModel`. Define reactive values on `this.state` in `beforeInit()`, which runs before bindings are attached, and add methods for UI updates and event handlers. An optional second hook, `afterInit()`, runs once those bindings and listeners are wired up. See [Lifecycle & Hydration](Lifecycle-and-Hydration) for both.

```js
// Counter.js
import { SprinculModel } from "sprincul";

export default class Counter extends SprinculModel {
	beforeInit() {
		this.state.count = 0;
	}

	increment() {
		this.state.count++;
	}

	decrement() {
		this.state.count--;
	}

	/** @param {HTMLInputElement} el */
	showCount(el) {
		el.value = this.state.count;
	}

	resetCounter() {
		this.state.count = 0;
	}
}
```

### 2. Register and initialize

**Important:** All model registrations must be set up **before** calling `Sprincul.init()`. It only wires up what's registered at the moment it runs.

```js
// main.js
import { Sprincul } from "sprincul";
import Counter from "./Counter.js";

Sprincul.register("Counter", Counter);
Sprincul.init();
```

For bulk registration, use `registerAll` with an object of model names and classes:

```js
// main.js
import { Sprincul } from "sprincul";
import Counter from "./Counter.js";
import UserProfile from "./UserProfile.js";
import ShoppingCart from "./ShoppingCart.js";

Sprincul.registerAll({ Counter, UserProfile, ShoppingCart });
Sprincul.init();
```

Each key is the name used in `data-model`. Values that aren't model classes are skipped with a warning.

> **New projects:** Binding native `on*` attributes such as `onclick` is deprecated in favor of `data-on-*` (see [Events](Events#native-on-attributes)). If you only use `data-on-*`, opt in to the future behavior before registering: `Sprincul.setOption("processNativeEvents", false)`.

### Registering from an index file

`registerAll` also takes a module namespace, so an app can keep its models in one folder, export them all from an index, and register them in one line:

```js
// models/index.js
import Counter from "./Counter.js";
import UserProfile from "./UserProfile.js";
import ShoppingCart from "./ShoppingCart.js";

export { Counter, UserProfile, ShoppingCart };
```

```js
// register.js
import { Sprincul } from "sprincul";
import * as models from "./models/index.js";

Sprincul.registerAll(models);
```

Registration doesn't touch the DOM, so it can run from a script in `<head>`. Call `Sprincul.init()` from a script that runs once the markup is parsed, such as one at the end of `<body>`. Both scripts must import the same `sprincul` module, so they share one registry.

During initialization, Sprincul scans the DOM, wires bindings and event listeners, and then runs lifecycle hooks.

### 3. Annotate your HTML

Wrap each model in a container marked with `data-model="<Name>"`. Put the bindings and event attributes for that model inside the container.

```html
<div data-model="Counter">
	<p>Counter</p>
	<button data-on-click="decrement">-</button>
	<input type="number" data-bind-count="showCount" readonly />
	<button data-on-click="increment">+</button>
	<button type="reset" data-on-click="resetCounter">reset</button>
</div>
```

See also: [Data Bindings](Data-Bindings), [Events](Events), [Lifecycle & Hydration](Lifecycle-and-Hydration).
