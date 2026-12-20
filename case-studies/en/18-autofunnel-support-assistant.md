🇷🇺 [Русский](../ru/18-autofunnel-support-assistant.md) · 🇬🇧 [English](../en/18-autofunnel-support-assistant.md) · 🇪🇸 [Español](../es/18-autofunnel-support-assistant.md)

# Case Study: AutoFunnel AI Support Assistant

**Status:** 🧪 MVP running in Telegram · answer completeness is being improved before launch to all users · closed source

---

## Problem

[AutoFunnel](10-autofunnel.md) users ask support about things the documentation already covers: why a funnel did not fire, how to connect a channel, where to enable payments. Finding the right section takes time, and waiting for a person takes longer.

The assistant has to find the section, answer from it with a link, and not make things up. If the documentation has no answer, it must say so and hand the question to a person.

## Features

**Answers from the documentation.** The knowledge base is built only from the service's public pages: 13 pages, 23 documents, 300 chunks. Answers based on the documentation link to the section on the website.

**Honest refusal.** A question outside the knowledge base gets "this is not in the documentation" and the support contacts.

**Handover to a person.** Each answer has "Helped" and "Need a person" buttons. The second one records the question for support along with the sections found.

**Secret protection.** Tokens, keys, passwords, card numbers, emails and phone numbers are masked before anything reaches the model. If a user sends a secret, the bot asks them to delete the message and reissue the key.

**Context.** The bot remembers the last two exchanges, so it understands follow-up questions.

## Business value

A routine question is closed in seconds with a link to the instructions, and support is left with what the documentation does not cover. Unanswered questions show which articles still need to be written.

## Stack

Python · aiogram 3 · Qdrant · BM25 · RRF · OpenAI (gpt-5.4-mini, gpt-6-luna, text-embedding-3-small) · Gemma 4 26B · SQLite · systemd · pytest · basedpyright

## Engineering decisions

**Hybrid search.** The model rewrites the question into 1–4 queries in the language of the documentation. Semantic search and keyword search with Russian morphology are merged by rank, and up to 10 chunks go into the context.

**Code checks the link, not the model.** The address in the "Source" line is accepted only if it comes from the retrieved chunks.

**Three model tiers.** If the main model does not answer within 10 s, the backup does; if the cloud is down entirely, our own Gemma 4 26B on a GPU server answers. Without the embedding service, search keeps working by keywords. Quality in this emergency mode was not measured separately; only the fact that the bot answers was checked.

**A log without user ids.** Questions and answers are stored after masking, a salted hash replaces the id, and records are kept for 90 days.

## Metrics

An AI agent wrote the held-out set of 22 questions from the website pages, and the bot was not tuned on it. The answers were graded blind by AI judges, not by people.

| metric | value |
|---|---|
| Correct / partial / wrong | **12 / 10 / 0** of 22 |
| Previous version on the same questions | 9 / 11 / 2 |
| Questions outside the knowledge base | 2 of 2 honestly "not in the documentation" |
| Required fact found by search (working sets) | 53 of 54 |
| Response time | median 3.7 s, 95 % under 5.5 s |
| Cost per answer | about 0.41 RUB |

55 % of answers are correct against an MVP target of 85 %, so the bot has not been launched to all users yet. Of the 10 partial answers, 6 lack a detail or contain an extra phrase, and 4 contain an inaccuracy. Next steps: articles for unanswered questions, reranking and a completeness check.

## Role

Product owner: problem statement, requirements, decisions on quality and launch. The code, tests and deployment were done in Claude Code under my direction. Graduation project of the "Prompt Engineering 3.0" course.

## Screenshots

![Architecture](../../assets/support-assistant-diagram.svg)

## Run

The bot runs as a service on an owned server. Source code and addresses are not published. The service itself: [autofunnel.optimum-ltd.com](https://autofunnel.optimum-ltd.com).

---

[← Back to portfolio](https://github.com/alexanderomobile/portfolio/blob/main/README.en.md)
