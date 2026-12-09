# marcrepo_sample

Samples of code from my marcrepo library: "greyhound," a set of valuation-based Treasury market-making and removal models that run on BrokerTec. The C++ code implements a computation-graph framework in which theoretical prices ("theos"), trade signals, and risk protections are nodes in a directed acyclic graph. The Python code fits market-impact curves used by the models.

## Design

Each node computes a value from market data and its inputs, with memoized construction, cycle detection, topological ordering, and dirty-propagation, so values recompute only when an input changes. Node families include:

- **Theos** — theoretical prices: midpoints, weighted averages, price-to-fill, and fill-based averages; composite theos blend them (EMA/VWAP).
- **Trade signals** — signed-volume and related measures derived from the theo graph.
- **Protection adjusters** — guards that veto or adjust orders under bad conditions: low liquidity, fast markets, wide spreads, and toxic flow (bad markups).

The Python side (`python/`) is research code for fitting market-impact curves: non-negative least squares over sigmoid bases, with cross-validation and split-significance testing.

Dependencies: Google Test and Boost.

## A note on this sample

This is an excerpt from a larger personal library, published as a code sample. All of the code is my own work, and I retain full ownership of it. It depends on platform headers and libraries that are not included, so it does not build standalone; it is presented to show design and implementation rather than as a runnable project. The Google Test suite for the protection adjusters illustrates the intended usage.
