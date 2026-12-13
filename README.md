# titterpig-dsl
A Domain Specific Language for encoding Tabletop Roleplaying Game Sourcebooks

> **This repo is kept pristine.** It holds the **spec and its supporting files** only — grammar,
> validator, gates, authoring guidelines, conformance fixtures. **Nothing system-specific and no
> working files.** Session working logs, handoffs and conversion notes live in
> `titterpig-mastra/worklogs/`; system content lives in its own `titterpig-dsl-<system>` repo.

## Status (v0.5)

| Artifact | Status |
|---|---|
| `titterpig-dsl-spec.md` | **Canonical v0.5 spec** — current, authoritative, single source of truth |
| `AUTHORING-GUIDELINES.md` | Authoring best-practices for system-specific `.ttrpg`/`.lore` (advisory; the spec wins on conflict) |
| `ttrpg.peg` | **The grammar** — the formal statement of the syntax (v0.5, with the v0.6 working draft) |
| `check_grammar.py` | **Grammar check** — runs `ttrpg.peg` against files, with no dependency. `python3 check_grammar.py tests/*good* tests/decision6.ttrpg tests/ports-origin modules/0.6` must accept every file; `python3 check_grammar.py tests/grammar-bad --expect-refused` must refuse every file. A corpus may be measured the same way and is not gated |
| `ttrpg_validator.py` | **Validator** — two levels: lint (spec adherence) + coherence (referential integrity), with FIAT waivers. `python3 ttrpg_validator.py <file-or-dir>` |
| `check_references.py` | **v0.5 gate** — two parts. **A:** `REFERENCES` coherence (DECISION-11). `MENTIONS`, the block's 0.4 name, is read the same, and a `REFERENCED BY` block is read past; both were removed in 0.6 and the validator reports them (DECISION-52). **B:** every other reference site (§5d, DECISION-13) — `EXTENDS`, `APPLIES TO`, `LIST OF`, `CONCERNS`, `OVERRIDE`, `MODIFY`, `ALIAS … FOR` across all DSL file types. A hashless reference WARNs; a hashless reference whose name resolves to more than one distinct entity is an **ERROR**. `--show-warns` lists every site. |
| `check_constructs.py` | **v0.5 gate** — `GUIDANCE` / `HOOKS` / `OPTIONAL` / `.selections` semantics |
| `check_structure.py` | **Shape gate** — fails a corpus whose `DESCRIPTION`s outnumber its `PROPERTIES` blocks. It checked `REQUIRED` until v0.6; the validator does now (DECISION-34) |
| `apply_references.py` | Migration tool — emits `REFERENCES` blocks, hashing a target when its name has exactly one anchor |
| `samples/` | v0.5 conformance fixture (`.ttrpg` + `.selections`, edition `arm5e`) and a codex sample (`lore-codex/`, edition `tor2e`). Two editions: validate each on its own |
| `tests/` | Validator fixtures — `good.*` (conformant) / `bad.*` (intentional findings), `mods-*` for the §13 modification system, `good.bridge` / `bad.bridge` for §21, `dice-good.ttrpg` for §8's dice (run it with `modules/0.6/`), `emphasis-good/` and `emphasis-bad/` for §5c's `EMPHASIS` kinds and `LABEL`, `embedded-good/` and `embedded-bad/` for §5c's embedded references (run both pairs with `check_references.py` as well), `tables-good.ttrpg` and `tables-bad.ttrpg` for §5e's `TABLE` (run the good one with `modules/0.6/`), `markdown-good.ttrpg` and `markdown-bad.ttrpg` for the Markdown-emphasis finding, `narrative-good/` and `narrative-bad/` for §16's `FROM` imports and scene types, `anchors-good/` and `anchors-bad/` for §20's two tiers of target (run both with `check_references.py` as well), `ports-good/` and `ports-bad/` for §19's ports (run both with `--corpus port-old=tests/ports-origin`, the edition they were ported from), `restate-good/` and `restate-bad/` for what may be stated twice under one hash (§13, DECISION-27), `actors-good/` and `actors-bad/` for §2's `.actor` files (DECISION-28), `text-good/` and `text-bad/` for §10's prose fields and §15's keywords in context (DECISION-29, DECISION-30), `grammar-bad/` for eighteen planted syntax faults that `check_grammar.py --expect-refused` must refuse (DECISION-31), `values-good/` and `values-bad/` for a value against what its definition extends (DECISION-32; run `check_constructs.py` on both as well), `names-good/` and `names-bad/` for when two names are the same (DECISION-33; run `check_references.py` and `check_constructs.py` on both as well), `required-good/` and `required-bad/` for `REQUIRED` (DECISION-34), `pins-good/` and `pins-bad/` for `DEPENDS_ON … VERSION` pins (DECISION-35), `deps-good/` and `deps-bad/` for what a file depends on (DECISION-36), `situational-good/` and `situational-bad/` for `SITUATIONAL` (DECISION-38), `keywords-good/` and `keywords-bad/` for values and declarations with no type keyword (DECISION-39; `keywords-good/old.ttrpg` declares 0.5 and keeps the keywords), `records-good/` for unnamed entries of a list (DECISION-41), `sites-good/` and `sites-bad/` for references in lists and system blocks (DECISION-44), `page-good/` for the `^"Page"` property (DECISION-45), `escapes-good/` and `escapes-bad/` for the escapes of a string (DECISION-46), `paragraphs-good/` and `paragraphs-bad/` for longer text as one string (DECISION-48), `guidance-good/` and `guidance-bad/` for `EMPHASIS` in a guidance `ENTRY` (DECISION-51; run `check_references.py` on both), `removed-good/` and `removed-bad/` for the three forms removed in 0.6 and what is written in their place (DECISION-52), `modify-good/` and `modify-bad/` for guidance, a table, a nested definition and a constraint in a `MODIFY` (DECISION-70, DECISION-71; 3 errors; run `check_references.py` and `check_constructs.py` on both as well) |
| `modules/` | **The dice module (§8, `marked/` for the forms marked as likely to be replaced (DECISION-53 and DECISION-54; 10 warnings), `uses-good/` and `uses-bad/` for the `USES_` lines folded into `DEPENDS_ON` (DECISION-55), `rules-good/` and `rules-bad/` for the removed rule form `WHEN […] THEN` (DECISION-56), `alias-good/` and `alias-bad/` for an alias as a second name of a hash (DECISION-57; run both with `check_references.py` and `check_constructs.py` as well), `edition-good/` and `edition-bad/` for the `EDITION` line every file declares, a codex included (DECISION-59, DECISION-60), `system-good/` and `system-bad/` for the `.system` file, a system's keywords and its index of files (DECISION-62), `nested-good/` for a list member that names a nested definition by its hash, `entity-good/` and `entity-bad/` for a codex entity and its hash: a file that adds to an entity, the same name under another hash, an `ENTITY` with no hash, an entity with no `IS` (DECISION-64), and an entity and a DEF of one name told apart by the hash on an edge's object (DECISION-65), `source-good/` and `source-bad/` for the source every codex edge cites, each with a small `.lore` file whose headings are checked (DECISION-66), `nameform-good/` and `nameform-bad/` for what a name holds: an empty name, a control character, a name with no letter and no digit (DECISION-69; 4 errors, 7 warnings), `sides/` for the `VERSION` beside an edition on a bridge's side (DECISION-61; two bridges and two small corpora, run with `--corpus sides-old=tests/sides/old --corpus sides-new=tests/sides/new`), DECISION-18)** — `^"Die"` and d2 to d100, shipped with the spec and included by every edition. Validate a corpus that rolls dice with `modules/0.6/` passed alongside it |
| `bridges/` | **Cross-edition conversion documents (§21)** — cross-system, not system-specific; see the note below |

`titterpig-dsl-spec.md` is the single source of truth. `ttrpg.peg` states its syntax and is proven
on this repo's fixtures; the validator is a separate reader of the same syntax. **Coherence is corpus-wide** — validate a whole system version directory (not a lone file) so
cross-file references resolve.

### Why `bridges/` sits here despite the pristine rule
A `.bridge` (§21) is the one construct with **two** dependency lineages: it asserts correspondence
*across* two edition namespaces and belongs to neither. The spec places it "outside both, in the
canonical DSL repo's `bridges/<specver>/`" precisely so it cannot be mistaken for either edition's
content — so it is cross-system rather than system-specific. Validate in two-corpus mode:

```bash
python3 ttrpg_validator.py bridges/0.6/ \
    --corpus dnd5e="../titterpig-dsl-dnd5e/0.6" \
    --corpus dnd5.5e="../titterpig-dsl-dnd5.5e/0.6" \
    --corpus arm5e="../titterpig-dsl-arm5e/arm5e/0.6"
```
