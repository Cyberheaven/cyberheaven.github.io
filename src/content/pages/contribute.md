---
title: "Contribute"
description: "How to help CyberHeaven: where your work goes, what we expect, our AI policy, and what happens after you send something in."
---

CyberHeaven is free and run by volunteers. You don't need to be an expert, and you don't need to write code. This page is the full guide for the website and for our community projects.

## Where things go

| You have… | Send it to |
| --- | --- |
| An article, a fix, a resource or a glossary term | The [website repository](https://github.com/Cyberheaven/cyberheaven.github.io), or the [content editor](/admin) if you'd rather not touch code |
| A tool, script, CTF challenge, lab or anything else that helps the community | The [community-projects repository](https://github.com/Cyberheaven/community-projects) |
| A question, or an idea you're not sure about | [Discord](https://discord.gg/QH8mRSCdW9) |
| A security issue | [Email us privately](mailto:cyberheavenhq@proton.me?subject=Security%20issue), please don't open a public issue |

## Write or fix an article

1. **Pitch it first.** For a new article, [open a pitch](https://github.com/Cyberheaven/cyberheaven.github.io/issues/new/choose) or post it on Discord: the topic, who it's for, and what you'd cover. It saves you from writing something we already have.
2. **Write it.** Sign in to the [content editor](/admin) with GitHub, or edit the Markdown in the repository. The editor's *Start here* page explains how it works.
3. **Send it for review.** You're credited by name when it's published.

Small fixes, like a typo or a dead link, don't need a pitch. Just send them.

A good article is written for beginners, explains terms the first time they appear, links to its sources, and only includes commands you have run yourself.

## Share a project

Tools, scripts, CTF challenges, labs, detection rules and cheat sheets are all welcome in [community-projects](https://github.com/Cyberheaven/community-projects). Each project gets its own folder.

1. Copy the `_template` folder and rename it.
2. Fill in its README: what it does, how to run it, and who maintains it.
3. Add your project to the list in the main README and open a pull request.

Three rules keep the repository safe to use:

* **No live malware, stolen data, or real passwords and keys.** Link to a trusted source for samples instead.
* **Only for systems you're allowed to test.** Say so in the README if a tool could be misused.
* **No flags from a running CTF.** Share the challenge once the event is over.

## AI policy

You can use AI tools. You can't hand us slop: work that was generated, not checked, and left for a volunteer to clean up. We judge the work, and you're responsible for all of it.

* **Tell us.** If AI helped write your text or code, say which tool and what it did. One line is enough, for example: "Claude drafted the introduction, and I rewrote it and tested every command." Spell-checking and autocomplete don't count.
* **Check everything.** Run the commands, test the code, and open every source you cite. AI invents links, tool options and facts.
* **Understand it.** If a reviewer asks why something is there, answer in your own words.
* **No unattended agents.** A person has to read a pull request, issue or comment before it's sent.
* **Keep private data out of AI tools.** That includes other people's details and evidence from real cases.

Put the disclosure in your pull request. If you use the content editor, add it as a comment on the pull request it opens for you. Telling us never counts against you. Hiding it does.

**What happens to slop:** we close it with a short note and no detailed review. You're welcome to fix it and try again. If it keeps happening, we'll stop accepting your contributions.

We don't use AI detectors. They get it wrong too often, especially for people writing in a second language.

## What happens next

* **Automatic checks run first.** On the website, they look for broken links, unsafe content and build errors.
* **A volunteer reviews it.** They may ask for changes or edit small things themselves. Reviews can take a while, so ask on Discord if you've heard nothing after a week.
* **It's published.** If we say no, we'll tell you why.

People who contribute regularly can be invited to become writers, editors or maintainers.

## Credit and licences

You must have the right to share what you send us, and you keep the credit for it.

* **Website articles and content** follow our [terms](/legal#content-and-contributions).
* **Community projects** are released under the MIT licence, unless the project's folder has its own licence file.

Everywhere we work together, the [community guidelines](/legal#community-guidelines) apply: be respectful and give feedback on the work, not the person.
