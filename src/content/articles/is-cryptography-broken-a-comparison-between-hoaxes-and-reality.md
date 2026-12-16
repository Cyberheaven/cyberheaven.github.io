---
title: Is cryptography broken? A comparison between hoaxes and reality.
category: ''
date: 2026-12-16
author: ''
excerpt: ''
cover: ''
coverAlt: ''
tags: []
draft: false
---



For about two weeks, headlines about cryptography have swung from alarming to absurd. "AI broke encryption." "Bitcoin is finished." "RSA is dead." "NSA knew all along." Some of it is nonsense. Some of it is real. The annoying part is that the real part and the nonsense part are tangled together, and you can't tell which is which from a screenshot.

So here's the untangled version, written for people who don't do cryptography for a living.

## The short version

- **Real:** Two AI labs, Anthropic and OpenAI, have said publicly that their researchers found weaknesses in some of the cryptography protecting the internet. The US government acted on it. Chrome, Cloudflare and others are changing things. [1][3][7][13]
- **Reported, not confirmed by the labs:** The weakness is in elliptic curve cryptography (ECC). That comes from the New York Times, citing unnamed people. [11]
- **Not shown to anyone:** A broken key. As of December 14, nobody has publicly recovered a private key from a real, standard curve. [17]
- **Unknown:** Which curves, how badly, and at what cost. The labs aren't publishing their methods. [1]
- **The hoax part:** The viral versions. "ECC is cracked, wallets are getting drained," "RSA-2048 is broken," "here's the proof." None of that has evidence behind it. More in Section 5.

The panic is running ahead of the evidence. The caution is justified. Confusing the two has made the story louder than the facts support.

## 1. What is elliptic curve cryptography?

Public-key cryptography solves a weird problem. How do two strangers agree on a secret over a connection anyone can listen to?

ECC does it with a math game on a curve. Here's the beginner version.

Imagine a fixed starting point on a special curve. You pick a secret number, say 1,000,000, and "hop" from the starting point that many times, following a set rule. You land somewhere. That landing spot is your **public key**. You can show it to the world.

Doing the hops is quick, because there are shortcuts. But if someone only sees where you landed, working out _how many hops_ you took is brutally hard. That secret number is your **private key**. This one-way difficulty is called the elliptic curve discrete logarithm problem, which is a scary name for "count the hops backwards."

You use ECC all the time without knowing it. It helps secure HTTPS connections, SSH logins, messaging apps, and the signatures that authorize Bitcoin and Ethereum transactions. [26][25]

### The curves you'll keep seeing in the news

| Name | Where you'll find it |
| --- | --- |
| **P-256** (a.k.a. secp256r1) | Web certificates, lots of enterprise software |
| **X25519 / Ed25519** (Curve25519 family) | Modern TLS, SSH, messaging apps |
| **secp256k1** | Bitcoin and many other blockchains. Not the same curve as P-256. [26] |
| **P-384 / P-521** | Larger NIST curves. The NSA has long approved only these for national security systems |

### What "128-bit security" means, and why 256-bit keys

A 256-bit elliptic curve key is meant to give you about **128 bits of security**. The best known general attack takes roughly the _square root_ of the curve's size in steps. Square root of 2²⁵⁶ is 2¹²⁸. That's a number of steps so huge it's not worth thinking about. [17]

Keep that "square root" detail in your head. It matters in Section 6.

### What "broken" means to a cryptographer

This is where half the confusion starts. To you, "broken" means someone can read your messages. To a cryptographer, it means **weaker than the promised security level**. Bruce Schneier flagged this exact difference himself. [6] A trick that drops a lock from 128 bits of strength to, say, 85 would count as "broken" in the lab. It might still take a nation-state's worth of computers to use. So "broken" in a cryptographer's tweet and "broken" in a viral headline are not the same word.

## 2. The timeline

Everything below is dated, and each row is labeled by how solid it is. **Confirmed** means an official source or the people involved said it on the record. **Reported** means credible outlets, anonymous sources. **Claim** or **Speculation** means exactly that.

![Point-Hopping (Scalar Multiplication) on y² = x³ - x + 1 on elliptic curve](/media/20261216-232020.webp)

| Date (2026) | What happened | Status |
| --- | --- | --- |
| **Oct** | Per the New York Times, an unreleased Anthropic model devises an attack on elliptic curve cryptography. [11][12] | Reported |
| **Nov** | OpenAI researchers largely replicate it, per the same reporting. [11] | Reported |
| **Nov 28** | Rumors spread that a frontier lab cracked 2048-bit RSA. Coinbase says it sees no AI breakthrough posing an immediate practical threat. [27] | Rumor / Confirmed (Coinbase statement) |
| **Nov 30** | Anthropic publishes four papers on *lattice* cryptography. A group of 21 cryptographers (CIRG) says the results fall far short of compromising current NIST standards. This is a *different* story from ECC. [18][29] | Confirmed |
| **Dec 2** (Wed) | NSA, CISA and the White House cyber office say recent AI advances don't pose an "immediate and widespread threat," but NSA urges national security systems to "immediately accelerate" the move to post-quantum cryptography. Its advisory asks operators to flag any elliptic curve other than P-384 or P-521. [3][4] | Confirmed |
| **Dec 2** | Filippo Valsorda, a well-known cryptography engineer, reads the advisory and concludes 256-bit curves are "likely broken or significantly weaker than we thought." It's his inference, not an announcement. [5] | Inference |
| **Dec 2** | Eight big tech companies, including Anthropic, OpenAI, Google and Apple, back the push to migrate to post-quantum standards. [31] | Confirmed |
| **Dec 3** | Google says Chrome will stop trusting certificate chains with a P-256 CA key from March 15, 2027. Mozilla and NIST also issue statements. [7][8][9][10] | Confirmed |
| **Dec 3** | Schneier says he heard from "a reliable source" that P-256 was broken, and that he doesn't know the details. [6] | Claim (unnamed source) |
| **Dec 3** | Nine Bitcoin developers say they know of no concrete attack and have no private info. They'll draft post-quantum signature proposals by end of January 2027. [19] | Confirmed |
| **Dec 5** (Sat) | Anthropic and OpenAI publish a joint statement. They say researchers at each lab, testing unreleased models, separately found weaknesses in some internet cryptography. The weaknesses are "in the underlying mathematics and have always existed." Not an immediate threat, and NIST's post-quantum standards aren't affected. They won't publish methods or exact timelines. No algorithm named. [1][2][24] | Confirmed |
| **Dec 7** (Mon) | The New York Times reports the weakness is in elliptic curve cryptography, classical (no quantum computer needed), and may affect only a "weaker version" of it. No curve named. Severity couldn't be determined. [11] | Reported |
| **Dec 8** | Google Quantum AI and KTH researchers publish an estimate for *quantum* attacks on crypto curves. It's about hypothetical machines. Different topic. [21] | Confirmed (paper) |
| **Dec 9** | The Times reports Anthropic researchers put the cost of an attack at hundreds of millions to billions of dollars. Same day, a preprint claims a classical subexponential attack on prime-field curves. It's asymptotic, not checked, and its own abstract says the crossover with the standard attack is far beyond real curve sizes. [12][17][20] | Claim |
| **Dec 11** | Cloudflare starts reissuing more than a hundred million certificates to move off P-256 CA keys. It calls P-384 an interim step, not post-quantum. [13] | Confirmed |
| **Dec 12** | Tim Ruffing, who works on Bitcoin's signature library, argues Bitcoin should move off secp256k1 quickly. He's reasoning from the public signals and says nobody has named secp256k1. [16] | Opinion |
| **Dec 14** | Daniel Bernstein and Tanja Lange publish a statement on the "cube-root" rumor. They say a 2012 paper already described such a machine and that it's useless for attackers. They don't claim the rumor is only that. [14][15] | Confirmed (statement) |
| **Dec 14** | Scoreboard site cipher.fail still lists P-256, secp256k1, X25519 and Ed25519 as **not broken**, with only hearsay-level rumors. [17] | Status check |

![The White House announcing post quantum cryptography way before the hype train.](/media/20261216-232249.webp "The White House announcing way before the hype train.")

![Joint statement from Anthropic and OpenAI on cryptography.](/media/20261216-232510.webp)

![Google's post on Chrome's plan to distrust P-256 CA keys.](/media/20261216-232634.webp "Chrome has been putting efforts and planning migration for over a decade.")

## 3. What we know, what we're told, and what we're guessing

| Claim | Where it stands |
| --- | --- |
| AI labs found weaknesses in the math behind some deployed cryptography | **Confirmed.** Joint statement, no details. [1] |
| It's elliptic curve cryptography | **Reported** by the NYT, not confirmed by the labs. [11] |
| It's classical, no quantum computer needed | **Reported** by the NYT. Cloudflare also describes the reported weaknesses as exploitable without a quantum computer. [11][13] |
| 256-bit curves are the target | **Strong inference.** Chrome's choice and the NSA's inventory list point there, but nobody official has said it. [5][17] |
| P-256 specifically is broken | **Unconfirmed.** One unnamed source via Schneier. [6] |
| Bitcoin's curve (secp256k1) is affected | **Inference from its size.** No official statement names it. [16][30] |
| Someone has recovered a real private key | **No public evidence.** [17][32] |
| RSA-2048 is broken | **No.** People briefed on the findings reportedly told the Financial Times it doesn't break RSA-2048. [31][27] |
| The cost of an attack | **Reported:** hundreds of millions to billions of dollars, per the NYT. It doesn't say per what, which matters. [12][16] |

Notice the pattern. The most dramatic claims live at the bottom of the confidence scale.

## 4. Why Chrome and Cloudflare are moving if nothing is "broken"

Fair question. If no key has been cracked, why is a company like Cloudflare reissuing over a hundred million certificates?

Because the people closest to the work are acting like time is short. Chrome's rule targets the **CA key** (the key a certificate authority uses to sign other certificates), not your website's own key. One CA key signs a huge number of certificates, so it's the sensible place for a browser to start if you want to be careful. [8][17] Mozilla said it understood there had been a classical advance affecting a widely deployed public-key system, and that details hadn't been shared with its engineers. [17] Cloudflare called the move to P-384 an interim step. [13]

Moving early is cheap insurance. Most of this migration was on the calendar anyway: NIST's own plan deprecates elliptic curve signatures and key exchange after 2030 and disallows them after 2035. [33]![](/media/20261216-233134.webp)

## 5. The hoax part: what's false, and why it spreads

The core event is real. Many claims circulating around it are false or unsupported.

These viral claims are false or unsupported.

**"AI cracked Bitcoin, wallets are being drained."** No one has shown a way to steal Bitcoin by breaking its math. A public test site, ecdlp.live, posts fresh keys on several curves every day for anyone to crack, and as of December 7 it showed no cracked key on any curve in real use. [32][30] The longest key recovered in public on Bitcoin's own curve is 134 bits, inside a known range. Bitcoin's keys are 256 bits. [28]

**"Proof: 410,566 keys cracked."** A December 11 preprint recovered keys, including 678 Bitcoin ones, from signatures made by _buggy wallet software_ that reused or leaked a secret number. That's a software bug. It cracks no properly made key. If you see this number in a screenshot with "AI" next to it, that's the context being stripped. [28]

**"RSA-2048 is broken."** This one started on November 28 and traveled fast. No factored 2048-bit key, paper or demonstration exists. Bitcoin doesn't even use RSA. [27][31]

**"It's quantum computers."** The quantum threat to ECC is real and long known. But this story is different. The NYT reports the attack is classical. Mixing the two makes every claim sound scarier and less checkable. [11]

**"It's proof NIST's curves were backdoored."** Some posts say this finding proves someone planted a trapdoor years ago. Nothing public supports that. [29] The labs said the weaknesses have "always existed" in the math, which is a different claim from a planted backdoor.

**"ECC drops to exactly 85 bits."** The next section examines this claim. It's a popular guess, and one analyst who thinks the risk is serious still calls it speculation. [16]

**"The NSA/Anthropic/OpenAI said X"** with no link. Check the primary source. The real statements are short and vague on purpose. If a quote is dramatic and specific, be suspicious. [1][3]

## 6. The "cube-root" theory, in plain English

This is the most interesting, and most argued-over, theory right now.

Remember the square root from Section 1? The standard attack on a 256-bit curve takes about 2¹²⁸ steps. A few cryptographers have noticed that the public signals are _consistent with_ an attack that takes the **cube root** of the curve size instead. That's about 2⁸⁵ steps. [22] Alfred Menezes, a respected ECC researcher, floated this as a hypothesis. [22] Neil Madden, who wrote about it, notes that the NSA has long steered national security users toward P-384, which would still give about 128 bits against such an attack. [22]

If true, a 256-bit curve would drop from "never" to "very hard but not unthinkable." P-384 would sit where P-256 was always supposed to be. That's one reason "just use a bigger curve" is a common short-term suggestion.

Now the cold water. Bernstein and Lange, two of the most respected names in the field, put out a statement on December 14. A rumor claimed AI had worked out how to build a machine that breaks a targeted P-256 key with about 2⁸⁶ computations. They point out their 2012 paper already described such a machine. It takes about 2¹⁷⁰ operations to build, needs a table of size 2⁸⁶, and they call it useless for attackers. [14][15] They also say counting computations per key is the wrong question, and that they don't endorse overconfident claims about P-256 either way. [14]

Two honest readings exist. One says the rumor is a rediscovery of that 2012 idea. The other says something feasible really was found. Bernstein and Lange note that commentators are split, and they don't say who's right. [14] The public evidence does not settle which reading is right.

![](/media/20261216-234213.webp)

![](/media/20261216-234236.webp)


## 7. So what should you actually do?

**If you're a regular person:** Update your browser, phone and apps when they ask. That's genuinely most of it. Be extra suspicious of anyone using this news to sell you a "quantum-proof wallet" or a "crypto rescue" service. Panic is a sales funnel.

**If you build software:** The consensus advice is boring and good. Take inventory of where you use ECC (TLS, SSH, signing, tokens). Follow the NSA's list in [4]. Plan the move to post-quantum or hybrid schemes on your existing timelines, and treat P-384 as a stopgap, not the destination. [13][22]

**If you hold Bitcoin:** No public attack on secp256k1 exists. Developers are working on upgrade proposals, and a core library maintainer thinks Bitcoin should move sooner rather than later, though that's his reasoned opinion, not a demonstrated break. [16][19] One analysis counted 7.17 million BTC sitting at addresses whose public keys are already visible on-chain. Those are the coins most exposed _if_ the curve ever fell. [27] Avoiding address reuse is a sensible habit regardless.

## 8. What to watch next

- **A checkable key recovery.** Bernstein has described how a researcher could publicly certify a break without revealing the method. That would be real evidence. [17]
- **ecdlp.live and similar leaderboards.** A solved challenge on a real curve would change everything overnight. [32]
- **The preprints.** ePrint 2026/3187 and a second paper rest on an unrefereed OpenAI result. Look for independent checks. [20]
- **Anything from NIST or the labs naming a curve.** So far, nobody official has.

As Madden argues, a lab able to break a 256-bit curve cheaply could demonstrate that by solving a known public challenge. [22] That nobody has is not proof of safety. It is a reason to stay calm while still upgrading.

***

## References

Numbers in brackets in the text point here. 

**Primary and official**

1. Anthropic and OpenAI, _Joint statement on cryptography_ (Dec 5, 2026). https://anthropic.com/news/joint-statement-cryptography
2. OpenAI's copy of the joint statement. https://openai.com/index/joint-statement-recent-advances-cryptography/
3. NSA, _NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems_ (Dec 2, 2026). https://nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/
4. NSA advisory PP-26-4956, _Immediate Actions to Push Toward Post-Quantum_ (PDF). https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF
5. Google, _Keeping HTTPS Connections Safe in Chrome_ (Dec 3, 2026). https://blog.google/security/keeping-https-connections-safe-in-chrome/
6. Chrome Root Program, P-256 CA keys and certificate chains (Dec 3, 2026). https://groups.google.com/a/ccadb.org/g/public/c/E4M_IG6VT_o
7. Mozilla, _Accelerating Mozilla's post-quantum cryptography transition_ (Dec 3, 2026). https://blog.mozilla.org/en/mozilla/post-quantum-transition/
8. NIST, _Statement on implications of recent research for cryptographic security_ (Dec 3, 2026). https://nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security
9. Cloudflare, _Ahead of the deadline: how Cloudflare is upgrading your domain's cryptography_ (Dec 11, 2026). https://blog.cloudflare.com/pq-your-domain/
10. Cryptography Incident Review Group, Statement 1 (Nov 30, 2026). https://cirg.org/statements/1/
11. Bitcoin developers, joint statement on post-quantum signatures (Dec 3, 2026). https://groups.google.com/g/bitcoindev/c/5f2hUqD60ic

**Expert analysis and papers**

5. Filippo Valsorda, _What to Make of the NSA Advisory_ (Dec 2, 2026). https://words.filippo.io/nsa-advisory/
6. Bruce Schneier, _NSA Urging Rapid Transition to Post-Quantum Cryptography_ (Dec 3, 2026). https://schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html
7. Daniel J. Bernstein and Tanja Lange, _Cube-root attacks_ (Dec 14, 2026). https://projectbullrun.org/statements/20261214-cuberoot.html
8. Bernstein and Lange, _Non-uniform cracks in the concrete: the power of free precomputation_ (2012). https://eprint.iacr.org/2012/318
9. Tim Ruffing, _Why Bitcoin needs to move off secp256k1 quickly_ (Dec 12, 2026). https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588
10. _A Subexponential Time Algorithm for Elliptic Curve Discrete Logarithm_, ePrint 2026/3187 (Dec 9, 2026, not peer reviewed). https://eprint.iacr.org/2026/3187
11. Khattar, Zalcman, Ekerå, Babbush, Gidney, quantum attack resource estimate, arXiv 2612.13694 (Dec 8, 2026). https://arxiv.org/abs/2612.13694
12. Neil Madden, _Is elliptic curve crypto broken?_ (Dec 4, 2026), plus later posts on his blog. https://neilmadden.blog/2026/12/04/is-elliptic-curve-crypto-broken/
13. Ian Mattas, _AI, ECC, and the P-256 Panic_ (Dec 8, 2026). https://ianmattas.com/posts/ai-ecc-p256-panic

**News and trackers**

11. The New York Times, _A.I. May Threaten Vital Tool for Digital Security, N.S.A. Fears_ (Dec 7, 2026). https://nytimes.com/2026/12/07/us/politics/nsa-encryption-ai.html
12. Volz and Conger, The New York Times, on the lab briefings (Dec 9, 2026; syndicated copy in The Star). https://www.thestar.com.my/tech/tech-news/2026/12/12/how-an-encryption-breakthrough-by-ai-ignited-a-race-to-protect-the-internet
13. _Is ECC broken yet?_, Is Crypto Broken Yet? (cipher.fail), last updated Dec 14, 2026. https://cipher.fail/ecc/
14. The Register, _Google and Mozilla on P-256_ (Dec 4, 2026). https://www.theregister.com/security/2026/12/04/google-mozilla-kicking-out-p-256-in-wake-of-mystery-cryptographic-algo-weakness/5314707
15. BleepingComputer, _Anthropic, OpenAI confirm flaws in cryptography securing the internet_ (Dec 5, 2026). https://www.bleepingcomputer.com/news/security/anthropic-openai-confirm-flaws-in-cryptography-securing-the-internet
16. Science News, _AI found a weakness in internet security. Here's what that could mean_ (Dec 9, 2026). https://www.sciencenews.org/article/ai-internet-security-encryption-data
17. Galaxy Research, _Why Everyone Is Upgrading: AI, Elliptic Curves, and the Race to Replace the World's Cryptography_. https://www.galaxy.com/insights/research/ai-elliptic-curve-cryptography-upgrade-bitcoin-ethereum-solana-post-quantum-pqai-2026
18. NodeWitness, _An RSA Break Wouldn't Touch Bitcoin_ (Dec 2026). https://nodewitness.com/en/analysis/ai-rsa-rumor-bitcoin-exposed-keys/
19. notacompany, _Bitcoin threat monitor: AI and quantum risk_ (checked Dec 14, 2026). https://www.notacompany.com/tools/bitcoin-threat-monitor
20. Has it been Pwned, _Which curve is in trouble? A field guide to the elliptic curve rumors_ (Dec 8, 2026). https://hasitbeenpwned.com/research/2026-12-08/
21. Crypto Briefing, report on the Financial Times story on RSA-2048 (Dec 3, 2026). https://cryptobriefing.com/openai-anthropic-rsa-2048-encryption-secure/ (also: Tilia, _Post-quantum cryptography: the December 2026 announcements_, https://tilia.coop/post-quantum-cryptography-december-2026-announcements/)
22. Bitcoin Industry Body (Australia), _Has AI broken Bitcoin?_ (Dec 7, 2026). http://bitcoinindustrybody.org.au/publications/has-ai-broken-bitcoin
23. NIST IR 8547, _Transition to Post-Quantum Cryptography Standards_. https://csrc.nist.gov/pubs/ir/8547/final
