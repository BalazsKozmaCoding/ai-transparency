---
name: ai-transparency
description: Adds or updates the AI transparency line under a document's title, which shows which steps a person did and which an AI did (proposed, drafted, reviewed, approved). Use when the user asks for an AI transparency line, an AI byline or AI disclosure on a document, says they reviewed or approved a document that has the line, or when you write a document in a repository whose documents already have it.
---

# AI transparency line

The format is defined in [README.md](README.md), next to this file. Read its part "Writing the line (for AI agents)" first, then:

1. Find the document's title. The line goes directly under it. If there is one already, update it, do not add a second.
2. Fill in the four steps from what you know: this conversation, the git history, the user's words. If you do not know who did a step, ask. Do not guess.
3. Never write `human` for a review or an approval unless the user said they did it. Being asked to add the line is not an approval. A step not done yet is `—`.
4. Link the label to `https://github.com/BalazsKozmaCoding/ai-transparency`, not to `README.md`: that relative link only works in this repository.
5. Use the badges if the document's repository has them, or if the user wants them: copy `badges/human.svg` and `badges/ai.svg` from this folder to `docs/img/transparency/` there and set the relative path. Otherwise use the plain text form (README.md, "Fallback: plain text").
6. Show the user the finished line.
