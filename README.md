# 4 open-source add-ons that make Claude design better websites

From the [@iqan.io](https://www.instagram.com/iqan.io/) reel *"Claude can now design websites that don't look AI-made."*
Each one plugs into **Claude Code**, so you describe the site in plain English and Claude builds it with real design rules.
Facts and links checked on **8 December 2026**.

| Add-on | What it adds | Licence | GitHub stars* |
| --- | --- | --- | --- |
| [Impeccable](#1-impeccable--real-design-rules-and-an-ai-slop-detector) | design rules, reviews, and a detector for the generic "AI look" | Apache-2.0 | 123,882 |
| [Emil Kowalski's skills](#2-emil-kowalskis-skills--polished-animations) | animation and design-engineering know-how | MIT | 63,685 |
| [Taste Skill](#3-taste-skill--no-more-generic-ai-pages) | art direction, reference images and a browser check | MIT | 127,004 |
| [Playwright MCP](#4-playwright-mcp--claude-opens-the-site-and-checks-it) | lets Claude open the site in a real browser and check it | Apache-2.0 | 40,753 |

\*Read from the GitHub API on 2026-12-08.

**Honest notes before you start**
- The four add-ons are free and open source. **Claude Code itself is not free:** it needs a Pro, Max, Ultra, Team, Enterprise or Console account; the free claude.ai plan doesn't include it ([docs](https://code.claude.com/docs/en/setup)).
- Impeccable also sells an optional **Pro** plan ($20/month on 8 Dec 2026). Everything below uses only the free skill.
- Install only from the official links below. Skills are instructions Claude follows, so read what you install.

---

## 0. Install Claude Code

From the [official setup page](https://code.claude.com/docs/en/setup):

- macOS, Linux, WSL: `curl -fsSL https://claude.ai/install.sh | bash`
- Windows PowerShell: `irm https://claude.ai/install.ps1 | iex`

Then open a terminal in an empty folder for your site and run `claude`. Sign in when asked.
You also need [Node.js](https://nodejs.org) (version 22 or newer covers all four add-ons).

## 1. Impeccable: real design rules and an AI-slop detector

"The design vocabulary for your coding agent" by Paul Bakaus. It gives Claude a design vocabulary and commands to critique, audit and polish, and its detector catches the defaults that make pages look AI-made.

1. In your project folder, run: `npx impeccable install`
   (or inside Claude Code: `/plugin marketplace add pbakaus/impeccable`, then open `/plugin` and install Impeccable).
2. In Claude Code, run `/impeccable init` once per project.
3. Then name a command and a target, for example:
   - `/impeccable critique the pricing cards` (a scored review)
   - `/impeccable audit` (accessibility, performance, responsiveness)
   - `/impeccable polish the hero` (the final pass before shipping)

Source: [github.com/pbakaus/impeccable](https://github.com/pbakaus/impeccable) · [impeccable.style](https://impeccable.style)

## 2. Emil Kowalski's skills: polished animations

"Skills for Designers and Engineers" by Emil Kowalski (who helped build the UI of Linear and Vercel, per his site). They teach Claude when and how to animate, so motion feels smooth instead of random.

1. Inside Claude Code: `/plugin marketplace add emilkowalski/skills`
2. Then: `/plugin install emil@emilkowalski`
   (or from a terminal: `npx skills@latest add emilkowalski/skills`)
3. Ask for motion in plain words, e.g. "animate the menu opening and the cards appearing". The skills guide how Claude does it.

Source: [github.com/emilkowalski/skills](https://github.com/emilkowalski/skills) · [aiforui.dev/skills](https://aiforui.dev/skills)

## 3. Taste Skill: no more generic AI pages

"Agent skills that give coding agents taste: art direction, reference images and a browser check instead of generic AI pages." The site shows the same page built with and without it.

1. From a terminal: `npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"`
   (or inside Claude Code: `/plugin marketplace add Leonxlnx/taste-skill`, then `/plugin install taste-skill@taste-skill`)
2. Needs Node 22+ and Chrome, Edge or Chromium. It needs no API keys.
3. Ask Claude to build or redesign a page; the skill steers the art direction and checks the result in a browser.

Source: [github.com/Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) · [tasteskill.dev](https://tasteskill.dev)

## 4. Playwright MCP: Claude opens the site and checks it

Microsoft's Playwright MCP server lets Claude drive a real browser: open your site, click through it, and look at what it built, so it can fix what's broken.

1. From a terminal: `claude mcp add playwright npx @playwright/mcp@latest`
2. Needs Node.js 20 or newer.
3. In Claude Code, ask: "open the site in the browser, check it on a phone-sized screen, and fix anything that looks off."

Source: [github.com/microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) · [playwright.dev](https://playwright.dev)

---

## Put it together

In your project folder, start `claude` and describe the site you want, for example:

> Build a one-page site for a neighbourhood bakery: hero with the bread, menu, opening hours, map. Use Impeccable and the taste skill for the design, add subtle animations, then open it with Playwright and fix anything that looks off on a phone.

Then run `/impeccable critique` on the result and ask Claude to apply what it finds.

---

Not affiliated with any of these projects. Follow [@iqan.io](https://www.instagram.com/iqan.io/) for one AI tool like this, every day.
