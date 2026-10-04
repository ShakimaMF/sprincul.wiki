# Performance

Sprincul's own work is small next to what the browser does with the DOM changes it makes. Most of what keeps a page fast is how you write your models and markup.

## Benchmarks

The [repository](https://github.com/ShakimaMF/sprincul) includes a benchmark that runs real scenarios in Chromium through Playwright and checks the DOM after every sample:

```bash
bun run bench                 # every scenario
bun run bench --filter init   # scenarios whose name contains "init"
bun run bench --cpu 4         # slow the CPU 4x, roughly a mid-range phone
bun run bench --json out.json # also save the results
```

Times are Sprincul's own work: its code and the DOM calls it makes. The `+ layout` column adds the browser's layout of what changed, which depends more on the page than on Sprincul.

Some results for 0.4.0 on an Apple M1 Max:

| Scenario                    | Sprincul | + layout |
| --------------------------- | -------- | -------- |
| `init()`, 100 models        | 1.3 ms   | 1.9 ms   |
| `init()`, 1,000 models      | 8.7 ms   | 13 ms    |
| Update 1 model of 1,000     | 75 µs    | 1.1 ms   |
| Click to render, 1 of 1,000 | 105 µs   | 1.3 ms   |
| `unmount()` 1,000 models    | 1.3 ms   | 1.3 ms   |

Each mounted model takes about 2 KB of memory, and unmounting releases it.

## Keep in mind

These follow MDN's [tips for writing more efficient code](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Performance/JavaScript#tips_for_writing_more_efficient_code).

- **Touch as little of the DOM as you can.** A binding callback runs every time its prop changes, so update just its element (`el.textContent = ...`) instead of rebuilding markup around it.
- **Let batching work.** State writes in the same frame become one render pass (see [Reactivity & Batching](Reactivity-and-Batching)). Reading layout, such as `offsetHeight`, in between writes forces the browser to lay out the page each time.
- **Keep markup lean.** `init()` and `wire()` scan every element inside a model, so fewer elements mount faster.
- **Mount only what you need.** For long lists, `wire()` rows into one model as they're added instead of mounting a model per row up front.
- **Move heavy computation off the main thread.** Run it in a Web Worker and write the result to state.
- **Clean up what you start.** Use `$listen()` and `$signal` so listeners and requests stop with the model, and unmount models you remove. You can remove an element first and [unmount afterward](Mounting-and-Unmounting#removing-an-element-first).

See also: [Reactivity & Batching](Reactivity-and-Batching), [Mounting & Unmounting](Mounting-and-Unmounting).
