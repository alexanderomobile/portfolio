🇷🇺 [Русский](../ru/19-birthday-cards-bot.md) · 🇬🇧 [English](../en/19-birthday-cards-bot.md) · 🇪🇸 [Español](../es/19-birthday-cards-bot.md)

# Case Study: Birthday Cards Bot for HR

**Status:** 🧪 MVP with documentation, being shown to the client · runs in Telegram on our server (test group) · MAX covered by tests against a simulated API; the client connects the production MAX bot · closed source

---

## Problem

An internship assignment at ZeroCoder for a group of companies. The HR department congratulates employees with birthday cards in the shared corporate chat. In Russian the card needs the person's full name in the accusative case and the job title in the genitive ("congratulates Irina Sergeevna Belova, leading occupational safety engineer" — every word changes its ending), plus a poem, a background and the logo of the right company.

HR writes birthday messages in whatever way is handy: a form, a comma-separated line or an ordinary sentence with a greeting and a signature. The bot has to understand such a message, get the name, date and age right, and never let a wrong card into the shared chat.

## Features

**Free-form messages.** A form ("Name: …", "Date of birth: …"), a line ("Gromov Sergey Petrovich, 23.12.1979, senior storekeeper, central warehouse") or a sentence ("Today is the birthday of Irina Sergeevna Belova, leading occupational safety engineer"). One message can name several people. The bot understands "today" and "tomorrow", age and jubilee, expands abbreviated job titles, and skips greetings, thanks and signatures.

**Declension.** The name on the card is in the accusative case, the job title and department in the genitive. Where the bot is unsure of a declension or of how it read the message, the draft caption says "⚠️ … please check". If the name does not show whether the person is a man or a woman, the bot asks with buttons.

**Draft for review.** This is the default mode: a person sees every card. HR gets the exact image that will go to the groups, with buttons: publish, new poem, new background, edit, cancel. After publishing, a card can be removed from the groups within 48 hours.

**Instant mode.** Switched on in the settings; we recommend doing it after a trial period. A card goes out by itself only if the bot recognized the whole message and has no doubts, and HR gets a copy with a "Remove from groups" button. A card with any doubt waits for a person, and the caption says what to check.

**Scheduler.** A card can be set for a future date. From an employee list (.xlsx or .csv) the bot prepares birthday cards by itself: preparation in the morning, publishing at the set time, and after downtime the missed days of the past week are caught up.

**Groups and access.** A card goes to Telegram and MAX groups at once; each group has its own company filter. Access is by one-time invitations, with administrator and HR roles.

## Business value

One message and a tap on "Publish" are enough for HR: a card with correctly declined name and job title reaches the shared chat on time, in the style of the employee's own company. If generation is unavailable, the card still comes out: the poem and background are taken from a checked library.

## Stack

Python 3.12 · asyncio · aiohttp · httpx · SQLite (WAL) · pymorphy3 · pytrovich · Playwright (Chromium) · Jinja2 · Pillow · openpyxl · OpenAI · Gemma 4 26B · Z-Image Turbo (ComfyUI) · systemd · pytest · basedpyright

## Engineering decisions

**Three generation modes and a fallback.** "Our server": Gemma 4 26B writes the poem and Z-Image Turbo draws the background on our own GPU server; nothing leaves for generation. "External": OpenAI first. "Auto": OpenAI first for poems, our server first for backgrounds. The order follows measurements: the external model gave about 32 good poems out of 36, the local one about 1 good in 4–6, while local backgrounds were as good as external ones, faster and free. If no provider answers, the poem and background come from the library: 203 checked quatrains and 54 backgrounds in nine themes.

**Privacy.** The external API receives only gender, jubilee age, month, tone and the profession stripped of department and names: "leading occupational safety engineer" → "leading engineer". If the bot is not sure the job title is clean, it is not sent at all. Names, dates, phone numbers, company and department never leave our side. Message parsing by a model uses only the local one.

**Poems checked by code.** Exactly four lines, no informal "you", grammatical gender matching the person's gender, no words from the name or company names, no lines repeated from recent cards. For the local model and the library, rhyme and even meter are also required.

**Two checks before self-publishing.** Parsing rules cannot cover every phrasing: each new review found phrasings the rules did not know, and in instant mode a mistake reaches the shared chat with no person in the loop. So before a card made from an HR message can go out by itself, two independent modules check it. The check starts from the card and works by a whitelist: everything on the card must be found in that person's part of the message, and the job title must be on the list of professions. The acceptance check starts from the message: all of it must consist of familiar parts (name, job title, date, age, form lines, greeting, signature, wishes), and every field of the card must come from a piece that belongs to that person. Words that change the meaning ("or", "not", "soon", "yesterday") and anything unrecognized are a doubt: the card waits for HR, and the caption names the reason and quotes the part of the message the bot did not understand.

**Background fit for text.** Code checks that the middle of the background is light and calm and that every block of the card has room free of decoration. The renderer fits font size to long names and job titles, and the heading and poem move around the decoration using the background's decor map.

**Delivery reliability.** A send that may have arrived is not blindly repeated, so groups get no duplicates; the bot asks HR to check the group instead. A publication cut off by a restart is finished in the remaining groups. If a platform is silent for more than 3 minutes, administrators get one message, and another one when the link is back.

**Deployment.** Before the restart the full test suite runs on the server and the database is backed up; if the new version does not stay running, the previous one is restored. The service runs in a systemd sandbox. Images and personal data of cards older than 90 days (configurable) are deleted.

## Metrics

The instant-mode acceptance corpus is 3925 HR messages with fictional people: forms, lines, sentences, forwarded and deliberately confusing messages. Expectations were written from the meaning of each message, not copied from program output. Every message goes through the bot's real core (rule parsing, declension, the check, the acceptance check, the scheduler); messengers, generation, rendering and the parsing model are fakes in this run. Separately, the bot was tested on fresh sets: messages it never saw during development.

| metric | value |
|---|---|
| Acceptance corpus: 3925 messages | **2843 cards went out by themselves, wrong among them: 0** |
| Fresh set: 355 messages | 402 cards, **370 went out by themselves, wrong among them: 0** |
| Fresh set: needless waiting | of 398 correct cards, 23 (5.8 %) waited for confirmation without need |
| Fresh set: 325 deliberately confusing messages | in instant mode **12 wrong cards** would have gone out by themselves; the bot held the other wrong ones |
| Automated tests (run on the server) | 16 418: 16 248 passed, 86 skipped, 84 expected failures (xfail) |

The twelve wrong cards on confusing messages come from a pet name, part numbering "2/2:" read as a date, a date inside a proper name and a cut-off message. So by default a card goes out after HR confirms it, and instant mode is switched on after a trial period.

## Role

Intern on the assignment: analysis of the client's requirements, the development spec, decisions on quality and privacy. The code, tests and deployment were done in Claude Code under my direction.

## Screenshots

HR message → card: the bot's real parsing, declension and rendering; people and logo are placeholders.

![Cards made from HR messages](../../assets/bday-cards-examples.jpg)

![Architecture](../../assets/bday-cards-diagram.svg)

## Run

The bot runs as a service on an owned server with a Telegram test group: since 22.12.2026, the final version since 24.12.2026. The MVP is being shown to the client together with documentation: the spec, a guide for HR, an administrator's guide to installation and setup, and step-by-step instructions for moving the bot to the client's server. Source code, the bot's name and addresses are not published.

---

[← Back to portfolio](https://github.com/alexanderomobile/portfolio/blob/main/README.en.md)
