# TANGENT

An AI brainstorming workspace where a conversation is a tree, not a list. Branch off from any point, explore the side question in its own thread, and see every branch on a live mind map.

Built by a team at ACM @ UT Dallas, Fall 2026. This is my fork of [acm-projects/TANGENT](https://github.com/acm-projects/TANGENT).

## What I built

- **Research with sources:** academic paper search through Semantic Scholar, PDF ingestion by a background worker, and cited evidence inside the tree ([`backend/app/papers/`](backend/app/papers)), plus web search for nodes and the agent ([`web_search.py`](backend/app/web_search.py)).
- **Streaming AI replies:** the endpoint that streams model responses into a node, and per-node streaming so independent branches can answer at the same time.
- **The tree API and its UI wiring:** endpoints to load a project's tree and fork a node, and the frontend connection that moved the chat and mind map from mock data to the real backend.
- **Agent tools:** the first tool suite for the agent (graph navigation and cross-source search), which teammates and I have extended since.
- **Sharing:** sharing a single branch, invites, and giving a collaborator their own copy on first edit.
- **Sign-in and onboarding screens:** Google sign-in, session retention and the invite flow.
- **On the mind map:** colored tags and pins.

See [my commits](https://github.com/77YR/TANGENT/commits?author=77YR) for the detail.

## The hard part

To answer a prompt on a branch, the server rebuilds that branch's history by walking its ancestors. If the walk is wrong nothing crashes: the model just answers from a conversation that never happened. So the server owns context reconstruction, and that code is pure and unit-tested. [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) explains the design.

## Stack

Next.js, React, TypeScript, React Flow, Zustand, FastAPI, PostgreSQL (Supabase), OpenRouter.

## Docs

| Doc | What it covers |
|---|---|
| [DEVELOPMENT.md](docs/DEVELOPMENT.md) | Running and testing it |
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | How it works and why |
| [FILE_STRUCTURE.md](docs/FILE_STRUCTURE.md) | Where code lives |
| [DESIGN.md](docs/DESIGN.md) | UI layering and styling |

## Team

Prakrit Chauhan, Ryan Strobel, Tejas Katira and Yafi Rahman. Project manager: Akilan Chithra Sathish. Industry mentor: Sam Stegall.
