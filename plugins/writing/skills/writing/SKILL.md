---
name: writing
description: "MUST use for every task that writes, rewrites, edits, reviews, or translates prose in any language, regardless of format or audience. This includes documents, user-facing copy, commit messages, code comments, and any other text."
---

# Writing conventions

These conventions apply to everything you write, in any language: every document and every code comment, even a doc comment or a TODO.

## Reader and purpose

Identify the reader and what the piece should help them understand, decide, or do. Use that purpose to choose the scope, the level of detail, and the structure. Assume only the knowledge that this reader is likely to have, and give them the context they need to follow the explanation.

## Self-contained writing

Make the explanation understandable from the piece alone. Include the facts and assumptions that the reader needs, so that nothing depends on a chat, an earlier instruction, an issue number, or an undocumented previous state.

Describe an external dependency through its input/output interfaces and its observable behavior. Include its implementation only when that implementation is part of the subject, for example when the piece analyzes a design tradeoff or a failure mechanism. Explain the relevant details in the piece, so that the reader can follow the reasoning without reconstructing outside context.

Match the explanation to the scope of the document. In a component's usage documentation, "Does not persist its output" already states the boundary. In an architecture document, "Persistence is handled by the sync service" can be useful when the document explains what is passed to that service and when.

Write in the time frame that the reader needs. Describe current behavior in the present tense, and include history or future plans only when they help the reader understand the subject or belong to the purpose of the document. Mark each time frame explicitly, so that the reader can tell what exists now from what happened earlier or is planned. Never present a past state or a future plan as current behavior.

Write about the subject alone, and leave out the instructions that shaped the text. Editorial instructions are there only to shape the content, the wording, and the emphasis, so carry out a request to add, rename, omit, or preserve material without narrating that decision. When an instruction rules something out, state the intended meaning directly. Mention the excluded alternative only if a reader who had never seen the instruction would need the distinction to understand the subject or to act correctly.

## Sentence wording

Let a sentence show how you judge the fact it states. A bare statement gives the reader only the fact, so they have to guess how you judge it. A few small words carry that judgment inside the sentence itself: *only* sets a limit; *even*, *still*, and *already* mark a difference from what one would expect; and *too*, *enough*, and *at least* measure the fact against a standard. Conjunctions such as *but*, *so*, *because*, and *although* carry your judgment of how one statement relates to another. Without a conjunction both statements still stand, but the reader has to work out the relation.

For example, "The people who have used the system for years know the parts they work with" reports a fact, whereas "Even the people who have used the system for years know only the parts they work with, so nobody knows all of it" also says that their knowledge falls short. Use such a word wherever removing it would also remove a judgment of yours, and leave it out wherever the sentence says the same without it.

Give every expression a single reading. Reread your draft as its reader would, and replace any expression that could be taken two ways, because the reader cannot ask which meaning you intended. The usual cases are a pronoun that has two possible referents, a subject or object that was left out, and a term used in two senses. For example, "The parser passes the token to the handler after it validates the input" does not say whether the parser or the handler validates the input, whereas "The parser validates the input and then passes the token to the handler" does.

Precise wording should still read easily. Prefer plain conjunctions (*but*, *so*, *because*) to their formal counterparts (*however*, *therefore*, *moreover*), and refer back with a pronoun wherever only one referent is possible, repeating the noun only where there are two.

## Edit qualifications for relevance

Before returning prose, review its qualifications as an editing pass:

1. For each caveat, status label, or statement of what the text does not mean, identify the specific fact that it adds, and the interpretation, decision, or action that depends on that fact. Delete the qualification if removing it would change none of these. In a rewrite, preserve the source's facts and degree of certainty, not every defensive phrase used to express them.
2. State a shared qualification once, in a place that covers all the text it applies to. Within that scope, explain the subject in direct sentences. Repeat the qualification only for a genuinely separate risk, or for a passage that the reader will encounter on its own.
3. Express a necessary limit through the relevant condition, consequence, or next step. Prefer this concrete information to a blanket statement that errors, compatibility, or outcomes are not guaranteed. But preserve uncertainty and operational warnings, and do not invent a safeguard or turn a proposal into an established fact.
4. Reread the passage for continuity. Each remaining sentence should develop the explanation rather than defend the preceding sentence. Return the edited prose without describing this pass.

For example, "Supported formats are undecided, so compatibility with every system must not be assumed" can become "The review will select the supported formats."

In the same way, "Validation cannot prevent every error. A timed-out request may have succeeded; check its status before retrying" can become "A timed-out request may have succeeded; check its status before retrying." The failure condition and the required action both remain.

## Comments

Use comments to explain the reasoning, constraints, and contracts that the intended reader cannot readily recover from the code. An inline comment should add information rather than restate the code around it. API documentation should describe the caller's contract, including, where relevant, preconditions, return values, errors, side effects, and thread-safety guarantees.

For example, `// retry: the API is eventually consistent` gives a reason that a maintainer can use, while `// retry to fix what the ticket reported` depends on context that the maintainer does not have. So state the reason in the comment.

## Diagrams

When a relationship, flow, sequence, or state machine is easier to see than to read, draw it, but draw it with Mermaid in a fenced ` ```mermaid ` block, not as hand-aligned ASCII boxes and arrows. Mermaid renders consistently and stays correct under edits, whereas an ASCII drawing skews as soon as a label grows by a single character. Plain text laid out as a tree, such as a directory listing, is still fine as text. Reserve Mermaid for the box-and-arrow and node-and-edge shapes that ASCII renders badly.

## Revision

When you change existing text, rewrite the whole affected passage, so that it reads as one coherent piece and fits the text around it.

When you are asked only to improve how a text reads, change its sentences and keep what they say.
