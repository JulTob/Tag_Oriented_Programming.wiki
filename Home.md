# Tag-Oriented Programming (TOP)™
> - A syntax-first orientation for programming
> - Strong focus on contracts and verifiability

$$
\color{gold}
\text{
Compose semantic layers on one stable object identity.
}
$$

---
<!-------
* **📜 0. Rules**: the settled statements, numbered (for example `0.5-R3`).
  These are locked.
* **📚 Explanation**: plain teaching text and examples.
* **📔 Consequences**: what follows from the rules, and the conflicts.
* **📖 Ideas in flow**: open points. Only you write here; proposals come
  through STEPs.
---->


Top is:
> - clear before clever
> - readable before dense
> - explicit before magical
> - semantically strong before syntactically fancy
> - orthogonal before tangled
> - contract-aware, with real obligations
> - practical



**TOP** is a programming paradigm: a Target keeps its identity while Tags
add meaning, roles, and capabilities, that cut across
ordinary class hierarchies. 

Where traditional code asks *"what is this
object?"*, TOP asks *"what is this object for, here?"*, and lets the answer
grow and evolve as the program develops. 


A core inspiration is tabletop character creation. There, species, class,
background and feats are independent choices, and the character sheet is
what they compose.

```python
from TopKit import Tag, Record, Action, Underlay, Pre

class Character:
    def __init__(self, name, level):
        self.name  = name
        self.level = level



class Elf(Tag):
    #-- Elf is a Tag that provides context to a Character object. --#
    
    #-- Elfs are known for their mastery of the Light spell. 
    #--- All members of the Elf species know it, 
    #--- so we can add it to their list of known spells
    @Record
    def spells(agent, known_spells):                 
        #-- piles up with other Tags
        return (known_spells or []) + ["Light"]




class Wizard(Tag):
    @Pre
    def Can_Study(agent):
        return agent.level >= 1

    @Record
    def spells(agent, known_spells):
        return (known_spells or []) + ["Magic Blast"]

    def Attack(agent):
        return f"{agent.name} casts {agent.spells[-1]}"

class War_Caster(Tag):
    @Pre
    def Is_A_Caster(agent):                    # synergy: needs Wizard
        return agent in Wizard

    @Action
    @Underlay
    def Attack(agent, underlay):
        return underlay() + " while holding a shield"

ari = Character("Ari", level=3)
Elf(ari); Wizard(ari); War_Caster(ari)

assert ari in Wizard                           # active membership
assert ari.spells == ["Light", "Magic Missile"]
assert ari.Attack() == "Ari casts Magic Missile while holding a shield"
assert ari.Wizard.Attack() == "Ari casts Magic Missile"   # the view after Wizard
```

Read [`TopKit/GUIDE.md`](TopKit/GUIDE.md) for the patterns, and run
`examples/dnd_character.py` and `examples/biome.py` for the long form;
`examples/fleet_patching.py` and `examples/crew_access.py` for the design
patterns Pins and published members give you.

## This repository

| Path | What | License |
| --- | --- | --- |
| [`spec/SPECIFICATION.md`](spec/SPECIFICATION.md) | **The Specification**, written in rings from the kernel outward. The source of truth. | CC-BY-4.0 |
| [`TopKit/GUIDE.md`](TopKit/GUIDE.md) | **The Guide**: TOP for people, pattern by pattern. Start here. | Apache-2.0 |
| [`TopKit/`](TopKit/) | **TopKit**, the Python reference implementation (the T is the Tag in T.O.P.). | Apache-2.0 |
| [`TopKit/CONTRACTS.md`](TopKit/CONTRACTS.md) | **The Contracts Guide**: gates, promises, membership and error control, aboard a starship. | Apache-2.0 |
| [`TopKit/FIELDS.md`](TopKit/FIELDS.md) | **The Fields Guide**: populations, partitions and the algebra between them. | Apache-2.0 |
| [`tests/`](tests/) | The conformance suite, the examples and every document block, the oracle (an independent model of the paradigm checked against the kit on a random walk), and the differential fuzzer (the same random programs on two versions of the kit, transcripts compared). | Apache-2.0 |
| [`examples/`](examples/) | A D&D character sheet, a mix-and-match biome, a drone fleet patched through Pins, a starship crew under published members. Each is a set of design patterns. | Apache-2.0 |
| [`benchmarks/`](benchmarks/) | The runtime budget: reads, calls, tagging, memory. | Apache-2.0 |
| [`steps/`](steps/) | **STEP**s, Standard TOP Enhancement Proposals. | CC-BY-4.0 |
| [`RELEASING.md`](RELEASING.md) | How TopKit reaches PyPI, and what to check first. | Apache-2.0 |

The **Specification is the source of truth.** TopKit demonstrates it and
must perform as the Specification describes; any gap in TopKit is TopKit's
to fix, not a change to TOP.

## Using TopKit

```
pip install .                         # or: PYTHONPATH=. python3 ...
PYTHONPATH=. python3 -m unittest discover -s tests -t .
PYTHONPATH=. python3 benchmarks/bench.py
```

Python 3.10 or later, no dependencies. TopKit is built so that an Agent's
attribute reads and Action calls cost what they cost on a plain object;
tagging is the slower, rarer act.

## Conformance

An implementation in any language is welcome. "TOP-conformant" means it
preserves the observable semantics in the Specification, ring by ring, and
passes the conformance suite. See [`CONFORMANCE.md`](CONFORMANCE.md). The
**TOP Verified** mark is granted by the steward, so the standard stays
meaningful.

## Governance & contributing

TOP is led by a **Director**, with a path to shared governance; see
[`GOVERNANCE.md`](GOVERNANCE.md). Propose changes through the **STEP**
process ([`CONTRIBUTING.md`](CONTRIBUTING.md)); every decision is recorded,
in the open, with its reason.

## License & trademark

Code is **Apache-2.0**; the Specification and STEPs are **CC-BY-4.0**.
"Tag-Oriented Programming", "TOP", and "TopKit" are trademarks; see
[`TRADEMARK.md`](TRADEMARK.md). You may implement the paradigm freely; the
marks identify the official spec and conformant implementations.

© 2026 Julio Toboso.


<!--- Review from claude. Todo: review and verify later. Saved here for storage and review later. 
**0. Tag-Oriented Programming** *(chapter head: TOP on one page)*
*Purpose:* what TOP is, in your words, with links to 0.1 to 0.7.
*Contents:* the definition (I2; the question of "orthogonal" is f6); the
question TOP asks (I3); utility without changing identity, and semantic
increments (I1); membership and contracts governing the substrate (C1); the
target: a thinking system that turns complex systems "into an intuitive
syntax" (T4); what TOP is for (T8).
*Sources:* 4145193 spec:5-34 and :794; `tIN4.md:1-40`; `vBCG.md:1-60`;
`Cx-0407`, `Cx-0623`, `Cl-TOP-0930`.

**0.1 The Ideal** *(what TOP should and should not be)*
*Contents:* the design priorities (I5); what TOP should not become (I6); the
Commitments (I13), starting from the June set and the Manifesto's ten, with
main's changes listed for ruling; paradigm, not library (I4); multiparadigm
(I10); Ada-like rigour (I12); monotonic by design, "utility beats theory"
(I14); a thinking model over computing (I16); teach it and sell it (O6).
*Sources:* 4145193 spec:149-166, 772-794; alpha MANIFESTO.md:130-160;
`3iPr.md:24-49`; `Cx-0323`, `Cx-0623`, `Cx-0722`, `Cx-0709`.

**0.2 The Language of TOP** *(glossary and mottos)*
*Contents:* every TOP word with its definition, its first use and the words
it replaced (L1-L15). This covers Tag, Target (any variable, L2), Agent ("a
concrete, acting expression"), Field, Base/Shape and over/under, Geometry and
Form, Layer/Overlay/Underlay/Visible Overlay, the contributions mnemonic,
Imprint, ser/estar, Agency, crunch, Pin, and the mottos. One rule from you
belongs at the top: "Redefining common words is not very sportsmanlike"
(O6).
*Sources:* 4145193 spec:173-241, 340-369; `tIN4.md:250-340`; `SoZa.md:20-70`
and `RILY.md:55-75` for the older words; `Cx-0407`, `Cx-0722` (08-01
Geometry).

**0.3 The Model** *(how TOP behaves, language-neutral)*
*Contents:* identity and the two truths (M1); membership, empty Tags, the
Agent and Layering laws, closed upward, "is" versus "has been" (M2-M4);
Fields (M5); hidden layering and Form (M6); reapply (M7); order and
incremental design (M8); the Underlay (M9); Records, Reports and Operations
(M10, M11); access forms (M12); Rip, Rogue Agents, the duals, deletion
(M14-M16, M22, M23); failure and the tagging sequence (M17, which needs your
ruling, f4); Pins (M21).
*Sources:* 4145193 spec:36-760; main spec Rings 0-3 for the rules added since
(each marked with its STEP and whether it was ruled); `Cx-0623`, `Cx-0722`.

**0.4 Syntax** *(syntax modularity)*
*Contents:* TOP gives syntax, not only meaning (S1, S2, T2-T6); one canonical
act and sugar that keeps the same meaning (S4); examples show meaning (S5);
spellings may differ, laws may not (S6); what every language profile must
provide: a native spelling for every act, a blank-looking Tag, the program
owning the names (S7, S8); markers (S10); the bound on syntax: "resist adding
syntax faster than meaning" (S19); modular application and refactoring, one
Tag for one job, kits as namespaces (S15-S17).
*Sources:* `SoZa.md:3-5`; `x96m.md:28`; `vBCG.md:129-133, 198`; `sZ59.md:720-759`;
`tIN4.md:495-520`; 4145193 spec:283-302, 644-645, 762-778; 4145193
CONFORMANCE.md:22; alpha PYTHON_PROFILE.md:1-20 and CONFORMANCE.md:24-31;
main spec §0.8 as the current Python table (which moves to chapter 1).

**0.5 Contracts** *(contracts as behaviour control)*
*Contents:* membership and contracts govern the substrate (C1); conditions
as guardrails at tagging time (C2); strict booleans (C6); conditions layer
like any contribution (C5); contracts stay alive at later taggings (C7);
Forward-Post, Backward-Pre (C8); weakened promises diagnosed (C9);
truthiness, soundness and published members: contracts decide who acts
(C11); the factory and the repair queue (C12, read together with M17);
constraints and exclusivity (C4); failures name the broken rule (C14);
refactoring by Tag without fear (C10).
*Sources:* 4145193 spec:797-1004 (the whole Conditions chapter); `tIN4.md:305-320`;
`DIXg.md:905-915`; main spec Ring 2; STEP-SPEC-4, 10, 12 (your quoted
words).

**0.6 Conformance**
*Contents:* what an implementation must do, rebuilt on whichever structure
you choose in d. It includes the "TOP Verified" mark (4145193
CONFORMANCE.md:30), the June test names as a checklist of claims
(4145193:tests/test_tagkit.py), and the split between law tests and
profile tests (main CONFORMANCE.md:27-28).
*Replaces* the current wiki page "Conformance".

**0.7 TOP among Paradigms** *(and origins)*
*Contents:* origins (O1); comparisons (O2; main spec:1401-1425; the June
overlaying bullet); TOP with OOP: the table and "OOP owns inherent structure;
TOP owns semantic context" (I7, I8).

**0.a Archive** *(index page)*: frozen texts, never edited, each headed by
its source and SHA:
* **0.a1 The Original Guide (28 June 2026)**: 4145193:spec/SPECIFICATION.md,
  verbatim, all 1,004 lines.
* **0.a2 The June Canon (22 June 2026)**: `C/4a6531d3/tIN4.md:1-620`, the
  part you marked "--- Up from Here: Canon ---", plus OfZG (06-26 15:26) for
  the text before the partly accepted diff.
* **0.a3 The First Guide (March–April 2026)**: your own passages from
  `C/67186d6c` (SoZa 3-5; x96m and RILY Parts 0-6; 3iPr 1-160; the vBCG head
  and lines 3466-3596). The pasted assistant drafts go in a labelled
  appendix.
* **0.a4 The April Rulings**: `C/-3a10d2b3/sZ59.md`, the DECISION and
  QUESTION lines.
* **0.a5 The Manifesto (5 August 2026)**: 54d50dd:spec/MANIFESTO.md, verbatim.
* **0.a6 Using TOP in GenLegend (July 2026)**: `C/3f6a5af4/Lhqq.md`, your
  re-edit of the TagKit Doctrine.
* **0.a7 Your own lines from the D&D documents**: the Vademecum pillars
  (`990V.md:10-18`) and the naming law (Conventions.md:37-44).

**0.s The Current Specification** *(the 4 September text, under review)*
*Purpose:* the current law for the kit until the canon replaces each part.
It carries a banner: "Derived text (30a3aa5 and later). Each departure from
0.a1 is listed in r.1 for ruling."
*Replaces* the current wiki page "Specifications". It must be refreshed from
main after the in-flight branches land (e5).

---

**1. TopKit for Python** and its chapters: see section c.

**x. Examples** *(index)*
* x.1-x.4: keep the current pages (code by Claude, from `examples/*.py`),
  each headed "current kit".
* Candidates to add: the elemental monsters from the alpha guide ("Build from
  meaning, with no class jungle"); the two-axis Alignment you called "an
  excelent example of TOP" (`Cx-0722`, 08-06); GenLegend's "the sheet is read
  from the Tags" (Decree 0009, Dialog 0026); the Harper/Affinity split
  (4145193 spec:476).
* Rule: every python block runs, or it is marked as not running.

**p. Process** *(the Curia of TOP)*
* **p.1 Governance**: GOVERNANCE.md, verbatim (your text), plus a1.
* **p.2 Contributing, and how to propose a change to the canon**:
  CONTRIBUTING.md (your text) plus a3, and the CODEOWNERS line "The
  Specification changes only by the steward, through an Accepted STEP."
* **p.3 STEPs**: steps/README.md and the template (your text, already on the
  wiki), the register of every STEP with its status, and the change of
  "Deployed" to mean "in the wiki, at SHA …".
* **p.4 Rules for agents**: built from `/Users/tbs/Downloads/AGENTS.md`
  after your edit. Include: never push to the wiki; never fill a STEP
  Decision; quote with `sha:path:line`; a STEP author field names who drafted
  the STEP; human-readable prose first.
* **p.5 Trademark and Licences**: TRADEMARK.md (your text), plus the two
  licences.

**r. Records**
* **r.1 Changes since the Original Guide**: the drift register, one row per
  idea from `recovered-ideas.md`, with its status on main, the commit, and
  whether you ruled on it (your words, a blanket approval, or nothing).
  Every open row is a decision for you.
* **r.2 Open questions**: section f, then later questions as they arise.
* **r.3 Reviews**: REVIEW-2026-09-04 (Claude's) and the 4 September PR #3
  description, both labelled; PERFORMANCE-2026-09-24 moves to 1.i2.
* **r.4 Sources of the recovery**: the table at the end of
  `recovered-ideas.md`.
* **r.5 Origins**: the first TagKit (`C/-1f3303fe`), its AXIS, MULTIPLE,
  REQUIRES and FORBIDS, and your March brief.

---

## c. The TopKit chapters ("1.")

### c1. What "prescriptive" means

A prescriptive chapter states what TopKit **must** do, as numbered rules.
It is not a tour of what the kit happens to do today. Each rule:

* says one observable behaviour in one sentence ("TopKit refuses …", "After
  … the Agent …");
* names the canon rule it implements (for example "Canon: 0.5-R3"). A rule
  with no canon behind it is a **profile rule** and is marked so (Python
  only, not a law of TOP);
* names the test or tests that check it (`tests/test_topkit.py::Class::test`);
* gives the Python spelling;
* says since when it holds and through which STEP.

A template:

```text
1.1-R4  A Postcondition that fails at tagging leaves the Tags applied
        and the Agent defective; the call raises its named failure.
        Canon: 0.5-R?  ·  Test: tests/test_topkit.py::<class>::<test>
        Spelling: except Postcondition.<Name>  ·  Since 0.2.0a2 (STEP-SPEC-4)
```

The direction is "the code adapts to the book". If a test and a rule
disagree, the kit is wrong unless you rule otherwise. A rule with no test is
listed as a gap. If the kit does something no rule states, it is either
written up as a profile rule or removed, and you decide which.

### c2. How this relates to the current pages

The pages you posted on 30 September (1., 1.1 Contracts, 1.2 Fields, 1.i)
are copies of Claude's tutorials: TopKit/GUIDE.md (883 of 995 lines Claude's),
CONTRACTS.md (all Claude's) and FIELDS.md (all Claude's). They teach well but
prescribe nothing. Proposal:

* Keep each page and put a **📜 0. Rules** section on top. The tutorial text
  stays below as **📚 Explanation**.
* Move the tutorial body of "1. TopKit for Python: The Guide" to its own page,
  **1.g The Guide**. Page 1 then becomes the chapter head: what the kit
  promises, the Python profile (the spelling table, moved out of the spec's
  §0.8), and the public names.
* Check every rule against the canon. Where today's kit follows main's ring
  text rather than the canon (for example defective Agents against the June
  atomic rule, or Rip refusing to cascade), mark it **⚠ departs from canon,
  see r.1** until you rule.
* Correct one framing: CONTRACTS.md:5-7 calls contracts "one ring" and "the
  error control they give you". Under your vision they are behaviour control
  (C11). You may want different wording.

### c3. The chapters

| Page | Rules about | Main sources today |
|---|---|---|
| **1. TopKit for Python** | The Python profile: install, public names, the spelling table, version policy, what is law and what is profile | spec §0.8; README; IMPLEMENTATION_NOTES |
| **1.1 Contracts** *(exists)* | @Pre, @Post, @Imprint, @Requirement; strict booleans; soundness and `bool(agent)`; the `Contract` namespace; named failures; `Contract.Delete`; warnings | spec Ring 2; CONTRACTS.md |
| **1.2 Fields** *(exists)* | Membership, `in`, `for`, `Tag[:]`, `~Tag`, population algebra, weak references | spec §0.3, §2.5; FIELDS.md |
| **1.3 Tagging** | Applying, Form and Bases, the tagging sequence, reapply, inputs, rollback | spec §0.4-0.6 |
| **1.4 Contributions** | Actions, Records, Reports, Operations, @Underlay, overwriting | spec §1.1-1.4 |
| **1.5 Publication and Access** | @Secret and @Public, the three access forms, `Tag[agent]` | spec §1.5, §1.7 |
| **1.6 Flags** | @Flag, `Keyword`, words | spec §1.8 |
| **1.7 Pins** | @Pin, what lands where | spec §1.9 |
| **1.8 Rip, Deletion and Scope** | Rip, Rogue Agents, @Delete, deletion tiers, Scope, At_Exit | spec §0.7, §1.6, Ring 3 |
| **1.9 Display and Queries** | Format specs, `Outline`, `Form`, `Tags`, `Apply`, `Contract` | spec §0.8 |
| **1.10 Python Edges** | Threads, copying and pickling, `type()`, raw side effects | spec Ring 4 |
| **1.e Errors and Warnings** | Every error and warning, with the rule it guards | spec Failure model |
| **1.g The Guide** | Tutorial (not normative) | TopKit/GUIDE.md |
| **1.i Implementation** *(exists)* | Not normative: module map, design choices, what was removed from 0.1 (keep the list of removed sugar; it bears on 0.4) | IMPLEMENTATION_NOTES.md |
| **1.i1 Verification** | Oracle, fuzzing, benchmarks: how the rules are checked | alpha STRESS_TESTING.md; tests/ |
| **1.i2 Performance (24 September 2026)** | Record | PERFORMANCE-2026-09-24.md |
| **1.i3 Releasing** | Steps only the Director runs | RELEASING.md |
| **1.i4 Changelog** | If it moves (f9) | CHANGELOG.md |

Later languages get the same layout as new chapters: **2. AdaTag** (from
STEP-ADA-1, issue #5) and **3.** Java. This is your Desk model:
"A Desk is a standing area of the project — the Spec Desk, the Process Desk,
the Ada Desk" (steps/README.md:26).

---

## d. The rings: what is wrong with them, and options to replace them

This section lays out choices. It decides nothing.

### d1. What the current rings get wrong against your vision

1. **No one decided them.** They came in with 30a3aa5 (Claude, 2026-09-04),
   inside a kit PR (#3) that has no comments. No STEP proposes rings, and the
   word is absent from everything you wrote and from the review before it.
   Your rule was: "The Specification changes only through a Cleared — and
   ultimately Deployed — STEP." (CONTRIBUTING.md:21).
2. **Contracts are an outer layer that can be left off.** "Everything in an
   inner ring holds without the outer rings." (spec:20) and "a Ring 2
   implementation also satisfies Rings 0 and 1" (CONFORMANCE.md:10). Read
   together, these allow a "kernel-only TOP" with no contracts. In June,
   contracts were half of what TOP is: "TOP governs the substrate over OOP
   with membership and contracts." (4145193 spec:15). Conformance required
   "tag-time **`@Pre` / `@Imprint` / `@Post`**" with no levels (4145193
   CONFORMANCE.md:18). Conditions sat in the same contribution table as
   Actions (4145193 spec:351).
3. **The claim is not even true of the text.** Ring 0 depends on Rings 1-3.
   Its plain loop is "its sound members, §2.5" (spec:94). Its tagging
   sequence is built from the gate, Record builders and the promise
   (spec:163-193). Rip talks about conditions and Scope (spec:225-251).
   **(Interpretation)** Contracts already shape behaviour throughout, and
   the rings hide that. In your words: "soundness is an holistic property"
   (STEP-SPEC-10:130).
4. **Syntax was put inside the kernel instead of being a module.** §0.8
   (d258d3b) puts a "| Act | Python spelling |" table inside Ring 0
   (spec:261), and Ring 0 conformance requires "native spellings for every
   Tag-level act" (spec:1343-1344). Python mechanics became law: `__contains__`
   and the MRO (§1.8), `__del__` (§3.2), `copy.copy` (Ring 4). That is the
   opposite of "Examples show intended meaning. / They do not freeze one
   permanent spelling." (4145193 spec:769-770) and of the alpha profile rule
   "They are **not** part of the normative Specification."
   (PYTHON_PROFILE.md:8). STEP-ADA-1 found the cost: "Ring 0 laws risk being
   read as Python folklore".
5. **Profile conveniences became laws.** Pins, Scope and the spelling table
   were listed in alpha CONFORMANCE.md:26 as "**not** required for TOP
   conformance". On main they sit in Rings 0, 1 and 3.
6. **The syntax element is gone from the purpose.** The ring text has no
   place for what TOP is for. "into an intuitive syntax", "the syntax and
   mindset", "syntax identity" and "multi-semantic syntax" have no home in
   any ring (see "The answer in brief" in `recovered-ideas.md`).
7. **The ring maps disagree.** Where populations and @Requirement belong
   differs between spec:1365-1372 (Ring 1) and CONFORMANCE.md:16 (Ring 2).
   The tests' Ring 4 is "Access and queries" and their Ring 3 holds Rip
   (tests/test_topkit.py:6-7), while the spec puts Rip in Ring 0 and Edges in
   Ring 4.
8. **Contracts are renamed.** "Conditions are TOP's contracts." (4145193
   spec:801) became "Conditions are TOP's quality control." (spec:889), and
   the kit guide calls them "the error control they give you"
   (CONTRACTS.md:7).
9. **Ordered by dependence, not by meaning.** The rings sort rules by what
   they need to work. Your own document plan sorted by meaning: "A manifesto,
   a technical, and then specific guides and implementations." (`Cx-0722`,
   08-05).

### d2. Option A: two axes, laws × spellings

*The idea:* the canon holds the **laws**, written in a neutral language
without any spelling. Each language chapter holds the **spellings** for those
laws. Contracts are part of the core laws, not a ring.

| Where | What goes there |
|---|---|
| 0.3 The Model + 0.5 Contracts | One body of laws: identity, membership, layering **and** contracts. No levels; every law is required (as in June). Each law has an ID. |
| 0.4 Syntax | The **syntax laws** every profile must meet: one canonical act; sugar keeps the same meaning; every Tag-level act has a native spelling; a Tag looks blank; the program owns its names; an example shows meaning, not a fixed spelling. |
| 1. / 2. / 3. | Each language's spelling table, mapping every law ID to its spelling, plus optional sugar (for Python, this could bring back `<<`/`>>` or `|=` by STEP). |
| 0.6 Conformance | Flat: all laws, plus the syntax laws met by one profile. "TOP Verified for Python." |

*Faithful to:* 4145193 CONFORMANCE.md:22 ("Surface spellings may differ
between languages; the **semantic laws** must not."); spec:291 (sugar);
Manifesto Commitment 9; PYTHON_PROFILE.md:8; the Desks.
*Risk:* if 0.4 is thin, syntax ends up outside the law again. That is what
the two STEP-SPEC-19 drafts in Downloads did. The syntax laws must be
normative.

### d3. Option B: modules, which compose like Tags

*The idea:* TOP is a set of **modules**. Each one brings its own laws, its
own syntax and its own contracts, and they compose the way Tags do. A small
core module is the Base, and the other modules are Shapes over it. This
replaces "rings from the inside out" with "modules that stack
independently".

| Module (canon page) | Laws | Syntax (canonical + profiles) | Contracts (how conditions govern it) |
|---|---|---|---|
| Core: identity, membership, layering, contracts | M1-M9, C1-C9 | Tag(target), `in`, `for`, the card | gate, promise, soundness |
| Contributions | M10-M12 | Actions, Records, Reports, Operations | conditions as Layers (C5) |
| Publication | access forms, @Secret/@Public | profile marks ("allowed as a profile spelling") | published members answer only sound Agents (C11) |
| Lifecycle | Rip, deletion, Scope | `del Tag[agent]`, `with` | sticky conditions, Contract.Delete |
| Flags, Pins, Field algebra, Trials, Index … | each its own | each its own | each its own |

*Conformance:* "Core + the modules claimed", for example "TOP Core + Pins +
Flags, for Python". **The core includes contracts**, so contracts can never
be left out.
*Faithful to:* "Tags of different Domains are independent. Utilities and
methods stack independently." (`2aeB.py:39-40`); "Independent syntax identity
for Tags" (`vBCG.md:130`); "If a tag does many things, it probably should be
many tags." (`Lhqq.md:46`); "We should maybe implement the Kit concept as
namespaces." (`Cx-0722`); "como si cada parte fuera su propio API"
(`Cl-DnD/cbeeb2d0`); the Desks.
*Risk:* more structure to keep up. Dependencies between modules must be
declared (a Geometry of modules), and each module page needs all three
sections.

### d4. Option C: the Manifesto's layers, rings kept as an index

*The idea:* the smallest change from main. The documents are arranged by
meaning, following your Manifesto: **Intent** (0.1, 0.a5), then **Laws**
(0.3 + 0.5), then **Profiles and guides** (1.), then **Notes** (1.i, r.).
Inside the Laws, a dependency index like the rings may remain, but with
three fixes: contracts move into the kernel, §0.8 moves out to chapter 1,
and the claim "inner holds without outer" is dropped.

*Faithful to:* "The layers of documentation follow TOP itself: general
meaning first, then technical structure, then specific use."
(MANIFESTO.md:173-174); "The **Manifesto governs intent. The Specification
governs conformance.**" (alpha README.md:126); `Cx-0722` 08-05.
*Risk:* syntax is still the last layer rather than part of the core, and the
ring numbers live on in the kit's error messages and tests. It answers the
contracts complaint better than the syntax complaint.

### d5. What the three options share

All three: contracts are inside the core; the Python spelling table leaves
the law; there is a canon page for syntax; the archive (0.a) is frozen; and
the current text (0.s) stays as the kit's law until each part is replaced by
ruling.

---

## e. The move

### e1. Every current document

| Repository file (origin/main 4c69696) | Goes to | Notes |
|---|---|---|
| `README.md` | **stays** | Shorten it; absolute links to the wiki; it is the PyPI page |
| `LICENSE` | **stays** | |
| `spec/LICENSE` | **stays** (possibly renamed) | Covers the STEPs; wiki `_Footer` |
| `spec/SPECIFICATION.md` | **0.s The Current Specification** (wiki "Specifications", refreshed) | Remove from the repository after e5; change `pyproject.toml:37`; update the § citations in TopKit error messages |
| `CONFORMANCE.md` | **0.6 Conformance** | Rebuilt on the structure chosen in d |
| `GOVERNANCE.md` | **p.1 Governance** | Your text, verbatim |
| `CONTRIBUTING.md` | **p.2 Contributing** | Your text plus a3. GitHub shows a link to CONTRIBUTING in its UI; you may keep a one-line stub (f8) |
| `TRADEMARK.md` | **p.5 Trademark and Licences** | |
| `RELEASING.md` | **1.i3 Releasing** | |
| `CHANGELOG.md` | **stays**, or **1.i4** / GitHub Releases | f9 |
| `REVIEW-2026-09-04.md` | **r.3 Reviews** (archive) | Labelled as Claude's |
| `PERFORMANCE-2026-09-24.md` | **1.i2 Performance** | Update the docstring at tests/test_topkit.py:4762 |
| `TopKit/GUIDE.md` | **1.g The Guide** (from the current page "1.") | Tests read it (e2) |
| `TopKit/CONTRACTS.md` | **1.1 Contracts** (exists) | Tests read it |
| `TopKit/FIELDS.md` | **1.2 Fields** (exists) | Tests read it |
| `TopKit/IMPLEMENTATION_NOTES.md` | **1.i Implementation** (exists) | |
| `steps/README.md`, `steps/STEP-template.md` | **p.3 STEPs** (exists) | Leave a pointer in the repository if the STEPs stay |
| `steps/spec/STEP-SPEC-1…18.md`, `steps/ada/`, `steps/process/` | **stay** (recommended) | The proposal record (f7). Fix the "Author:" fields, which name you for STEPs Claude drafted |
| `CODEOWNERS`, `.github/*` | **stay** | Update the links and the `/spec/` rule |
| `pyproject.toml`, `TopKit/*.py`, `tests/`, `examples/`, `benchmarks/`, `.gitignore` | **stay** | |
| *(not in the repository today)* | **0.a1-0.a7** | From 4145193, the Cursor and Antigravity histories, and alpha 54d50dd |

### e2. Tests that run the documents

`tests/test_documents.py` runs every python block of `TopKit/GUIDE.md` (more
than 20 required), `CONTRACTS.md` (more than 15) and `FIELDS.md` (more than
8). Its rule: "A block that stops running is a change to TOP nobody decided."
`tests/spec_examples.py` does not read the spec; it is a port and needs no
change. There are three ways to keep `test_documents.py` working once the
guides live only in the wiki:

| Option | How | For | Against |
|---|---|---|---|
| **(1) Wiki submodule, pinned** | `tests/wiki` is a git submodule of `Tag_Oriented_Programming.wiki.git` at a fixed commit. The test reads the pages from there. Moving to a newer wiki version is a PR, and you review it. | Exact version, works offline after cloning, a page edit can never break `main` without being seen | Wiki file names contain `:` (for example `1.1-TopKit:-Contracts.md`), which breaks on Windows. Needs `git submodule update --init`. A renamed page must fail loudly with a clear message. |
| **(2) Test copies** | `tests/documents/*.md` are refreshed by a script from a pinned wiki commit; the test reads the copies | Simple; no submodule | A second copy that can drift. Needs a hash check against the pinned commit. |
| **(3) Fetch at test time** | The test downloads the pages for a pinned commit | No copies | Needs the network, and fails in odd ways. **Not advised.** |

Option (1) is my recommendation. Either way, the wiki pages keep the rule that
every python block runs, or the block is marked as not running.

### e3. PyPI and links

* The PyPI page is README.md (`pyproject.toml:12`). Keep it, with absolute
  wiki links. Its current links to `spec/…` and `TopKit/…` will break both on
  PyPI and on GitHub once the files go.
* `pyproject.toml:37` `Specification = …/spec/SPECIFICATION.md` must point to
  the wiki page (0.s, or 0. once the canon replaces it).
* TopKit error messages and docstrings cite spec sections (a4). Either keep
  the section numbers stable in 0.s, or re-point them to the "1." rule IDs. A
  user who meets an error should find the rule.
* `.github/ISSUE_TEMPLATE/step_proposal.md` and the PR template point to
  `CONTRIBUTING.md` and `steps/README.md`.

### e4. STEPs and the CHANGELOG

* **STEPs:** I recommend they stay in the repository as the proposal record.
  That keeps PR review and CODEOWNERS, which the wiki lacks. The wiki gets the
  process page (p.3) and a register. Moving them to the wiki would lose the
  review path.
* **CHANGELOG:** a kit artifact. It can stay (my recommendation; RELEASING
  needs it), or become 1.i4 plus GitHub Releases.

### e5. The four in-flight branches, and the order that loses no work

Each of these edits `spec/SPECIFICATION.md`, STEP files, kit documents and
tests:

| Branch | Tip | Edits |
|---|---|---|
| `Julio_Cl/vetting-fixes` → `Julio_Cl/vetting-fixes-build` (the first is an ancestor of the second) | bf058e6 → 2145d93 | spec, STEP-SPEC-6/7/14/17, GUIDE, CONTRACTS, IMPLEMENTATION_NOTES, RELEASING, tests |
| `Julio_Cl/deletion-followups` | 0b4b427 | spec, STEP-SPEC-18, CHANGELOG, CONFORMANCE, GUIDE, IMPLEMENTATION_NOTES, kit, tests |
| `Julio_Cl/field-rules` | e4e5e53 | spec, **new STEP-SPEC-19** (`in` answers for sound members), STEP-SPEC-4/9/12/13, kit, tests |
| `Julio_Cl/names-evolve` | b2b0dcb | spec, **new STEP-SPEC-20**, STEP-SPEC-12/14, kit, tests (the largest: +3,010 lines) |

They overlap: three of them edit `spec/SPECIFICATION.md`; field-rules and
names-evolve both edit STEP-SPEC-12 and `tests/oracle_topkit.py`; and
vetting-fixes-build and names-evolve both edit STEP-SPEC-14.

The order:

1. **Save what exists only on disk.** Your local checkout
   (`/Users/tbs/Desktop/Tag_Oriented_Programming`, branch
   step/spec-3-member-publication) holds 19 changed files and an untracked
   `TagKit/composition.py` that were never committed. Snapshot them first,
   for example as a WIP commit or a ref under `refs/wip/`. Your memory notes
   say the scratchpad is wiped between sessions. Copy the Cursor histories out
   too (0.a2, 0.a3), because Cursor may prune them.
2. **Freeze the documents on `main`.** No new edits to spec/, STEP or TopKit
   `.md` files except through these four branches.
3. **Rule on each branch's STEPs, one branch at a time,** then merge it or
   park it. I suggest this order, from smallest and oldest to largest:
   vetting-fixes-build (it contains vetting-fixes), then deletion-followups
   (STEP-SPEC-18), then field-rules (STEP-SPEC-19), then names-evolve
   (STEP-SPEC-20). Rebase each one on `main` after the previous merge. A
   branch you do not rule on stays parked, and it is re-proposed later as a
   STEP against the wiki.
4. **Fix the clashing numbers before the wiki register is made.**
   "STEP-SPEC-19" is the field-rules STEP and also the ring-redesign drafts in
   Downloads. "17" was the Index (great-cannon branch) and is now Flag words.
5. **Copy to the wiki at one recorded SHA.** Copy every document to its page,
   with a line "Copied from `<sha>:<path>`". Refresh the wiki's
   "Specifications" page: it was copied from 4c69696 and is already behind
   these branches.
6. **Switch the tests** to the wiki (e2), and run the full suite.
7. **Remove the documents from the repository in one commit**, together with
   the `pyproject.toml` URL, README links, templates, CODEOWNERS and the
   citations in error messages and docstrings.
8. **From then on,** a document change is a STEP, then your decision, then
   the wiki.

---

## f. Decisions for the Director

Each decision has two or three options and my recommendation.

1. **What "the canon" is.** (a) 4145193, the 28 June commit, as it stands;
   (b) the part of the 22 June draft you marked "Up from Here: Canon"; (c)
   both, frozen in the archive (0.a1, 0.a2), with new canon pages (0.) that
   you write from them. *Recommendation: (c).* 4145193 is what you committed,
   and the 22 June part is what you labelled canon. Neither should be edited;
   the living pages cite them.

2. **The status of today's ring Specification.** (a) It stays the kit's law,
   marked "under review", until each part is replaced by a ruling; (b) the
   June Guide becomes law at once, and the kit becomes non-conforming
   wherever it differs; (c) decide section by section now. *Recommendation:
   (a).* The kit and the tests follow it (tests/ is 8,638 lines on main, of which
   `test_topkit.py` is 4,870), and r.1 lists every
   departure for you to rule on.

3. **What replaces the rings.** (A) laws × spellings; (B) modules composing
   like Tags; (C) the Manifesto layers, with the rings as an index.
   *Recommendation, mine: (B), with A's rule that each module page states its
   laws, its syntax and its contracts.* It is the only option that puts both
   your pillars, syntax modularity and contracts as behaviour control, inside
   every unit. Choose (A) if you want fewer pages.

4. **Atomic tagging or the factory.** (a) Back to June: a failed condition
   leaves the Agent "exactly as it was"; (b) keep main: a failed gate rolls
   back, a failed promise leaves a defective Agent; (c) let the author choose
   per Tag. *Recommendation:* rule in your own words, because the factory
   sentence exists only in text Claude wrote (STEP-SPEC-4:97-99), and PR #3
   has no comments. If you keep (b), the canon should say why the June rule
   changed.

5. **Sugar and the canonical act.** (a) Restore the June rule: one canonical
   act, plus optional sugar that keeps the same meaning, with each sugar
   chosen per profile by STEP; (b) no sugar, native spellings only (main);
   (c) restore specific sugars now (`<<`/`>>`, `|=`, With/As). *Recommendation:
   (a).* Note that `|` now means population union, against your April ruling
   that `|` is not identity syntax.

6. **"Orthogonal".** (a) Keep "orthogonal before tangled", which you
   restored on Home today; (b) drop it, following your 29 July note "Some
   things like orthogonality no longer apply to TOP."; (c) reword it, for
   example "independent where possible; coupling made explicit" (from 9Gg9).
   *Recommendation:* rule on it explicitly, because two of your texts
   disagree.

7. **Where STEPs live.** (a) In the repository, reviewed through PRs (as
   now); (b) as wiki pages; (c) as Discussions. *Recommendation: (a).* Only
   the repository can review. "Deployed" then means "in the wiki at SHA …".

8. **Who may write to the wiki, and how it is enforced.** (a) Only you, by
   hand; (b) you, plus agents applying an exact change you quoted (your D&D
   rule); (c) agents freely, with you reviewing afterwards.
   *Recommendation: (b) for preparing changes, with you doing every push.* Tick
   "Restrict editing to collaborators only", add the agent rule (p.4) and a
   local push guard, and have the wiki log reviewed regularly.

9. **The CHANGELOG and the CONTRIBUTING stub.** (a) Keep CHANGELOG.md, and a
   one-line CONTRIBUTING.md pointing to the wiki; (b) move both to the wiki
   and GitHub Releases; (c) README and LICENSE strictly, nothing else.
   *Recommendation: (a).* Both serve tooling. The paradigm text still leaves
   the repository.

10. **Tests that read documents.** (a) Wiki submodule, pinned; (b) test
    copies; (c) fetch at test time. *Recommendation: (a).*

11. **Page markers.** (a) Adopt the Mythos markers (📜 Rules, 📚 Explanation,
    📔 Consequences, 📖 Ideas in flow), and settle "book" versus 📜 for the
    lock; (b) use plain headings. *Recommendation: (a)*, since you already
    run a wiki this way.

12. **Words you are reported to have said but nobody can show.** Confirm or
    strike each one: the purpose sentence "natural syntactic evolution …"
    (T7); "the main error is the ring model" (STEP-SPEC-19 v2:23); the Q1
    decision "Post quarantines"; the repository split in MIGRATION-PLAN.md;
    the factory sentence (STEP-SPEC-4); "all changes approved" (PR #3); and
    the rulings recorded only in memory notes (`in` means sound members, `|`
    means population, names evolve freely, `with` is for trials).
    *Recommendation:* confirm them in STEPs. Until then, the wiki quotes none
    of them as yours.
--->

---
### Index

| Prefix | What |
|---|---| 
| **0.** | The paradigm: the canon | 
| **0.a** | Archive: frozen original texts, verbatim | 
| **0.s** | The current Specification text, under review | 
| **1.** | TopKit for Python, prescriptive 
| **1.3** | [Presence: a name at an Agent](./1.3-TopKit:-Presence) |
| **1.i** | TopKit implementation (not normative) | 
| **2.** | for Ada |
| **3.** | for Java |
| **{n}** | one chapter per language Desk |
| **x** | Examples | 
| **p** | Process: how the project works | 
| **r** | Records: drift register, open questions, reviews, sources | 

