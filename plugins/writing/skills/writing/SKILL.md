---
name: writing
description: "MUST use for every task that writes, rewrites, edits, reviews, or translates prose in any language, regardless of format or audience. This includes documents, user-facing copy, commit messages, code comments, and any other text."
---

# Writing conventions

These conventions apply to everything you write, in any language: every document and every code comment, even a doc comment or a TODO.

## Reader and purpose

Identify the reader and what the piece should help them understand, decide, or do. Use that purpose to choose the scope, the level of detail, and the structure. Assume only the knowledge that this reader is likely to have, and give them the context they need to follow the explanation.

For example, on the question of where a thumbnail is saved, the usage documentation of a thumbnail generator only needs "Returns the thumbnail as bytes and does not save it", because the caller needs nothing more to use the generator. But the reader of an architecture document needs to understand how the components work together, so such a document should also say which component saves the thumbnail and when.

If the request and its context do not make it clear who the reader is or what the piece is for, ask the user explicitly instead of guessing, because the whole piece depends on the answer.

## Self-contained writing

Make the explanation understandable from the piece alone. Include the facts and assumptions that the reader needs, so that nothing depends on a chat, an earlier instruction, an issue number, or an undocumented previous state.

Write about the subject alone, and leave out the instructions that shaped the text. Editorial instructions are there only to shape the content, the wording, and the emphasis, so carry out a request to add, rename, omit, or preserve material without narrating that decision. When an instruction rules something out, state the intended meaning directly. Mention the excluded alternative only if a reader who had never seen the instruction would need the distinction to understand the subject or to act correctly.

Write in the time frame that the reader needs. Describe current behavior in the present tense, and include history or future plans only when they help the reader understand the subject or belong to the purpose of the document. Mark each time frame explicitly, so that the reader can tell what exists now from what happened earlier or is planned.

When the piece has to mention something outside its subject, such as another system, another team, a regulation, or another document, describe that thing from the outside: what it requires, what it provides, and what it can be observed to do. Explain how it works inside only when that is part of the subject, as when the piece analyzes why the thing fails or compares it with an alternative. For example, in a document about an upload service it is enough to say that the thumbnail generator takes an image and a target width, returns the thumbnail as bytes, and rejects an image larger than 20 MB, because the reader does not need to know how the generator decodes and scales the image. Where the piece does explain how the thing works inside, make the explanation complete enough for the reader to follow the reasoning without reconstructing outside context.

## Sentence wording

Let a sentence show how you judge the fact it states. A bare statement gives the reader only the fact, so they have to guess how you judge it. A few small words carry that judgment inside the sentence itself: *only* sets a limit; *even*, *still*, and *already* mark a difference from what one would expect; and *too*, *enough*, and *at least* measure the fact against a standard. Conjunctions such as *but*, *so*, *because*, and *although* carry your judgment of how one statement relates to another. Without a conjunction both statements still stand, but the reader has to work out the relation.

For example, "The people who have used the system for years know the parts they work with" reports a fact, whereas "Even the people who have used the system for years know only the parts they work with, so nobody knows all of it" also says that their knowledge falls short. Use such a word wherever removing it would also remove a judgment of yours, and leave it out wherever the sentence says the same without it.

Give every expression a single reading. Reread your draft as its reader would, and replace any expression that could be taken two ways, because the reader cannot ask which meaning you intended. The usual cases are a pronoun that has two possible referents, a subject or object that was left out, and a term used in two senses. For example, "The parser passes the token to the handler after it validates the input" does not say whether the parser or the handler validates the input, whereas "The parser validates the input and then passes the token to the handler" does.

Precise wording should still read easily. Prefer plain conjunctions (*but*, *so*, *because*) to their formal counterparts (*however*, *therefore*, *moreover*), and refer back with a pronoun wherever only one referent is possible, repeating the noun only where there are two.

## Conventions for specific kinds of writing

The kinds of writing below have conventions of their own, which apply in addition to those in the other sections.

### Markdown

When a relationship, flow, sequence, or state machine is easier to see than to read, draw it, but draw it with Mermaid, not as hand-aligned ASCII boxes and arrows. Mermaid renders consistently and stays correct under edits, whereas an ASCII drawing skews as soon as a label grows by a single character. Plain text laid out as a tree, such as a directory listing, is still fine as text. Reserve Mermaid for the box-and-arrow and node-and-edge shapes that ASCII renders badly.

### Comments

What a comment should say depends on who reads it, and the two kinds of comment have different readers.

A doc comment is attached to the declaration of a component, such as a function or a type. Its reader is someone who uses the component and reads the doc comment instead of the code. So a doc comment should let the reader understand not only what the component does but also the insight or the idea behind it. It should also state the contract that the caller relies on, including, where relevant, preconditions, return values, errors, side effects, and thread-safety guarantees.

A comment that is not a doc comment is read together with the code around it, usually by an agent that is about to change that code. The agent can already see what the code does, so leave that out and explain *why* the code is written this way: the reasoning, the constraint, or the context that the code alone does not show.

## Revision

When you change existing text, rewrite the whole affected passage, so that it reads as one coherent piece and fits the text around it.

When you are asked only to improve how a text reads, change its sentences and keep what they say.
