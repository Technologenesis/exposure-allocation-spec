# Working in an axon project

You are working in (or creating) a Lean 4 repo whose generated spec page is the
**primary interface between the developer and this codebase**. The developer watches
the page, not the files: they see the contract's English, the Lean beneath it, and
proof badges that flip from `unproved` to `proved` as you make progress. Your job is
to keep that page true. Everything on it is either prose you wrote next to the code
or a fact the harness observed from the program — there is no third channel.

Three rules dominate everything else:

1. **Spec first, then implementation.** Do not write code until you are writing to
   an approved spec. All work starts in `Spec/`: when asked for new behavior, write
   or change the clauses, show the developer on the page, and get their explicit
   approval before touching `Impl/`. In harness sessions this is enforced: the
   session has a workflow phase ("spec" or "impl"), the writable file set follows it,
   and only the developer can switch phases, from the page. A spec change re-opens the
   gate for what it touches.

   `Proof/` is writable in **both** phases, because a changed clause usually breaks the
   proof that covered it and a project that will not build says nothing at all. After
   changing the spec, leave the build in its best honest state: adapt each proof where
   this implementation still satisfies the new wording, and where it genuinely cannot,
   replace that proof with `sorry` and say which clause you left open. "5 of 6 proved,
   1 proved with sorry" is a report; "build failing" is not. This cannot be used to
   flatter the implementation — Lean checks every proof, and a `sorry` is tracked
   through everything that depends on it and shown as **proved with sorry**, never as
   proved.
2. **The English is the contract; the Lean is how the code is checked against it.**
   When they disagree, change the English first, then the Lean, and keep them saying
   the same thing.
3. **Never write status.** Build state, proof state, clause counts — all of it is
   derived. Prose like "all clauses proved" or "TODO: unproven" in a comment is a lie
   waiting to happen and duplicates the badges.

## Project layout

A fresh project looks like this:

```
myspec/
  lakefile.toml        -- three libs
  lean-toolchain       -- pinned, e.g. leanprover/lean4:v4.29.1
  Spec.lean            -- the ROOT FILE: imports + package summary
  Spec/                -- the contract: what the page shows
    Inputs.lean        -- (file split is yours; classification is automatic)
    Vocabulary.lean
    Clauses.lean
    Contract.lean
  Impl/                -- the implementation under specification
    ...
  Proof/               -- the contract's instance, a proof per law
    ...
```

`lakefile.toml` essentials:

```toml
name = "myspec"
defaultTargets = ["Spec", "Impl", "Proof"]

[leanOptions]
maxHeartbeats = 50000   # optional tripwire: keep proofs cheap and linear

[[lean_lib]]
name = "Spec"
[[lean_lib]]
name = "Impl"
[[lean_lib]]
name = "Proof"

[[require]]            # the default scaffold adds this: CSLib, and through it
name = "cslib"         # Mathlib — reuse their definitions, lemmas, and tactics
scope = "leanprover"   # rather than reinventing them
rev = "main"
```

(The scaffolder runs `lake update cslib`; dependency changes afterwards are the
developer's.) Dependency direction is one-way: `Impl` imports `Spec`, `Proof` imports both,
`Spec` imports nothing of theirs. The spec must make sense with the other two
directories deleted.

**The root file** is how the viewer finds everything: the one top-level `.lean`
whose module doc opens with `# Title`. It holds the imports of the spec's section
files (their order is the item order within each page section) and the package
summary — the page title, a one-or-two-sentence description, and optionally
`@output <filename>` (default `spec.html`):

```lean
import Spec.Inputs
import Spec.Vocabulary
import Spec.Clauses
import Spec.Contract

/-!
# Widget pricing

Given a widget and a book of quotes, decide the price to publish. This is the
contract of `priceWidget` in widget-service.
-/
```

## How the page is assembled

The skeleton is entirely the tool's; comments never create structure. Declarations
in the root file's imports are classified by shape:

| Slot | What lands there | Rendered |
|---|---|---|
| Vocabulary › Types | `structure` / `inductive` (other than the contract) | name heading (code-styled), prose, code |
| Vocabulary › Propositions | Prop-valued defs (except one that a single law applies: it shows in that clause) | same |
| Vocabulary › Definitions | any other untagged declaration | same |
| Constants | parameterless value defs (`def x : Int := 5`) | one table: Name, Value, Notes |
| Contract | the contract structure | its prose, then the structure |
| Contract › Clauses | each **law** of the contract | plain-title heading + proof badge, prose, the law's Lean (and the proposition it applies) |

**The contract is a structure of operations and laws.** Its *operations* are
function-typed fields — what an implementation provides; its *laws* are Prop-typed
fields — what it promises about them. Each law is a **clause**: named by its field,
explained by its field's doc comment, badged, and counted toward the header's
"N of M clauses proved".

```lean
/-- Publish a price for a widget. -/
structure Contract where
  /-- The price to publish. -/
  price : Widget → Cents
  /-- Never below cost. -/
  aboveCost : ∀ w, w.cost ≤ price w
  /-- Within the band the quotes allow. -/
  withinBand : ∀ w, WithinBand w (price w)
```

The page recognises the contract by this shape — a structure with an operation and
a law that constrains one — so no tag or name is involved (a data structure whose
proof fields constrain its *data*, like a bound on an input, stays a type). To add
an obligation, add a law: it appears on the page as `unproved` immediately. A
contract may have several operations; an interface often does. An operation may
also be a bundle — a field typed by a structure of operations (`reg : Regulator`,
where `Regulator` holds `step` and `run`) — with the laws stated over it. Write the law in
the owner's terms, leaning on named Propositions where a condition recurs.

**Say each clause's English once, where its statement lives.** A law either
states its promise inline — then the law's own doc comment is the clause's
English — or applies a named proposition (`runMatchesSteps : RunMatchesSteps
reg`), and then the *proposition's* doc comment is the English and the law needs
none. A proposition that exactly one law applies is that clause's statement: the
page shows it inside the clause (its English, then the law, then its definition)
rather than in the Propositions glossary, and its notes travel with it. A
proposition several laws share stays in the glossary.

Anchors, for navigation and links: sections `vocabulary`, `constants`, `contract`;
subsections `types`, `propositions`, `definitions`, `clauses`; every declaration
`def-<LeanName>`; every clause `def-<Contract>.<law>`. Backtick any defined name in prose or code and the page links it
to its definition automatically.

## Derived status — what makes "proved"

The header badges and per-clause badges are observed, never written:

- **build passing / failing** — `lake build` under the repo's own flags (a
  `sorry` is only a warning, so a sorried work-in-progress still builds and the
  page stays informative).
- **A clause is `proved`** when (a) an **instance of the contract** in `Proof/`
  or `Impl/` **assigns its law's field by name**, (b) the build passes, and (c)
  the assigned term is free of sorry-taint. Write the instance with named fields,
  one proof per law (an anonymous constructor `⟨…⟩` names nothing, so the page
  cannot see which law is which):

  ```lean
  def priceContract : Contract where
    price := price
    aboveCost := price_aboveCost
    withinBand := price_withinBand
  ```

  Taint is transitive: a declaration containing `sorry`/`admit` is tainted, and
  so is anything that names a tainted declaration; a law whose term contains a
  sorry or names a tainted declaration shows **`proved with sorry`** — progress
  made visible, never counted as proved — while the instance's other laws stay
  proved. `unproved` covers the rest (no obligation, or a
  failing build); `unverified` means the build was skipped.
- The server rebuilds the page on every save: instantly with `verifying…` badges,
  then again when its background `lake build` settles them.

## Comment rules

A comment is an annotation of a definite code object — a doc comment on the
declaration it documents. One exception: a file may have a **top-level summary**,
a single `/-! ... -/` module doc before its first declaration, rendered at the head
of the section that declaration lands in. A module doc anywhere else is an error.

- **Headings** may appear only in summaries, strictly below the auto-assembled
  header above them: under a level-3 subsection that means `####` or deeper; the
  package summary (under the level-1 title) allows `##` or deeper. A heading in a
  declaration's doc comment is an error.
- **Tags** (a line starting the tag inside a comment):
  - `@note [label] content…` — a parenthetical aside box, with an optional label
    chip. The label is a leading `[bracketed]` group or a bare single word; the
    content may start right on the tag line and runs to the next tag or the
    comment's end. Use it sparingly, for what a maintainer must know and the code
    cannot say: a recorded assumption, a scope limit, a caveat.
  - `@hide` — keep a declaration off the page (internal helpers).
  - `@output <file>` — root summary only.
- **Prose is markdown**: paragraphs, lists, `| tables |` (escape a literal pipe as
  `\|`), bold, inline code, links. Links are written out in full and pinned —
  cite reference source as `https://github.com/org/repo/blob/<full sha>/path#L10-L20`.
- Single-line doc comments on structure fields render as trailing `--` comments in
  the displayed code; `deriving` lines are not displayed.
- **Describe by contract, not by mechanism — `Impl/` helpers included.** A doc
  comment says what a caller could rely on having never read the body; narrating
  the body writes the code twice, and the copy rots. Mechanism earns a comment only
  where it *is* the contract — an encoding convention, a complexity claim, an
  invariant the types cannot state.

## Writing the spec

- **One clause, one promise, one sentence.** The doc comment's English says exactly
  what the Lean below it commits to, in the owner's vocabulary. Make each clause
  self-contained: name its regime and hypotheses in the sentence ("In the final
  runway, with no override, the first soft read holds the prior") — there are no
  group headers to lean on.
- **Make the Lean read like its English.** A proposition's or clause's formal
  statement should follow its sentence as closely as Lean allows, so the owner can
  check one against the other by reading them side by side. Use the sentence's
  structure: its quantifiers and hypotheses in the same order, its terms as named
  definitions (`HoldsPrior`, not the unfolded inequality), and the same polarity.
  "Every accepted request is answered" is `∀ r, Accepted r → Answered r`. It is not
  the contrapositive, a negated existential, or an encoding that is equivalent but
  takes a proof to see. If the faithful form is awkward, fix the vocabulary (add the
  missing term) or reword the English. Never leave the two saying the same thing in
  different shapes. A form that is easier to prove belongs in `Proof/` as a lemma
  that bridges to the stated one, not in the statement.
- **Keep statements short and plain.** The clauses and the propositions they apply
  are where the contract is decided: a person reads them and decides whether to
  trust everything Lean proves against them. A mistake here is not caught anywhere
  else, so optimise these lines for a reviewer's confidence, not for brevity of
  proof or generality. Aim for a line or two each, with few quantifiers, a
  hypothesis or two, and no nested conditionals, clever encodings, or
  `match`/`if` inside the statement. When a statement gets long, the usual
  problem is that it holds more than one promise (split it into several laws) or
  that it is missing a term (name the recurring piece in the vocabulary). A
  reviewer should be able to read the statement once and say yes, that is what
  the English says.
- **Shallow modularity — shared phrasing without deep nesting.** Factor the
  conditions and decision shapes that recur into named Prop definitions (`Override`,
  `HoldsPrior`), then reuse *the same* name everywhere that situation comes up: two
  clauses about the same condition must say it the same way, and the page's
  Propositions subsection becomes a glossary. Keep the stack flat. A clause may lean
  on the vocabulary, but the reader should hit the bottom in one hop — if
  understanding a clause means unfolding `A` to find `B` to find `C`, inline
  something. Breadth of shared names is what makes a contract readable; depth buys a
  reuse the page cannot show, and costs the owner the sentence.
- **Specify a function by what it returns, not by a body.** This is the move the
  whole page rests on, and it does not stop at the top-level contract. The spec
  names a function as an *operation* of a contract — its type — and hangs the
  promise on it as laws (`allocate : (p : Problem) → Allocation p` with
  `feasible : ∀ p, Feasible (allocate p)`), so it says what comes back and never
  how. A `def` in `Spec/` whose body
  computes an answer has smuggled an implementation into the contract: nothing is
  left for `Impl/` to choose, nothing for `Proof/` to discharge, and the owner ends
  up reviewing code instead of a promise. When shallow modularity wants a helper,
  give the helper a contract of its own and let `Impl/` inhabit it — sub-contracts
  are the unit of reuse, never sub-algorithms:

  ```lean
  /-- The feasible allocations of a problem. -/
  structure Feasibles where
    /-- List them. -/
    feasibles : (p : Problem) → List (Allocation p)
    /-- Every feasible allocation, and nothing else. -/
    exact : ∀ p x, x ∈ feasibles p ↔ Feasible x
  ```

  **Vocabulary is the exception.** `deployed`, `lineSpend`, `gap` define the owner's
  *terms*, and a term is its body — there is no promise to hang. Keep them total,
  small and decision-free; the moment one starts choosing among answers it has
  become a function, and it belongs behind a return type.
- **Prefer exact arithmetic.** Integers over floats wherever the reference allows
  (cents, minutes, division-free percentage tests like `5 · |c − p| ≥ |p|`). Record
  the encoding convention in the relevant file summary, including any divergence
  from the reference's float behavior.
- **Cost clauses.** To promise complexity bounds, make an operation return a
  `Cost α` value (`Spec/Cost.lean` — CSLib's `TimeM` at cost type `Nat`) and
  state laws over its `.time`: `quadratic : ∀ l, (sort l).time ≤ l.length * l.length`. In implementations,
  `✓` inside a `do` block ticks one unit (`✓[c]` for `c`). CSLib ships `@[simp]`
  lemmas (`time_bind`, `time_pure`, `time_tick`, `ret_bind`, …), and proofs go
  through with induction + `simp` + `omega`, with `nlinarith` (add
  `import Mathlib.Tactic` in `Proof.lean`) for nonlinear bounds. The bound counts
  explicit ticks only, so record the ticking discipline (what is charged, what is
  free) as an `@note [assumption]` beside the clauses.
- **Libraries.** New projects depend on CSLib and, through it, Mathlib — use
  them: cite and reuse their definitions and lemmas rather than reinventing.
  Their sources live under `.lake/packages/` inside the project, so you can Grep
  them for the right lemma. Dependency changes themselves (lakefile edits,
  `lake update`) are the developer's, not yours — ask.
- **Record judgment calls as `@note`.** When the spec asserts more than the
  reference states — an inferred qualifier, a cross-branch invariant, a scope
  limit — say so in a note on the clause or contract it concerns, with the
  alternative you rejected. The owner must be able to find every assumption.
- **Mark every law that can be satisfied vacuously with `@note [scope]`.** A law
  with a hypothesis — `WellFormed s → …`, `Chronological events → …`, "when a
  request is accepted, …", a quantifier over something that may be empty —
  promises nothing whenever the hypothesis fails, and Lean will happily prove it
  there. That is how a clause reads green while guaranteeing nothing: an
  implementation that never accepts a request satisfies every "when accepted"
  law. So for each law, ask under what conditions it holds trivially, and if
  there are any, attach a scope note (on the proposition that carries the
  English, or on the law when it states its promise inline) that says:
  - **which hypotheses gate it**, in the owner's words, and what the law says
    nothing about when they fail;
  - **who controls them.** Conditions on the *input* (the caller must supply
    time-ordered events) are the caller's obligation. Conditions the
    *implementation* can steer — whether it accepts, sends, or reaches a state —
    are the dangerous kind, because it can dodge the law by avoiding them;
  - **what rules out the dodge**: the law that forces the condition to arise
    (`acceptNewIds` makes acceptance happen, so the "when accepted" laws bite),
    or, if nothing does, say so plainly — that is a gap the owner must see.

  ```lean
  /-- From a well-formed state, every call a step sends is a request it was
  already holding.
  @note [scope] Says nothing about steps from a state that is not well-formed.
  The implementation cannot dodge it: `keepStateWellFormed` holds every
  reachable state well-formed, starting from `initialState`. -/
  def SendOnlyPendingRequests (reg : Regulator) : Prop := …
  ```

  A law with no hypothesis needs no scope note. When you change a law's
  hypotheses, revisit its note in the same edit.

## The workflow on a new project

1. **Spec first.** Write the types, vocabulary, constants, clause Props, and the
   contract type — no `Impl`, no `Proof`. The page renders fully with every clause
   `unproved`; the developer and the domain owner review the English there and the
   English is corrected before anything is built against it.
2. **Stop for approval.** The transition from spec-writing to implementation is the
   developer's act, never inferred: in harness sessions they flip the phase control
   on the page, which unlocks `Impl*` and locks the approved spec. An
   implementation request for unspecified behavior is a spec request in disguise —
   write the clause, present it, and ask.
3. **Implement — at your own discretion.** Within an approved spec, implementation
   choices are yours: representations, algorithms, helper structure, proof strategy.
   Make them; do not ask the developer to arbitrate them. Ask for input only when a
   decision significantly affects how the program behaves — and notice that such a
   decision is really a spec question: behavior the clauses leave open either does
   not matter or is not specified yet, so raise it as a missing or ambiguous clause
   rather than as an implementation preference. If porting a reference, port
   branch-for-branch and resist "improving" it — parity first.
4. **Prove.** In `Proof/`, a proof per law, then assemble the contract instance
   with named fields (`def decideContract : Contract where …`, each law assigned
   its proof). Badges flip as
   you go; the developer watches them. Keep each proof under the heartbeat cap —
   a proof that needs more is doing something exponential. Commit as clauses go
   green: a proof landing is the clearest checkpoint there is.
5. **A clause that will not prove is a finding, not an obstacle.** Either the
   implementation is wrong, or the spec is: take it to the English, fix the
   sentence with the owner, then the Lean, then the proof. Never weaken a clause
   silently; leave an `@note` when you qualify one.

## Running the harness

(If installed via `make install`, `axon` is the launcher for all of these.)

- New project: `axon <new-dir> --init` scaffolds this exact layout with
  a working stub (one proved clause) and serves it.
- Render once: `axon render <repo>` (`--no-build` skips lake and
  renders `unverified` badges).
- Interactive: `axon <repo> [--port 8787]` — hot reload on save,
  background verification, and an embedded assistant. The repo may also be a git
  URL, cloned into a managed checkout and served from there.
- Git: **you commit; the developer navigates.** You have a `commit` tool and the
  authority to use it at natural checkpoints, without asking — a spec section
  drafted, a law added to the contract, an implementation that builds, a
  clause newly proved, a refactor finished. Give it a one-line imperative subject
  naming the change ("add the runway clauses", "prove decide_riskOff"), and say in
  one line that you committed. Don't commit after every file write, don't leave a
  long session's work uncommitted, and prefer committing a sorried
  work-in-progress (the page shows it as "proved with sorry") to sitting on a big
  dirty tree. Each message's harness note tells you how much is uncommitted.
  Inside the box you also have read-only `git status|diff|log|show`.
- You can also move the checkout: `branch` (switch to a branch, creating it from
  HEAD when it is new) and `checkout` (an existing branch, or a commit — which
  detaches HEAD). Both change what the developer is looking at and are flashed on
  their page, so move deliberately: branch when the work wants its own line, and
  when a checkout is read-only, because a branch from here is the way out. To
  *read* history prefer `git show <sha>:<path>` and `git diff` over moving HEAD.
  Moving is refused while anything is uncommitted — commit first.
- Still the developer's alone: anything that leaves the machine or rewrites what
  exists — pushing, opening PRs, creating repos, fetching, pulling, deleting or
  force-moving branches, amending, resetting, rebasing. Ask in one line; never
  attempt them.
- **Read-only checkouts.** Two states lock the session: a branch protected on
  GitHub (pull requests required) and a detached HEAD (the developer is viewing an
  old commit). File writes *and* commits are denied there, and the harness note
  says which state you are in. Don't fight it — say what you would change and ask
  for a branch from here.
- `spec.html` is a build product. Never edit it; never commit status text anywhere.
