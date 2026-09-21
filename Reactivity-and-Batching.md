# Reactivity & Batching

Batching is how Sprincul groups multiple state changes together into a single DOM update instead of applying each one as it happens. This is useful to understand when several state changes occur close together, and you want to know what to expect in terms of timing and render passes.

- Sprincul batches DOM updates with `requestAnimationFrame`.
- Multiple state changes in the same frame are coalesced into one render pass.
- Computed-property invalidations run in the same batch.
- This reduces redundant work and keeps rapid UI updates predictable.

See also: [Computed Properties](Computed-Properties), [Data Bindings](Data-Bindings).
