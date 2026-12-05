# PQC Migration Is Not a Cipher Swap: Practical Blockers and a Six-Step Plan

**Source:** [https://x.com/manicode/status/2128404406911782984](https://x.com/manicode/status/2128404406911782984)  
**Author:** @manicode  
**Date:** 2026-12-03 (America/New_York)  
**Found in:** likes

## Original Text

> This is horrible advice that is not at all practical. We need years for the ecosystems to catch up.
>
> 1) Can't fit PQC signed JWT's in HTTP cookies
> 2) CA's are not supporting PQC signatures yet
> 3) Large PQC-signed tokens exceed header limits imposed by web servers, reverse proxies, API gateways, load balancers and WAFs
> 4) Post-quantum public keys and signatures radically increase the size of X.509 certificate chains
> 5) Larger cryptographic artifacts increase network handshake bandwidth
> 6) Cloud KMS support is incomplete
> 7) Identity providers do not support PQC yet
>
> Etc, etc, etc.

Quoted post: [@eastdakota](https://x.com/eastdakota/status/2128381823898337691): "The best advice right now is to follow the NSA guidelines and move to post-quantum cryptographic algorithms. We're not doomed, the researchers have been responsible and we have time before any potential techniques are released, but this is no longer a drill."

## Thread Context

Background: in early December 2026 the NSA published an advisory recommending an immediate move to post-quantum cryptography (PQC), after AI companies disclosed findings affecting some cryptography in use. Filippo Valsorda's write-up ([What to Make of the NSA Advisory](https://words.filippo.io/nsa-advisory/), read for this note) summarizes it as: 256-bit elliptic curves (P-256, X25519, Ed25519) are likely broken or weaker than thought, RSA and P-384 are at best a stopgap, and ML-KEM (key exchange) and ML-DSA (signatures) are the targets to move to quickly. He says PQ key exchange should come first because of harvest-now-decrypt-later, and that PQ authentication has moved from "later" to "now".

The full conversation (153 posts) was read. @manicode's own follow-ups:
- [Six practical outcomes](https://x.com/manicode/status/2128493011160154202): (1) inventory cryptography and where it protects sensitive data; (2) deploy supported hybrid PQC key establishment on priority connections first, the easy wins; (3) plan signature, PKI and identity migration separately, since it is much harder and may need architectural changes; (4) give every legacy crypto dependency an owner, migration path and retirement date; (5) verify that migration keeps business function, tenant isolation, availability and recovery; (6) push ISPs, CAs, IdPs, cloud providers and security vendors for concrete PQC timelines and open those support tickets now.
- [Capacity, not bandwidth cost](https://x.com/manicode/status/2128491654269342187): the concern in point 5 is that backend microservices may not be ready for the traffic spike, an infrastructure capacity issue.
- [JWT revocation](https://x.com/manicode/status/2128504393800806408): revocation needs state but not a session store. Rotating the signing key kills every token, a jti denylist only holds revoked tokens until expiry, and DPoP or mTLS (RFC 9700) makes a stolen token useless.
- [Falcon](https://x.com/manicode/status/2128475858851737733): agreed with a reply that Falcon-1024 signatures fit his points 1 and 3; he meant the NIST ML-DSA sizes are too big.
- [Architecture](https://x.com/manicode/status/2128630309801595296): moving JWTs server side is a big architectural change for some teams; "PQC fixes are often wholesale architectural changes."

## Useful Replies

- @rafal_fitt ([link](https://x.com/rafal_fitt/status/2128629841545355522), [link](https://x.com/rafal_fitt/status/2128629905457856594)): hybrid key exchange is already in production; Chrome, Safari, Edge and Firefox send X25519MLKEM768 by default, and about 73% of browser connections to Cloudflare use hybrid ML-KEM. The ML-KEM key share adds roughly 1 KB to the TLS handshake and nothing to cookies, JWTs or X.509 chains, so points 3 and 5 mostly do not apply to key exchange.
- @slinafirinne ([link](https://x.com/slinafirinne/status/2128480075506954398)): an app can keep its existing JWTs and certificates while its TLS endpoints negotiate hybrid PQ key exchange, which protects against recording traffic now and decrypting later.
- @utsxvrai ([link](https://x.com/utsxvrai/status/2128446561093124542)): most of the list is about signatures, and a signature only has to hold until it expires; a 15 minute JWT does not need to survive a future quantum computer, but recorded key exchanges do.
- @santoretech ([link](https://x.com/santoretech/status/2128602861164724666)): opaque session cookies solve point 1 today; keep the large token server side and send the browser a small random ID.
- @cjpatton_ ([link](https://x.com/cjpatton_/status/2128723517852258415)) and @InsanityBit ([link](https://x.com/InsanityBit/status/2128510489613218163)): if you are the only verifier, an HMAC (for example HMAC-SHA-384) or a random ID with metadata in a database avoids public-key signatures in cookies entirely. @InsanityBit also says header limits are configurable, and that the NSA guidance is to start the migration now, not finish it now.
- @ProgrammerDude ([link](https://x.com/ProgrammerDude/status/2128448750729253050)): AWS signs API requests with HMAC, a reasonable pattern when the shared secret is set up over a PQ key exchange.
- @RandolphInRed ([link](https://x.com/RandolphInRed/status/2128474101916614911)): Falcon-1024 signatures are small enough to address points 1 and 3, though CA, KMS and IdP support is still needed. (A Grok reply in the thread notes FN-DSA, the Falcon standard, is still in development.)
- @knz_dev ([link](https://x.com/knz_dev/status/2128470077855207804)): ML-DSA signatures around 4 KB plus PQC cert chains can pass 15 KB in the handshake, more than a typical TCP initial window of about 14 KB, adding round trips.
- @new23d ([link](https://x.com/new23d/status/2128524468234392010)): from TLS filtering telemetry, a PQC ClientHello spans two packets; the server ACKs only the first, the client retransmits the second, and this happens often, slowing handshakes until TCP window scaling adjusts.
- @sawaba ([link](https://x.com/sawaba/status/2128508854275059792), [link](https://x.com/sawaba/status/2128508855256522965)): client and server must migrate together; he reports enterprises stuck on old browser versions because Google moved faster than Cisco.
- @YokushObiwan ([link](https://x.com/YokushObiwan/status/2128515170112872546)): PQC is a size and protocol tax. Do inventory and crypto-agility first (make algorithm choice config, not code), then prioritize long-lived confidentiality such as archives, identity roots and firmware signing.
- @PRaSeN_S ([link](https://x.com/PRaSeN_S/status/2128550452346454264)): list where RSA and ECC are used today (certs, JWTs, KMS keys) and who owns each, so the swap is a plan once support lands.
- @cno_ai ([link](https://x.com/cno_ai/status/2128422759336202431)): short-lived access JWTs with long-lived refresh tokens reduce exposure while waiting.

## Media

The post, the quoted post and the useful replies have no images. Filippo's article has a header image at https://assets.buttondown.email/images/9de91808-1162-407e-a3c4-4f5c21180e7d.jpeg (not downloaded).

## Extracted Tip / Why Useful

Split PQC work into two tracks. Key exchange is the easy, urgent track: turn on hybrid ML-KEM (X25519MLKEM768) on TLS endpoints now, since browsers already support it and it adds about 1 KB to the handshake without touching tokens or certificates. Signatures, PKI and identity are the hard track: ML-DSA signatures and PQ cert chains are large enough to break cookies, header limits, gateways and TCP initial windows, and CAs, IdPs and cloud KMS support is incomplete, so treat this as an architecture project with an inventory, owners, retirement dates and vendor tickets.

For tokens, prefer designs that do not put public-key signatures in the browser: opaque session IDs with server-side state, or HMAC when you are the only verifier. Keep tokens short-lived and bind them with DPoP or mTLS.

**Caveats:**
- Size figures (about 1 KB for ML-KEM, about 4 KB ML-DSA signatures, 15 KB chains) come from replies, not from a measurement in this note.
- Load test handshake-heavy paths; larger handshakes can cause retransmits and extra round trips, and backend capacity is the concern, not only bandwidth.
- Middleboxes and vendor gear may lag browsers, so roll out in step with what your clients and appliances support.

## Topics

- Post-Quantum Cryptography
- TLS
- JWT and Session Design
- PKI
- Security Engineering
