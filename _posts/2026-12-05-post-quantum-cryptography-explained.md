---
title: "Post-quantum cryptography explained: why RSA has to change"
date: 2026-12-05
description: "Why quantum computers threaten RSA and elliptic-curve cryptography, how NIST's post-quantum standards work, the 2029 to 2035 deadlines, and how to start migrating."
categories: [Cryptography]
tags: [post-quantum, pqc, rsa, ecc, nist, ml-kem, ml-dsa, quantum-computing, security]
image:
  path: /assets/img/posts/post-quantum-cryptography-explained/cover.png
  alt: "A padlock and key overlaid with a mathematical lattice grid, the basis of post-quantum cryptography"
---

Quantum computers will eventually break the RSA and elliptic-curve cryptography that protects the internet, and the move to replacements is already under way. This post explains why, how, and what to do about it.

## In short

- RSA and elliptic-curve cryptography (ECC) protect almost every secure connection today. Both rely on math problems that normal computers cannot solve in practical time.
- Shor's algorithm, published in 1994, lets a large enough quantum computer solve those exact problems quickly. Using bigger keys does not fix this.
- Attackers can record encrypted traffic now and decrypt it later. This is called "harvest now, decrypt later", so long-lived secrets are at risk before such a machine exists.
- Post-quantum cryptography (PQC) replaces RSA and ECC with algorithms built on different math. NIST published the first three standards in August 2024.
- NIST's final transition plan (IR 8547, October 2026) deprecates RSA and ECC after 2030 and disallows them after 2035. Google and Cloudflare are both targeting 2029.

## This week: why the urgency jumped

- **Dec 2, 2026:** the NSA advised owners, operators and vendors of National Security Systems to immediately accelerate their move to PQC and published an advisory, "Immediate Actions to Push Toward Post-Quantum" ([NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)). Its steps include inventorying cryptographic dependencies, prioritizing quantum-resistant firmware signatures and hardware roots of trust, and building crypto-agility. Note the scope: this directive applies to national security systems, not to every organization.
- **Dec 2, 2026:** Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI and Oracle issued a [joint statement](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) supporting US government guidance to move to the NIST PQC standards and to accelerate migration as soon as possible.
- **AI research context:** the NSA, CISA and the Office of the National Cyber Director said AI companies had disclosed recent discoveries affecting the security of some cryptographic systems in use, and that these "do not present an immediate and widespread threat" ([The Record](https://therecord.media/cisa-oncd-nsa-cryptography-warnings-quantum-resistance-guidance)).
- **Dec 3, 2026:** NIST said it has assessed Anthropic's research and remains confident in its PQC standards. It urged organizations to aggressively accelerate their transition and said it will soon release a revised, more aggressive deprecation timeline ([NIST statement](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security)).
- **Federal policy:** Executive Order 14412 (June 22, 2026) requires federal high-value assets and high-impact systems to use PQC key establishment by Dec 31, 2030 and PQC signatures by Dec 31, 2031. National Security Systems follow separate rules, including NSA's CNSA 2.0 ([White House](https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/)).

## How public-key encryption works today

Every HTTPS connection starts with a problem. Your browser and a website have never met, yet they must agree on a secret over a network that anyone can watch. Public-key cryptography solves this with a key pair.

1. The server publishes a public key. Anyone can use it to lock data, but it cannot unlock anything.
2. The server keeps a private key. Only this key can unlock what the public key locked.
3. Your browser creates a random secret, locks it with the public key, and sends it over.
4. The server unlocks it. Both sides now hold the same secret and switch to fast symmetric encryption (such as AES) for the rest of the session.

![public-key exchange](/assets/img/posts/post-quantum-cryptography-explained/public-key-exchange.png)

The public key can be shared with everyone because it can only lock. The secret itself never travels unprotected.

Public-key cryptography does two separate jobs. Key exchange sets up the shared secret. Digital signatures prove who you are talking to, and they sit behind certificates, software updates and code signing. Today the key exchange is mostly done with elliptic curves, while RSA is still common for signatures and older setups. Quantum computers threaten both jobs.

## What RSA and elliptic curves depend on

Both systems rest on a one-way problem: easy to do in one direction, practically impossible to undo without a secret.

![RSA and ECC one-way problems](/assets/img/posts/post-quantum-cryptography-explained/rsa-and-ecc-one-way-problems.png)

The solid arrow is what everyone does all day. The dashed arrow is what an attacker would need to do, and what the rest of this post is about.

RSA depends on factoring. You pick two huge primes, p and q, and multiply them to get a public number n. Multiplying is instant. Recovering p and q from n alone is the factoring problem, and for a 2048-bit n no classical computer can do it in a realistic time. A toy example with small numbers shows the idea:

```text
p = 61, q = 53        ->  n = 3233
e = 17                (public exponent)
d = 2753              (private exponent, built from p and q)

Public key:   n = 3233, e = 17
Private key:  d = 2753

Encrypt m = 65:   65^17   mod 3233 = 2790
Decrypt 2790:     2790^2753 mod 3233 = 65
```

The private exponent d is calculated from (p - 1) x (q - 1), so anyone who can split n back into p and q can rebuild d and read everything. Real RSA uses primes of 1,024 bits or more each, plus padding schemes (OAEP for encryption, PSS for signatures) so the raw math is never used directly.

Elliptic-curve cryptography depends on the discrete logarithm problem on a curve. Everyone agrees on a public starting point G. Your private key is a secret number k, and your public key is the point you get by adding G to itself k times, written kG. Computing kG is fast. Working out k from G and kG has no known efficient classical method on well-chosen curves. That is why a 256-bit curve gives security roughly equal to a 3072-bit RSA key, with far smaller keys.

![elliptic-curve point addition](/assets/img/posts/post-quantum-cryptography-explained/elliptic-curve-point-addition.png)

The curve here is schematic. Real systems do this arithmetic on very large numbers, but the geometry is the same.

In practice, security also depends on key size, good randomness for generating keys, and correct implementation. A reused or predictable nonce in ECDSA, for example, can leak the private key with no quantum computer involved.

| System | Used for | Hard problem behind it | Quantum attack |
| --- | --- | --- | --- |
| RSA | Encryption, signatures | Integer factoring | Shor's algorithm: broken |
| Diffie-Hellman (finite field) | Key exchange | Discrete logarithm | Shor's algorithm: broken |
| ECDH, ECDSA, EdDSA | Key exchange, signatures | Elliptic-curve discrete logarithm | Shor's algorithm: broken |
| AES-256 | Bulk data encryption | No known structure to exploit | Grover's algorithm only halves the effective key length: still safe |
| SHA-256, SHA-3 | Hashing | No known structure to exploit | Still safe |

## How a quantum computer breaks them

A quantum computer does not guess keys faster. It computes in a different way, and one algorithm happens to fit the math behind RSA and ECC almost perfectly.

Peter Shor published that algorithm in 1994. It uses quantum effects to find the repeating pattern (the period) of a modular-arithmetic function. That period reveals the prime factors of n, and the same idea solves the discrete logarithm problem on elliptic curves.

The important part is how the cost grows. The best classical factoring method takes sub-exponential time, so every extra bit of key length makes it much slower. Shor's algorithm takes polynomial time, so extra bits barely slow it down. This is why bigger RSA keys are not a fix. Doubling the key size would hurt the attacker only a little, and one research proposal even imagined terabyte-sized RSA keys just to stay ahead of the math.

![attack cost vs key size](/assets/img/posts/post-quantum-cryptography-explained/attack-cost-vs-key-size.png)

On the classical curve, a longer key buys real safety. On the quantum curve, it buys almost nothing.

One nuance: NSA guidance reportedly suggests larger classical keys, such as 3,072-bit RSA, only as a stopgap for systems that cannot yet be upgraded ([The Record](https://therecord.media/cisa-oncd-nsa-cryptography-warnings-quantum-resistance-guidance)). That is not protection against a quantum attack.

What holds Shor back today is hardware. Breaking RSA-2048 needs a large, error-corrected quantum computer, often called a cryptographically relevant quantum computer (CRQC). Machines with useful error rates currently have only about 100 to 1,000 qubits. The worrying trend is that the estimated requirement keeps shrinking:

| Year | Estimate for factoring RSA-2048 | Source |
| --- | --- | --- |
| 2012 | About 1 billion physical qubits | [Google Security Blog](https://blog.google/security/tracking-cost-of-quantum-factori/) |
| 2019 | 20 million physical qubits, about 8 hours | Gidney and Ekera |
| 2025 | Under 1 million physical qubits, under a week | [Gidney, arXiv:2505.15917](https://arxiv.org/abs/2505.15917) |

![Qubit estimates for RSA-2048](/assets/img/posts/post-quantum-cryptography-explained/qubit-estimates-for-rsa-2048.png)

Newer estimates are lower still. Cloudflare reports that Google improved the quantum algorithm for breaking elliptic curves, and that Oratomic estimated about 10,000 qubits to break P-256 on a neutral-atom computer. Both are company-reported and some details are withheld ([Cloudflare](https://blog.cloudflare.com/post-quantum-roadmap/)).

Nobody can say exactly when a CRQC will exist. But when Google moved its migration deadline to 2029, it pointed to progress in quantum hardware, error correction and factoring estimates, and that is the reason this is now treated as a planning problem instead of a distant theory.

## Why it matters before the machine exists

The threat does not start on the day a CRQC is switched on. It starts when someone records your data.

Harvest now, decrypt later. An attacker can copy encrypted traffic or stolen encrypted files today and store them cheaply. Once a quantum computer can break the key exchange, the old recordings can be opened. Anything that must stay secret for many years is exposed in the meantime: medical and legal records, government data, trade secrets, financial history.

![harvest now, decrypt later](/assets/img/posts/post-quantum-cryptography-explained/harvest-now-decrypt-later.png)

The attacker does nothing clever today. The cleverness arrives later, and the recording is what you cannot get back.

A simple rule of thumb, often called Mosca's inequality, makes the risk concrete. If the years your data must stay secret plus the years your migration takes are longer than the years until a CRQC exists, you are already late.

Signatures are a different kind of risk. A signature cannot be forged retroactively, so the deadline is the arrival of the machine itself. But signature keys are hard to replace. They sit in certificate chains, firmware, hardware roots of trust and software update systems, and some are burned into devices that will be in the field for a decade. Google said it moved its threat model to prioritize migrating authentication for this reason, and Cloudflare makes the same point: encryption has been post-quantum by default since 2022, but authentication is the unfinished half.

Migration is slow. NIST has warned that earlier cryptographic transitions took 10 to 20 years. Progress so far is uneven:

- Cloudflare reported in April 2026 that over 65% of human traffic to its network is post-quantum encrypted.
- The Electronic Frontier Foundation noted that measurements vary, with up to about 4 in 10 websites supporting post-quantum key exchange.
- Entrust's 2026 survey found only 38% of organizations are actively transitioning, and 68% said managing their cryptographic assets is already very or extremely difficult.

## A short history: from Shor to NIST IR 8547

The problem was identified in 1994, the formal standards race began in 2016, and the first standards landed in 2024. The table runs oldest to newest.

| Date | What happened | Why it matters |
| --- | --- | --- |
| 1977-78 | RSA is invented and published | The first widely used public-key system |
| 1985 | Elliptic-curve cryptography is proposed by Koblitz and Miller | Same security with much smaller keys |
| 1994 | Peter Shor publishes his quantum factoring algorithm | RSA and ECC become breakable in theory |
| 2016 | NIST starts its post-quantum standardization process | The formal search for replacements begins |
| 2017 | Round 1 opens with dozens of candidate algorithms | Cryptographers worldwide start attacking them |
| 2019 | Cloudflare begins preparing its post-quantum migration | Work started years before the 2022 rollout |
| Jul 2022 | CISA launches its Post-Quantum Cryptography Initiative | Government planning begins in earnest |
| 2022 | Cloudflare turns on post-quantum encryption for all websites | First large-scale real-world deployment |
| Aug 2023 | CISA, NSA and NIST publish the Quantum-Readiness factsheet | Organizations told to inventory and plan |
| Aug 2024 | NIST publishes FIPS 203, 204 and 205 | The first official post-quantum standards |
| Nov 2024 | NIST releases the draft IR 8547 transition plan | First 2030 and 2035 dates proposed |
| Mar 2025 | NIST selects HQC as a backup key-exchange algorithm | A second, differently built option |
| May 2025 | Gidney shows RSA-2048 needs under 1 million qubits | The hardware bar drops 20 times |
| Mar 2026 | Google sets a 2029 migration deadline | A major platform commits to a date |
| Apr 2026 | Cloudflare targets 2029 for full post-quantum security, including authentication | Signatures become the focus |
| Jun 22, 2026 | US Executive Order 14412 signed | Federal PQC dates: 2030 key establishment, 2031 signatures |
| Sep 2026 | CISA and G7 partners publish a post-quantum call to action | Coordinated international guidance |
| Oct 27, 2026 | NIST publishes the final IR 8547 | Official deprecation and disallowance dates |
| Dec 2, 2026 | Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI and Oracle issue a joint statement | The industry backs fast migration |
| Dec 2, 2026 | NSA advises national security systems to immediately accelerate PQC transition | Applies to National Security Systems |
| Dec 3, 2026 | NIST says it will soon release a more aggressive deprecation timeline | Treat 2030 as the outer limit |

## What post-quantum cryptography is

Post-quantum cryptography is ordinary software that runs on ordinary computers. What makes it different is the math underneath: problems that neither classical nor quantum computers are known to solve efficiently. It is not the same as quantum key distribution, which needs special physical hardware.

| Family | Hard problem behind it | Standardized examples | Trade-off |
| --- | --- | --- | --- |
| Lattice-based | Finding hidden structure in noisy high-dimensional grids (Learning With Errors) | ML-KEM, ML-DSA, FN-DSA | Fast and compact enough, the main choice |
| Hash-based | Security of hash functions only | SLH-DSA | Very conservative, but signatures are large |
| Code-based | Decoding random error-correcting codes | HQC | Different math, chosen as a backup |

A lattice intuition: picture a huge grid of points. Someone gives you a location that is close to one grid point but nudged by a small random error, and asks which grid point it started from. In two dimensions you can see the answer. In several hundred dimensions, with the nudge hidden in noise, no known method finds it. Shor's trick of detecting a hidden repeating pattern does not apply to this problem.

![lattice intuition](/assets/img/posts/post-quantum-cryptography-explained/lattice-intuition.png)

Not every candidate survived the process, and that is the point of a public competition. SIKE, which reached the fourth round, was broken in 2022 by a classical attack on an ordinary computer. Rainbow, a multivariate signature scheme, was also broken in 2022. In April 2024 a preprint claimed a quantum algorithm for certain lattice problems, which got everyone's attention until a flaw was found. The lesson is that new math needs years of open attack before it earns trust.

This is why many deployments use hybrid mode. A hybrid key exchange, such as X25519MLKEM768 in TLS, combines a classical algorithm with a post-quantum one, so the connection stays safe as long as at least one of them holds. NIST's final transition plan explicitly allows hybrids that include an approved post-quantum component.

## The new standards

NIST finalized its first three post-quantum standards in August 2024. Two more are on the way.

| Standard | Algorithm (original name) | Job | Replaces | Status |
| --- | --- | --- | --- | --- |
| FIPS 203 | ML-KEM (Kyber) | Key exchange | RSA key exchange, ECDH, Diffie-Hellman | Final, ML-KEM-768 is the recommended default |
| FIPS 204 | ML-DSA (Dilithium) | Digital signatures | RSA, ECDSA, EdDSA | Final |
| FIPS 205 | SLH-DSA (SPHINCS+) | Digital signatures | RSA, ECDSA, EdDSA | Final, hash-based backup |
| FIPS 206 (in development) | FN-DSA (Falcon) | Digital signatures | RSA, ECDSA, EdDSA | Under development |
| Not yet numbered | HQC | Key exchange | Backup to ML-KEM | Selected March 2025, standard under development |

The price of the new math is size. Post-quantum keys and signatures are noticeably bigger than the ones they replace, which makes handshakes heavier and certificate chains longer.

| Algorithm | Public key | Ciphertext or signature |
| --- | --- | --- |
| X25519 (ECC key exchange) | 32 bytes | 32 bytes |
| RSA-2048 | 256 bytes | 256 bytes |
| Ed25519 (ECC signature) | 32 bytes | 64 bytes |
| ML-KEM-768 | 1,184 bytes | 1,088 bytes |
| ML-DSA-65 | 1,952 bytes | 3,309 bytes |

![Key and signature sizes](/assets/img/posts/post-quantum-cryptography-explained/key-and-signature-sizes.png)

This size gap is one reason signatures are the harder half of the migration. Cloudflare points out that on the open web not every browser will support post-quantum certificates at once, so servers have to keep supporting the old ones in the meantime.

## Deadlines to plan around

The dates are now firm enough to build a project plan around.

| Who | Date | What it means |
| --- | --- | --- |
| NIST (IR 8547, final) | Deprecated after 2030, disallowed after 2035 | Covers every quantum-vulnerable signature and key-establishment algorithm. The final version also deprecates RSA-3072, P-256 and Ed25519, which the 2024 draft had left alone until 2035. |
| US national security memo (NSM-10) | 2035 | Federal systems should be quantum-resistant by then |
| Google | 2029 | Full migration across systems, products and services, with Android 17 adding ML-DSA signatures |
| Google Cloud | End of 2027 for harvest-now-decrypt-later protection, 2029 for the full roadmap | Quantum-safe key exchange already on its API endpoints |
| Cloudflare | 2029 | Fully post-quantum secure, including authentication |
| US federal (EO 14412) | Dec 31, 2030 key establishment; Dec 31, 2031 signatures | Applies to high-value assets and high-impact systems, excluding National Security Systems |
| US national security systems (CNSA 2.0) | New acquisitions must use quantum-resistant algorithms from Jan 1, 2027 | Legacy systems that cannot support them are to be phased out by 2030 |

![PQC deadlines](/assets/img/posts/post-quantum-cryptography-explained/pqc-deadlines.png)

The platform goals sit before NIST's first date, so your vendors may move before you are required to.

On December 2, 2026, Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI and Oracle issued a joint statement. They support the US government guidance urging organizations to move to the NIST post-quantum standards and to speed up the migration, and they said they are working to help organizations and governments make the change across the internet.

Treat 2030, not 2035, as your real planning date. NIST itself notes that earlier cryptographic transitions took 10 to 20 years, and the last date only says when old algorithms stop being allowed, not when it is safe to begin.

## How to start your migration

Government and industry guidance all point to the same order of work: see what you have, rank it, then replace it in phases.

1. Inventory your cryptography. List every place RSA, ECC and Diffie-Hellman are used: TLS, VPNs, SSH, certificates, code signing, databases, firmware and third-party services. A cryptographic bill of materials (CBOM) keeps this list current.
2. Rank by risk. Start with data that must stay secret for years and with signature keys that are hard to replace, such as firmware and root certificates.
3. Ask your vendors. Cloud, VPN, HSM and SaaS providers should be able to tell you their post-quantum dates. CISA and NSA both recommend asking early.
4. Build crypto-agility. Avoid hard-coding algorithms, so a future swap is a configuration change and not a rewrite. This also helps the next migration, because this will not be the last.
5. Turn on hybrid key exchange first. It stops harvest-now-decrypt-later attacks and is already supported in major browsers, CDNs and cloud endpoints.
6. Test for size problems. Larger handshakes and certificates can trip firewalls, load balancers, embedded devices and packet-size limits.
7. Plan the signature move. Certificates, code signing and firmware roots take the longest, so schedule them against your certificate authority's timeline.
8. Fold the rest into normal refresh cycles. Buy products with post-quantum support where you can, and retire quantum-vulnerable algorithms as systems are replaced.

![migration phases](/assets/img/posts/post-quantum-cryptography-explained/migration-phases.png)

The eight steps above group into these three phases.

Symmetric encryption and hashing do not need this treatment. AES-256 and the SHA-2 and SHA-3 families are not on NIST's deprecation schedule.

If you do not run infrastructure, the advice is simpler: keep your browser, phone and messaging apps updated, since most of this arrives as software updates. When you replace devices in the next few years, check that they support post-quantum protections if your threat model needs them.

## Sources and further reading

- [NIST IR 8547 final (official PDF)](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf)
- [NIST statement, Dec 3, 2026](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security)
- [NSA press release, Dec 2, 2026](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
- [Executive Order 14412](https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/)

Facts were checked on December 5, 2026 against primary sources where available. Confirm compliance details on the official pages below.

- [Joint statement on transition to post-quantum cryptography, Anthropic](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography)
- [NIST Post-Quantum Cryptography project](https://csrc.nist.gov/projects/post-quantum-cryptography)
- [NIST IR 8547 final, summary at PostQuantum.com](https://postquantum.com/security-pqc/nist-ir-8547-final/)
- [NIST IR 8547 final, summary at Encryption Consulting](https://www.encryptionconsulting.com/nist-ir-8547-final-pqc-transition/)
- [Gidney, How to factor 2048 bit RSA integers with less than a million noisy qubits](https://arxiv.org/abs/2505.15917)
- [Google, Tracking the cost of quantum factoring](https://blog.google/security/tracking-cost-of-quantum-factori/)
- [Google, Quantum frontiers may be closer than they appear](https://blog.google/innovation-and-ai/technology/safety-security/cryptography-migration-timeline/)
- [Google Cloud, PQC in Plaintext roadmap](https://cloud.google.com/blog/products/identity-security/pqc-in-plaintext-google-clouds-post-quantum-cryptography-roadmap)
- [Cloudflare, Cloudflare targets 2029 for full post-quantum security](https://blog.cloudflare.com/post-quantum-roadmap/)
- [Cloudflare, State of the post-quantum Internet](https://blog.cloudflare.com/pq-2025)
- [EFF, Encryption's Y2K moment is coming years early](https://www.eff.org/deeplinks/2026/04/yikes-encryptions-y2k-moment-coming-years-early)
- [CISA and G7, Preparing for the Post-Quantum Era: A Call to Action](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/4284027)
- [CISA, NSA and NIST, Quantum-Readiness: Migration to Post-Quantum Cryptography](https://cisa.gov/resources-tools/resources/quantum-readiness-migration-post-quantum-cryptography)
- [Entrust, How to migrate your platform for post-quantum cryptography](https://www.entrust.com/es/blog/2026/08/migrating-for-post-quantum-cryptography)
- [NVISO, The Road to Post-Quantum Readiness, Part 2](https://blog.nviso.eu/2026/07/01/the-road-to-post-quantum-readiness-part-2-of-2-the-migration-playbook/)
