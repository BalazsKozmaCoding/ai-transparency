# AI transparency for documents

<sub>(**[AI transparency](README.md):** proposed by <img src="badges/human.svg" alt="human" align="absmiddle"> · drafted by <img src="badges/ai.svg" alt="AI" align="absmiddle"> · reviewed by <img src="badges/human.svg" alt="human" align="absmiddle"> · approved by <img src="badges/human.svg" alt="human" align="absmiddle"> at [`e1a6c1f`](https://github.com/BalazsKozmaCoding/ai-transparency/compare/e1a6c1f...main))</sub>

In projects where documents are written with AI, this short line under a document's title tells you how much a person was involved in its creation, so you know what you are reading.

## How to read the line (for humans)

Take this page's own line, above, as an example:

- **proposed by** <img src="badges/human.svg" alt="human" align="absmiddle">: a person had the idea for the document.
- **drafted by** <img src="badges/ai.svg" alt="AI" align="absmiddle">: an AI wrote the text.
- **reviewed by** <img src="badges/human.svg" alt="human" align="absmiddle">: a person read it and commented.
- **approved by** <img src="badges/human.svg" alt="human" align="absmiddle"> at a git commit hash: a person read the whole document and accepted it. The hash names the version of the document the approver read. Click it to see what has changed since.

A blue <img src="badges/human.svg" alt="human" align="absmiddle"> box marks a step a person did, a purple <img src="badges/ai.svg" alt="AI" align="absmiddle"> box a step an AI did. A dash, —, means the step has not happened yet.

One more form: **all AI, not reviewed by a human** means no person took part. Read it as an AI's notes, for example a worklog.

### Section-by-section approval

When the whole document is not approved yet, parts of it can be. An approved part is marked with a small note:

<sub>(<a href="#section-by-section-approval">approved</a> at <code>a1b2c3d</code>)</sub>

It means a person read that part and accepted it. The hash names the version they read; click it to see what has changed since. A note covers the section it is in. Parts without a note are not approved yet, and the document's AI transparency line says **approved by** <img src="badges/human.svg" alt="human" align="absmiddle"> **in marked sections**.

## Writing the line (for AI agents)

The rest of this page is for agents that write documents in a repository that uses the line (and for a person who edits the line by hand). Every document there (for example the README and the files in `docs/`) starts with the line, directly under the title. It is set in smaller text and in parentheses, so that it reads as a note about the document and not as part of its content, and its label links to this page.

### The line

```markdown
<sub>(**[AI transparency](README.md):** proposed by <img src="badges/human.svg" alt="human" align="absmiddle"> · drafted by <img src="badges/ai.svg" alt="AI" align="absmiddle"> · reviewed by <img src="badges/human.svg" alt="human" align="absmiddle"> · approved by <img src="badges/human.svg" alt="human" align="absmiddle"> at [`a1b2c3d`](https://github.com/OWNER/REPO/compare/a1b2c3d...BRANCH))</sub>
```

It renders as:

<sub>(**[AI transparency](README.md):** proposed by <img src="badges/human.svg" alt="human" align="absmiddle"> · drafted by <img src="badges/ai.svg" alt="AI" align="absmiddle"> · reviewed by <img src="badges/human.svg" alt="human" align="absmiddle"> · approved by <img src="badges/human.svg" alt="human" align="absmiddle"> at [`a1b2c3d`](#approval-and-the-commit-hash))</sub>

Each value is a small badge: blue for `human`, purple for `AI`. Two colours and nothing else, so the line stays balanced and quick to read. The short form below has no badges: with no person involved there is nothing to set apart. The words are always written this way: `human` in lower case, `AI` in upper case.

### Short form: all AI

When no person took part in any step, one short line replaces the full one:

```markdown
<sub>(**[AI transparency](README.md):** all **AI**, not reviewed by a human)</sub>
```

<sub>(**[AI transparency](README.md):** all **AI**, not reviewed by a human)</sub>

As soon as a person does any step, switch to the full line.

### The four steps

| Step | Values | Meaning |
|---|---|---|
| proposed by | `human` or `AI` | Whose idea the document was. `AI` when an agent wrote it on its own, for example a worklog |
| drafted by | `AI`, `human`, or both (`AI` `human`) | Who wrote the text. Both when one wrote and the other edited substantially; the main writer comes first |
| reviewed by | `human`, `AI`, both, or `—` | Who read it and commented. A review does not approve |
| approved by | `human` at a short commit hash, `human` in marked sections, or `—` | A human read the whole document as it was at that commit and accepted it; or only some sections were approved, each ending with its own note (see [Approving section by section](#approving-section-by-section)). Only a human approves |

A step not done yet is a plain dash, `—`.

### Approval and the commit hash

The hash names the commit whose version of the document was approved; a commit cannot contain its own hash, so it is the commit before the one that writes the approval. The approval records that the whole document was approved once, at that version. Later edits do not change or remove it. The hash links to GitHub's comparison of that commit with the branch (`https://github.com/OWNER/REPO/compare/a1b2c3d...BRANCH`, e.g. `main`), so a reader sees what changed since. Outside GitHub, write the hash without the link. A new approval replaces the hash.

### Approving section by section

A human may approve a document in parts ([Section-by-section approval](#section-by-section-approval) shows how readers see it). Place each note where it clutters the reading least, and use as few notes as possible:

- **A short section:** the note goes at its end, in the bottom right corner, where it closes the part without getting in the way. It covers the text above it, back to the nearest heading. It is HTML because Markdown cannot align right:

  ```html
  <p align="right"><sub>(<a href="https://github.com/BalazsKozmaCoding/ai-transparency#section-by-section-approval">approved</a> at <a href="https://github.com/OWNER/REPO/compare/a1b2c3d...BRANCH"><code>a1b2c3d</code></a>)</sub></p>
  ```

- **A long section** (longer than a screen, or with subsections approved together): the note goes right under its heading, on the left like the document's line, so the reader knows before reading on and the eye does not jump across the page. It covers the whole section, subsections included:

  ```html
  <sub>(<a href="https://github.com/BalazsKozmaCoding/ai-transparency#section-by-section-approval">approved</a> at <a href="https://github.com/OWNER/REPO/compare/a1b2c3d...BRANCH"><code>a1b2c3d</code></a>)</sub>
  ```

The hash links to GitHub's comparison of the approved version with the branch, so readers see what changed since; only changes inside the part count against it. Outside GitHub, write the hash without the link.

- In the document's line, write **approved by** <img src="badges/human.svg" alt="human" align="absmiddle"> **in marked sections**.
- When the human approves the whole document at once, remove the section notes and give the line one hash.
- Do not rewrite the branch's history after an approval: the hash would leave the branch. If it happens, the human approves again.

Approve sections, not paragraphs.

### Fallback: plain text

Where images do not render (a terminal, a commit message, a plain-text export, another repository without the badge file), write `human` and `AI` in bold instead of the badges and leave out the smaller text and the link:

```markdown
(**AI transparency:** proposed by **human** · drafted by **AI** · reviewed by **human** · approved by **human** at `a1b2c3d`)
```

The badge version also falls back by itself: each badge has its word (`human` or `AI`) as alt text, so a viewer that does not load images shows the word.

### Badge files

`badges/human.svg` and `badges/ai.svg` in this repository; copy them into your repository (for example to `docs/img/transparency/`). Each is written as an HTML `<img>` with `align="absmiddle"` so that it sits in the middle of the line; a plain Markdown image sits on the baseline and looks raised. Adjust the relative path to where the file is.

## Use it as a skill

The repository is also a skill for AI agents. For Claude Code:

```bash
git clone https://github.com/BalazsKozmaCoding/ai-transparency ~/.claude/skills/ai-transparency
```

Then ask: "add the AI transparency line to this document". Other agents that read `SKILL.md` files can use it too: clone it into their skills folder.

## Licence

[MIT](LICENSE): use, copy and change it freely, the badges too.
