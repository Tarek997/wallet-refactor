# Issues / Anti-Patterns

- getPriority recreated every render → should be outside the component or memoized.

- any type used for blockchain → loses type safety.

- Undefined variable lhsPriority inside filter → bug, breaks filtering logic.

- Filter logic is inverted / confusing → balance.amount <= 0 allows zero balances instead of positive ones.

- Repeated calls to getPriority → inefficiency in both filter and sort; should compute once.

- prices included in useMemo dependency but unused → unnecessary recomputation.

- .sort() mutates original array → could cause side effects.

- formattedBalances is unused → dead code.

- Array index used as React key → can cause reconciliation issues.

- No check for missing token prices → could produce NaN.

- Inline functions inside JSX → can re-render unnecessarily.
