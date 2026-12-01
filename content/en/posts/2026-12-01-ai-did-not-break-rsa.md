---
title: "\"AI Broke RSA\" Is a Garbled Story: What Was Actually Attacked Is Post-Quantum Crypto"
date: 2026-12-01T16:00:00+08:00
slug: ai-did-not-break-rsa
categories:
- ai
tags:
- Cryptography
- RSA
- Post-Quantum Cryptography
- AI
---

Over the past few days, the claim that "a frontier AI lab has broken RSA-2048" spread widely on social media, and Elon Musk replied that he had "heard this from a few people." If that made you worry about your bank, your payments or your messages, here is the bottom line first: **as of December 1, there is no paper, no reproducible attack and no factored RSA-2048 number showing that RSA-2048 has been broken.** The encryption behind HTTPS, online banking and mainstream messaging apps is no less secure because of this.

Behind the rumor are two real results. One is engineering: AI helped push the RSA factoring record to 896 bits. The other is theory: an Anthropic model found a quantum algorithm for the math problem that post-quantum cryptography relies on. Neither is a practical attack on deployed systems, but they change different things. This post separates the three stories and ends with what ordinary users and developers should each do.

<!--more-->

| | True? | Target | Impact on deployed systems |
|---|---|---|---|
| RSA-896 factoring record | Yes (September 2026) | RSA | None on RSA-2048; RSA-1024 is no longer safe enough |
| Anthropic's lattice papers | Yes (November 30, 2026) | The math under post-quantum crypto | Theoretical; the attack cost is astronomical |
| RSA-2048 broken | No evidence | — | — |

## 1. How the rumor got garbled

In chronological order:

- **September 3 and September 19:** the RSA-260 and RSA-896 factoring records fell in quick succession, both with AI involved (see section 2).
- **November 16:** Anthropic shared drafts of a set of lattice cryptography results with a group of outside cryptographers and the US government.
- **November 28–29:** unconfirmed claims that "a frontier AI lab cracked RSA-2048" began circulating on X. On the 29th, Steve Weis, who completed RSA-896, posted the URL of a newly formed group, the Cryptography Incident Review Group (CIRG). The same day, Musk replied "I've heard this from a few people" under a post discussing the rumor.
- **November 30:** Reuters reported that Germany's Federal Office for Information Security (BSI) was "reviewing the matter intensively," while the head of security at the German digital association Bitkom said there was "no cause for panic." Reuters later issued a correction: Musk had *cited reports* of a break rather than reporting it as fact. The same day, CIRG published its statement and Anthropic released four papers.

The CIRG statement is the most complete primary source in this sequence, and it is about **lattice cryptography**. It does not mention RSA at all. In other words, the "an AI lab made a major cryptography finding" half of the rumor was true; the "it broke RSA-2048" half was wrong.

To judge any "X has been broken" claim, check three things: is there a paper or technical detail; has anyone independently reproduced it; and, if it is about RSA, has someone published the factors of a challenge number? That last one anyone can verify by multiplying two numbers. The RSA-2048 rumor had none of the three.

## 2. RSA-896: AI lowered the engineering cost, not the algorithmic complexity

RSA's security rests on the difficulty of factoring the product of two large primes back into those primes. RSA Laboratories once published a set of "challenge numbers" of various sizes, and factoring them became the public yardstick for factoring capability. The fastest known algorithm at this scale is the **General Number Field Sieve** (GNFS), from the 1990s. It is subexponential: far faster than brute force, but its cost still climbs steeply as numbers get longer.

The recent records:

- **RSA-250** (829 bits): February 2020, by six researchers including Boudot, Gaudry, Heninger and Zimmermann, using the open-source CADO-NFS. No new record followed for six years.
- **RSA-260** (862 bits): September 3, 2026, by Eric Lu of Cognition. He had the AI coding agent Devin build a GPU implementation of GNFS, while his own role was "primarily to set priorities, establish benchmarks, and recognize when work was going off-track." Total compute was about 13.5 GPU-years, roughly $400k at market prices.
- **RSA-896** (896 bits, 270 decimal digits): September 19, 2026, by Steve Weis of Anthropic. In his words, "Claude was used to port CADO-NFS to run on GPUs," orchestrating "a fleet of up to 2048 GPUs as a low-priority job during unused idle time between regular jobs." Over 10 days it used about 30 GPU-years.

What the two records share: **the algorithm didn't change.** Weis is explicit that the work did not meaningfully improve the runtime of GNFS. What AI did was engineering: port a complex piece of mathematical software to GPUs and schedule the computation across a large fleet. That used to take a specialist team a long time; now one person and a model can do it.

What about RSA-2048? A rough estimate from the standard GNFS complexity formula (my own order-of-magnitude calculation, not a measurement):

- RSA-2048 is about **35 billion times** (about 2³⁵) harder than RSA-896. At Weis's rate, that is on the order of 10¹² GPU-years.
- RSA-1024 is only about **30 times** harder than RSA-896, on the order of hundreds to a thousand GPU-years.

That is why, right after saying the work "does not impact the security of deployed RSA-2048 keys," Weis added that it **demonstrates that RSA-1024 keys are vulnerable to many actors with data center-level fleets of GPUs**. Cognition estimates that hyperscalers or frontier AI labs could factor an RSA-1024 number for about $30 million. Still expensive for an ordinary attacker, but no longer "theoretically possible" — just "possible with a budget."

That is the useful takeaway for developers: **RSA-2048 is fine; RSA-1024 should be retired.**

## 3. The lattice papers: aimed at post-quantum crypto, but far from a practical attack

### Why post-quantum cryptography exists

The real long-term threat to RSA and elliptic-curve cryptography (ECC) is not AI but quantum computers. Shor's algorithm, published in 1994, would efficiently factor integers and solve discrete logarithms on a large enough quantum computer, breaking RSA and ECC alike. No such machine exists yet, but as a precaution the US National Institute of Standards and Technology (NIST) published its first post-quantum standards in 2024. The two most important are:

- **ML-KEM** (formerly Kyber), for key exchange, already used by Chrome, Cloudflare, Signal and iMessage.
- **ML-DSA** (formerly Dilithium), for digital signatures.

Both are built on **lattices**. Picture a lattice as a regular grid of points extending infinitely through high-dimensional space. In lattices of hundreds or thousands of dimensions, many problems are very hard, such as **Learning With Errors** (LWE): given a system of linear equations with a little random noise added, recover the original solution. Without the noise, Gaussian elimination solves it; with the noise, there is no known efficient algorithm, classical or quantum.

Plain LWE needs very large keys, so ML-KEM uses a structured variant, **Module-LWE**: the equations are grouped into k "blocks," each a polynomial ring of dimension 256. The structure makes keys smaller and operations faster, at the cost of an extra layer of algebraic structure that could in principle be exploited. That is the distinction between "structured" and "unstructured" lattices, and it is the focus of these papers.

### What the papers say

Anthropic published four papers on GitHub along with a Lean 4 formalization (132 main theorems machine-checked in Lean). The papers are authored simply "Anthropic," and the README states that "the results were discovered by an internal research Claude model"; the formalization was also written by AI models. The primary sources do not say how much humans steered the research or who wrote the paper text.

The main paper (283 pages) gives a **quantum algorithm** that solves certain Module-LWE instances in "quasi-polynomial" time. Quasi-polynomial is far faster than exponential, so in theory this is a strong result. But the conditions are narrow: a specific family of polynomial rings, random instances, small noise, and a small number of blocks k.

### Why it doesn't affect ML-KEM

The paper's own abstract says the algorithms are "galactic" — the field's term for algorithms that are asymptotically faster but only pay off on inputs too large to ever matter — and "not practical for the parameter sets of ML-KEM and ML-DSA." There are three layers to this:

1. **It needs a large quantum computer.** This is not an attack anyone can run today.
2. **The cost is astronomical.** CIRG estimates that, even under assumptions favorable to the attacker, "2¹⁰⁰⁰ quantum operations would be far below its cost" for the smallest parameter sets, ML-KEM-512 and ML-DSA-44. For comparison, the observable universe has roughly 2²⁶⁶ atoms.
3. **The speedup points in the wrong direction.** This is the key point. The algorithm's advantage grows as the dimension n of each block grows, but ML-KEM and ML-DSA fix n at 256 and raise the security level by adding blocks (ML-KEM-512, 768 and 1024 use k = 2, 3 and 4). The way the standards scale security is exactly the direction this attack is bad at.

The other three papers are good news: they strengthen the security proofs for **unstructured** lattices. CIRG calls this "meaningful evidence in support of the post-quantum security of mainstream unstructured-lattice systems."

### How others see it

Anthropic's own statement is measured: "For real-world key sizes, the method is still dramatically slower than the methods that already exist. We tested whether it could be extended to pose a practical threat to widely-deployed security schemes—it could not. We still believe that ML-KEM and ML-DSA are two of the strongest public key algorithms available." But it also says the results "lower our long-term confidence in structured lattices," a "limited signal that weaknesses in structured lattices could be found in the future."

CIRG consists of 21 cryptographers serving in a personal capacity, including Dan Boneh, Chris Peikert, Vadim Lyubashevsky (a co-designer of Kyber and Dilithium) and Nadia Heninger. Their conclusion: the attack falls "far short" of threatening ML-KEM and ML-DSA, but "it is reasonable to expect that the attack will be improved in the near future."

According to New Scientist, an unnamed US government source called it "a significant quantum theoretical result, that doesn't have any practical attack on the algorithms," and MIT's Yael Tauman Kalai said that even with a quantum computer, the algorithm is not relevant for the parameters used today.

So the accurate summary is: **a significant theoretical advance, zero practical threat, worth watching.**

## 4. Hybrid encryption: why findings like this don't turn directly into risk

Even if lattice cryptography were broken one day, mainstream systems would not be exposed outright, because nearly all of them use **hybrid encryption**: they negotiate keys with both classical ECC and post-quantum ML-KEM, and an attacker must break both to recover the session key. A quantum computer could break ECC, but ML-KEM would still stand; if lattices fail, ECC still stands.

Take iMessage PQ3, which Apple announced in February 2024:

- Session setup uses both a NIST P-256 elliptic curve key and Kyber-1024.
- During a conversation, keys are periodically renegotiated with Kyber-768 — about every 50 messages, and at least once every 7 days — so a key compromised at one moment exposes only a short stretch of conversation.
- The protocol has two formal analyses: a security proof by Douglas Stebila of the University of Waterloo, and a machine-checked Tamarin proof by David Basin's team at ETH Zürich.

Apple defined security levels for messaging apps: Level 1 is end-to-end encrypted but not quantum-secure; Level 2 uses post-quantum crypto only for initial key establishment, as Signal's 2023 PQXDH did; Level 3 uses it for both key establishment and ongoing rekeying, and PQ3 was the first. Signal added post-quantum ongoing rekeying (SPQR) in 2025.

On the web, Chrome has used X25519MLKEM768 hybrid key exchange by default since version 131, and Cloudflare reported in April 2026 that over 65% of human traffic to it is post-quantum encrypted.

These systems are deploying post-quantum crypto now to defend against **"harvest now, decrypt later"**: an attacker records encrypted traffic today and decrypts it once a quantum computer exists. The hybrid design exists to hedge against the post-quantum algorithm itself turning out to be flawed — and these papers show exactly why that hedge is worth having.

## 5. What to do

**Ordinary users**

- Nothing special. Keep your OS, browser and apps updated and you'll get the latest encryption automatically.
- The next time you see "X has been broken," apply the three checks from section 1: is there a paper, has anyone reproduced it, is there a verifiable result?

**Developers and operators**

- **Hunt down RSA-1024.** Certificates, SSH keys, code signing, legacy devices and internal systems still using 1024-bit RSA should be replaced. RSA-2048 and mainstream ECC don't need replacing because of this news.
- **Keep the post-quantum migration on schedule, using hybrids.** Enable X25519MLKEM768 for TLS first, and think about "harvest now, decrypt later" for data that must stay confidential for a long time.
- **Keep crypto agility.** Don't hard-code algorithms and parameters, so you can switch quickly if something breaks. Anthropic and CIRG both recommend this.
- **Choose the highest security level your application can support.** That is CIRG's wording. For ML-KEM, higher levels mean more blocks, which is precisely not where this attack gains ground.

## Closing

In this news cycle, "AI broke RSA" is false, but AI really is changing cryptography in two ways. In engineering, it has sharply lowered the bar for large-scale factoring, retiring RSA-1024 ahead of schedule. In theory, it has started producing cryptanalysis results with formal proofs. CIRG's statement urges AI labs to share such findings openly, including what they tried and which systems resisted attack. For practitioners, the best response is still the old set of rules: don't use outdated parameters, use hybrids, and keep the ability to swap algorithms.

## References

- Steve Weis, [RSA-896](https://saweis.net/posts/rsa-896.html)
- Eric Lu, [Factoring RSA-260](https://cognition.com/blog/factoring-rsa-260)
- Paul Zimmermann, [Integer factoring records](https://members.loria.fr/PZimmermann/records/factor.html)
- Anthropic, [lattice papers and Lean formalization (GitHub)](https://github.com/anthropics/formal-math/tree/main/lattices)
- Anthropic's [announcement on X](https://x.com/AnthropicAI/status/2127538548119339339)
- CIRG, [Initial Assessment of Anthropic's Findings on Lattice Cryptography](https://cirg.org/statements/1/)
- Reuters, [German cybersecurity agency examines claim RSA-2048 encryption was cracked](https://ca.news.yahoo.com/german-cybersecurity-agency-examines-claim-144703637.html)
- Apple Security Research, [iMessage with PQ3](https://security.apple.com/blog/imessage-pq3/)
- Signal, [PQXDH](https://signal.org/blog/pqxdh/), [SPQR](https://signal.org/blog/spqr/)
- Google Security Blog, [A new path for Kyber on the web](https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html)
- Cloudflare, [Post-quantum roadmap](https://blog.cloudflare.com/post-quantum-roadmap/)
