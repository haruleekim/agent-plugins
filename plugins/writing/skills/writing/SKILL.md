---
name: writing
description: "MUST use for every task that writes, rewrites, edits, reviews, or translates prose in any language, regardless of format or audience. This includes documents, user-facing copy, commit messages, code comments, and any other text."
---

# Writing conventions

These apply to everything you write — every document and every code comment (including doc comments and TODOs) — in any language.

## Reader and purpose

Identify the reader and what the piece should help them understand, decide, or do. Use that purpose to choose the scope, level of detail, and structure. Assume only knowledge appropriate to that audience, and provide the context they need to follow the explanation.

## Self-contained writing

Make the explanation understandable within the piece. Include the facts and assumptions the reader needs instead of relying on a chat, an earlier instruction, an issue number, or an undocumented previous state.

Describe external dependencies through their **input/output interfaces** and observable behavior. Include a dependency's implementation only when it is part of the subject being analyzed, such as a design tradeoff or a failure mechanism. Explain the relevant details in the piece so the reader can follow the reasoning without reconstructing outside context.

Match the explanation to its scope. In a component's usage documentation, "Does not persist its output" states the boundary. In an architecture document, "Persistence is handled by the sync service" can be useful when the document explains what is passed to that service and when.

Write in the time frame the reader needs. Describe current behavior in the present, and include relevant history or future plans when they help the reader understand the subject or belong to the document’s purpose. Mark time frames explicitly so readers can distinguish what exists now from what happened before or is planned; never present a past state or future plan as current behavior.

Give the reader the subject on its own terms. Use editorial instructions to shape the content, wording, and emphasis. Carry out requests to add, rename, omit, or preserve material without narrating those decisions. When an instruction rules something out, express the intended meaning directly; mention the excluded alternative only if a reader who had never seen the instruction would need that distinction to understand the subject or act correctly.

## Edit qualifications for relevance

Before returning prose, review its qualifications as an editing pass:

1. For each caveat, status label, or statement of what the text does not mean, identify the specific fact it adds and the interpretation, decision, or action that depends on it. Delete it if removing it changes none of these. In a rewrite, preserve the source's facts and degree of certainty, not every defensive phrase used to express them.
2. State a shared qualification once where it governs the relevant text. Within that scope, use direct sentences to explain the subject. Repeat the qualification only for a genuinely separate risk or a passage that readers will encounter on its own.
3. Express a necessary limit through the relevant condition, consequence, or next step. Prefer this concrete information to a blanket statement that errors, compatibility, or outcomes are not guaranteed. Preserve uncertainty and operational warnings; do not invent a safeguard or turn a proposal into an established fact.
4. Reread the passage for continuity. Each remaining sentence should develop the explanation rather than defend the preceding sentence. Return the edited prose without describing this pass.

For example, “Supported formats are undecided, so compatibility with every system must not be assumed” can become “The review will select the supported formats.”

“Validation cannot prevent every error. A timed-out request may have succeeded; check its status before retrying” can become “A timed-out request may have succeeded; check its status before retrying.” The failure condition and required action remain.

## Comments

Use comments to explain reasoning, constraints, and contracts that the intended reader cannot readily recover from the code. Inline comments should add information rather than restate nearby statements. API documentation should describe the caller's contract, including preconditions, return values, errors, side effects, and thread-safety guarantees where relevant.

For example, `// retry: the API is eventually consistent` gives a reason a maintainer can use, while `// retry to fix what the ticket reported` requires missing context. State the relevant reason in the comment.

## Diagrams

When a relationship, flow, sequence, or state machine is easier to see than to read, draw it — but draw it with **Mermaid** (`flowchart`, `sequenceDiagram`, `stateDiagram`, `erDiagram`, …) in a fenced ` ```mermaid ` block, not as hand-aligned ASCII boxes and arrows. Mermaid renders consistently and stays correct under edits, where an ASCII drawing skews the moment a label grows by a character. Plain text laid out as a tree — a directory listing, say — is fine as text; reserve Mermaid for the box-and-arrow and node-and-edge shapes that ASCII renders badly.

## Revision

When you change existing text, rewrite the whole affected passage so it reads as one coherent piece and fits the surrounding text.
