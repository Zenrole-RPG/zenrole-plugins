# Adventure package reference

## The format

File, folder and field names stay exactly as given here. Write the game package in English, including translated tables and handouts.
Keep proper names, and keep the original wording beside the English where the wording itself is evidence — an
inscription, a riddle, a pun. The table may play in any language: the GM is told which and narrates in it.

```text
<folder>/
  manifest.yaml
  introduction.md
  overview.md
  standing.md
  presentation/    public facts and localized texts, outside the game package
  subjects/        Subjects — may be grouped in subfolders for whoever browses
  definitions/     formats 7, 8 and 10: the files the ruleset reads, and nothing else — under the name the manifest gives
  map-art/         optional public board backgrounds, one file per setting
  triggers/        triggers, one file each; often empty
  doubts.md
```

**`manifest.yaml`**

```yaml
format: 5
id: salt-quay
title: "Salt Quay"
revision: 1
system: "the system's name, and its edition when the source states it"
visual_context: "Optional public setting for artwork, e.g. a fogbound 1890s fishing port."
sources:
  - id: adventure
    title: "the document's title"
    bytes: 235
    sha256: 9ae45fbc80ac0b1e009874750caf67533c6b6a90a4e7ebf9188d21d66a32b312
introduction: introduction.md
overview: overview.md
standing: standing.md
prepared_by: "skill version and model; no personal data"
```

In format 5, `title` and `system` are what the GM is told of the campaign it is running and the game it is
played in.

An adventure prepared for a ruleset package is of **format 6**: format 5 with the declaration the package gives
you, copied exactly — it names the very version your definitions were read by, and a campaign is played by that
one.

```yaml
format: 6
ruleset:
  id: "the package's identifier"
  version: 1
  digest: "64 hexadecimal digits"
```

One that also carries definitions is of **format 7**: format 6 with the folder they are in. Every file below
that folder is a definition, so nothing else is kept there, and a format-7 package has at least one.

```yaml
format: 7
definitions: definitions
```

An adventure with a starting clock uses **format 8** in place of 6 or 7. Keep the ruleset
declaration and the definitions folder if there is one. The package's forms give the shape of
`start` and `due` and the allowances for notices. Each notice is due strictly after the start.
The list is optional. For a game counting days and whole hours:

```yaml
format: 8
clock:
  start: {day: 1, hour: 21}
  notices:
    - due: {day: 2, hour: 4}
      note: The ferry is due to leave.
```

Use **format 10** for adventures with lookup-only Subjects. Keep the introduction, overview
and standing text. Preserve any ruleset declaration, definitions and clock as above.
Definitions and a clock each require a ruleset. Earlier formats ignore the new header key.

Set `lookup_only: true` in a Subject header to reserve all its chunks for the GM's
explicit directory, search and reading tools. Leave it out for ordinary material.
Its chunks cannot use `filed_under` or `travels_with`. Links remain available.
For example, a port scene can name the registry and say which vessel is missing.
The full register can be lookup-only. Check that the GM could find it by name
and from the situation without seeing its summary.

**A Subject** is a Markdown file under `subjects/` with a YAML header, followed by its chunks.

| Header field | Read by | What it is |
| --- | --- | --- |
| `id`, `title` | reference lookup and saved campaigns | A person's name is their title. |
| `summary` | reference lookup | Required. |
| `lookup_only` | reference lookup | Optional boolean in format 10. Defaults to false. |
| `other_names`, `descriptors` | reference lookup | The source's names and phrases for it. |
| `place`, `links` | the GM, when browsing | Optional: where it is, in words; identifiers of what it involves. |

**A chunk** is a level-2 heading followed by a YAML block, then the text for the GM.

| Chunk field | Read by | What it is |
| --- | --- | --- |
| `id` | the engine; recorded campaigns; links | Unique in the package. Keep it across revisions for what continues; never give an old id to something else. |
| `description` | reference lookup | Required. |
| `source` | whoever checks | `document` (an id of the manifest) with `pdf_pages` (positions in the file, from 1), or `passage` for a text without pages; `note` for the printed page or a remark. What you add yourself is marked `preparation`, with the reason. |
| `filed_under` | the engine | Optional. Subjects this chunk is also offered under, besides the one it lives in. |
| `travels_with` | the engine | Optional. IDs of chunks this one accompanies, one step only, as space allows. State the condition for any consequence so the GM can tell whether it has happened. |
| `status`, `known_by` | the GM | Optional, each one text: how to treat the information (true at the start, someone's belief, conditional), and who knows or can perceive what. `known_by` is not a permission. |

An example of the form, from an adventure invented for it — one body with two ways in. The ledger is found in the
customs house, and is needed again wherever the table puts its dates to someone:

````markdown
---
id: customs-house
title: "The customs house"
summary: "The customs building on the quay, shut at night and watched by Jonas, a thin watchman deaf in one
  ear: how to get in, what the records room holds, and the ledger that shows who signed for the salt cargoes
  that went missing."
---

## The customs ledger
```yaml
id: customs-house.ledger
description: "What the ledger proves and does not prove: the three salt cargoes written off as lost, their
  dates, Corina Vaz's signature on each and the different hand on the third; what Corina and Captain Ramiro
  answer when someone shows them the book or quotes the dates."
source:
  - document: adventure
    pdf_pages: [21, 22]
filed_under: [corina-vaz, ramiro]
```

(the text for the GM)
````

At the customs house the table reaches it through the place. Weeks later, at Corina's dinner, a player says "I
put the three dates to her": nothing names the customs house. Corina's summary says she signed for the lost
cargoes. Filing the ledger under Corina too makes that route explicit. Its description
should still tell a reader what the ledger establishes about her.

**A trigger** is a Markdown file under `triggers/`: a YAML header with `id` (unique in the package), `title`,
`when` (read with the title when offered), `once` (`true` when it happens a single time;
left out otherwise) and `source` (as a chunk's), then the text for the GM.

**`doubts.md`** — what the source leaves open or contradicts: where, the readings, what each changes. A doubt
that changes how a chunk is played is also said in that chunk.

Keep originals outside the release and use their actual byte counts and SHA-256 digests.
Inspect page images where tables, columns and maps carry information. Cite the source page.

## Battle preparation

Read the target release's forms. A GM should be able to open the scene from its
encounter id, adjust for what happened in play and start initiative only if a fight
breaks out. Keep that id, the map id, enemy references and alternate entrances with
the scene. If the ruleset lacks a form, put the missing setup in GM notes and
report what still needs manual placement. Never invent package fields.

- Prepare the major battles first, then optional fights, ambushes and reinforcements.
  Resolve every enemy to a working stat block. Use exact catalog ids for unchanged
  creatures and prepare adventure definitions for unique or modified ones. Give
  counts, sides, positions and any conditions for later arrivals. Preserve rolls
  and choices for play. For random tables reuse maps and formations by environment.
- Follow the printed map and scale wherever supplied. Where missing, design the
  grid and obstacles from the narrative. Mark inferred staging in review notes.
  Keep approaches, exits, cover, sight lines and movement plausible. Suggest
  passable party starts the GM can change. Check placements against the terrain,
  including alternate approaches. Preserve distances, obstacles and relevant
  conditions in prose for play with the grid off.
- When the current model has image generation and the ruleset supports backgrounds,
  generate one per distinct tactical setting without asking for individual approval.
  Use an original overhead composition with consistent lighting, materials and scale.
  Fill the board edge to edge in its aspect ratio. Align landmarks with cells and
  leave tokens legible. Omit grids, labels, creatures, door states and secrets.
  The entire image is public even under fog. Use a neutral filename in `map-art/`.
  Compare the image with a grid and terrain overlay before delivery. Correct any
  misleading geometry. Keep mechanical obstacles even when painted.
- Without generation, finish the same setup with visible terrain and omit missing
  image references and drawing overrides. If generation fails, keep the board usable
  and report the gap. Check the packed file size and report which encounters,
  shared maps and backgrounds were prepared, plus any unresolved enemies.
