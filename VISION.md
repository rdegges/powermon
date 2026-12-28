# Vision

I built `powermon` to answer one question from the terminal: how much power is
this computer using right now? It shows the current draw in watts, updates in
real time, and works on macOS, Linux, and Windows.

A single number only tells you so much, so `powermon` also keeps a short
history. You get a sparkline graph, a trend (increasing, decreasing, or stable),
and the min, max, and average. If the machine has a battery, you see its charge
and whether it's charging, too.

I want it to look good and stay simple. It's one screen, two flags to tune it
(`-interval` and `-history`), and two keys to remember (`q` to quit, `c` to clear
the graph).

One opinionated stance here: `powermon` reads what your operating system already
exposes -- `ioreg` and `pmset` on macOS, sysfs on Linux, WMI on Windows. It only
needs `sudo` on desktop Macs, because that's what Apple's `powermetrics`
requires. If you skip it, the app still runs and tells you what to do.
