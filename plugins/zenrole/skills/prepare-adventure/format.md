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
  portraits/       optional public participant portraits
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
| `lookup_only` | reference lookup | Optional boolean in formats 10 and 11. Defaults to false. |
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

## Board preview

When the system supports public portrait scopes, use its documented participant
fields to bind an individual or shared appearance by key or adventure filename.
For example, put `watch.webp` directly in `portraits/` and write
`portraits: {town.guard: watch.webp}` at the top level of manifest.yaml.
Reserve image filenames for literal adventure files. Use a separate key without an image extension.
This mapping overrides a system or module key for this adventure. A shared
subject `shared:town.guard` uses the key by default. Give a distinct NPC an
individual identity even when reusing the same file. Tell the GM the prepared
key alongside the person's description so it can be given as `portrait` on a
public person discovery. Keep it private until the likeness can be revealed.
Only include images you can distribute. Check the packed .zenrole against
128 MiB overall and 32 MiB excluding map and portrait payloads. Use neutral filenames and public aliases
that disclose no secrets. Keep individual likenesses separate from shared models.
Verify the file and its extension, its public reveal and its absence before reveal.
Reuse the system or module's suggested looks where appropriate. Supply exceptions
for distinct appearances. Leave the GM free to withhold the suggestion on disclosure.
Identify any secrets a public name or image could spoil. Check a disguise
and an improvised encounter. Never ship private GM illustrations as public assets.

Keep one public background per setting in `map-art/` under the adventure root.
Use a neutral filename. Follow the target's forms for names, formats, terrain
and drawing controls. Check the packed size. Keep previews outside the adventure.

For the bundled fifth-edition SRD use a fresh output directory per inspection.
Pass the actual encounter file under the definitions folder, including
`encounter.json` for a fight already underway. The tool reads the referenced
`maps/<id>.json` beside the encounters folder. The definitions folder sits
directly under the adventure root.

```
render-panel encounter path/to/definitions/encounters/watch.json tmp/watch-1
```

Open **both** PNGs. These are author diagrams without fog or live sight.
Keep both private. `board.png` shows the entire background stretched to the
grid with symbols for non-secret terrain that requests drawing. The game
uses different artwork and can outline tiles even when drawing is suppressed. `private.png` overlays all terrain,
including transparent blockers and hidden cells (pink), and the full formation.
On each terrain cell the left stripe marks solid (orange) or passable (mint).
The right stripe shows sight obstruction (full, half or none).
Blue marks suggested starts or opening characters, red marks creatures.
`#` means wall, × closed door, / open door, □ crate, ♣ tree. @ and L number
points and lights in the printed lists. Compare image dimensions with grid
proportions. In the SRD use `draw: false` for painted obstacles, or
`drawTerrain: false` with `draw: true` on features the board must still draw.

For large grids also check coordinates in the files. If the tool is unavailable
or the system differs, use its equivalent or make local overlays from the
forms. A successful render says nothing about creature definitions or fidelity.
Run the ruleset checks too. Never claim alignment without seeing it.

## Presentation files

In `presentation/presentation.yaml` give the facts once. Use `length: one_shot` for a standalone
case or `length: campaign` for a longer story. Set `prepared_character` to true or false. Give
`starting_level` as a positive integer only when the game starts at a particular level.

Declare the genres that describe play, primary first, without duplicates, for example
`genres: [fantasy, investigation]`. Choose from fantasy, investigation, horror, science_fiction, cyberpunk, adventure, mystery, historical, western, post_apocalyptic, thriller, comedy.
Older presentations may omit genres. Leave editorial recommendation to the official catalogue.
Mention relevant tone and content warnings in the public synopsis without spoilers.

Write `presentation/en.yaml` and `presentation/pt-BR.yaml`, one natural rendition per language.
Use the following plain text fields in each file.

- `title` — the adventure title, suitable as a campaign name (one line, up to 120 characters).
- `hook` — one sentence that invites the player into the opening situation.
- `synopsis` — a short account of the premise and what the player gets to do.
- `scope` — the part available to play, explicit about where a partial preparation ends.
- `character` — who the player is or how they will create their character.
- `cover` — a brief description of one distinctive image safe to see before play.

### Draw and review the cover

Always write the `cover` description. If the adventure has no cover and your model
can generate images, automatically create an original, spoiler-free illustration
that captures the adventure. Keep an existing cover unless the user requests a
replacement. Without image generation, report that no new cover was drawn and
continue preparing the adventure.

Check the English `cover` against what the player can see at the opening. Include the setting and
period the artist needs. Run `adventure cover-prompt <folder>` and draw from this prompt.
Keep any added visual detail within the public premise. Never send private material. Inspect the original and run
`adventure cover <image> tmp/<unique-draft>.webp` for the shelf crop.

For a smaller download, use `cwebp -q 87 -m 6 <draft.webp> -o tmp/<shelf>.webp` when available.
Review the file that will actually be installed.

Look at the draft at full size and at shelf size. Check that the subject reads clearly,
the setting is right, the crop works, and no text, marks or story secrets are visible.
Only keep a reviewed image, as `presentation/cover.webp`. If the image fails, report what you saw
and keep the previous cover if there was one. Ask before drawing again.
Check the package digest again after installing the art.

## Required modules

Use **format 11** for a private adventure that needs another book to work.
Keep the opening, definitions, optional clock and lookup-only material as in
format 10. Use only trusted modules. Inspect their executable changes first.

Name the books the adventure uses directly after `--require`. Supply the other
files they depend on after `--with`. For example, if Islands requires Sailing
and the adventure uses Islands directly, run the following.

```sh
ruleset declaration "$base" --require islands.zenrole --with sailing.zenrole
ruleset read "$base" "$story" --compose '{}' sailing.zenrole islands.zenrole
```

Between commands, copy the generated `ruleset` and `modules` fields into
manifest.yaml unchanged. The kit follows declared requirements in the supplied
files and prints providers first. Supply one compatible release per book.
With no indirect books omit `--with`. If anything is missing, obtain the exact
files from the user. Never download or execute an unknown dependency.

Use the generated order for the minimum check. Repeat with any optional books
and intended choices. Compare the resulting entries with the source. Reuse
catalogue ids in encounters. For a genuine variant, use a distinct id and
the system's inheritance form when available. Check what it inherits,
including actions, size, immunities and limited uses. Keep a full local
definition when inheritance cannot express the differences.

Read the packed adventure with the same files. Deliver the exact module files
separately from the adventure. The player imports the system if private, then
the books, then the adventure. Required books remain active at their fixed
versions. Changing one requires a new adventure revision. Keep optional books
out of the lock. Report their ids, versions, order, choices and the GM fallback without them. An independent adventure still has to work on its base alone.
