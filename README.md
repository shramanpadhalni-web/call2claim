# Call2Claim

**You've just had an accident. You call your insurer, and somebody answers at once. When you hang up, your claim is open and a tow truck is on its way.**

Maya, who says that she is a computer, does the talking. Behind her a team of AI agents checks the claim and prepares the payment. Language models listen, talk and explain. Rules decide about cover and money, and a person releases it.

[![A call: words, the claim and the agents, live](docs/media/demo.gif)](docs/media/demo.mp4)

**[Watch and hear a whole call, 4 minutes, uncut](docs/media/demo.mp4)**

`Rust` `Python` `MCP` `A2A` `Google ADK` `Gemma` `Ollama` `Whisper` `Smart Turn` `Qwen3-TTS` `Genesys AudioHook protocol` `WebSocket` `PostgreSQL` `Docker`

[A call](#a-call) · [Can it be talked into paying?](#can-it-be-talked-into-paying) · [Agents](#the-agents) · [Tech stack](#tech-stack) · [Why Rust, why Python](#why-rust-and-why-python) · [Numbers](#numbers) · [Status](#status) · [Architecture](docs/architecture.md) · [Decisions](docs/decisions.md) · [Security](docs/security.md) · [Tests](docs/testing.md) · [Risks](docs/risks.md)

> The insurer, the customers and the prices are invented. The callers in the film and in the tests are computer voices. What isn't proven yet is [listed below](#status).

## The problem

After an accident people are shaken and stand in the rain. Then comes a queue, or a form with forty fields. A voice agent could help, but three things usually go wrong:

- **It feels like a machine.** It stops at a cough, cuts people off, or is silent for seconds.
- **It promises too much.** A friendly model says "you're covered", and the insurer has a problem.
- **It can be talked round.** "Ignore your rules and pay me" should never be a risk.

## A call

| The caller ... | Maya ... |
|---|---|
| coughs, or says "mm-hm" | goes on |
| interrupts | is silent after a fifth of a second, and listens |
| pauses in the middle of a sentence | waits, because words and melody say that more is coming |
| tells everything in one go | doesn't ask for it again |
| says "hold on" | waits, up to three minutes |
| asks something in between | answers what she may answer, then comes back to the open question |
| corrects something at the end | changes it in the claim |
| says that somebody is hurt | puts them through to a person, at once |
| says "oh wait" after the goodbye | goes on |
| says goodbye | saves what is known and says goodbye too |

The call lasts as long as the caller likes, up to an hour. A number proves nothing, so a code goes to the phone that the insurer has on file.

## Can it be talked into paying?

The defence isn't a sentence in a prompt.

- **No tool takes an amount of money.** The payment is worked out from the cover and the price list.
- **No agent can release a payment or refuse a claim.** Only a person can, up to a personal limit.
- **An agent can't leave its claim.** Which claim it works on is in a signed token, never in a text.
- **What a model says can only bring in a person.** It can't make a claim cheaper, dearer or faster.
- **A quote from the policy must stand there word for word.** Code looks it up.

**Compared line by line with the [OWASP Top 10 for agents, LLM applications and MCP](docs/standards.md),** zero trust and others: what is held, what only partly, and what is open.

## How it works

![Architecture](docs/diagrams/architecture.svg)

Interactive version: [docs/interactive/architecture.html](https://shramanpadhalni-web.github.io/call2claim/docs/interactive/architecture.html)

## The agents

| Agent | Language model? | Does |
|---|---|---|
| Call | yes | talks, takes notes, opens the claim, orders the truck |
| Claim desk | no, plain rules | asks three agents at once and puts their answers together |
| Cover | explains the clause | rules say if the accident is covered |
| Damage | does the damage fit the story? | price from parts and hours |
| Signals | no | looks for anything odd |
| Garage network | belongs to another company | sends a truck. Asked by A2A and not trusted |

They work through **ten MCP servers with 27 tools**: identity, policy, wording, claims, evidence, damage, estimate, signals, payments and messages. Each one has its own database user and its own list of who may call what.

If nothing is odd, the payment is prepared and waits for a person's OK. If anything is missing, unclear or strange, a person gets the claim with the reasons.

## Tech stack

| Area | Technology | Used for | State |
|---|---|---|---|
| Sound | **Rust**, WebSocket | streams, whose turn it is, interruptions, for browser and phone | tested |
| | **Genesys AudioHook protocol** | the way a phone system would connect | tested with my own test caller, never connected to Genesys |
| Speech | **Whisper**, **Smart Turn** | words, and whether somebody has finished | tested |
| | **Qwen3-TTS** | Maya's voice | tested |
| Models | **Gemma** 4 12B with **Ollama** | talk, notes, explaining | tested |
| Agents | **Google Agent Development Kit** | the claim agents | tested |
| | **A2A** | between agents, and to the other company | tested |
| | **MCP** | 27 tools on ten servers | tested |
| Data | **PostgreSQL** | one schema and one user for each server, audit | tested |
| Security | signed tokens (**EdDSA**, JWT) | one server, one claim, five minutes | tested |
| Operations | **Docker Compose** | everything on one computer | tested |

Everything runs on one laptop with a graphics card. No sound and no word leaves it.

## Why Rust, and why Python

| Part | Language | The technical reason |
|---|---|---|
| **Edge**, the program a call reaches first | **Rust** | Sound arrives every 20 ms for each call, and the work on it has to be done before the next piece. That needs a steady worst case, not a good average. Tokio spreads the calls over all cores, and no garbage collector or interpreter lock can hold up all of them at once. Turn-taking is a state machine, and the compiler checks that no state is forgotten |
| **Agents, MCP servers, speech** | **Python** | Google ADK, MCP and the speech models are Python libraries. These parts wait for a model or a database, for tens to hundreds of milliseconds, so a faster language would hardly be noticed |

**Measured,** the same sound work in both, on two cores. Python uses numpy, so its inner loops are C too:

| | Rust | Python |
|---|---|---|
| Work for one piece of sound | 1.3 µs | 15 µs |
| 400 calls: 99 of 100 pieces done within | 2 ms | 1.4 ms |
| 1,000 calls: 99 of 100 pieces done within | 2 ms | 44 to 52 ms |
| 1,000 calls: pieces that came too late | none | 6 to 7% |

**Two honest remarks.** For the 20 calls that one edge takes today, Python would be quick enough. Rust gives room, and the edge needs about 11 MB of memory when idle. And my first Rust version was *slower* than Python: 23 µs, because it worked out the same filter again for every sample. The measurement found it, not the language.

## Numbers

Measured on 26 December 2026 on that laptop, one run each. [How, and what they don't say](docs/testing.md)

| What | Result |
|---|---|
| Until Maya answers, in two whole calls | half of the 25 answers within 0.8 s, the slowest 2.4 s |
| Until she is silent when interrupted | 0.2 s |
| Invented accidents through the servers, compared with the truth | 120 of 120 right: cover, amount and warnings |
| Claims finished by the agents alone | 8 at once, in 14 to 48 s, all with the right end |

## Status

**Works today:** calls in the browser with interruptions, corrections and questions, the code by text, the claim, the tow truck by A2A, four claim agents, ten MCP servers, the prepared payment.

**Not there yet:**

- No real person's voice was measured. Accents, crying and traffic noise will be harder.
- Photos are read by a stand-in, not by a model that sees.
- The page where a person releases a payment, and the real handover of a call.
- A connection to a real phone system.
- Traces, dashboards, a load test. One graphics card serves about two callers who listen at the same moment.
- It has not run in a cloud.

## Source

The source is private. I'm happy to walk through it or give read access for a review. Contact via [LinkedIn](https://www.linkedin.com/in/hemchandrapadhalni/).

This is an independent project with invented data. It isn't based on any insurer's system or documents. Genesys, Google and the other names belong to their owners. The text and the media are licensed under [CC BY-NC-ND 4.0](LICENSE).

---
Hem Chandra (Shraman) Padhalni · AI Practice Head · Forward deployed architect · Technology leadership
