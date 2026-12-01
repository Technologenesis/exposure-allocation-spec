# Exposure allocation

A machine-checked specification, in Lean 4, of an exposure-allocation problem:
given a pool of capital, credit lines with hard spending limits, indivisible
assets of several types with fixed costs, and preferred ratios across credit
lines and across asset types, decide which assets to buy and which credit line
pays for each one.

Built as an **axon** project: the contract lives in `Spec/` as English-plus-Lean
doc comments (a structure whose laws are the clauses), the implementation in
`Impl*`, and the contract's instance, a proof per law, in `Proof*`. Axon renders
`spec.html` — the spec page with derived build and proof badges — from the Lean
sources; `AGENT.md` (vendored from axon) is the patterns document for agents
working in this layout. `Tests/` holds saved inputs for the page's **Try it**
drawer.

```
lake build              # verify; a sorry builds, and the page shows it as "proved with sorry"
axon .                  # serve the spec page interactively
axon render .           # render spec.html once
```

Depends on nothing but Lean itself.
