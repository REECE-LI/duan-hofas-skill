---
name: duan-hofas
description: Check, draft, or polish HOFAS/FAS/sub-FAS Markdown and LaTeX manuscripts using Guang-Ren Duan's authentic vocabulary, sentence patterns, notation, article organization, formal environments (Definition, Assumption, Problem, Lemma, Proposition, Theorem, Corollary, Remark), and proof structures (substitution, ROEA, contradiction, high-order backstepping, induction), or create a Duan-style LaTeX template.
---

# Duan HOFAS

Use this skill as a **Duan-style checker, manuscript drafter/polisher, and template generator**. Its four core tasks are:

1. check whether symbols, concepts, and terminology in an existing Markdown or LaTeX manuscript align with Duan's canonical model family first;
2. draft or polish HOFAS / sub-FAS / switched sub-FAS prose, formal statements, proofs, Remarks, Examples, and simulation narratives using **Duan's authentic recurring expressions and structural templates** in [duan-writing-corpus.md](references/duan-writing-corpus.md);
3. audit whether every Theorem, Lemma, Proposition, and Corollary states its purpose explicitly in its own statement and follows Duan's proof structures (direct substitution, ROEA characterization, proof by contradiction, high-order backstepping, sufficiency/necessity, induction);
4. quickly create a Duan-style IEEEtran LaTeX manuscript skeleton.

Use Duan-first-authored papers and Duan's sole-authored 2026 monograph as the canonical primary corpus (`Duan & Zhou 2022` Lemma 4.4 is additionally authorized as the user-approved contradiction-proof template `[E]`). Keep the 513-page monograph as searchable background evidence via `scripts/search_volume1.py`; return to the exact PDF only when a concrete symbol, equation, theorem, or attribution needs primary verification. For broader FAS community surveys, related-work checks, and benchmark comparisons, query the graded **secondary backup FAS library** (1,041 journal & conference papers, scored 0–5) via `scripts/search_backup_fas.py` (`corpus/backup_fas/`, see [backup-fas-library.md](references/backup-fas-library.md)); never let non-Duan papers in the backup library override Duan's canonical terminology, notation, or style.

## Default operating modes

For engineering papers, apply the local writing rules below in drafting, polishing and review. Read section 9.1 of the [quick guide](references/duan-style-quick-guide.md) for examples and the concept count.

### 1. Check an existing Markdown or manuscript

1. Read the target file without modifying it immediately (**modify files ONLY when the user explicitly says "改" or "动手"**, or gives a direct editing command such as "回退", "去掉…", "调整…", "更新…"; otherwise provide a concrete scheme only).
2. Identify the model family: global FAS or sub-FAS; single- or multi-order; continuous- or discrete-time; affine or nonaffine; or a named branch (SFS, UC-FAS, OD-FAS, delay, switched sub-FAS).
3. Read [duan-style-quick-guide.md](references/duan-style-quick-guide.md) and [duan-writing-corpus.md](references/duan-writing-corpus.md).
4. Check, in order:
   - Duan-first concept, terminology, and **highest-priority Duan paper symbol** alignment (no self-coined terms when Duan has one; when an external/added symbol collides with a Duan canonical symbol, keep Duan's symbol and rename/decorate the external symbol; upright transpose `^{\mathrm{T}}` rather than `\top` or italic `^T`; parametric-design gain $A_{0\sim n-1}$ for $r>1$ and lowercase $a_{0\sim n-1}$ for $r=1$ consistent with the cited Duan source; no index collisions across scopes);
   - boundary between the end-of-Introduction `Notations:` paragraph (`=`, unnumbered `equation*`, no `:=` or `\col`) and body definitions;
   - Definition, Assumption, and Problem form (separating Duan's original definitions from paper-added `[D]` assumptions);
   - explicit goal in every Theorem, Lemma, Proposition, and Corollary statement, plus six-part theorem order;
   - Duan proof structure and sentence patterns (substitution-first, state-space form, contradiction template, high-order backstepping, multi-part proof);
   - Remark boundaries, Example/simulation narration (`"... are shown in Fig. X"`, `"It can be observed that ..."`), short figure captions, `matlab/p1ot.m` plotting rules, and three-line tables;
   - LaTeX layout safety (undefined references, Overfull boxes, single-subsection headers, single-word orphan lines).
5. Report each issue in Chinese as: `位置 → 当前写法 → 建议写法及来源 → 理由 → [E]/[D]/[U]`.
6. Distinguish an actual error or misalignment from an acceptable paper-local choice; never claim a stylistic preference is a mandatory mathematical correction.

### 2. Draft or polish in Duan style

1. Read [duan-writing-corpus.md](references/duan-writing-corpus.md) before writing or revising prose, formal environments, or proofs.
2. **Actively adopt Duan's authentic expressions and connectors** (`"the feasible set clearly has the following expression:"`, `"we construct the following controller:"`, `"Substituting (...) into (...) gives"`, `"is equivalent to the following state-space form:"`, `"In view of (...), we have"`, `"It follows from (...) that"`, `"The above theorem/result reveals/converts..."`, `"gives the following corollary"`). Do **not** strip out Duan's natural phrasing in the name of generic "modernization", while still writing out nontrivial algebraic or limit/squeeze steps explicitly.
3. Eliminate AI-flavored defensive negative disclaimers (`"not X, but Y"`, `"Their values need not equal..."`), redundant meta-previews (`"We first show that..."` in single-claim proofs), and vague overclaims.
4. Ensure every formal result (`Theorem`, `Lemma`, `Proposition`, `Corollary`) carries its complete purpose inside its own statement.

### 3. Create a Duan-style article template

Copy and adapt [duan-hofas-paper-template.tex](assets/duan-hofas-paper-template.tex). Select the model family before filling symbols. For an approximately eight-page IEEE Transactions manuscript, target ~1.5 pages for the Introduction, place article-wide conventional notation in an italic `Notations:` paragraph at the end of the Introduction (unnumbered `equation*`, `=`), introduce paper-local objects only after the system that gives them meaning, and format tables as `booktabs` three-line tables (`\toprule`, `\midrule`, `\bottomrule`, no vertical rules).

### 4. Resolve a disputed mathematical detail

Use [corpus-guide.md](references/corpus-guide.md), `scripts/search_corpus.py` (which searches all 36 local Duan first-author papers plus the 513-page *Volume I* monograph), and `corpus/papers/<doc_id>.md` (symlinked from `/home/yzk/.cache/duan-hofas/corpus`), escalating to the primary PDF page via `<!-- PDF p.X/N -->` when verifying multi-line matrix subscripts or symbols. When the question extends beyond Duan's primary corpus to broader FAS community work, top-journal comparisons, or recent extensions (e.g., switched/impulsive/fault-tolerant FAS), search the graded backup library via `scripts/search_backup_fas.py` (preferring `--min-score 4 --sort-by-score` or `--min-score 3`; treat Score 1 conferences/MDPI as leads only and exclude Score 0 *IEEE Access*). Quote the exact source passage verbatim, record its locator, and keep `[E]` source-supported statements strictly separate from `[D]` derivations and `[U]` unverified items.

## Inspection depth, source-verification workflow, and editing protocol

- For routine notation or writing-style checks already settled by [duan-style-quick-guide.md](references/duan-style-quick-guide.md) and [duan-writing-corpus.md](references/duan-writing-corpus.md), perform a direct static check and stop once answered; escalate to PDFs only for disputed equations, exact quotations, or unresolved source conflicts.
- Keep edits proportional to the user's request; do not bundle unrelated cleanups or touch protected files (in particular, never modify `/home/yzk/paper-phi/latex/ieee_subfas_active_switching/main_v2.tex` unless explicitly instructed).
- Task-specific reference index:
  - **verbatim Duan writing corpus & environment/proof templates**: [duan-writing-corpus.md](references/duan-writing-corpus.md), **FAS approach advantages, method comparisons & objective boundaries (distilled from 53 sorted passages)**: [fas-advantages-corpus.md](references/fas-advantages-corpus.md), and **series-specific templates (OD-FAS, UC-FAS, IJSS Parts VI & X, SCIS Delay/Chained, Chinese *Acta Automatica Sinica*)**: [duan-series-templates.md](references/duan-series-templates.md)
  - fast notation & drafting checklist: [duan-style-quick-guide.md](references/duan-style-quick-guide.md)
  - terminology, symbols, & **full thematic index of Duan's 109 classic definitions (94 formal `Definition`s + 15 prose/theorem definitions)**: [concepts-and-notation.md](references/concepts-and-notation.md), [canonical-definitions-index.md](references/canonical-definitions-index.md), and [symbol-dictionary.md](references/symbol-dictionary.md)
  - model variables, dimensions, and objective-specific regularity of $f$ and $B$: [model-definition-registry.md](references/model-definition-registry.md)
  - theorem/lemma/proposition/corollary/definition/problem/remark template bank (distilled from 867 sorted environments) & explicit-goal rule: [theorem-writing-template.md](references/theorem-writing-template.md) (`T1–T6`, `L1–L6`, `P1–P5`, `C1–C4`, `D1–D2`, `Pr1–Pr3`, `R1–R5`) and [canonical-theorems.md](references/canonical-theorems.md)
  - derivation chains, 3 proof-placement modes, & 12 canonical proof templates (distilled from 117 `Proof` blocks + constructive derivations): [derivation-patterns.md](references/derivation-patterns.md) and [proof-templates.md](references/proof-templates.md) (`PT-1` to `PT-12`)
  - empirical cross-paper conflict audit & Check-vs-Draft reconciliation (12 corpus variations across 1,065 sorted blocks): [corpus-conflict-resolution.md](references/corpus-conflict-resolution.md)
  - recurring assumptions, lemmas, and cited literature: [common-assumptions.md](references/common-assumptions.md), [common-lemmas.md](references/common-lemmas.md), and [frequently-cited-references.md](references/frequently-cited-references.md)
  - Duan first-author habits & style guidance: [duan-first-author-habits.md](references/duan-first-author-habits.md) and [writing-style.md](references/writing-style.md)
  - source catalog, full-text Markdown corpus (`corpus/papers/*.md`), sorted environment/proof banks (`corpus/sorted/*.md` via `scripts/sort_corpus_environments.py`), unified FTS5 search (`scripts/search_corpus.py`), & **graded secondary backup FAS library (1,041 papers, 0–5 tiers via `scripts/search_backup_fas.py`)**: [corpus-guide.md](references/corpus-guide.md), [backup-fas-library.md](references/backup-fas-library.md), [source-catalog.md](references/source-catalog.md), [volume1-authority.md](references/volume1-authority.md), [concept-lineage.md](references/concept-lineage.md), and [coauthored-comparison.md](references/coauthored-comparison.md)
  - rigor audit, structural & **physical-background example/advantage handbook (9 physical domains: spacecraft, UAV/quadrotor, manipulator, crane/pendulum, marine/USV, nonholonomic/Brockett, servo/microgrid, suspension/pneumatic, FTC/impulsive sub-FAS)**, simulations, and regression tests: [rigor-audit.md](references/rigor-audit.md), [example-library.md](references/example-library.md), [physical-examples-and-advantages.md](references/physical-examples-and-advantages.md), [simulation-patterns.md](references/simulation-patterns.md), and [adversarial-tests.md](references/adversarial-tests.md)
  - copyable LaTeX template: [duan-hofas-paper-template.tex](assets/duan-hofas-paper-template.tex)

## Non-negotiable alignment and source discipline

- **Duan-first priority & highest priority of Duan's paper symbols**: Always use Duan's established concepts, terms, and symbols first (singularity functions $\varphi_{i,0},\varphi_{i,\infty},\varphi_i$, $|\varphi_i|$ instead of coining `"score"`, singular/feasible sets, substability / substabilizing controller, ROEA / RoEA, initial value $X_0=x^{(0\sim n-1)}(0)$, `"state-space form"` rather than `"first-order form"`). **Duan's canonical paper symbols hold highest priority**: whenever a symbol collision arises between Duan's canonical FAS notation ($x, u, n, r, f, B, B_c, A_{0\sim n-1}/a_{0\sim n-1}, \Phi(\cdot), F, Z, V(Z,F), \varphi_0, \varphi_\infty, \varphi, \mathbb{S}/\mathcal{S}, \mathbb{F}/\mathcal{F}, X_0, \mathcal{R}/R_s$) and an external or newly added module (switching index/signal, Lyapunov/barrier function, observer, disturbance, optimization weight, or external-literature symbol), **keep Duan's symbol unchanged and rename, decorate, or specially define the external conflicting symbol** (e.g., $\mathbb{F}$ or $\mathcal{F}$ for feasible set so $F$ stays the eigenstructure matrix; $V_L$ or subscripted $V_i$ when $V(Z,F)$ is present; $\mathcal{P}$ instead of $P$ for subsystem index set). Use the terminology hierarchy below for concepts outside Duan's scope. Preserve the source's mathematical meaning when adapting notation.
- **Transpose (`^{\mathrm{T}}`) & parametric-design (`A_{0\sim n-1}` / `a_{0\sim n-1}`) notation standards `[E]`**:
  - **Transpose**: Across Duan's raw author-compiled LaTeX/SWP preprints (`OD-FAS Part 1 & Part 4`, `Overview 2024`) and all published monograph/journal PDFs (*Volume I*, *IEEE TCYB*, *IJSS*, *SCIS*, *JSSC*, *自动化学报*, *航空学报*), matrix/vector transpose is exclusively typeset in **upright roman `^{\mathrm{T}}`** (`CMR`/`Times-Roman`/`MinionPro-Regular`; conjugate transpose `^{\mathrm{H}}`), never `\top` and never math-italic `^T` (`CMMI`). Always write `^{\mathrm{T}}` in Draft/Template mode; in Check mode, flag `\top` as non-Duan and note `^{\mathrm{T}}` as Duan's canonical form while keeping single-manuscript uniformity.
  - **Parametric design**: Stay strictly consistent with Duan's parametric-design texts (*Volume I* Ch. 3 & Appendix A, *AAS 2020 I*, *IJSS Part I, VI, VII*): use uppercase $A_{0\sim n-1}=[\,A_0\ A_1\ \cdots\ A_{n-1}\,]\in\mathbb{R}^{r\times nr}$ for multivariable systems ($r>1$; multi-order decoupled $A_{k,0\sim\mu_k-1}$, coupled $A_E$) and **lowercase $a_{0\sim n-1}=[\,a_0\ a_1\ \cdots\ a_{n-1}\,]\in\mathbb{R}^{1\times n}$** (with scalars $a_0,\ldots,a_{n-1}$ and $\Phi(a_{0\sim n-1})$) for single-input/scalar channels ($r=1$), parameterized by $A_{0\sim n-1}=-ZF^nV^{-1}(Z,F)$ (or $a_{0\sim n-1}=-zF^nV^{-1}(z,F)$). Do not replace $A_{0\sim n-1}$ / $a_{0\sim n-1}$ with generic state-space gain $K$, and do not use $F_{0\sim n-1}$ unless open-loop plant matrices already occupy $A_i(\cdot)$ (as in `OD-FAS Part 1, 2, 4` when parametric $F$ is absent). When parameterizing the Hurwitz target matrix $F$ itself, match the cited Duan paper's scalar convention (e.g., positive scalars $a_i>0$ for real poles $-a_i$ in *IJSS Part I & VI*, or negative scalars $s_k<0$ in *Volume I* Appendix A).
- **Provenance separation (`[E]` / `[D]` / `[U]`)**: Keep Duan's original definitions, Duan's original assumptions, and paper-added conditions strictly apart. Never read unstated conditions into Duan's text (e.g., Duan 2023 §III-A does not specify piecewise continuity, whereas Duan & Wang 2026 / Overview / UC-FAS Part I do `[E]`; Duan does not require $\mathcal S$ closed, Borel measurability, or local boundedness of $B^{-1}$ in the basic model; $\det B(X)=\infty$ is used directly without inventing `"entries have poles"` explanations; quote Duan's examples verbatim). When adopting Duan's standard model variable declaration, write directly in Duan's format without redundant `"As in Duan..."` lead-ins unless citing a specific definition or theorem.
- **Switched sub-FAS extension conventions `[D]`**: In deterministic switched sub-FAS manuscripts, use index set $\mathcal P=\{1,2,\ldots,N\}$, refer to `the ith subsystem` consistently (rather than mixing `mode` and `subsystem` or inventing `"fixed-mode ROEA"`), write active-subsystem conditions as `If \sigma(t)=i` (not `i=\sigma(t)`), and treat $|\varphi_i|$, $\mathcal F_{\rm ext}=\bigcup_{i\in\mathcal P}\mathcal F_i$, $\Omega_i$, $\widetilde\Omega_i$, $\kappa^*$, $\mathcal R_\kappa$, $\mathcal R_{\kappa^*}$, and $\mathcal R_i(A_{0\sim n-1})$ as paper-introduced `[D]` constructions.
- **Explicit goal in every formal result**: Every Theorem, Lemma, Proposition, and Corollary must state its purpose and final control/set conclusion inside its own statement—never split the real takeaway into a Remark or lead-in sentence. Follow Duan's proof templates (e.g., contradiction proofs per Duan & Zhou 2022 Lemma 4.4: `"Suppose that … Then it follows from (x) that … Therefore, there exists … On the other side, … This yields a contradiction. Thus … The proof is finished."`).
- **Mathematical & numerical precision**: For sub-FASs, linearizing the closed loop does not imply global stability unless trajectories remain in the feasible set for all $t\ge 0$. Distinguish **definition**, **exact characterization**, **inner estimate**, and **numerical approximation**; never call numerical checks `"proofs"`, never alter paper conditions silently to match a plot, and avoid vague claims like `"all checks passed"`.

## Engineering manuscripts — local writing rules

These are the fork owner's editorial requirements. Attribute technical definitions to their actual sources. Apply switching-specific conventions only to work involving switching.

1. **Choose terms in order.** First use Duan's verified terminology and notation for matching FAS concepts [E]. Then use established terminology from classical control, robotics, mechanics, mechatronics and the relevant experimental literature [E]. Identify the source family in reviews. If neither covers a necessary new concept, define it in terms of established concepts [D]. Explain its mathematical or physical purpose. Combining familiar components alone does not justify a new name.
2. **Audit distinct concepts.** At least 95% must be established. Limit new concepts to 5% and at most three per paper, with zero allowed. Merge bilingual equivalents, aliases and abbreviations. Follow the quick guide's counting procedure. Record unverified usage [U] and disclose incomplete coverage. Keep [E], [D] and [U] in review notes by default.
3. **Prefer plain sentences and equations.** Do not invent compressed labels or Chinese technical translations. Retain verified compound terms. When a translation is uncertain, use the original English term or describe the operation in plain language.
4. **Minimize symbols.** Reuse physical variables, derivatives and transposes. Avoid aliases for one-off expressions. Distinguish nominal, actual and estimated quantities when they differ. Define genuine observer, filter and controller states explicitly. Use upright $^{\mathrm{T}}$ throughout. In rigid-body manuscripts, write $[a]_{\times}b=a\times b$ and $\dot R=R[\omega]_{\times}$ for body angular velocity. Reserve hats for estimates such as $\hat{\delta}_h$. Flag any use of a hat for the cross-product matrix during review.
5. **Organize around the engineering problem.** Explain the plant, dynamics, objective, FAS derivation, controller, stability and validation in that order where applicable. Keep peer headings parallel. Explain a new method's motivation and full name at first use. Trace measurements to actuator commands and explain each added term. Separate proved results, simulation and hardware evidence. Include only theory relevant to the plant and control objective.

## Communication, compilation, and output rules

- **Reply in Chinese**: Explanations, evaluations, and reports must be in Chinese (assume expert PhD background in control theory and HOFAS). English is used only for verbatim manuscript quotes, LaTeX source, standard technical terms (ROEA, Hurwitz, Zeno, etc.), and shell commands.
- **Equation numbers from fresh `.aux`**: Always cite manuscript formulas as `"content + current number"` (e.g., `"严格包含关系 (42)"`), reading numbers from `newlabel{eq:...}` in the freshly compiled `.aux` file rather than memory. Refer to inequalities as `inequality (x)`, not `equation (x)`.
- **LaTeX manuscript edit workflow**: Backup before editing (`*.backup-before-<desc>.tex`) $\to$ compile with `latexmk -pdf` $\to$ report page count, undefined references, and Overfull boxes $\to$ inspect rendered affected pages when layout changes (checking single-word orphan lines, symbol overlap, and figure overflow; keep temporary renderings outside the manuscript folder).
- **Open-file commands at end of turn**: After modifying `.tex`/`.pdf` manuscript files, end the reply with **ONLY** the changed `.tex` and `.pdf` open commands as two separate code blocks using absolute paths (do not list scripts, figures, backups, or CSVs; if no `.tex`/`.pdf` was modified, output no open commands):

```bash
code '/absolute/parent/file.tex'
```

```bash
xdg-open '/absolute/parent/file.pdf'
```

- In persistent Markdown, use `$...$` and `$$...$$`; never place equations in fenced code blocks unless showing raw LaTeX source.

## Final audit

- For engineering work, did the review check terminology sources, count distinct concepts or disclose incomplete coverage, and remove invented labels and redundant notation?
- Are headings parallel, abbreviations explained and the path from measurements to actuator commands clear? Are proof, simulation and hardware claims distinguished?

- Does every concept, term, and symbol give highest priority to Duan's canonical paper notation (renaming external conflicting symbols on collision, using upright `^{\mathrm{T}}` for transpose, and using $A_{0\sim n-1}$ for $r>1$ / lowercase $a_{0\sim n-1}$ for $r=1$ in parametric design), with paper-specific additions built on Duan's version and labeled `[D]`?
- Does the language use Duan's authentic expressions from [duan-writing-corpus.md](references/duan-writing-corpus.md) without AI-style defensive negations or meta-previews?
- Does every Theorem, Lemma, Proposition, and Corollary state its purpose explicitly inside its own statement?
- Do proofs follow Duan's templates (explicit substitution, state-space form, contradiction template, high-order backstepping, full-time sub-FAS feasibility)?
- Is general notation in the end-of-Introduction `Notations:` paragraph (`=`, unnumbered `equation*`, no `:=` or `\col`), with local notation introduced after the model and no index collisions?
- Are all tables `booktabs` three-line tables, figure captions short Duan-style noun phrases with `"… are shown in Fig. X"` / `"It can be observed that …"` in the body, and MATLAB figures styled after `matlab/p1ot.m`?
- Were equation numbers verified from `.aux`, and did the answer distinguish definition, exact characterization, inner estimate, and numerical approximation?
