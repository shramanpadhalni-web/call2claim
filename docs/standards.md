# Compared with OWASP and other standards

Checked on 27 December 2026. This is my own comparison, line by line with the code. It is no certificate, and nobody outside has audited it.

*Held:* there is a protection, and a test or the design shows it. *Partly:* there is one, with a known gap. *Open:* not solved yet.

## [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/top-10-for-agentic-applications-2026/)

| | Risk | State | In Call2Claim |
|---|---|---|---|
| ASI01 | Agent goal hijack | partly | a caller's words count as speech, never as an order. Rules decide about cover and money. A model's opinion about the story can still be influenced |
| ASI02 | Tool misuse | held | each agent has its own short list of tools. None takes an amount of money |
| ASI03 | Identity and privilege abuse | partly | own login for each agent. A token counts for one server, one claim, five minutes, and an agent has to show who gave it the claim. A quicker way to switch an agent off is missing |
| ASI04 | Supply chain | open | main libraries have fixed versions. Signed images and a list of parts are missing |
| ASI05 | Unexpected code execution | held | nothing that a model writes is executed. Containers have no Linux rights, and nearly all have a read-only disk |
| ASI06 | Memory and context poisoning | held | agents remember nothing between claims. Facts are added, never overwritten |
| ASI07 | Communication between agents | partly | signed tokens between agents, and a strange answer is refused. Encryption between the containers is missing |
| ASI08 | Cascading failures | partly | a missing answer sends the claim to a person. A stop button is missing |
| ASI09 | Human trust in agents | partly | Maya says that she is a computer, and quotes are checked word for word. The page for the person who decides isn't built |
| ASI10 | Rogue agents | open | every tool call is written down. Nothing raises an alarm yet |

## Other lists and protocols

| Standard | How it was used |
|---|---|
| [OWASP Top 10 for LLM Applications 2026](https://genai.owasp.org/top-10-for-llm-applications-2026/) | compared. Held: excessive agency, hidden context, output handling. Open: supply chain. Vectors aren't used. The rest partly |
| [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/) (beta) | compared. Every tool wants a token made for exactly this server |
| [MCP](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) and [A2A](https://a2a-protocol.org/latest/topics/enterprise-ready/) | login between agents and tools, and between agents |
| [RFC 8693](https://www.rfc-editor.org/info/rfc8693), [RFC 8707](https://www.rfc-editor.org/info/rfc8707) | the idea: a token shows who asked, and for which server it is. Not complete implementations |
| [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final), zero trust | being in the network gives no right to a tool. No agent reaches the database or the internet, tried from inside the containers |
| [OWASP Docker rules](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html) | rights, networks, limits and disks |

## What the comparison found

Two things were weaker than I had written. An agent could name any claim and got a token for it, and all containers shared one network. Both are fixed, and the new tests failed on the old version.
