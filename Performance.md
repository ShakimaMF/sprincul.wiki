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

Some results for 0.5.0 on an Apple M1 Max. The benchmark binds events with `data-on-*` and sets `processNativeEvents: false`, the future default (see [Events](Events#native-on-attributes)). Both columns start from markup already on the page: [custom elements](Custom-Elements) mount when their model is registered. Removal takes the models off the page, which for `data-model` means `unmount()` and then removing them:

| Scenario                    | `data-model` (`init()`) | Custom elements (self `mount()`) |
| --------------------------- | ----------------------- | -------------------------------- |
| Mount 100 models            | 1.4 ms                  | 1.4 ms                           |
| Mount 1,000 models          | 9.1 ms                  | 9.9 ms                           |
| Mount 10 × 100 nested       | 7.6 ms                  | 9.2 ms                           |
| Update 1 model of 1,000     | 70 µs                   | same                             |
| Click to render, 1 of 1,000 | 95 µs                   | same                             |
| Remove 1,000 models         | 2.3 ms                  | 2.7 ms                           |

Once mounted, a model works the same either way. At 1,000 models, custom elements take about 10 to 20% longer to mount and remove, still well under a frame. Each mounted model takes about 2 KB of memory, and unmounting releases it.

## Keep in mind

These follow MDN's [tips for writing more efficient code](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Performance/JavaScript#tips_for_writing_more_efficient_code).

- **Keep markup lean.** `init()` and `wire()` scan every element inside a model, so fewer elements mount faster.
- **Add elements in one go.** Build new rows in a [`DocumentFragment`](https://developer.mozilla.org/en-US/docs/Web/API/DocumentFragment), `wire()` it (or `init({ root })` it for models), and append it once, instead of appending and wiring each row. See [Wiring before appending](Wiring-Dynamic-Content#wiring-before-appending).
- **Move heavy computation off the main thread.** Run it in a Web Worker and write the result to state.
- **Clean up what you start.** Use `$listen()` and `$signal` so listeners and requests stop with the model, and unmount models you remove. You can remove an element first and [unmount afterward](Mounting-and-Unmounting#removing-an-element-first).

See also: [Reactivity & Batching](Reactivity-and-Batching), [Mounting & Unmounting](Mounting-and-Unmounting).
