---
tags: [cs-learn, assessments]
date: 2026-12-09
status: parked
---

# CS Learn - Symbolic Expressions

Research for the M1 card "Real symbolic-math checking for math answers". Parked on 2026-12-09, before any code.

## The problem

Today a math answer is either a number with a tolerance (`numeric_tolerance`) or free text graded by the AI grader. There is no way to check that two written expressions mean the same thing.

Our courses rarely ask for a function of x. They ask for big-O bounds, sets, logic formulas, probabilities and counts. Generic algebra libraries, and random-point sampling, fit those poorly.

## Approach: one checker per answer kind

The question declares what kind of answer it expects. Each kind gets a small, exact checker. Anything that doesn't parse, or any prose definition, falls back to the AI grader. A typed checker is fairer than the AI grader: the same answer always gets the same result.

| Kind | Example | Check | Exact? |
|---|---|---|---|
| Asymptotics (big-O, Θ, recurrences) | `O(n² + n log n)` = `O(n²)`; `O(log₂ n)` = `O(log n)` | Reduce to a growth class (exponential base, polynomial degree, log power, factorial) and compare; for edge cases check that f/g tends to a nonzero constant | Yes, for the usual forms |
| Multi-variable asymptotics | `O(V + E)`, `O(E log V)` | Same, per variable; never drop one variable against another | Yes |
| Finite sets, tuples, intervals | `{3, 1, 2}` = `{1, 2, 3}`; `[0, 1)` | Order-insensitive normal form | Yes |
| Set algebra | `(A ∪ B)ᶜ` = `Aᶜ ∩ Bᶜ` | Compare the Venn regions covered (2ⁿ regions for n named sets) | Yes |
| Propositional logic | `¬(p ∧ q)` = `¬p ∨ ¬q` | Truth table | Yes |
| Set-builder over integers | `{x ∈ ℤ : x even}` = `{2k : k ∈ ℤ}` | Membership for every integer in a bounded range (say −1000 to 1000) | Very strong, not a proof |
| Exact numbers (probability, counting) | `C(5,2)/2⁵` = `5/16` | Exact fraction arithmetic | Yes |
| Formulas (15-259 style) | `E[X] = np` = `pn` | Symbolic check, random-point sampling as backup | Strong |
| Definitions in prose | "strings with an even number of 1s" | AI grader | — |

## Decisions still open

- Big-O tightness: is `O(n³)` accepted for an `O(n²)` algorithm? It is a true upper bound. Usual choice: grade against the tight bound (Θ) and say so in the question. Make it an instructor setting.
- Answer form: "must be factored" or "simplified" needs a form check on top of equality.
- Input: MathLive gives students a proper math input box that produces LaTeX.

## Libraries (checked 2026-12-09)

The libraries end up as a parser only. The checkers are our own code.

| Library | License | State | Role |
|---|---|---|---|
| Cortex Compute Engine (`@cortex-js/compute-engine`) | MIT | 0.215.0, released 2026-12-08, ~353k/week | Pick: reads LaTeX such as `O(n \log n)` and `\{x \in \mathbb{Z} \mid ...\}` into a tree. Same author as MathLive. Which method does symbolic identity (`isEqual` vs. an identity check) still needs confirming in code. |
| KAS (`@khanacademy/kas`) | MIT | 3.1.1, Oct 2026; maintained inside Khan's Perseus code, old repo archived | Built for algebra in x. Not needed. |
| math-expressions (Doenet) | GPL-3.0 or Apache-2.0 | 3.0.0-alpha | Equality by sampling. Not needed. |
| mathjs | Apache-2.0 | 15.3, ~5.6M/week | Parsing and evaluation, weak algebra. Possible numeric backup. |
| nerdamer-prime | MIT | 1.5, Jul 2026 | Not a full algebra system. Skip. |
| Algebrite | MIT | Last release 2022 | Inactive. Skip. |
| SymPy / Maxima (STACK) | BSD / GPL | Python / Lisp | Strongest, but needs a separate service. Not for a first version. |

Known pitfalls, from STACK's documentation: decimals vs. exact values, equations (`y = 2x` vs. `2x - y = 0`), domain issues (`x/x` vs. `1`), slow factoring with huge exponents (needs a timeout), and answer form.

## Next step

Pull the pilot courses' quiz questions (MLiP, 15-259, 15-110, 02-180) read-only, and sort their answers into the kinds above to see which kinds matter most. Then build the checkers under `lib/quiz/`, with tests, once PRs #71 and #72 have merged.

## Sources

- [Compute Engine: symbolic computing](https://mathlive.io/compute-engine/guides/symbolic-computing/)
- [Compute Engine on npm](https://npmjs.com/package/@cortex-js/compute-engine)
- [KAS README](https://unpkg.com/@khanacademy/kas@2.1.0/README.md)
- [math-expressions on npm](https://www.npmjs.com/package/math-expressions)
- [STACK: equivalence answer tests](https://docs.stack-assessment.org/en/Authoring/Answer_Tests/Equivalence/)
- [nerdamer-prime README](https://app.unpkg.com/nerdamer-prime@1.5.0/files/README.md)
