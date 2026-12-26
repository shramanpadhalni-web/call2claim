# Architecture

![Architecture](diagrams/architecture.svg)

Interactive version: [docs/interactive/architecture.html](https://shramanpadhalni-web.github.io/call2claim/docs/interactive/architecture.html)

What matters most, in this order. When two of them disagree, the upper one wins:

1. Somebody is hurt: a person takes over.
2. Nobody gets money, or a promise, by talking.
3. It feels like a talk.
4. Nothing gets lost when somebody hangs up in the middle.

## A call

![One call](diagrams/call.svg)

Interactive version, shorter: [docs/interactive/call.html](https://shramanpadhalni-web.github.io/call2claim/docs/interactive/call.html)

**Whose turn is it?** The hardest part of a voice agent. After a quarter of a second of silence the words so far are read. Words and melody together say how long to wait: not at all after a finished sentence, a second and a half after "and" or "because".

**A sound holds, it doesn't cancel.** The first version threw its answer away at every new sound. After a cough there was silence. Now a sound only pauses Maya. Only words count as words.

**Quick without hurry.** She often begins with a short reaction that needs no model. Meanwhile the model writes the next sentence, and each sentence is spoken while the next one is being made.

**Code leads.** It knows what is missing and gives the model one small task for each turn. The model finds the words and takes notes, and a note is kept only if the caller really said it.

## A claim

![One claim](diagrams/claim.svg)

Interactive version, shorter: [docs/interactive/claim.html](https://shramanpadhalni-web.github.io/call2claim/docs/interactive/claim.html)

The claim desk asks three agents at the same time. Then plain rules look for reasons to bring in a person: not clearly covered, damage that doesn't fit the story, an odd hint, a missing answer. No reason left: the payment is prepared.

## When something breaks

| What | What the caller notices |
|---|---|
| the language model stops in a call | simpler questions. The talk goes on |
| speech stops | one sentence, then a person |
| a server for policies or claims stops | nothing. A person sorts it out afterwards |
| the garage network doesn't answer, or answers nonsense | "a colleague arranges it" |
| a claim agent stops | a person gets the claim |
| the caller hangs up | what they said so far is in the claim, if it was open already |
| the claim desk is restarted | nothing. It takes up its work again, and no step is done twice |
