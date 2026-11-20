# Clean Code principles: research for SIMRS lint and review

_Research note for evaluating `CODING_STANDARDS.md`; recommendations below are not adopted standards._

---

## 📋 Scope and conclusion

`CODING_STANDARDS.md` names eight principles: KISS, readability, SRP, DRY, small functions, minimal side effects, YAGNI, and consistency.[^1] These are engineering goals, not eight equally automatable ESLint checks. Google’s review guidance prioritizes understandable, maintainable changes and a consistent review standard; it cautions against treating personal preference as correctness.[^2][^3]

**Recommendation:** use native lint rules for objective syntax and size limits; use a few narrowly scoped local rules only where repeated, concrete policy violations justify their maintenance; review semantic cohesion, business-rule duplication, side-effect placement, and speculative complexity. These are proposals for discussion, not decisions.[^2][^3]

| Principle | SIMRS application | Best enforcement |
| --- | --- | --- |
| KISS | Prefer straightforward loan/report flows over speculative branches and wrappers | Review; lint only objective syntax |
| Readability | Names and control flow should reveal the domain operation | Review; naming rule only for stable conventions |
| SRP | Separate independently changing business, persistence, and presentation concerns | Review; file/function size is a warning signal, not proof |
| DRY | Share one authoritative business rule, not merely similar syntax | Review, targeted extraction |
| Small functions | Break a long operation at meaningful responsibilities | Native line limit as guardrail; review semantics |
| Minimal side effects | Keep render/reducers pure; place I/O at explicit boundaries | Framework rules, native lint, review |
| YAGNI | Avoid unrequested fallback and backward-compatibility paths | Review against requirements |
| Consistency | Follow one agreed convention across backend and frontend | Config and review; consistency need not mean identical framework patterns |

## 🔍 Principle-by-principle findings

### KISS and readability

Google’s review guidance asks whether code can be understood quickly, whether complexity can be reduced, and whether naming and comments help a maintainer. It treats readability as a concrete maintenance concern, not a demand for the shortest expression.[^2] For SIMRS, a handler calling a concrete feature operation is easier to review than a generic framework introduced for one endpoint. Prefer explicit names such as `approveLoan` over opaque abbreviations. Google permits comments that explain why; the proposed SIMRS comment ban is stricter. Record rationale that names and structure cannot convey in the relevant design documentation.

**Lint boundary:** nested ternary bans or objective naming conventions can remove recurring friction, but ESLint cannot decide which domain abstraction is simpler or whether a name explains intent. Use review for that judgment.[^2][^4]

### SRP: semantic cohesion, not one public function per file

Robert C. Martin defines SRP around one reason to change: gather things that change for the same reasons and separate things that change for different reasons.[^5] The local preference to place each function in a separate file can help when functions are independent, but is not a universal definition of SRP. A feature module may coherently expose one public operation while retaining private helpers; conversely, several public functions in one feature file can still share one cohesive reason to change.

For example, loan approval policy, persistence mechanics, and notification delivery may change for different stakeholders and belong at separate boundaries. A route’s validation and private mapping helpers may change together and remain cohesive. Framework conventions, import aliases, overloads, and generated/re-exported APIs can also make a literal “one public function” rule misleading. Treat file boundaries as a review decision based on cohesion and change ownership, not a syntax counter.[^5][^2]

**Lint boundary:** file length and function length can flag review candidates. They cannot infer stakeholders, change reasons, or whether framework-required exports belong together.[^4]

### DRY: duplicated knowledge versus repeated syntax

The Pragmatic Programmer defines DRY as one authoritative representation of each piece of knowledge—not a ban on repeated text.[^6] Two similar blocks may encode separate policies that should evolve independently; merging them can couple unrelated behavior. A rule such as loan eligibility or a report status mapping is a stronger extraction candidate when changing the same business knowledge requires edits in multiple places.

For SIMRS, centralize a genuinely shared eligibility rule used by more than one workflow. Do not introduce a generic helper solely because two handlers currently have similar syntax. A shared helper is useful only if it represents shared intent and remains clear to its callers.[^6][^2]

**Lint boundary:** duplicate-code detection sees text or structure, not whether duplicated code represents the same business rule. Review decides; a focused automated check may be useful only after a specific recurring duplication pattern is established.[^6]

### Small functions

The Clean Code contents list “Small!” and “Do One Thing” as separate topics in its function chapter.[^7] This supports treating size and responsibility as related but distinct: reducing line count does not guarantee one responsibility, and a small function can still obscure behavior through fragmentation. Google likewise evaluates complexity at function level, rather than making line count the sole measure.[^2]

SIMRS does not impose a line limit per function. Extract a named step when it clarifies a responsibility or boundary, not merely to shorten a function.[^2][^7]

**Lint boundary:** ESLint’s `max-lines` and `max-lines-per-function` are native rules with configurable thresholds and blank/comment handling.[^4] If the project wants limits, configure measured physical-line behavior explicitly; do not imply the book dictates 50 lines.

### Minimal side effects and explicit I/O

React requires rendering to be pure: same inputs should produce the same output, and render must not mutate external values or perform side effects. Side effects belong in event handlers or Effects when appropriate; local mutation of newly created objects is compatible with purity.[^8] Redux says reducers must not perform side effects and should calculate state from state and action.[^9]

For SIMRS, keep network, database, and file I/O in the layer that owns each effect rather than hiding it inside presentation rendering or state calculation. Make an operation’s effects visible in its call path. This is a recommendation to clarify boundaries, not a demand that every function be mathematically pure.

`no-param-reassign` needs a deliberate tradeoff: its default disallows parameter reassignment but permits property mutation; enabling `props: true` also flags property changes. Redux Toolkit’s `createSlice` and `createReducer` intentionally use Immer drafts, where mutation-style case reducers produce immutable updates.[^10][^11] A blanket property-mutation ban can conflict with that supported pattern. If enabled, use a narrow, justified exception for Immer case reducers rather than weakening state immutability elsewhere.[^10][^11]

### YAGNI, fallback, and backward compatibility

YAGNI means do not implement speculative capabilities before they are needed; it does not mean refusing refactoring or work that keeps code adaptable.[^12] For SIMRS, avoid fallback behavior, compatibility branches, retries, and configurable abstractions without a requirement, known caller, or operational evidence. A fallback can conceal a broken invariant or make failures harder to diagnose.

This aligns with the current standards’ explicit preference against fallback/backward-compatibility work unless requested.[^1] Review should ask which present requirement or observed failure the branch serves. If none exists, omit it; if evidence establishes a real need, document the supported case and test it.[^12][^2]

### Consistency

Google’s review standard recommends applying consistent conventions and distinguishing required fixes from optional nits.[^3] SIMRS has backend ESLint configuration based on ESLint/TypeScript ESLint and a frontend TanStack ESLint preset, with Prettier independently used by the frontend.[^13][^14] Consistency should mean coherent policy and predictable review, not forcing backend and React code into identical patterns when frameworks differ.

Prettier formats code; it does not replace semantic linting or code review. Keep formatting decisions with Prettier and use ESLint for correctness, boundaries, and objective maintainability rules.[^15]

## ⚙️ Confirmed lint primitives and limits

These are available implementation mechanisms, not claims that every rule is currently enabled. The backend config currently composes ESLint recommended and typescript-eslint recommended presets; frontend config composes TanStack’s preset and overrides selected rules.[^13][^14]

| Concern | Available mechanism | Important limitation |
| --- | --- | --- |
| 300 physical lines per file | Core `max-lines` | Configure `skipBlankLines` and `skipComments` explicitly; threshold is a project choice.[^4] |
| Function length | `max-lines-per-function` is available but disabled by SIMRS policy | Review whether the function stays focused; length alone does not prove responsibility.[^4] |
| Nested ternary / unnecessary `else` | Core `no-nested-ternary`, `no-else-return` | Syntax-level readability checks only; no general ban on ternaries or `else`.[^4] |
| Naming exceptions | `@typescript-eslint/naming-convention` supports selectors, modifiers, filters, and custom patterns | Exceptions should be explicit; naming policy cannot establish semantic clarity.[^16] |
| Comments and inline directives | `noInlineConfig` disables inline lint directives; a local rule can inspect comments via `SourceCode.getAllComments()` | Disabling directives does not ban ordinary comments. Google permits comments that explain why; an unconditional ban is a local policy.[^2][^17] |
| Import boundaries | `no-restricted-imports` for static imports/re-exports; `no-restricted-syntax` can match `ImportExpression` | Literal AST matching does not resolve arbitrary computed values or full dependency graphs; aliases/re-exports need carefully scoped patterns or semantic analysis.[^18][^19] |
| React Hook calls | React Hooks lint rules validate Hook usage patterns | Parent’s local ESLint 9.39.5 probe found `no-restricted-imports` `importNames: ["useState"]` flags named aliases, namespace imports, and static re-exports, but not literal dynamic imports. This is a probe observation, not a general guarantee of alias-aware Hook analysis.[^20] |
| Parameter mutation | Core `no-param-reassign` | Default flags parameter reassignment, not property mutation; `props: true` changes that and may conflict with Immer drafts.[^10][^11] |
| Console logging | Core `no-console` | Detects console calls, not runtime event coverage or whether each meaningful event/state is logged.[^21] |

For strict frontend/backend boundaries, prefer explicit source-module restrictions and tests/review of the intended boundary. Static import rules can cover specifier patterns, named imports, and static re-exports; dynamic imports require separate AST handling, while aliases, wrappers, computed specifiers, and transitive re-exports limit purely syntactic proof.[^18][^19] A type-aware local rule is justified only if a specific policy cannot be expressed with existing rules and the resulting semantic resolution is worth maintaining.[^22]

A logger rule also cannot prove complete runtime event coverage. `no-console` can prohibit direct console usage, while a review or architecture decision must determine which business events and state transitions require structured logging and where a logger sink is used.[^21] Avoid promising “log every event/state” as a lint-enforceable guarantee.[^21]

## ✅ Recommendations for discussion

1. Keep the eight principles as review guidance; assess changes against concrete SIMRS requirements and maintenance impact.[^1][^2]
2. Consider native line-count, nested-ternary, and no-else-return rules only as objective guardrails, with documented measurement and narrowly justified exceptions.[^4]
3. Review SRP and DRY semantically: separate independent change reasons and centralize shared business knowledge, not merely similar syntax.[^5][^6]
4. Keep I/O outside React render and Redux reducers; preserve Immer’s intended draft mutation where Redux Toolkit owns the draft.[^8][^9][^10]
5. Apply YAGNI to speculative fallbacks and abstractions; introduce compatibility only for a demonstrated requirement.[^12]
6. Use existing ESLint/TypeScript ESLint/Prettier dependencies first. Add no dependency absent evidence that native rules and review cannot enforce a concrete need.[^15][^22]

## 🔗 References

[^1]: SIMRS repository, `CODING_STANDARDS.md`, principles and project preferences (internal source).
[^2]: Google Engineering Practices. “What to look for in a code review.” https://google.github.io/eng-practices/review/reviewer/looking-for.html
[^3]: Google Engineering Practices. “The Standard of Code Review.” https://google.github.io/eng-practices/review/reviewer/standard.html
[^4]: ESLint. “max-lines,” “max-lines-per-function,” “no-nested-ternary,” and “no-else-return.” https://eslint.org/docs/latest/rules/max-lines · https://eslint.org/docs/latest/rules/max-lines-per-function · https://eslint.org/docs/latest/rules/no-nested-ternary · https://eslint.org/docs/latest/rules/no-else-return
[^5]: Robert C. Martin. “The Single Responsibility Principle.” https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html
[^6]: Dave Thomas and Andy Hunt. “The Evils of Duplication,” *The Pragmatic Programmer*, 20th Anniversary Edition. https://media.pragprog.com/titles/tpp20/dry.pdf
[^7]: Robert C. Martin. *Clean Code: A Handbook of Agile Software Craftsmanship*, Chapter 3 contents excerpt, p. 34–36. Pearson/Sams Publishing. https://www.informit.com/content/images/9780132350884/samplepages/9780132350884.pdf (table-of-contents evidence only; not a quotation or full chapter text)
[^8]: React. “Components and Hooks must be pure.” https://react.dev/reference/rules/components-and-hooks-must-be-pure
[^9]: Redux. “Style Guide: Reducers Must Not Have Side Effects.” https://redux.js.org/style-guide/
[^10]: ESLint. “no-param-reassign.” https://eslint.org/docs/latest/rules/no-param-reassign
[^11]: Redux Toolkit. “Writing Reducers with Immer.” https://redux-toolkit.js.org/usage/immer-reducers
[^12]: Martin Fowler. “Yagni.” https://martinfowler.com/bliki/Yagni.html
[^13]: SIMRS repository, `be/eslint.config.mjs` (internal source).
[^14]: SIMRS repository, `web/eslint.config.js` and `web/package.json` (internal source).
[^15]: Prettier. “Prettier vs. Linters.” https://prettier.io/docs/comparison.html
[^16]: typescript-eslint. “naming-convention.” https://typescript-eslint.io/rules/naming-convention/
[^17]: ESLint. “Configuration Files” and “Custom Rules.” https://eslint.org/docs/latest/use/configure/configuration-files#disabling-inline-configuration · https://eslint.org/docs/latest/extend/custom-rules#accessing-comments
[^18]: ESLint. “no-restricted-imports.” https://eslint.org/docs/latest/rules/no-restricted-imports
[^19]: ESLint. “no-restricted-syntax.” https://eslint.org/docs/latest/rules/no-restricted-syntax
[^20]: React. “Rules of Hooks.” https://react.dev/reference/rules/rules-of-hooks (React Hook rules documentation; alias observation is from a local ESLint 9.39.5 probe reported by the parent agent)
[^21]: ESLint. “no-console.” https://eslint.org/docs/latest/rules/no-console
[^22]: typescript-eslint. “Typed linting” and “Custom rules.” https://typescript-eslint.io/getting-started/typed-linting/ · https://typescript-eslint.io/developers/custom-rules/
