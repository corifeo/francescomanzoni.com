---
layout: post
title: What NIST's elliptic-curve deprecation means
description: NIST has deprecated P-256 and Ed25519 without saying what was found. What broken means to a cryptographer, and what to do before December 2027.
tags: [security-risk]
---
The US National Institute of Standards and Technology (NIST) has [deprecated P-256 and Ed25519](https://csrc.nist.gov/projects/crypto-transitions), the two elliptic curves behind most of today's certificates, SSH keys and passkeys. They can still be used for now, but after 31 December 2027 they're disallowed for everything except checking signatures and recovering keys for data that's already protected, and RSA and the larger curves start down the same path a year later. The replacement is NIST's set of post-quantum algorithms, which are built to hold against a quantum computer.

The reason given is one sentence: progress towards that quantum computer, "along with cryptanalytic advances recently disclosed by U.S. frontier SI labs that affect traditional public-key algorithms". A [joint statement](https://www.nist.gov/news-events/news/2026/12/usg-follow-joint-statement-post-quantum-cryptography) from five US agencies, dated 30 December, speaks of "mathematical discoveries" and adds no detail. Neither names the labs or says what was found.

So how worried should you be? I think it depends on what you mean by broken, because a cryptographer and an engineer don't mean the same thing.

## Where P-256 and Ed25519 are used today

Elliptic curves do two jobs very well. They let two parties agree a secret key over an open network, and they let one party sign something so that others can check where it came from.

P-256 is NIST's own curve, and Ed25519 came later from independent cryptographers. Between them they're in most of what you run:

- **Websites and APIs**. Many TLS certificates are signed with P-256, and the key exchange that sets up each session uses P-256 or Curve25519, Ed25519's sister curve.
- **Single sign-on**. The tokens that carry a login between web applications are often signed with P-256, where it goes by the name ES256.
- **Passkeys and security keys**. Passwordless logins with Face ID, Touch ID or a YubiKey mostly use P-256.
- **Device hardware**. P-256 is built into Apple's Secure Enclave, the Android Keystore, the TPM chips in PCs, smart cards and hardware security modules (HSMs).
- **SSH and Git**. Ed25519 is the key type GitHub and GitLab recommend, so it's on most developers' laptops and in most pipelines.
- **Messaging**. The Signal protocol, which also runs under WhatsApp and Google Messages, uses the Curve25519 family to authenticate end-to-end encrypted chats.
- **Code signing** and **software updates**, which use both.

On the web the share can be measured. Bitsight [looked at 100 million certificates](https://www.bitsight.com/blog/is-nist-p-256-elliptic-curve-broken) issued in April and May 2026 and found a P-256 key in 43.05% of them, just ahead of 2048-bit RSA at 42.51%. P-384, the larger curve, was in 7.48% and 4096-bit RSA in 6.66%. That is more than four in ten new certificates on a curve with a year left.

<figure>
  <a href="/assets/nist-elliptic-curve-deprecation/certificates.png"><img src="/assets/nist-elliptic-curve-deprecation/certificates.png" alt="Bar chart of public key types across 100 million certificates issued in April and May 2026, from Bitsight. ECDSA P-256: 43.05%. RSA 2048-bit: 42.51%. ECDSA P-384: 7.48%. RSA 4096-bit: 6.66%. P-521: under 1%."></a>
  <figcaption>Public key types in 100 million website certificates issued in April and May 2026. Data from Bitsight.</figcaption>
</figure>

## Nobody agrees on what was found

I've spent the past few days following how cryptographers are reacting, and they don't agree. Some take the size and speed of the change as a sign of a serious break. Others point out that NIST would have disallowed P-256 at once if a practical attack existed, and that short deadlines are also how you move people who have put this migration off for years. There's a rumour of a faster attack that would explain where NIST drew the line, but nobody repeating it can say where it comes from.

The complaint that comes up most is about trust. Cryptography runs on published results that others can check, and this time the field is being asked to act on one it can't read.

## Broken, for a cryptographer

An algorithm like P-256 doesn't come with a proof that it is secure or an absolute guarantee. It comes with a claim that the best possible attack needs a certain amount of work, usually expressed as 2 to the power of N attempts, and the claim rests on a mathematical problem nobody has found a shortcut for. For a cryptographer the algorithm is *broken as soon as someone finds an attack that needs less work than claimed*, even if the new figure is still far more than anyone could run. The safety margin has gone and attacks only improve, so you stop building new things on it.

That's a long way from the algorithm no longer protecting anything. SHA-1, a hash function, was shown to be weaker than claimed in 2005, and it was 2017 before anyone demonstrated the attack in practice and shared a proof of concept on GitHub. RSA with 1024-bit keys was retired by NIST years ago, and as far as is publicly known no key of that size has been broken. Retiring both early was the right call, and nothing that still used them fell over the next morning.

I think that's the most likely meaning of deprecated here. The curves no longer meet the level of security they were designed for, and NIST hasn't said by how much.

The range that leaves open is wide. BN-254, another elliptic curve, lost a large part of its margin to a shortcut in 2016 and would still take millions of years to attack. SIKE, a candidate for NIST's post-quantum standards, was broken in 2022 in about an hour on one ordinary computer. P-256 and Ed25519 were already known to fall to a large enough quantum computer, in about a day by one published estimate, which is why the algorithms replacing them, such as ML-KEM, are built to resist both kinds of attack.

<figure>
  <a href="/assets/nist-elliptic-curve-deprecation/broken.png"><img src="/assets/nist-elliptic-curve-deprecation/broken.png" alt="Bars showing how long the best known attack takes on a classical computer by design, on a classical computer after a shortcut, and on a quantum computer. P-256 and Ed25519: 10.8 quadrillion years by design, the shortcut reported in December 2026 not made public, and about a day on a quantum computer nobody has built. BN-254, weakened in 2016: 10.8 quadrillion years by design, 40 million years after the shortcut, about a day quantum. SIKE, broken in 2022: as hard as AES-128 by design, about an hour on one ordinary computer after the shortcut. ML-KEM-768, the post-quantum standard: more than 2 to the power of 128 on both kinds of computer, with no known shortcut."></a>
  <figcaption>How long the best known attack takes on each algorithm: on a classical computer as designed, on a classical computer after a shortcut was found, and on a quantum computer. Classical times assume a million machines each making a billion attempts a second.</figcaption>
</figure>

## Secure enough, for long enough

For an engineer, secure has never meant unbreakable. It means that breaking something costs more than it's worth, for as long as it's worth anything. So the question I'd ask of each key is what it protects, and whether that will still have any value after next December.

A lot of what these curves protect won't. A session that's over in minutes, or a token that expires tonight, is worth nothing to someone who breaks the curve in two years. Data that has to stay confidential for years is the other case, because someone can record the traffic today and decrypt it once the attack gets cheaper, so that's where I'd move first. The keys that anchor trust, like a certificate authority's or the one that signs your software, come next, since they're public and stay valuable for a long time.

Where a post-quantum option exists, go to it. NIST also lets these curves stay as one half of a hybrid, paired with a post-quantum algorithm, and for a lot of systems that's the easier step. Where neither exists, P-384 is a reasonable move, but it's deprecated in turn after 2028, so treat it as buying two years. I wouldn't rip out passkeys over this either. They still protect people from phishing far better than passwords do.

## A year goes quickly

NIST hasn't said what was found, but the context of its decision says something. December 2027 is an arbitrary date, but I'd expect it to have a margin of safety built in, because if the problem were considerable I think these curves would have been disallowed already. That's the reading I side with. The joint statement wants DSA and a few older algorithms dealt with immediately, while the curves get a year. Giving everyone a date to stop, when it could have said stop now, is a different kind of caution. It suggests there's still time to do this in order, though NIST couldn't disallow overnight something this widely used, and a year is short by its standards.

If you own the risk for an organisation, that makes this a planning problem with a date on it. NIST says a deprecated algorithm "may present some level of security risk", and leaves it to whoever relies on it to assess that risk. So write your assessment down now, even a short one, starting from a list of where these curves are used, because customers and auditors will ask what you decided and why. NIST's pages don't say who the guidance binds, but I'd assume your customers and auditors will follow it.

One question belongs at the centre of it: which data are you still encrypting with these curves, and would it matter if someone could read it after December 2027? The same goes for signatures: what would it cost you if someone could forge one after that date?

Better advice will have to wait until we know what the problem is. I'm inclined to think the detail is being held back because sharing it now would only bring the risk forward. I'd start anyway, since the move to post-quantum algorithms needs this work whatever the research turns out to say.
