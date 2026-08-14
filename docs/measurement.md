# Measuring context and traffic responsibly

## What to measure

For every task, record cumulative counters over time and derive increments from adjacent observations:

- input tokens;
- cached input tokens;
- output tokens;
- reasoning output tokens;
- tool-result bytes;
- number and encoded size of images;
- delegated task count and maximum depth;
- context compactions;
- retries or polls without new evidence.

## Avoid inherited-counter double counting

Forked or resumed tasks may begin with a large cumulative token baseline. Summing each task's final cumulative value counts inherited history repeatedly.

For task `i`, calculate:

```text
increment_i = final_total_i - first_total_i
```

Then sum the increments for tasks in the observation window. Retain separate input, cached-input, output, and reasoning increments.

## Do not confuse three quantities

1. **Token volume** is the model-reported logical input and output size.
2. **Network bytes** are compressed transport traffic and may be much smaller when the runtime uses caching or server-side state.
3. **Local disk usage** is the retained transcript, log, cache, and artifact footprint. It is cumulative unless measured from snapshots.

None can be substituted for another without an explicit model and uncertainty range.

## Estimating a text equivalent

If a rough comparison is useful, mixed Chinese, English, and source code may be represented as a broad range of 2–4 raw bytes per token. Label the result as a text equivalent, not network traffic.

Do not include images in this conversion. Measure their encoded payload separately.

## Minimum observational design

- Use at least one complete pre-adoption and post-adoption window.
- Keep workload categories visible; do not claim causality when the mix changes.
- Report cache-hit proportion.
- Report task count and delegation depth.
- Separate newly created tasks from old tasks merely updated during the window.
- Preserve the measurement query or script without publishing private task content.

## Stronger evaluation

A controlled evaluation should replay a fixed set of representative tasks against two policy configurations with the same model, tool availability, repository revision, and stopping conditions. Compare both resource use and task correctness. A policy that reduces tokens by omitting necessary verification is not an improvement.
