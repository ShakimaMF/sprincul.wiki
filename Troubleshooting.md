# Troubleshooting

- **Why isn't my `data-bind-*` callback firing?** Make sure the attribute is inside the same `data-model` container as the model instance, the callback name matches a method on your class, and that you mutated `this.state.<prop>` rather than `this.<prop>`.
- **Do I need a backend or bundler?** No. You can import Sprincul directly through `<script type="module">` from a CDN, your own registry, or your bundler output.
- **When can I seed `Sprincul.store` values?** Any time: before registering models, before `Sprincul.init()`, or after initialization. Remember to clean up store subscriptions if you remove any mounted models.
- **Why does `Object.freeze(this.state)` or `structuredClone(this.state)` throw?** `state` is a live proxy, and neither works on one. Never freeze it: a failed freeze also breaks later spreads and `Object.keys()` calls. Snapshot with `{ ...this.state }`, which omits computed properties.
- **Why is `event.currentTarget` the model's root in my handler?** Sprincul listens for events on the model's root element. Use the handler's first argument for the element with the attribute. See [Events](Events#handler-arguments).
- **Why doesn't `data-on-cartUpdated` fire for `$emit("cartUpdated")`?** HTML lowercases attribute names, so it listens for `cartupdated`. Emit lowercase names such as `cart-updated`.
- **Why does `wire()`/`addComputedProp()` throw "called before core was available"?** You called it from the constructor (or a field initializer). The model's core isn't assigned until just before `beforeInit()` runs: move the call to `beforeInit()` or later. See [Core availability](Lifecycle-and-Hydration#core-availability).
