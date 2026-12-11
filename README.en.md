# Small Business Kit - AI Solutions

[![Small Business Kit - AI Solutions](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-solucoes-pequena-empresa-ia/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

**Four business pains. One solution for each. AI builds it, you approve.**

## What it is

You want to fix the pains that eat the most time in your small business, one at a time, without hiring a programmer.
This free project shows the solution to four of them. For each one, it gives you a **ready-made prompt** to paste into
the Claude app (Code tab). The AI builds the solution in a new folder on your computer. It asks what it needs to know
about your business, tests it with you, and teaches you the command to use it again. Nothing goes out to any client without your ok.

## 📖 User guide

Full guide (landing page + the 4 solutions with a copy button): **https://linnoff88-dev.github.io/arckhe-solucoes-pequena-empresa-ia/guia/en/**

## The 4 solutions

| pain | solution | prompt | how it comes |
|---|---|---|---|
| "I don't have time to post" | **The month's posts ready before lunch**: a calendar of 12 posts, captions in your voice, and 4 reel scripts to shoot in one afternoon | [`prompts/1-conteudo.md`](prompts/en/1-conteudo.md) | the prompt builds it |
| "The client asks for a price and vanishes" | **Clients who don't vanish**: an instant quote, follow-ups on day 2 and day 7, a reminder the day before | [`prompts/2-cliente-que-nao-some.md`](prompts/en/2-cliente-que-nao-some.md) | the prompt builds it |
| "I'm afraid of using AI the wrong way" | **Safe AI in your business**: a one-page policy, text masked before you paste it, checking a skill before you install it | [`prompts/3-ia-segura.md`](prompts/en/3-ia-segura.md) | the prompt builds it |
| "Nobody finds me" | **Does your business show up in AI?**: a checklist on your website, your clients' questions, the 3 fixes to do first | [`prompts/4-aparece-na-ia.md`](prompts/en/4-aparece-na-ia.md) | uses the [kit-apareca-nas-ias](https://github.com/linnoff88-dev/kit-apareca-nas-ias), already built |

## Getting started

1. Open the Claude app on your computer and go to the **Code** tab.
2. Pick the pain that weighs most today. Open its prompt (table above or the guide) and paste it into Claude.
3. Answer the AI's questions and approve each step. At the end, it tells you which command to call next time.

Want a ready-made team instead of building? This project's sister is the
[Small Business Kit - AI Agents](https://github.com/linnoff88-dev/kit-pequena-empresa-agentes-ia).

---

## Technical setup

**Requirements:** the Claude app with a paid plan (Pro or higher), Code tab (Claude Code); Windows or macOS. There is no
installer: each prompt is a text file in `prompts/` that Claude Code runs, creating a new folder in `~/Documents`.

**What each prompt builds**

| prompt | folder created | main files | commands |
|---|---|---|---|
| `1-conteudo.md` | `conteudo-ia/` | `CLAUDE.md`, `minha-empresa/perfil.md`, `minha-empresa/tom.md`, `.claude/settings.json`, `.claude/skills/mes-de-posts/SKILL.md`; output in `conteudo/<ano-mes>/` (`calendario.md`, `posts.md`, `reels-sabado.md`) | `/mes-de-posts` |
| `2-cliente-que-nao-some.md` | `cliente-ia/` | `CLAUDE.md`, `minha-empresa/precos.md`, `minha-empresa/tom.md`, `controle/pendentes.md` (in `.gitignore`), `.claude/settings.json`, 3 skills | `/orcamento`, `/retorno`, `/lembrete` |
| `3-ia-segura.md` | `ia-segura/` | `politica-de-ia.md`, `CLAUDE.md`, `.claude/settings.json`, 2 skills | `/antes-de-colar`, `/conferir-skill` |
| `4-aparece-na-ia.md` | `aparece-na-ia/` | clone of `kit-apareca-nas-ias` + `relatorio.md` | — (runs once) |

**Shared safety locks (prompts 1–3):** `.claude/settings.json` blocks `rm`, `curl`, `wget`, `sudo`, `git push`, and reading
`.env` or any file with "senha" (password) in its name. The generated `CLAUDE.md` files forbid publishing, sending, making up prices or deadlines,
and keeping any client data beyond their first name. Every prompt ends with "don't change anything outside the folder without my yes."

**Tests:** December 7, 2026, two rounds. Each prompt ran with `claude -p --model sonnet --permission-mode acceptEdits` in an empty folder with a made-up business. (1) bakery → 12 posts + 4 reels, only prices from the profile. (2) auto repair shop → 2 quotes, 1 follow-up, 3 reminders; `grep` found no phone number or CPF (Brazilian taxpayer ID). (3) hair salon → `/antes-de-colar` masked 13 items; `/conferir-skill` caught the bait skill with hidden `tar` + `curl` → "don't install." (4) arckhe → kit cloned, `confere.sh` on 5 pages: 45 ok, 0 failures. In `-p` mode, Claude Code doesn't write to `.claude/` without approval: the files go to a proposals folder and the AI asks for your yes. In the app, the owner approves on screen.

## The process, start to finish

1. 🧠 **Pick the pain** — the owner reads the guide and picks one of the 4.
2. 🧠 **Paste the prompt** — `prompts/<n>-*.md` into Claude Code (the app's Code tab).
3. 🤖 **The AI builds** — it creates the folder, asks about the business profile, and saves rules, safety locks, and skills (or downloads the kit, for #4).
4. 🤖 **The AI tests** — it runs the command once with an example and shows the result.
5. 🧠 **Use it** — the owner opens the folder in a new conversation and calls the command (`/mes-de-posts`, `/orcamento`, `/retorno`, `/lembrete`, `/antes-de-colar`, `/conferir-skill`), checks the result, and sends it themselves.
6. 🤖 **Project test (maintainer)** — each prompt runs with `claude -p --model sonnet` in an empty folder, with a made-up business, before publishing.

## Roadmap · Playbook · Kit

- **Roadmap:** the guide (the pains, how it works, the solutions).
- **Playbook:** the prompts in `prompts/` play this role. Each one is the step-by-step from an empty folder to a working solution. No separate `PLAYBOOK.md`.
- **Kit:** solution 4 has a ready-made kit ([kit-apareca-nas-ias](https://github.com/linnoff88-dev/kit-apareca-nas-ias)). Solutions 1–3 don't have a downloadable kit yet: the prompt builds it.

Free and open, from [ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-solucoes-pequena-empresa-ia).
