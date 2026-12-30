---
title: Did AI Break Elliptic Curve Cryptography (ECC)?
category: Cybersecurity News
date: 2026-12-16
author: akshay-rajhans
excerpt: What Anthropic and OpenAI confirmed about AI and encryption, why Chrome is moving away from P-256, and what it means for Bitcoin security.
cover: /media/20261216-cipher-cylinder.webp
coverAlt: A cipher cylinder with lettered rings, in front of a wall of random letters
tags: ["Cryptography", "Elliptic Curve Cryptography", "Post-Quantum Cryptography", "P-256", "Bitcoin", "AI", "Misinformation"]
draft: false
---

For around two weeks, cryptography stories have moved from bad to bizarre. Claims have been made that "AI broke encryption", "Bitcoin has been ruined" and "RSA is dead". Plus, the NSA has allegedly 'known about this all along'. Some of these are false, and some are true. Unfortunately, it is difficult to distinguish between them just by examining screenshots.

Below is the simplified version.

## Summary

- **Confirmed** — Anthropic and OpenAI have publicly announced they discovered mathematical flaws in some of the cryptography used on the web. As a response, the US government has taken action. Chrome, Cloudflare and others are also taking action. [[1]](https://anthropic.com/news/joint-statement-cryptography) [[3]](https://nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) [[5]](https://blog.google/security/keeping-https-connections-safe-in-chrome/) [[9]](https://blog.cloudflare.com/pq-your-domain/)
- **Reported (but not confirmed)** — The flaw relates to elliptic curve cryptography (ECC). Source: New York Times. [[21]](https://nytimes.com/2026/12/07/us/politics/nsa-encryption-ai.html)
- **Not seen** — There has been no public case of successfully obtaining a private key for a genuine standard curve as of December 14.
- **Unknown** — Which curves have been affected, to what degree and at what cost. Also, the labs are refusing to share the means by which they achieved their result. [[1]](https://anthropic.com/news/joint-statement-cryptography)
- **False** — Popular versions include "ECC has been broken – people’s wallets are being emptied"; "RSA-2048 is broken"; "Here’s how we did it". None of these have supporting information. See section 5 for further details.

Although the fear is ahead of the facts, concern is understandable. Unfortunately, the two aspects are often conflated, and this has inflated the importance of this issue compared to what is supported by facts.

## 1. What is elliptic curve cryptography?

Public key cryptography enables two people to establish a shared secret over an open communications channel.

Using ECC involves performing a mathematical process along an elliptic curve. Here is a basic overview.

Consider a particular point on an elliptic curve. Then, using a secret number (for example, 1,000,000) and adhering to a strict process, ‘jump’ from that point the specified number of times. This results in a new point, which becomes your **public key**; this can then be shared openly.

Whilst the jumping process can be performed rapidly due to available shortcuts, it is extremely difficult to reverse-engineer how many jumps were made, given only the final point. Your **private key** is this number. This property is known as the elliptic curve discrete logarithm problem – a menacing term for "working backwards to find the number of jumps".

![Scalar Multiplication (point hopping) on an elliptic curve y² = x³ − x + 1](/media/20261216-232020.webp)

_Scalar Multiplication (point hopping) on an elliptic curve y² = x³ − x + 1_

You probably use ECC every day without knowing it: it secures HTTPS, SSH and messaging, and signs transactions on both Bitcoin and Ethereum. [[27]](https://www.galaxy.com/insights/research/ai-elliptic-curve-cryptography-upgrade-bitcoin-ethereum-solana-post-quantum-pqai-2026) [[26]](https://www.sciencenews.org/article/ai-internet-security-encryption-data)

### Common curves in the news

| Curve | Application |
| --- | --- |
| **P-256** (also known as secp256r1) | Web certificates and much enterprise software |
| **X25519 and/or Ed25519** (part of Curve25519 family) | Modern TLS, SSH and messaging |
| **secp256k1** | Bitcoin and many other blockchains. Note that this is a different curve to P-256. [[27]](https://www.galaxy.com/insights/research/ai-elliptic-curve-cryptography-upgrade-bitcoin-ethereum-solana-post-quantum-pqai-2026) |
| **P-384 and P-521** | Larger NIST curves. For national security systems, the NSA has long recommended these over P-256 |

### And what does 128-bit security mean?

Generally, a 256-bit elliptic curve provides around **128-bit security**. The best known attack on a curve takes around the square root of the curve’s size in steps. The square root of 2²⁵⁶ is 2¹²⁸: an astronomically large number of steps, so the attack is not practical. [[23]](https://cipher.fail/ecc/)

Remember this – it is important in section 6.

### What ‘broken’ means to a cryptographer

This is where some of the misunderstanding begins. Whereas you interpret ‘broken’ as meaning that people can now access your data, to a cryptographer it means the security falls short of what was promised. Bruce Schneier has himself highlighted this distinction. [[13]](https://schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html)

Even if a clever method was developed which reduced the strength of a lock from 128 bits to, for example, 85, cryptographers would call the curve ‘broken’. However, such an approach may still require the combined power of an entire nation state’s computers to be effective. Consequently, ‘broken’, as stated by a cryptographer in a tweet, differs from ‘broken’, as generally presented in viral news.

## 2. Chronology

Below is a chronology. Each entry includes a reliability indicator. ‘Confirmed’ relates to information either officially reported or stated on record by those involved. ‘Reported’ refers to information provided by reputable media and/or unnamed sources. ‘Claim’, ‘Rumour’, ‘Inference’ and ‘Opinion’ are self-explanatory.

| Date (2026) | Event | Reliability |
| --- | --- | --- |
| **October** | According to the New York Times, an as-yet-unreleased Anthropic model produces an attack on elliptic curve cryptography. [[21]](https://nytimes.com/2026/12/07/us/politics/nsa-encryption-ai.html) [[22]](https://www.thestar.com.my/tech/tech-news/2026/12/12/how-an-encryption-breakthrough-by-ai-ignited-a-race-to-protect-the-internet) | Reported |
| **November** | OpenAI researchers largely reproduce the attack. Again according to the New York Times. [[21]](https://nytimes.com/2026/12/07/us/politics/nsa-encryption-ai.html) | Reported |
| **28 Nov** | Rumours begin to circulate that a leading laboratory has broken 2048-bit RSA. However, Coinbase states it does not see an imminent tangible threat from AI. [[28]](https://nodewitness.com/en/analysis/ai-rsa-rumor-bitcoin-exposed-keys/) | Rumour/Confirmed (Coinbase statement) |
| **30 Nov** | Anthropic issues four papers on lattice cryptography. A group of 21 cryptographers (CIRG) claim that this does not come anywhere near to undermining current NIST standards. This is a different matter to ECC. [[10]](https://cirg.org/statements/1/) [[20]](https://ianmattas.com/posts/ai-ecc-p256-panic) | Confirmed |
| **2 Dec** (Wednesday) | The NSA, CISA and White House cyber office state that whilst recent AI developments do not currently present an “immediate and widespread threat”, the NSA encourages national security systems to “immediately expedite” their transition to post-quantum cryptography. They go on to advise operators to alert them if elliptic curve cryptography other than P-384 or P-521 is being used. [[3]](https://nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) [[4]](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) | Confirmed |
| **2 Dec** | Cryptography engineer Filippo Valsorda analyses the NSA statement and concludes that 256-bit curves are "likely broken or significantly weaker than we thought." This is his conclusion, not an official statement. [[12]](https://words.filippo.io/nsa-advisory/) | Inference |
| **2 Dec** | Eight major technology firms, including Anthropic, OpenAI, Google and Apple, support the effort to transition to post-quantum standards. [[31]](https://cryptobriefing.com/openai-anthropic-rsa-2048-encryption-secure/) | Confirmed |
| **3 Dec** | Google announces that from 15th March 2027 it will no longer trust certificates signed with a P-256 CA key. Statements are also issued by Mozilla and NIST. [[5]](https://blog.google/security/keeping-https-connections-safe-in-chrome/) [[6]](https://groups.google.com/a/ccadb.org/g/public/c/E4M_IG6VT_o) [[7]](https://blog.mozilla.org/en/mozilla/post-quantum-transition/) [[8]](https://nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) | Confirmed |
| **3 Dec** | Schneier states he has received information from “a reliable source” that P-256 has been broken. However, he is unsure of the specifics. [[13]](https://schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html) | Claim (source not named) |
| **3 Dec** | Nine Bitcoin developers assert that they are unaware of any tangible attack and have no insider information. They will produce post-quantum signature solutions by the end of January 2027. [[11]](https://groups.google.com/g/bitcoindev/c/5f2hUqD60ic) | Confirmed |
| **5 Dec** (Saturday) | Anthropic and OpenAI issue a joint statement. They explain that, having tested as-yet-unpublished models, staff at both labs independently identified mathematical flaws in some of the web’s cryptography. These flaws “have always been present”. They are not an immediate threat to the public, and the NIST post-quantum standards are unaffected. The labs say they will not publish their methods or exactly when they made the discoveries. No algorithm is specified. [[1]](https://anthropic.com/news/joint-statement-cryptography) [[2]](https://openai.com/index/joint-statement-recent-advances-cryptography/) [[25]](https://www.bleepingcomputer.com/news/security/anthropic-openai-confirm-flaws-in-cryptography-securing-the-internet) | Confirmed |
| **7 Dec** (Monday) | The New York Times identifies the flaw as relating to elliptic curve cryptography. This does not involve quantum computers. It may only impact a “weakened form” of elliptic curve cryptography. Again, no curve is specified. The severity of the problem could not be ascertained. [[21]](https://nytimes.com/2026/12/07/us/politics/nsa-encryption-ai.html) | Reported |
| **8 Dec** | Researchers at Google Quantum AI and KTH publish an estimation of the quantum computer attack potential against cryptographic curves. Although this relates to theoretical quantum computers, it is a separate issue. [[18]](https://arxiv.org/abs/2612.13694) | Confirmed (paper) |
| **9 Dec** | The New York Times reports that Anthropic researchers estimated the financial cost of an attack to be in the hundreds of millions to billions of dollars. On the same day, a pre-print paper claims to have developed a sub-exponential classical attack against prime field curves. However, this is asymptotic and has not been verified. Moreover, its abstract notes that the point at which this type of attack becomes more efficient than the standard attack is well beyond the sizes of actual curves. [[22]](https://www.thestar.com.my/tech/tech-news/2026/12/12/how-an-encryption-breakthrough-by-ai-ignited-a-race-to-protect-the-internet) [[23]](https://cipher.fail/ecc/) [[17]](https://eprint.iacr.org/2026/3187) | Claim |
| **11 Dec** | Cloudflare begins re-issuing over 100 million certificates, to move away from certificates signed using a P-256 CA key. It describes P-384 as a transitional solution, not post-quantum. [[9]](https://blog.cloudflare.com/pq-your-domain/) | Confirmed |
| **12 Dec** | Tim Ruffing, who works on Bitcoin’s signature library, contends that Bitcoin should rapidly transition away from secp256k1. His conclusion is based on publicly available information. No official source has named secp256k1. [[16]](https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588) | Opinion |
| **14 Dec** | Daniel Bernstein and Tanja Lange issue a statement refuting the ‘cube-root’ rumour. They explain that their 2012 paper already described how to build such an attack machine, and why it is of no use to attackers. They note that commentators disagree on whether the rumour is just a rediscovery of that paper. [[14]](https://projectbullrun.org/statements/20261214-cuberoot.html) [[15]](https://eprint.iacr.org/2012/318) | Confirmed (statement) |
| **14 Dec** | The scoreboard site cipher.fail continues to list P-256, secp256k1, X25519 and Ed25519 as unbroken: the reports of a break are still only rumours. [[23]](https://cipher.fail/ecc/) | Confirmed (site listing) |

![The White House had been promoting post quantum cryptography long before the hype.](/media/20261216-232249.webp)

_The White House had been promoting post quantum cryptography long before the hype._

![Anthropic and OpenAI’s joint statement on cryptography.](/media/20261216-232510.webp)

_Anthropic and OpenAI’s joint statement on cryptography._

![Google’s blog post concerning Chrome no longer trusting P-256 CA keys. Chrome has been investing and planning for this transition for over a decade.](/media/20261216-232634.webp)

_Google’s blog post concerning Chrome no longer trusting P-256 CA keys. Chrome has been investing and planning for this transition for over a decade._

## 3. Facts, reports and speculation

| Report | Status |
| --- | --- |
| Cryptographic mathematical flaws were identified by AI labs | **Confirmed.** No details were given. [[1]](https://anthropic.com/news/joint-statement-cryptography) |
| The flaw concerns elliptic curve cryptography | **Reported in the New York Times.** Not confirmed by the labs. [[21]](https://nytimes.com/2026/12/07/us/politics/nsa-encryption-ai.html) |
| The flaw does not involve quantum computers | **Again, reported in the New York Times.** Additionally, Cloudflare mentions that the flaw can be exploited without requiring a quantum computer. [[21]](https://nytimes.com/2026/12/07/us/politics/nsa-encryption-ai.html) [[9]](https://blog.cloudflare.com/pq-your-domain/) |
| 256-bit curves are affected | **Strong inference.** Chrome and the NSA’s inventory both point to this, but no official confirmation has been given. [[12]](https://words.filippo.io/nsa-advisory/) [[23]](https://cipher.fail/ecc/) |
| Specifically, P-256 is broken | **Not confirmed.** Schneier says he heard it from “a reliable source”, but isn’t sure of the specifics. [[13]](https://schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html) |
| Bitcoin’s curve (secp256k1) is impacted | **Inferred from the curve’s size.** Again, no official confirmation of this was given. [[16]](https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588) [[30]](https://hasitbeenpwned.com/research/2026-12-08/) |
| A genuine private key has been obtained | **No public confirmation of this.** [[23]](https://cipher.fail/ecc/) [[32]](https://bitcoinindustrybody.org.au/media-centre/newsroom/has-ai-broken-bitcoin) |
| RSA-2048 is broken | **No.** Those informed of the research reportedly told the Financial Times that RSA-2048 is not compromised. [[31]](https://cryptobriefing.com/openai-anthropic-rsa-2048-encryption-secure/) [[28]](https://nodewitness.com/en/analysis/ai-rsa-rumor-bitcoin-exposed-keys/) |
| Cost of an attack | **Estimated to be in the hundreds of millions to billions of dollars.** This is reported in the New York Times. However, it is not stated what the cost buys (one key, or many), which is important. [[22]](https://www.thestar.com.my/tech/tech-news/2026/12/12/how-an-encryption-breakthrough-by-ai-ignited-a-race-to-protect-the-internet) [[16]](https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588) |

Note how the most sensational reports tend to be at the bottom of the reliability spectrum.

## 4. Why Chrome and Cloudflare are transitioning, despite nothing being ‘broken’

A fair question. Since there is no evidence of a private key having been obtained, why would an organisation such as Cloudflare begin to re-issue certificates?

Those most involved in this area are behaving as if time is pressing. Chrome’s policy relates to the **CA key** (the key a certificate authority utilises to sign other certificates), not to the key for a website itself. As many certificates are signed by one CA key, it makes sense for browsers to initially focus on this when seeking to be prudent. [[6]](https://groups.google.com/a/ccadb.org/g/public/c/E4M_IG6VT_o) [[23]](https://cipher.fail/ecc/)

Mozilla stated that it understood there had been a classical development which impacted a widely-used public key system, but that no details of this had been shared with its engineers. [[23]](https://cipher.fail/ecc/) Cloudflare referred to the shift to P-384 as transitional. [[9]](https://blog.cloudflare.com/pq-your-domain/)

Proactive early transition is relatively inexpensive. Indeed, for the most part, this was already planned. NIST itself already plans to deprecate the weakest elliptic curve signatures and key exchange from 2030, and to disallow them all from 2035. [[33]](https://csrc.nist.gov/pubs/ir/8547/final)

![P-256 CA deadlines: Windows stops trusting P-256 roots on 23 February 2027, and Chrome starts blocking chains with a P-256 CA key on 15 March 2027.](/media/20261216-233134.webp)

_The P-256 CA deadlines: Windows on 23 February 2027, Chrome on 15 March 2027._

## 5. False information – and why it spreads

Whilst the central issue is real, much of the associated information is false or unsubstantiated.

**“ECC is cracked, wallets are getting drained.”** There is no evidence to date that Bitcoin can be compromised by exploiting a mathematical flaw. An online testing platform (ecdlp.live) routinely uploads new keys for several curves for the general public to try and break. As of 7th December, no keys had been successfully broken for any currently used curve. [[32]](https://bitcoinindustrybody.org.au/media-centre/newsroom/has-ai-broken-bitcoin) [[30]](https://hasitbeenpwned.com/research/2026-12-08/) The longest key ever recovered in public on Bitcoin’s curve is 134 bits, and only because it was known to lie inside a small range. Bitcoin keys are 256 bits. [[29]](https://www.notacompany.com/tools/bitcoin-threat-monitor)

**“Proof: 410,566 keys cracked.”** On 11th December, a pre-print paper outlined how keys – including 678 Bitcoin keys – were obtained from digital signatures. However, these were produced by faulty wallet software which had either repeated or exposed the secret number. This is a software-related issue and does not compromise correctly generated keys. Should you encounter this figure alongside the word ‘AI’ in a screenshot, context has been lost. [[29]](https://www.notacompany.com/tools/bitcoin-threat-monitor)

**“RSA-2048 is broken.”** This rumour began on 28th November and spread rapidly. There is no evidence of a 2048-bit key having been factorised, nor of a relevant paper or demonstration. Plus, Bitcoin does not even utilise RSA. [[28]](https://nodewitness.com/en/analysis/ai-rsa-rumor-bitcoin-exposed-keys/) [[31]](https://cryptobriefing.com/openai-anthropic-rsa-2048-encryption-secure/)

**“It's quantum computers.”** Although the quantum computer threat to elliptic curve cryptography is real and has long been recognised, this is not the case here. The New York Times explains that the attack does not involve quantum computers. Combining the two factors causes all related information to appear more alarming and less easily verifiable. [[21]](https://nytimes.com/2026/12/07/us/politics/nsa-encryption-ai.html)

**“It demonstrates that there was a backdoor inserted into NIST curves in the past.”** There is no public evidence to support this. [[20]](https://ianmattas.com/posts/ai-ecc-p256-panic) Instead, the labs stressed that the mathematical flaw had “always been present”.

**“Elliptic curve cryptography has been reduced to precisely 85 bits.”** This is examined in the next section. Despite being widely repeated, it is speculation: even an analyst who takes the risk seriously labels it as such. [[16]](https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588)

**“The NSA/Anthropic/OpenAI said X.”** Always check the original source. The genuine statements are intentionally brief and non-specific. Hence, be wary of highly specific and emotive quotes. [[1]](https://anthropic.com/news/joint-statement-cryptography) [[3]](https://nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)

## 6. Explaining the ‘cube-root’ theory

This is currently the most intriguing and hotly debated theory.

As mentioned in section 1, the conventional method of attacking a 256-bit curve involves around 2¹²⁸ steps. Some cryptographers have noted that the public information is consistent with an alternative attack which takes the cube root of the curve’s size. This equates to around 2⁸⁵ steps. [[19]](https://neilmadden.blog/2026/12/04/is-elliptic-curve-crypto-broken/)

Alfred Menezes, an esteemed expert in elliptic curve cryptography, mentioned this as a possibility. [[19]](https://neilmadden.blog/2026/12/04/is-elliptic-curve-crypto-broken/) Neil Madden, who wrote about this, also highlights that the NSA has for some time advised national security clients to use P-384. This would still afford around 128-bit security against this type of attack. [[19]](https://neilmadden.blog/2026/12/04/is-elliptic-curve-crypto-broken/)

If true, a 256-bit curve would fall from "impossible" to "very hard but not unthinkable". Significantly, P-384 is where P-256 was always meant to be – hence, “simply increase curve size” is often suggested as an interim solution.

However, let us temper this. Bernstein and Lange, two of the most respected figures in this field, issued a statement on 14th December. They explain that there had been rumours that AI had developed a way to perform a targeted attack on P-256, involving around 2⁸⁶ computations. But their 2012 paper had already explained how to build such a machine, and why it is useless to attackers: building it would take around 2¹⁷⁰ operations, it would need a table of size 2⁸⁶, and each attack would still take 2⁸⁶ steps. [[14]](https://projectbullrun.org/statements/20261214-cuberoot.html) [[15]](https://eprint.iacr.org/2012/318)

They also emphasise that counting only the computations per key is asking the wrong question. Even so, they do not endorse overconfident claims that P-256 is secure. [[14]](https://projectbullrun.org/statements/20261214-cuberoot.html)

There are two honest interpretations of this. Either the rumour reflects a rediscovery of the 2012 paper’s information, or genuinely viable information has been uncovered. Bernstein and Lange point out that there is disagreement on this topic and do not make clear which viewpoint they favour. [[14]](https://projectbullrun.org/statements/20261214-cuberoot.html) Again, public information does not resolve this debate.

![Bernstein and Lange’s statement on cube-root attacks, 14 December 2026.](/media/20261216-234213.webp)

_Bernstein and Lange’s statement on cube-root attacks, 14 December 2026._

![Security bits: 128 for P-256 under the standard assumption, about 85 for P-256 under the cube-root guess (speculation), and about 128 for P-384 under the cube-root guess.](/media/20261216-234236.webp)

_Security bits for P-256 and P-384, under the standard assumption and under the cube-root guess. The 85 is speculation._

## 7. What should you really be doing?

### Ordinary individual

Update your browser, phone and apps when asked to. For the most part, this is all that is required. Be particularly wary of those capitalising on this information to sell you ‘quantum-proof’ wallets or ‘crypto rescue’ services. Alarm is a sales tool.

### Software developer

Broadly speaking, good advice is available. Firstly, identify where in your software ECC is being used (for example, for TLS, SSH and signing, as well as tokens). Next, adhere to the NSA’s list in [[4]](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF). Finally, incorporate post-quantum or hybrid cryptography into your transition plans, and view P-384 as transitional, not end-point. [[9]](https://blog.cloudflare.com/pq-your-domain/) [[19]](https://neilmadden.blog/2026/12/04/is-elliptic-curve-crypto-broken/)

### Bitcoin owner

To date, there is no evidence of a public attack on secp256k1. Developers are working on post-quantum upgrade options. Moreover, a core library maintainer believes that Bitcoin should transition away from secp256k1 sooner rather than later. However, this is his considered view and not evidence of a break. [[16]](https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588) [[11]](https://groups.google.com/g/bitcoindev/c/5f2hUqD60ic)

Analysis has revealed 7.17 million BTC at addresses where the associated public key is already on the blockchain. Should the curve ever be compromised, these are the most at risk. [[28]](https://nodewitness.com/en/analysis/ai-rsa-rumor-bitcoin-exposed-keys/) Avoiding re-use of addresses is also a wise practice.

## 8. What to look out for

- **A verifiable key break.** Bernstein has explained how a researcher could publicly confirm a break, without disclosing the means by which it was achieved. This would constitute genuine evidence. [[23]](https://cipher.fail/ecc/)
- **ecdlp.live and similar score-keeping sites.** Successfully solving a problem for a genuine curve would instantly alter the landscape.
- **Pre-prints.** Both ePrint 2026/3187 and another paper rely on an un-reviewed OpenAI outcome. Investigate independent verification. [[17]](https://eprint.iacr.org/2026/3187)
- **And finally, information from NIST or the labs specifying which curve has been affected.** To date, no official body has done this.

As Madden contends, if a lab could economically break a 256-bit curve, then it could prove this by solving a known public problem. [[19]](https://neilmadden.blog/2026/12/04/is-elliptic-curve-crypto-broken/) The fact that this has not occurred is not conclusive evidence of security. Nonetheless, it is a good reason to remain calm and continue to update.

## References

- **[1]** [Anthropic: joint statement on cryptography](https://anthropic.com/news/joint-statement-cryptography)
- **[2]** [OpenAI: joint statement on recent advances in cryptography](https://openai.com/index/joint-statement-recent-advances-cryptography/)
- **[3]** [NSA: advises immediate transition to post-quantum cryptography](https://nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
- **[4]** [NSA, CISA and others: immediate actions push toward PQC (PDF)](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)
- **[5]** [Google: keeping HTTPS connections safe in Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/)
- **[6]** [CCADB public list: Chrome Root Program announcement](https://groups.google.com/a/ccadb.org/g/public/c/E4M_IG6VT_o)
- **[7]** [Mozilla: post-quantum transition](https://blog.mozilla.org/en/mozilla/post-quantum-transition/)
- **[8]** [NIST: statement on the implications of recent research](https://nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security)
- **[9]** [Cloudflare: post-quantum for your domain](https://blog.cloudflare.com/pq-your-domain/)
- **[10]** [CIRG: statement 1](https://cirg.org/statements/1/)
- **[11]** [Bitcoin developers mailing list](https://groups.google.com/g/bitcoindev/c/5f2hUqD60ic)
- **[12]** [Filippo Valsorda: the NSA advisory](https://words.filippo.io/nsa-advisory/)
- **[13]** [Bruce Schneier: NSA urging transition to post-quantum cryptography](https://schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html)
- **[14]** [Bernstein and Lange: cube-root attacks](https://projectbullrun.org/statements/20261214-cuberoot.html)
- **[15]** [Bernstein and Lange (2012): Non-uniform cracks in the concrete](https://eprint.iacr.org/2012/318)
- **[16]** [Tim Ruffing: why Bitcoin needs to move off secp256k1 quickly](https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588)
- **[17]** [IACR ePrint 2026/3187](https://eprint.iacr.org/2026/3187)
- **[18]** [Google Quantum AI and KTH: arXiv 2612.13694](https://arxiv.org/abs/2612.13694)
- **[19]** [Neil Madden: is elliptic curve crypto broken?](https://neilmadden.blog/2026/12/04/is-elliptic-curve-crypto-broken/)
- **[20]** [Ian Mattas: the AI ECC P-256 panic](https://ianmattas.com/posts/ai-ecc-p256-panic)
- **[21]** [The New York Times, 7 December 2026](https://nytimes.com/2026/12/07/us/politics/nsa-encryption-ai.html)
- **[22]** [The New York Times (via The Star): how an encryption breakthrough by AI ignited a race to protect the internet](https://www.thestar.com.my/tech/tech-news/2026/12/12/how-an-encryption-breakthrough-by-ai-ignited-a-race-to-protect-the-internet)
- **[23]** [cipher.fail: ECC scoreboard](https://cipher.fail/ecc/)
- **[25]** [BleepingComputer: Anthropic and OpenAI confirm flaws in cryptography securing the internet](https://www.bleepingcomputer.com/news/security/anthropic-openai-confirm-flaws-in-cryptography-securing-the-internet)
- **[26]** [Science News: AI, internet security and encryption](https://www.sciencenews.org/article/ai-internet-security-encryption-data)
- **[27]** [Galaxy Research: AI, elliptic curve cryptography and post-quantum upgrades](https://www.galaxy.com/insights/research/ai-elliptic-curve-cryptography-upgrade-bitcoin-ethereum-solana-post-quantum-pqai-2026)
- **[28]** [Node Witness: the AI RSA rumour and exposed Bitcoin keys](https://nodewitness.com/en/analysis/ai-rsa-rumor-bitcoin-exposed-keys/)
- **[29]** [Not a Company: Bitcoin threat monitor](https://www.notacompany.com/tools/bitcoin-threat-monitor)
- **[30]** [Has It Been Pwned: research, 8 December 2026](https://hasitbeenpwned.com/research/2026-12-08/)
- **[31]** [Crypto Briefing: OpenAI and Anthropic say RSA-2048 is secure](https://cryptobriefing.com/openai-anthropic-rsa-2048-encryption-secure/)
- **[32]** [Bitcoin Industry Body: has AI broken Bitcoin?](https://bitcoinindustrybody.org.au/media-centre/newsroom/has-ai-broken-bitcoin)
- **[33]** [NIST IR 8547: transition to post-quantum cryptography standards](https://csrc.nist.gov/pubs/ir/8547/final)
