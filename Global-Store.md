# Global Store

The global store lets models store data within Sprincul that other models can access, either statically or reactively through a subscription. This is useful when you need cross-component communication, such as sharing a theme, a logged-in user, or any other value that more than one model cares about. Sprincul ships with a simple key/value store shared across models.

```js
// Set and get
Sprincul.store.set("theme", "dark");
const theme = Sprincul.store.get("theme");

// Subscribe (fires only after subsequent changes; call get() first for initial value)
const unsubscribe = Sprincul.store.subscribe("theme", (value) => {
	console.log("theme:", value); // string | undefined
});

// Clear all
Sprincul.store.clear();
```

| Method                                  | Returns                         | Behavior                                                                                                                                 |
| --------------------------------------- | ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `store.get(key)`                        | the latest value or `undefined` | Reads without subscribing                                                                                                                |
| `store.set(key, value)`                 | n/a                             | Creates the entry if needed and notifies subscribers                                                                                     |
| `store.subscribe(key, cb, { signal }?)` | an unsubscribe function         | Fires `cb` **after** the value changes (not on the current value). With `signal` (e.g. a model's `$signal`), unsubscribes when it aborts |
| `store.clear()`                         | n/a                             | Removes every key and notifies subscribers                                                                                               |

> Need the current value immediately? Call `Sprincul.store.get(key)` before subscribing, or seed a default with `Sprincul.store.set(key, value)`.
