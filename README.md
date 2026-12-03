<p align="center">
  <a href="https://berkeokur.github.io/thecommit/">
    <img src=".github/readme/x-header.png" alt="The Commit: AI, chips, security, platforms and the world on page 10. A new issue every Saturday." width="100%">
  </a>
</p>

<p align="center">
  <b>Technology news, explained in plain language. Ten pages, every Saturday. Free.</b>
</p>

<p align="center">
  <a href="https://berkeokur.github.io/thecommit/"><img src=".github/readme/button-website.png" alt="Visit the website" width="280"></a>
</p>

---

## What it is

**The Commit** is a small technology newspaper that comes out every **Saturday at 10:00 Europe/Rome**. Each issue is ten A4 pages: something you can read in about 15 to 17 minutes, on screen or printed and folded on the kitchen table.

It covers AI, the big products and platforms, security and privacy, regulation, what companies are actually doing, and technology beyond Silicon Valley. There is a full page on **AI**, explaining the week's most consequential development, and a full page on **semiconductors**: memory, new factories, lithography, Chinese chipmaking, advanced packaging. The last page is a short briefing on the world outside tech.

Every issue also has a **GitHub edition**: two pages on the open-source projects people are starring this week, six practical tools explained for home tinkerers and power users, plus Model watch with new lab releases and trending open models.

<p align="center">
  <img src=".github/readme/og-card.png" alt="The Commit link card: technology news, explained in plain language. Ten pages, every Saturday." width="80%">
</p>

## Inside an issue

| Page | Section | What you get |
|:---:|---|---|
| 1 | **Cover** | The week’s main story and pointers into the issue |
| 2 | **Lead & radar** | The main development and four short items |
| 3 | **AI** | The week’s main AI story, explained |
| 4 | **Semiconductors** | Global chip industry and supply chains |
| 5 | **Security & digital life** | Security, privacy, products and platforms |
| 6 | **Explainer** | One question, answered clearly |
| 7 | **Weekly feature** | A developing story, examined |
| 8–9 | **Companies & markets** | Company actions and market figures |
| 10 | **World** | Six consequential world developments |
| web | **GitHub** | Six power-user repositories and Model watch |

<p align="center">
  <img src=".github/readme/issue-pages.png" alt="All eight pages of issue 001 and the two pages of its GitHub edition, side by side" width="100%">
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <img src=".github/readme/story-poster.png" alt="Each issue as a git log: lead, tech, chips, explainer, companies, markets, world, github" width="100%">
    </td>
    <td width="50%" valign="top">
      <img src=".github/readme/github-card.png" alt="The Commit GitHub edition: 6 power-user repositories and Model watch" width="100%">
      <br><br>
      <h3>The GitHub edition</h3>
      <p>GitHub's trending page tells you <i>what</i> is popular, but rarely what a project does or who it is for. The GitHub edition covers six repositories for home tinkerers and power users across two pages, alongside Model watch. Each gets its exact stars and gains and a 75–90-word explanation: what it does, who it helps, what makes its approach distinctive, and what its documentation says about limitations.</p>
      <p>Every repository name links straight to GitHub.</p>
    </td>
  </tr>
</table>

## Why I made it

I wanted a newspaper for the technology I care about. Most tech news either assumes you already know everything or buries one real development under ten press releases. I wanted the opposite: a short paper with a beginning and an end, that tells me what actually happened, how we know, and why it matters. I also wanted it to take chips seriously, because so much of what happens in AI and computing comes down to who can build what, where, and how fast.

So I built one. It started as a personal paper I print at home twice a week, and it worked well enough that I wanted to share it.

## How it's made

The Commit is **written by AI** and says so on every issue. A small pipeline on a home server makes each one:

<p align="center">
  <img src=".github/readme/pipeline.png" alt="Pipeline: Collect (script) → Pick (AI) → Fetch (script) → Write (AI) → Check (sources and PDF layout) → Publish (PDF, web, English and Turkish). Source validation and certified PDFs are required before release." width="100%">
</p>

Scripts gather the news; AI picks and writes, working only from the pages the scripts collected; every number and quote is checked against its source before an issue goes online. Every story links to that source, so you can always read the original.

## It's free

The Commit is **free to read**: no paywall, no sign-up, no ads, no tracking. Read it in the browser or download the PDFs and print them (A4, 100%, double-sided, flip on the long edge).

<p align="center">
  <a href="https://berkeokur.github.io/thecommit/"><img src=".github/readme/button-website.png" alt="Visit the website" width="280"></a><br>
  <sub>berkeokur.github.io/thecommit</sub>
</p>

## About this repository

This repository holds the **published website** and is generated automatically: each new issue and daily market update is pushed here by the publishing server, so changes made here directly are overwritten. Found a mistake in an issue? Please [open an issue](https://github.com/berkeokur/thecommit/issues) and link the story.

Market figures are for information only and are not investment advice.

<p align="center">
  <img src=".github/readme/avatar.png" alt="The Commit logo" width="72"><br>
  <sub>Created by Berke Okur · AI-written</sub>
</p>
