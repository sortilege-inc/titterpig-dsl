---
name: titterpig-dsl
description: >-
  Author, validate, and migrate Titterpig DSL — the system-agnostic language for encoding TTRPG
  sourcebooks as machine-readable `.ttrpg`/`.actor`/`.arc`/`.setting`/`.lore` files. Use when working
  in `titterpig-dsl` or any `titterpig-dsl-<system>` repo: writing or editing DSL, running the
  validator, resolving lint/coherence findings, applying FIAT/errata, or migrating a system to a new
  SPEC_VERSION. This is the canonical hub; system repos have thin skills that defer here.
---

# Titterpig DSL (canonical)

Titterpig encodes tabletop-RPG sourcebooks as **structured, machine-readable** data. `titterpig-dsl`
is the canonical repo; each game lives in its own `titterpig-dsl-<system>` repo and validates against
the tooling here. Current spec: **v0.4**.

## Authoritative files (read these; don't reinvent them)

All paths are inside the `titterpig-dsl` repo (from a system repo, `../titterpig-dsl/`):

| File | What it is |
|---|---|
| `titterpig-dsl-spec.md` | **Single source of truth** — the normative v0.4 grammar & semantics. |
| `AUTHORING-GUIDELINES.md` | Advisory best-practices for writing system content. Spec wins on conflict. |
| `ttrpg.peg` | v0.4 PEG grammar, aligned to the spec. |
| `ttrpg_validator.py` | v0.4 validator (two levels: lint + coherence). |
| `tests/good.ttrpg`, `tests/bad.ttrpg` | Conformant / intentionally-broken fixtures — worked examples. |

**When a fact isn't here, read the spec** — do not guess grammar or keyword semantics from memory.

## Prime directive: structure over prose

Anything a tool will read is **structured DSL**, never packed into a free-text string or a comment.
The grammar is permissive; that is not license to bury data.

```
# Avoid — everything in one string:
#h9k7mQ2vX7wZ9tB4cD1a ^"Hida" DEF {
    EXTENDS #p4Tz8LwQ1nRv6YbK3xGs ^"Family"
    DESCRIPTION """
        Ring Increase: +1 Earth or +1 Fire
        Skill Increases: +1 Command, +1 Tactics
        Glory: 44
        Starting Wealth: 4 koku
    """
}

# Avoid — the fields named, the values still packed in strings:
#h9k7mQ2vX7wZ9tB4cD1a ^"Hida" DEF {
    EXTENDS #p4Tz8LwQ1nRv6YbK3xGs ^"Family"
    PROPERTIES {
        ^"Ring Increase"   STRING "+1 Earth or +1 Fire"
        ^"Skill Increases" STRING "+1 Command, +1 Tactics"
        ^"Glory"           INTEGER 44
        ^"Wealth"          STRING "4 koku"
    }
}

# Prefer — structured, machine-readable:
#h9k7mQ2vX7wZ9tB4cD1a ^"Hida" DEF {
    EXTENDS #p4Tz8LwQ1nRv6YbK3xGs ^"Family"
    APPLIES TO [#c2Hn7VdM9sXq5JrW8eLf ^"Samurai"]

    PROPERTIES {
        ^"Family Name" STRING "Hida" FIXED
        ^"Clan"        REF #w6Jc1ZpR4mXe9LtV3bKn ^"Crab"
        ^"Ring Increase" DEF {
            CHOOSE 1 [#k3nP8mQ2vX7wZ9tB4cD1 ^"Earth", #r7Yt2LmW9qKc4VbN6xHs ^"Fire"] TRANSFORM ADD 1
        }
        ^"Skill Increases" DEF {
            #d8Sg5QhT2yNk7McA4vPr ^"Command" TRANSFORM ADD 1
            #f1Bn6WxE3zHj9RdL5sUo ^"Tactics" TRANSFORM ADD 1
        }
        #m2Vq7KcY4tGf8NwJ6pXa ^"Glory" SET 44
        ^"Wealth" DEF { ^"Count" INTEGER 4  ^"Type" STRING "koku"  ^"Starting" BOOLEAN true }
    }
}
```

The *shape* of a structure is system-owned; the *discipline* of structuring is universal. Genuine
narrative flavor stays prose and goes in `.lore`.

## File types — the query test

If a tool must look something up in it → a **structured** container; if it's only meant to be read →
`.lore`.

| Content | File |
|---|---|
| Game mechanics / rules | `.ttrpg` |
| A single character (PC/NPC) as its own file | `.actor` |
| Structured world-building a tool queries (locations, factions, scenes, hooks) | `.setting` / `.frame` / `.arc` / `.campaign` |
| Free prose meant only to be read (history, color, fiction) | `.lore` (Markdown, no DSL) |
| A published **edition-conversion** document (5.1→5.2.1, ArM4→ArM5) | `.bridge` (§21) |

The same subject can appear in both — mechanics in `.ttrpg`, story in `.lore`. **Mirror, don't
duplicate.**

## Core constructs (defined normatively in the spec)

`BASE` / `EXTENSION` files · `DEF` · `PROPERTIES` · `EXTENDS` · `RULES` · `APPLIES TO` · `LIST OF` ·
`DEPENDS_ON … VERSION` · typed values (`STRING`/`INTEGER`/`ENUM`/`LIST`) with `REQUIRED`/`FIXED`/
`DEFAULT`/`MIN`/`MAX`. Reuse these rather than reinventing them; systems add their own *vocabulary* on
top, not their own *core*.

## Identity & references

- **Hash IDs** (`#…`): opaque, **≥16 alphanumeric chars**, globally unique, carry no parseable
  semantics. Add one to anything cross-referenced or corrected by errata.
- **Caret refs** `^"Name"` for readability. **Define before you reference.** Every `^"Name"` /
  `#hash` / `EXTENDS` / `APPLIES TO` / `DEPENDS_ON` must resolve — coherence validation flags danglers.
- Use `EXTENDS` when something *is a* Type with its own stat block; reserve `APPLIES TO` for
  trait/scope uses.

## Metadata (every file with a header)

`NAME`, `VERSION` (the game's own content version), `SPEC_VERSION "0.4"` (the DSL spec targeted),
`RELEASE_DATE`. Organize files under a **content-version directory** (`0.4/`); the version lives in
the directory, not re-encoded redundantly everywhere. Filenames: `<system>-<version>-<book>-<facet>.ttrpg`.

## Errata — never in comments

A stripped comment is a lost correction. Put corrections in a dedicated `*-errata-*` EXTENSION file as
machine-readable `MODIFY` / `OVERRIDE` / `ADD`. Source files stay pristine; tooling composes the overlay.
A `MODIFY` holds `SET`, `SET DESCRIPTION`, `PROPERTIES`, `RULES`, system blocks, and (spec §13, DECISION-70)
`GUIDANCE` (attaches to the target), `TABLE` (replaces the target's own table whole) and a child `DEF` under a
new hash (added, nested), and a bare constraint line (DECISION-71: replaces the target's own constraint lines
whole). To change a nested DEF, `MODIFY` it by its own hash. The synthesist refuses a merge
on anything else in a `MODIFY`.

## FIAT — deliberate, reasoned exceptions

For values/entities *intentionally* out of bounds or incomplete (a boss with supernatural Ring 7; a
one-off published NPC missing standard stats):

- **Reason required.** `^"Air" INTEGER 7 FIAT "Oni Lord: supernatural Air"` — never a bare `FIAT`
  (the validator errors on a reasonless FIAT). The reason turns a silenced error into an auditable
  decision.
- **Narrowest scope.** Property-level for a single odd value; element-level only when the whole
  definition is exceptional (it cascades and will also hide real mistakes beneath it).
- **Not for routine partial NPCs.** Give standard NPCs their own actor type. If you're reaching for
  FIAT a lot, the underlying type probably needs adjusting.

## Validation

Two levels: **lint** (spec adherence, per-file) + **coherence** (referential integrity, corpus-wide).
Because coherence is corpus-wide, **validate a whole content-version directory**, not a lone file, so
cross-file references resolve.

```bash
# from a system repo (e.g. titterpig-dsl-tor2e):
python3 ../titterpig-dsl/ttrpg_validator.py 0.4/
```

Output lines: `<level> <SEVERITY> L<line> <message>`, ending with a
`N file(s) checked — E error(s), W warning(s).` summary. **Exit codes:** `0` = no errors (warnings
allowed), `1` = one or more errors, `2` = bad invocation. Note: a `... | tail` pipe reports the pipe's
exit status, not the validator's — check the summary line, or run unpiped, to read pass/fail.

**Goal: iterate to 0 errors / 0 warnings.** A genuine content omission the game's owner must resolve
should be **flagged**, not silenced — don't paper over it with FIAT.

## Completeness — validation status is NOT completeness

**A file that validates 0/0 can still be missing half the source.** Validation checks that what you
wrote is well-formed and internally coherent; it says nothing about whether you captured everything
the source contains. Converting a *subset* of a source and reporting it "done" — even with a
"follow-up / known limitations" note — is a **failure**, not a caveat. Coverage is measured against
the **source's own enumerable sets**, never against validation status or your memory of what you did.

This is enforced, not advisory:

- **The coverage gate is hard-blocking.** A conversion is complete only when
  `titterpig-mastra/scripts/coverageAudit.ts <manifest>` **exits 0** — i.e. every enumerable content
  unit the source lists (its outline's `Table:` / `Adversary:` / `Loremaster Character:` /
  `Text Box:` / `Map` tags, plus headings) is either **covered** by a corpus entity or explicitly
  **deferred / excluded with a reason** in the coverage manifest. Run it before reporting any
  conversion done; if it fails, the conversion is not done.
- **Deferral is the owner's call, not yours.** Marking a unit `deferred`/`excluded` records a
  decision *and its reason* in the manifest (bulk-dispositionable by pattern). You do not get to
  silently drop content or unilaterally decide a bucket is "the clean subset" — surface it and get
  sign-off. "Harder to structure" (heterogeneous rules prose) is a reason to *ask how to model it*,
  never a reason to skip it.
- **`sources.json` must be in sync** with the files on disk — an unregistered file is uncaptured
  content as far as a consumer that reads the manifest is concerned.
- Reuse the schema you already built. If a bucket's schema fits more of the source (e.g. more
  roll-tables, more items), the remaining instances are *in scope by default* — narrowing to a
  subset is a decision to surface, not a default to take.

## Cross-edition conversions — `.bridge` (§21)

An edition is an identity namespace (§19); every other container has ONE dependency lineage. A
conversion document asserts correspondence ACROSS namespaces and inherently has **two** — that is the
gap `.bridge` fills. Not an EXTENSION, not errata (same edition), not `FIAT`.

- **`ORIGIN` / `DESTINATION` are mandatory and directed.** A bridge is *not reversible by
  inspection*: `Duergar → use Spy` does not invert, several origin entities collapse onto one
  destination, and a destination-only unit has no origin to run back to.
- **Lives outside both corpora** — the canonical DSL repo's `bridges/<specver>/`, named
  `<origin>-to-<destination>-<specver>-<document>.bridge`.
- **Validate in two-corpus mode**, or nothing cross-edition is actually checked:
  `ttrpg_validator.py 0.4/ --corpus <edition>=<dir> --corpus <edition>=<dir>`.
  A non-`EXTERNAL` side with no corpus is an ERROR — "not checked" must never read as "checked and
  fine". A side with no titterpig corpus is `EXTERNAL "reason"` and its unverifiable refs are counted
  and reported.
- **Three unit kinds** in `CONVERSION`: `MAP` (one correspondence — rename, revision, merge, split,
  introduction, omission, substitution), `REMAINDER` (the bulk disposition over everything not
  listed; `EXHAUSTIVE false` when the source hedges), `PROCEDURE` (+`CONVERT … UNCHANGED / SCALE n
  [OVER d] / RESTATE / MANUAL "…"` — values on a sheet, not entities). Plus `GUIDANCE { ENTRY … }`
  for prose, tagged with `CONCERNS` (gated, side-qualified, may name both sides) and `TOPICS`
  (ungated free strings for subsystems with no DEF).
- **Adopt the document's own disposition vocabulary**, declared in `DISPOSITIONS` as DEFs; an
  undeclared tag is a coherence error. If the source declares none, the bridge has none, and its
  `MAP`s carry no `DISPOSITION` (optional on a `MAP` from 0.6, DECISION-67; a `REMAINDER` needs one).
- **Untyped referents** (a plain `"Name"` instead of `^"Name"`) are legal for things the corpus has
  no DEF for, but the validator WARNS if the name would have resolved. A genuine cross-category
  collision gets `FIAT "reason"`.
- **`ALIASES`** reconciles a name the DOCUMENT uses with the one its edition uses
  (`ALIAS ^"Contract Patron" FOR DESTINATION ^"Level 9: Contact Patron"`) — the alias name then
  resolves on that side, so units keep the document's wording. For genuine document/edition
  disagreement only, never to force a wrong correspondence through.
- **Gates:** `titterpig-mastra/scripts/bridge/gates.sh` — validator + coverage + verbatim.

Worked examples: `titterpig-dsl/bridges/0.6/` (rich: SRD 5.2.1; sparse: ArM5 Appendix I) and the
`tests/good.bridge` / `tests/bad.bridge` fixtures.

## Migrating a system to a new SPEC_VERSION

The recipe that worked for l5r5e, tor2e, vtm5e, and draw-steel (see `titterpig-mastra/RESUME.md` for
the full write-up and live loose threads):

1. **Version dirs.** Freeze current content in a `<contentver>/` dir; create the new `0.4/` from it,
   renaming the version segment. Content `VERSION` stays the game's own; `SPEC_VERSION` is separate.
2. **Metadata.** Add `SPEC_VERSION "0.4"` and bump `VERSION` on every header. Watch for versions that
   live only in `DEPENDS_ON … VERSION` pins — those files still need a standalone `VERSION`, and pins
   updated. Beware false-positive `VERSION` matches inside keywords (`REVERSION`, `COTERIE_VERSION`).
3. **Hash IDs.** Lengthen any `#id` under 16 chars to ≥16, consistently corpus-wide.
4. **Undefined referenced types.** Define types referenced via `EXTENDS`/`APPLIES TO`/`LIST OF` but
   never defined — usually in core. If it's a genuine content omission the owner must resolve, flag it.
5. **`APPLIES TO` → `EXTENDS`.** Where a named *instance* uses `APPLIES TO [^"Type"]` to mean "is a
   Type" (has a stat block), convert to `EXTENDS`. Leave trait/scope uses. Per-case; validate after.
6. **Stale-hash `EXTENDS`.** `EXTENDS #deadhash ^"Name"` with a resolvable name → drop the dead hash
   (by-name is canonical). Hash-only `EXTENDS #dead` needs the intended target found.
7. **Validate** to 0/0.
8. **Commit** (see below).

## Git / commit conventions

- **Per-repo identity** — these clones carry no default git identity. Set:
  `Jordan Peacock <jordan@sortilege.online>`.
- **Push flow:** `git pull --rebase --autostash origin main && git push`. The remote frequently
  advances (Jordan pushes from elsewhere) and clones carry pre-existing whitespace/line-ending noise,
  so `--autostash` matters.
- Clone via SSH: `git@github.com:sortilege-inc/<repo>.git` (no `gh`/HTTPS).
- Commit/push only when the user asks.

## Pre-commit checklist

- [ ] All mechanical data structured (nothing in strings or comments)
- [ ] Correct file type for the content (query test)
- [ ] `NAME` / `VERSION` / `SPEC_VERSION` / `RELEASE_DATE` present
- [ ] Hash IDs opaque, ≥16 chars, unique — on everything referenced
- [ ] Every `^"Name"` / `#hash` / `EXTENDS` / `APPLIES TO` / `DEPENDS_ON` resolves
- [ ] One keyword-and-structure pattern per entity type (no internal inconsistency)
- [ ] Errata in overlay files, not comments
- [ ] Flavor prose in `.lore`, mechanics in `.ttrpg`
- [ ] Deliberate deviations marked `FIAT "reason"` — and nothing else silenced
- [ ] Validator reports 0 errors / 0 warnings (or every remaining finding is a flagged owner-decision)
- [ ] **Source-coverage gate passes** (`coverageAudit.ts` exits 0) — every enumerable source unit is
      covered or deferred/excluded-with-reason; `sources.json` in sync. Validation ≠ completeness.
