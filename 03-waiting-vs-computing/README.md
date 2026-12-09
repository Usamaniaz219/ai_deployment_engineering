# Waiting vs. computing: threads, asyncio or processes?

A benchmark notebook that answers a common deployment question: why can one server juggle thousands of slow network calls, yet stall on a few hundred CPU-heavy requests?

[`waiting_vs_computing.ipynb`](waiting_vs_computing.ipynb) tests three claims, each with a warm-up run and the median of five timed runs:

| Experiment | Workload | Compared |
|---|---|---|
| 1A | 256 simultaneous 50 ms waits | thread pool vs asyncio at equal concurrency |
| 1B | 5,000 simultaneous 50 ms waits | a 256-thread pool (works in waves) vs one event loop |
| 2 | 150 pure-Python prime counts | serial vs threads vs asyncio `gather()` |
| 3 | the same CPU work | a reusable process pool, including `run_in_executor` from asyncio |

It also shows a common mistake, `await count_primes(...)` on a plain function, and the right way to await CPU work from async code.

**Takeaway for serving models:** use async (or threads) for I/O-bound work such as calling an LLM API or a database, and push CPU-bound work such as preprocessing or local inference into a process pool or a separate worker, or it blocks every request on the event loop.

Run it with Jupyter or Colab; it uses only the Python standard library. The committed copy includes the outputs from one run, so results are readable on GitHub. Timings depend on the machine's core count.

This notebook is a reorganized rewrite of a course Colab notebook; the change map in its second cell lists what differs from the original.
