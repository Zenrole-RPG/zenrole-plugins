# A first adventure against the package

Use a fresh scratch copy of the small ferry scene supplied next to this guide.
The [source](ferry.txt) is a single page of original test material. The scene tests
the transfer of mechanical data. Adapt the premise in the copy if the game needs
a different protagonist. Do not ship the scene with the system.

From the workspace root, set SKILL to the directory containing this guide, BASE
to the release folder and STORY to a new directory under the workspace's tmp/.

```bash
set -eu
test ! -e "$STORY"
cp -R "$SKILL/rehearsal" "$STORY"
mkdir "$STORY/definitions"
ruleset declaration "$BASE" >> "$STORY/manifest.yaml"
ruleset forms "$BASE"
```

Using only the forms and guide a different author receives, write a new example
in definitions. Choose recognizable values. Predict the initial sheet and what
should stay in the catalog. When a system takes no definitions, use its documented
empty start instead. Keep the trial local.

```bash
adventure check "$STORY"
ruleset read "$BASE" "$STORY"
```

Compare the returned values with the prediction, including derived values,
identity, visibility and omitted defaults. In a separate copy misspell a populated
field. Check that the reader identifies it instead of silently losing data.
If the game has no fields, try an unsupported file. Report any limitation.
This exercise does not start a campaign or verify rendered views.
