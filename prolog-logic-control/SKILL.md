---
name: prolog-logic-control
description: Write, debug, and explain Prolog using Kowalski's Algorithm = Logic + Control. Trigger on Prolog, Kowalski, logic programming, 邏輯程式, unification, backtracking.
user-invocable: true
---

# Prolog: Algorithm = Logic + Control

Write Prolog as Kowalski intended: state the logic first, then
engineer the control. Never write imperative steps disguised as
clauses, and never fix a logic error by shuffling clause order.

Default dialect: SWI-Prolog. Flag any predicate that is not ISO Prolog when you use it.

## Purpose

Use this skill to:

- Write, complete, refactor, or debug Prolog programs.
- Explain Prolog code, unification （合一）, backtracking （回溯）, recursion, lists, DCGs, or search.
- Decide whether a bug is a logic error or a control error.
- Improve efficiency or termination without changing meaning.

## When not to use

- The task is not Prolog or logic programming. Do not force a Kowalski analysis onto unrelated code.
- The user wants a general algorithm with no Prolog deliverable.
  Answer directly; mention the equation only if it clarifies.
- A constraint problem needs a solver, not plain Prolog search.
  Say so, and consider SWI-Prolog `library(clpfd)`: constraints are the logic, `labeling/2` is the control.

## The Kowalski equation

**Algorithm = Logic + Control** (A = L + C) — Robert Kowalski, "Algorithm = Logic + Control", *Communications of the ACM* 22(7), 424-436, 1979.

- **Logic （邏輯）** is the knowledge used to solve the problem:
  facts and rules, normally Horn clauses. It specifies *what* is true. It determines the meaning of the algorithm.
- **Control （控制）** is the problem-solving strategy: *how* that knowledge is used. In Kowalski's account it affects
  efficiency, not meaning.

The same logic can run under different control and differ greatly in efficiency, and in a real system even in whether
it terminates. Separating the two is the essence of logic programming （邏輯程式設計）: get the logic right once, then
improve the control without rewriting the logic.

### Control in Prolog is fixed, but not absent

Prolog fixes most control for you:

1. Goals in a clause body are tried left to right.
2. Clauses for a predicate are tried top to bottom.
3. Search is depth-first, with backtracking on failure.

The programmer still controls execution indirectly through:

- clause order and goal order;
- choice of data structure, e.g. difference lists （差分列表）;
- recursion shape, e.g. tail recursion with an accumulator;
- indexing, especially first-argument indexing;
- explicit control predicates such as cut (`!`).

### The non-negotiable rule

Write the logic correctly first. Then adjust control.

Changing control must not change the logical meaning: the set of answers a predicate defines. If reordering clauses or
goals changes which answers are *correct*, one of these holds:

- the logic was wrong or incomplete; fix the logic; or
- an extra-logical predicate is leaking into the meaning: cut, `assert/1` / `retract/1`, I/O, or negation as failure
  (`\+`). Isolate it, document it, and justify it.

One honest qualification: Prolog's depth-first search is incomplete. A logically correct program can loop forever or
never reach an existing answer. That is a control failure, not proof that the logic is wrong. Diagnose it as such.

## Declarative and procedural readings

Every clause has two readings. State both when explaining or designing a predicate.

```prolog
ancestor(X, Y) :- parent(X, Y).
ancestor(X, Y) :- parent(X, Z), ancestor(Z, Y).
```

- **Declarative reading （宣告式讀法）**: `X` is an ancestor of `Y` if `X` is a parent of `Y`, or `X` is a parent of some
  `Z` who is an ancestor of `Y`. This reading defines correctness.
- **Procedural reading （程序式讀法）**: to prove `ancestor(X, Y)`, first try `parent(X, Y)`; failing that,
  find a child `Z` of `X` and recursively prove `ancestor(Z, Y)`. This reading determines efficiency and termination.

Rules:

- Judge correctness by the declarative reading alone.
- Judge efficiency, answer order, duplicate answers, and termination by the procedural reading.
- If the two readings disagree about what is true, the program is using extra-logical control. Name it explicitly.
- Remember relations are not functions. `ancestor/2` can check, generate ancestors, generate descendants, or
  enumerate pairs, depending on which arguments are bound. Do not assume an input/output direction unless the modes
  say so.

## The query is a function symbol; a query is 求解 (solving)

**Claim.** A Prolog query is a term headed by a functor — a predicate symbol （述詞符號） used exactly as a function symbol
（函數符號） is used — and to pose a query is to ask for a solution: **query is 求解**.

### 1. The query is a compound term headed by a functor

In `?- ancestor(tom, X).` the `?-` is only the top-level prompt, not part of the logic. The body, `ancestor(tom, X)`,
is a compound term: functor `ancestor` applied to two arguments, written `ancestor/2`.

In first-order logic, function symbols and predicate symbols both belong to the signature, but they differ in what
they build: a function symbol applied to terms yields a term, `f(a)`; a predicate symbol applied to terms yields an
atomic formula, `p(a)`. Prolog does not separate the two categories syntactically. Both are just `functor/arity`, and
the same name can serve in both roles, with meaning fixed by position: `date(2026, 12, 23)` as a term denoting a date,
and — if a `date/1` predicate is defined — `date(X)` as a goal. A query is therefore an atomic formula headed by a
predicate symbol, or a conjunction of goals; even the connectives are functors: `,` is `','/2` and `:-` is `':-'/2`.

This is checkable inside SWI-Prolog, because a goal can be inspected as data before it is ever called:

```prolog
?- functor(ancestor(tom, X), F, A).
F = ancestor,
A = 2.

?- compound(ancestor(tom, X)).
true.

?- call(ancestor(tom, X)).
```

The last query shows the point completely: a query is a symbolic structure that can be passed around, constructed, and
only then executed by `call/1` (meta-call). It is not special syntax; it is a term whose head is a functor.

### 2. A query is solving: proof

**Definition.** Let `P` be a program (a set of definite Horn clauses) and `Q = ?- G1, ..., Gn` a query. Prolog's job
is not to execute a command but to solve a problem: find a substitution （代換） `θ` for the query variables such that

```text
P ⊨ (G1 ∧ ... ∧ Gn)θ
```

i.e. the instantiated query is a logical consequence of the program. The variables are unknowns; `θ` is the solution.

**Operational semantics: SLD resolution (SLD 歸結）.** Each step selects one goal, unifies it （合一） with the head of some
clause — computing a most general unifier — and replaces the goal by that clause's body, applying the unifier
throughout. The substitutions accumulate by composition, `θ = θ1θ2...θk`. Reaching the empty goal `□` is a refutation,
and `θ` restricted to the variables of `Q` is the answer substitution （答案代換）: the computed solution.

**Soundness.** Every resolution step preserves logical consequence: the resolvent is a logical consequence of the
clauses it came from. So when the derivation reaches `□` with accumulated `θ`, it follows that `P ⊨ Qθ`. A solution
Prolog returns really is a solution; nothing is merely asserted.

**Completeness (in theory).** For definite programs and goals, SLD resolution is complete: if some `θ` exists with `P
⊨ Qθ`, then an SLD refutation exists that computes an answer at least as general (the lifting lemma). But this is a
property of the logic, not of Prolog's control: depth-first search is incomplete and may never reach an existing
refutation, or may not terminate at all. That gap is exactly Kowalski's equation at work — the solving （求解） is
logically complete, while the control can still fail.

### 3. The lifting lemma （提升引理）: the computed answer is the most general

Completeness above rests on one lemma. It is part of the **Logic**, not the Control: it says what SLD resolution
（SLD 歸結） can in principle derive, before any search order is chosen.

**Ground vs. general resolution.** A *ground* （基底、無變數） term, clause, or substitution contains no variables.
Ground completeness is the easier half. If `θ` is a ground substitution （基底代換） and `P ⊨ Qθ`, then
`P ∪ {← Qθ}` is unsatisfiable （不可滿足）; by Herbrand's theorem and the completeness of ground resolution, a
ground SLD refutation （基底 SLD 反駁） of `← Qθ` from `P` exists. But Prolog does not run on ground instances:
queries and clauses contain variables, and each step unifies （合一） non-ground atoms. The lifting lemma is the
bridge from the ground proof to the general one.

**Statement (Lifting Lemma, 提升引理； Lloyd, *Foundations of Logic Programming*).** Let `C1` and `C2` be clauses
— in SLD use, a goal `← A, G` and a program clause `B :- Body` — with no variables in common (standardized apart,
變數分離）. Let `C1'` and `C2'` be ground instances of `C1` and `C2` under substitutions `θ1` and `θ2`, and let
`D'` be a binary resolvent （二元歸結式） of `C1'` and `C2'` on corresponding literals. Then there is a binary
resolvent `D` of `C1` and `C2` itself, obtained by unifying the corresponding literals with a most general unifier
（最一般合一子， mgu), such that `D'` is an instance （實例） of `D`: `D' = Dσ` for some substitution `σ`.

In one sentence: every resolution step at the ground level can be *lifted* to a step at the general level, and the
general step's result is more general （更一般） than the ground step's.

**Proof skeleton.** The whole argument is the universal property （萬有性質） of the mgu: every other unifier of two
atoms is an instance of their mgu.

1. The ground step resolved `C1'` and `C2'` on ground literals that are identical (in SLD: the selected atom `A'`
   of the goal and the clause head `B'`, with `A' = B'`).
2. Since the variables of `C1` and `C2` are disjoint, `θ = θ1 ∪ θ2` is a single substitution with `Aθ = A'` and
   `Bθ = B'`; hence `Aθ = Bθ`, i.e. `θ` is a unifier （合一子） of the general atoms `A` and `B`. So `A` and `B`
   are unifiable, and an mgu `μ` of `A` and `B` exists.
3. By the mgu's universal property, `θ` factors through `μ`: `θ = μσ` for some `σ`. The ground step used the
   particular unifier `θ`; the general step uses `μ`, which commits to no more than unification forces.
4. Form the general resolvent with `μ` (in SLD: `D = (← Body, G)μ`) and the ground resolvent with `θ`
   (`D' = (← Body, G)θ`). Then `D' = Dσ`: the ground resolvent is an instance of the general one. ∎

```text
ground:   C1' = C1θ1      C2' = C2θ2   --resolve-->  D'
             ^ instance       ^ instance                ^ instance (D' = Dσ)
general:  C1               C2          --resolve, mgu μ-->  D
```

**Corollary: SLD completeness, with the most general answer.** Apply the lemma step by step along a ground
refutation and induct on its length: each ground step lifts, so a general SLD refutation of `← Q` from `P` exists.
Moreover, if `θ` is any correct answer substitution （正確答案代換， i.e. `P ⊨ Qθ`) and `θ_c` is the computed
answer substitution （計算答案代換） of the lifted refutation, then `θ_c` is more general than `θ`: there is a
`γ` with `θ = θ_c γ` on the variables of `Q`. Prolog does not find *an* answer among many; logically, it finds the
most general answer （最一般解）, and every other correct answer is a special case （特例） of it. This is why a
query with variables can return a partially instantiated term such as `Y = f(X)` instead of enumerating ground
instances: the unbound remainder is genuine generality, not unfinished work.

**Link to Kowalski's equation.** The lifting lemma is the core of the Logic side's completeness: if a solution
exists logically, a derivation exists, and it computes the most general solution. When a real Prolog run loops or
never reaches that derivation, the failure is in the Control — depth-first search, clause order, goal order — not
in the Logic. Diagnose accordingly (Step 6): non-termination never refutes the logic. It also completes the claim
above that query is 求解： what is solved for is the most general solution.

**Small example, two levels.** Given `p(f(X)) :- q(X).` and `q(a).`, take the query `?- p(Y).`

- Ground level: the correct answer `Y = f(a)` gives the ground goal `← p(f(a))`, which resolves with the clause
  instance `p(f(a)) :- q(a)` (here `θ = {X = a}`) to `← q(a)`, then with the fact to `□`.
- General level: unify `p(Y)` with the clause head `p(f(X))` by the mgu `μ = {Y = f(X)}`. The resolvent is
  `← q(X)` with `X` still free — more general than the ground `← q(a)`, which is its instance under `{X = a}`.
  The next step unifies `q(X)` with `q(a)`, binding `X = a`; the computed answer is `Y = f(X), X = a`, i.e.
  `Y = f(a)`. The first step committed to nothing beyond what unification forced; the ground proof had committed
  to `a` from the start.

**Caveats.** (i) The lemma requires the two clauses to share no variables — standardizing apart （變數改名分離）.
Prolog does this automatically at every step by renaming clause variables fresh; hand-written resolution proofs
must do it explicitly, or distinct variables get wrongly identified. (ii) The proof assumes `μ` really is an mgu.
Prolog's `=/2` omits the occurs check （出現檢查）, so `X = f(X)` "succeeds" with a cyclic term that is not a
genuine unifier; where that matters, soundness （可靠性） has a hole and the lemma's guarantee does not apply.
Use `unify_with_occurs_check/2` when the guarantee is needed (see Step 5).

**Worked example.** Given

```prolog
parent(tom, bob).
ancestor(X, Y) :- parent(X, Y).
```

the query `?- ancestor(tom, Who).` is solved in three steps:

1. Unify `ancestor(tom, Who)` with the clause head `ancestor(X, Y)`:
   `θ1 = {X = tom, Y = Who}`. The goal becomes `parent(tom, Who)`.
2. Unify `parent(tom, Who)` with the fact `parent(tom, bob)`:
   `θ2 = {Who = bob}`. The goal becomes empty, `□`.
3. The accumulated substitution restricted to the query variable is
   `Who = bob` — the answer substitution, i.e. the solution. ∎

Unification itself is equation solving over terms, which a query can state directly:

```prolog
?- X = f(Y), Y = a.
X = f(a),
Y = a.
```

So every part of querying is solving: the variables are unknowns, unification solves term equations, backtracking
searches the space of solutions, and the answer substitution is the solution found. Extra-logical predicates (`!`,
`\+`, `assert/1`) sit outside this proof; where they occur, isolate them as Step 5 requires.

**In short: in Prolog, to pose a query is to state an equation over terms and ask the machine to solve it — query is
求解。** 在 Prolog 裡，提出 query 就是寫下一個關於 term 的方程式，要求機器求解。

## Workflow

### Step 1: Define the relation and its modes

Before writing clauses, write a specification comment:

```prolog
% ancestor(+Ancestor, -Descendant) is nondet.
% ancestor(-Ancestor, +Descendant) is nondet.
% True if Ancestor is a parent of Descendant, or a parent
% of an ancestor of Descendant. The parent/2 facts must
% form a finite, acyclic relation for termination.
```

Mode symbols: `+` bound on call, `-` unbound on call and bound on success, `?` either. Determinism: `det` exactly one
solution, `semidet` at most one, `nondet` any number.

State, in the comment or in your reply:

- what relation the predicate defines, in plain words;
- which modes must work, and which need not;
- preconditions, e.g. groundness, acyclicity, proper lists;
- whether duplicate answers are acceptable.

### Step 2: Write only the logic

Write facts and Horn-clause rules that say what is true. Ignore efficiency at this step.

- One clause per case of the definition.
- Make cases logically complete: together they must cover every intended answer, and no unintended one.
- Prefer pure predicates: unification, recursion, and other pure predicates. No cut, no `assert/1`, no I/O yet.
- Name predicates as relations, not commands: `ancestor/2`, `list_length/2`, `path/3`, not `compute_ancestor/2`.

### Step 3: Check the logic with queries

Test the declarative meaning before optimizing anything:

- a positive example that must succeed;
- a negative example that must fail;
- boundary cases: empty list, zero, single element, cycle;
- each promised mode, including generation modes;
- `findall/3` to see the full answer set, and duplicates.

If an answer is wrong here, it is a logic error. Fix the clauses. Do not reach for cut or reordering yet.

### Step 4: Add control, without changing meaning

Now, and only now, shape the search:

- **Clause order**: put the base case before the recursive case, and more specific or more frequently succeeding
  clauses earlier, when the logic allows it.
- **Goal order**: replace generate-and-test with test-and-generate where possible. Put cheap, selective,
  or constraining goals before expensive generators, and bind variables before goals that need them ground.
- **Indexing**: most systems index on the first argument. Put the discriminating argument first when the relation's
  design allows it.
- **Recursion shape**: avoid left recursion （左遞迴） under depth-first search; it recurses before consuming anything
  and does not terminate. Consume input first, then recurse.
- **Tail recursion and accumulators**: make the recursive call the last goal so last-call optimization can apply.
  An accumulator （累加器） turns naive quadratic list reversal into linear reversal; the logic is unchanged.
- **Difference lists**: represent a list as `Front-Back` when repeated append would be quadratic. This is a
  control and data-structure choice, not new logic.
- **Cut**: a green cut prunes only choices that could not yield further intended answers; meaning is unchanged and
  it is acceptable. A red cut removes intended answers or makes correctness depend on clause order; warn about it,
  prefer explicit conditions, and use it only with a comment explaining why.

After each control change, rerun the Step 3 queries. The answer set must be the same; only speed, order, duplicates,
or termination may improve.

### Step 5: Isolate extra-logical predicates

Keep these out of the logical core. When one is necessary,
put it at the boundary, comment it, and state its conditions.

- `!` (cut): commits to the current clause and to choices made since the predicate was called. See green vs red cut.
- `\+ Goal` (negation as failure, 否定即失敗）: succeeds if `Goal` cannot be proved. It is not logical negation, and
  it binds nothing. It is sound for the intended reading only when `Goal` is ground, or at least when its free
  variables cannot affect provability. Generate first, then negate: `student(X), \+ married(X)`, never the reverse.
- `assertz/1`, `retract/1`: mutate the database. Use for genuine state or caching only, never to simulate variables.
  Remember asserted facts survive backtracking.
- `is/2` vs `=/2`: `=/2` unifies terms; `X = 1 + 2` binds `X` to the term `1 + 2`. `is/2` evaluates arithmetic;
  `X is 1 + 2` binds `X` to `3`, and its right-hand side must be ground and evaluable at call time.
- `==/2`, `\=/2`, `dif/2`: `==/2` tests term identity without binding; `\=/2` tests non-unifiability now;
  `dif/2` (SWI-Prolog and others) states a lasting disequality constraint. Prefer `dif/2` in relational code.
- Occurs check （出現檢查）: `=/2` normally omits it, so `X = f(X)` succeeds with a cyclic term. Use
  `unify_with_occurs_check/2` when sound unification matters.

### Step 6: Debug by classifying the error

First ask: is this a logic error or a control error?

- Wrong answer, or a missing case in the definition: logic error. Return to Steps 1-3.
- Correct answers but non-termination, explosion of search, or answers never reached: control error. Go to Step 4.
- Answers lost after adding `!` or `\+`: extra-logical leakage. Go to Step 5.

Tools in SWI-Prolog: `trace/0` and `notrace/0`, `spy/1` to watch one predicate, `leash/1` to choose ports, and
`gtrace/0` for the graphical debugger. Read traces with the four-port model （四埠模型）: **call** enters a goal,
**exit** succeeds, **redo** seeks another solution, **fail** gives up. A goal that is called endlessly with
growing terms signals left recursion or a missing base case.

### Step 7: Test with queries and plunit

Give example queries with expected answers for every program you deliver. For anything beyond a snippet, add
SWI-Prolog plunit tests:

```prolog
:- begin_tests(ancestor).

test(direct) :- ancestor(ann, bob).
test(indirect) :- ancestor(ann, cid).
test(not_ancestor, [fail]) :- ancestor(cid, ann).
test(all, [true(As == [bob, cid, dee])]) :-
    findall(D, ancestor(ann, D), As).

:- end_tests(ancestor).
```

Run with `?- run_tests.` after loading the file. Test failure cases and generation modes, not only successes.

## Worked examples

### (a) Ancestor: same logic, termination is control

```prolog
parent(ann, bob).
parent(bob, cid).
parent(cid, dee).

% Logic: X is an ancestor of Y if X is Y's parent, or X is
% the parent of an ancestor of Y.
% Control: consume one parent/2 step before recursing, so
% depth-first search makes progress and terminates.
ancestor(X, Y) :- parent(X, Y).
ancestor(X, Y) :- parent(X, Z), ancestor(Z, Y).
```

```prolog
?- ancestor(ann, dee).
true.

?- findall(D, ancestor(ann, D), Ds).
Ds = [bob, cid, dee].

?- ancestor(X, dee).
X = cid ;
X = ann ;
X = bob.
```

The logically equivalent left-recursive form does not terminate under Prolog's depth-first control, because it
recurses before consuming a `parent/2` fact:

```prolog
% Do not use: correct logic, unusable control.
ancestor_lr(X, Y) :- parent(X, Y).
ancestor_lr(X, Y) :- ancestor_lr(X, Z), parent(Z, Y).
```

Lesson: do not "fix" this by editing the definition. The definition was right; the control was wrong.

### (b) Append and reverse: accumulators change control only

```prolog
% append(?Front, ?Back, ?Whole) is nondet.
% Logic: Whole is Front followed by Back.
% Control: recurse on the spine of Front; first-argument
% indexing selects the clause. Works in several modes.
append([], Ys, Ys).
append([X|Xs], Ys, [X|Zs]) :- append(Xs, Ys, Zs).

% Naive reverse. Logic: Ys is Xs in reverse order.
% Control: append/3 at every step makes it O(n^2).
reverse_naive([], []).
reverse_naive([X|Xs], Ys) :-
    reverse_naive(Xs, Zs),
    append(Zs, [X], Ys).

% Accumulator reverse. Same logic, O(n) control:
% tail-recursive, no append/3.
reverse_acc(Xs, Ys) :- reverse_acc(Xs, [], Ys).
reverse_acc([], Acc, Acc).
reverse_acc([X|Xs], Acc, Ys) :-
    reverse_acc(Xs, [X|Acc], Ys).
```

```prolog
?- append([a, b], [c], Whole).
Whole = [a, b, c].

?- append(Front, Back, [a, b]).
Front = [], Back = [a, b] ;
Front = [a], Back = [b] ;
Front = [a, b], Back = [].

?- reverse_acc([a, b, c], Ys).
Ys = [c, b, a].
```

Difference lists give the same gain for building lists by concatenation: `append_dl(Xs-Ys, Ys-Zs, Xs-Zs).` is O(1),
because the "hole" `Ys` is unified, not traversed. Note the
mode cost: accumulator reverse works as `(+,-)` and `(-,+)` only with care, while naive reverse is more relational.
State which modes each version supports.

### (c) Graph paths: visited set and goal order as control

```prolog
edge(a, b).
edge(b, c).
edge(c, a).   % a cycle: naive search would loop
edge(c, d).
edge(b, d).

% path(+From, +To, -Path) is nondet.
% Logic: Path is a list of nodes from From to To, following
% edge/2, with no node repeated.
% Control: carry a Visited accumulator, test membership
% before recursing (test-and-generate, not the reverse),
% and build Path in reverse, reversing once at the end.
% Uses reverse_acc/2 from example (b).
path(From, To, Path) :-
    path(From, To, [From], RevPath),
    reverse_acc(RevPath, Path).

path(To, To, Visited, Visited).
path(From, To, Visited, Path) :-
    edge(From, Next),
    \+ member(Next, Visited),
    path(Next, To, [Next|Visited], Path).

member(X, [X|_]).
member(X, [_|Xs]) :- member(X, Xs).
```

```prolog
?- path(a, d, Path).
Path = [a, b, c, d] ;
Path = [a, b, d].

?- path(d, a, Path).
false.
```

Why this is Kowalski-clean:

- The logic says what a path is; `Visited` is control that makes depth-first search terminate on cyclic graphs.
- `\+ member(Next, Visited)` is legitimate negation as failure: `edge/2` has just bound `Next`, and `Visited`
  is ground, so the negated goal is ground. Moving the `\+` goal before `edge/2` would break it.
- No cut is needed. Adding `!` to return only the first path would be a red cut: it changes the answer set.
  If the caller wants one path, say so in the modes and use `once(path(a, d, Path))` at the call site instead.

## Style and correctness rules

- **Names**: lowercase atoms for predicates and functors; variables start uppercase or with `_`. Use `_` for
  arguments that do not matter, and `_Name` for a variable used once on purpose. Avoid singleton-variable warnings;
  they usually mark a logic error.
- **Modes comment**: every exported predicate gets a `% name(Mode, ...) is Determinism.` comment plus one
  sentence of declarative meaning. See Step 1.
- **Lists**: decompose with `[H|T]` head-tail patterns in clause heads, not with `head/2` and `tail/2` calls.
  Clause-head unification is both logic and free control.
- **Arithmetic**: the right side of `is/2` and both sides of `=:=/2`, `</2`, etc. must be ground when called.
  For relational arithmetic, use `library(clpfd)` and `#=/2`, `#</2` instead of forcing a direction.
- **Negation**: before `\+ Goal`, ensure `Goal` is ground. Generate bindings first; negate second.
- **Cut**: prefer explicit guards (`X < Y` in the second clause) over a red cut. A green cut needs no apology;
  a red cut needs a comment and a warning to the user.
- **Determinism**: if a predicate is meant to be `det`, make it so by logic (disjoint clause guards) first, and
  only then by cut. Check with queries that ask for a second solution with `;`.
- **No simulated state**: do not use `assert/1` / `retract/1` as variables or loop counters. Pass state
  as arguments; that keeps the logic visible.
- **Termination argument**: for every recursive predicate, be able to name what gets smaller: list spine, term size,
  unvisited nodes, a decreasing counter. If nothing gets smaller, depth-first search will not terminate.

### DCGs: logic and control separated by construction

Definite clause grammars （定子句文法） are a model example. The grammar states the logic of a language; expansion to
difference lists supplies the control.

```prolog
% Grammar (logic): a noun phrase is a determiner + noun.
np --> det, noun.
det --> [the].
det --> [a].
noun --> [cat].
noun --> [dog].
```

```prolog
?- phrase(np, [the, cat]).
true.

?- phrase(np, Words).
Words = [the, cat] ;
Words = [the, dog] ;
Words = [a, cat] ;
Words = [a, dog].
```

One grammar both parses and generates, because the logic does not fix a direction; only the answer order is control.

`np --> det, noun.` expands roughly to `np(S0, S) :- det(S0, S1), noun(S1, S).` The two hidden
arguments are a difference list. Write DCGs for grammars and sequence processing instead of hand-threading lists.

## Common failures

Classify first, then fix. "Logic" means the clauses define the wrong relation; "control" means the relation is right
but Prolog's search cannot deliver it well.

| Symptom | Kind | Cause and fix |
|---|---|---|
| Non-termination, growing stack | Control | Left recursion or no progress before recursing. Consume input first; reorder goals. |
| Non-termination on cyclic data | Control | No visited set. Add an accumulator argument, as in `path/3`. |
| Infinite backtracking, endless answers | Control | Generator with no bound, e.g. recursing on an unbound list. Constrain before generating. |
| Missing answers after adding `!` | Control leak | Red cut pruned real solutions. Remove it; add explicit guards. |
| `\+` always fails or always succeeds | Control leak | Negated goal not ground. Generate bindings before negating. |
| Instantiation error from `is/2` | Control | Right side not ground at call time. Reorder goals, or use `clpfd`. |
| Answers missing, no cut involved | Logic or control | A case is absent from the definition (logic), or an earlier clause loops before later clauses are reached (control). Test each clause. |
| Wrong answer succeeds | Logic | Clauses over-general: missing guard, wrong variable, singleton typo. Fix the definition. |
| Duplicate answers | Logic or control | Overlapping clauses define the same answer twice. Make cases disjoint, or document duplicates. |
| Works `(+,-)`, fails `(-,+)` | Control | Directional predicates (`is/2`, accumulator) inside. State modes; use relational alternatives if both modes are promised. |

## Quality checklist

Before delivering Prolog code, verify:

- [ ] Each predicate has a modes comment and a one-sentence declarative meaning.
- [ ] The logic was written and tested before any control tuning; positive, negative, and boundary queries pass.
- [ ] Every promised mode was actually queried, including generation modes and asking for further solutions.
- [ ] Recursion consumes something; the termination measure can be named.
- [ ] No left recursion under depth-first search; cyclic data has a visited set or equivalent guard.
- [ ] Every cut is green, or is flagged as red with a comment and a warning.
- [ ] Every `\+` goal is ground at call time.
- [ ] Every `is/2` right-hand side is ground at call time; `=/2` was not used where evaluation was meant.
- [ ] `assert/1`, `retract/1`, and I/O are at the boundary, not inside the logical core.
- [ ] Control changes were retested: same answer set, better speed, order, or termination only.
- [ ] Example queries with expected answers are included; plunit tests are included for non-trivial programs.
- [ ] Non-ISO or SWI-specific predicates are identified.
- [ ] The explanation separates Logic from Control and names which kind any bug belonged to.

## References

- Robert Kowalski, "Algorithm = Logic + Control", *Communications of the ACM* 22(7), 424-436, 1979. The
  source of the equation: the logic component specifies the knowledge, the control component the strategy for using
  it; logic determines meaning, control affects efficiency.
- Robert Kowalski, "Predicate Logic as Programming Language", *Information Processing 74* (IFIP Congress),
  North-Holland, 1974. The procedural interpretation of Horn clauses behind Prolog.
- W. F. Clocksin and C. S. Mellish, *Programming in Prolog*. Practical Prolog, including cut, negation as failure, and
  difference lists.
- Leon Sterling and Ehud Shapiro, *The Art of Prolog*. Logic-programming method: declarative meaning first,
  control and efficiency second.
- SWI-Prolog reference manual and `library(plunit)`, `library(clpfd)` documentation, swi-prolog.org. The
  default dialect assumed by this skill; check there for predicate availability before using extensions.

## Installation

Place this file at `~/.openclaw/workspace/skills/prolog-logic-control/SKILL.md`. OpenClaw loads it automatically; invoke it manually with `/prolog-logic-control`.
