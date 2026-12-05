# Post-Quantum Hardening Checklist: Isolate, Hybrid SSH Keys, Staged Updates

**Source:** [https://x.com/peter_szilagyi/status/2128282749194678638](https://x.com/peter_szilagyi/status/2128282749194678638)  
**Author:** @peter_szilagyi  
**Date:** 2026-12-02 (America/New_York)  
**Found in:** likes

## Original Text

> Advice for the normies among us:
>
> - Clean up your network. Unhost anything you don't need, isolate and hide everything you do. Individually, not big ACLs. If your router / switch / gateway cannot do it; I'm sorry, you may need to buy a new one. Run a blue teaming system that can double check your setup.
> - Generate and switch all pubkey logins to ssh-mldsa44-ed25519, consider old keys broken. This is especially important as broken ECC would allow arbitrary impersonations against you in ssh, git, etc leading to nasty software supply chain attacks.
> - Keep anything you have updated, but leave maybe a day in between updates appearing and installing it (just in case, unless urgent). Anything thats EOLed and roams (e.g. old phone), consider restricting to home / dev use. You don't want to carry it with you into untrusted networks.
>
> https://words.filippo.io/nsa-advisory/

## Thread Context

The post links Filippo Valsorda's [What to Make of the NSA Advisory](https://words.filippo.io/nsa-advisory/) (read for this note). It reads the December 2026 NSA advisory as saying 256-bit elliptic curves (P-256, X25519, Ed25519) are likely broken or weaker than thought, RSA and P-384 are only a stopgap, and ML-KEM and ML-DSA are what to move to. It says the disclosure came from AI companies and is probably a classical, not quantum, attack. By its name, the ssh-mldsa44-ed25519 key type in the post is a hybrid that pairs ML-DSA-44 with Ed25519.

The author posted no follow-ups. The conversation is very large and mostly jokes about the word "normies"; about 425 replies were read (the newest 400 plus a sample from the first hours), and no technical replies were found beyond those listed below. The rest of the thread was not read.

## Useful Replies

- @twinturbomonkey ([link](https://x.com/twinturbomonkey/status/2128444415610142965)): VyOS still does not accept mldsa44-ed25519 keys, so check that every SSH server and network appliance you log into supports the new key type before retiring old keys.
- @ME2_22 ([link](https://x.com/ME2_22/status/2128543694450053175)): raises the right follow-up checks: does per-host isolation survive IPv6 and mDNS reflection, does a hybrid SSH rollout actually revoke legacy key auth, and does active exploitation override the 24 hour update hold.
- @dave_not_here ([link](https://x.com/dave_not_here/status/2128465609608647146)): plain summary: remove old devices, update everything else, control router access, use separate IoT networks, and upgrade the router if needed.
- @martynpatrick ([link](https://x.com/martynpatrick/status/2128482425378386223)): point 2 only matters if you use SSH keys; for most people, update phone, laptop and router, replace routers without firmware updates, and keep unsupported phones off public Wi-Fi.
- @Axilx4 ([link](https://x.com/Axilx4/status/2128514122606338215)): for the "blue teaming system", suggests a SIEM such as Elastic Stack, endpoint monitoring such as Wazuh, and a firewall such as OPNsense or pfSense.

## Media

The post and the useful replies have no images.

## Extracted Tip / Why Useful

If the ECC concerns hold, SSH and git signing keys are a supply chain risk: a forged Ed25519 or ECDSA key could impersonate you to servers and repos. Generate hybrid post-quantum SSH keys (ssh-mldsa44-ed25519 per the post), add them everywhere, then remove the old keys from authorized_keys and forges so legacy auth is actually gone. Reduce what is reachable: unhost unused services and isolate each device or service on its own, rather than relying on a few broad ACLs, and verify with a monitoring or audit setup. Patch quickly but hold non-urgent updates for about a day, and keep end-of-life devices off untrusted networks.

**Caveats:**
- Support for the hybrid key type is uneven; one reply reports VyOS does not accept it yet. Keep a working login path while migrating.
- Isolation can leak through IPv6 or mDNS reflection; test it rather than assuming.
- The one day update delay should not apply to actively exploited vulnerabilities.
- How broken 256-bit curves are was not established publicly at the time; this follows the NSA advisory and Filippo's reading of it.

## Topics

- Post-Quantum Cryptography
- SSH Keys
- Supply Chain Security
- Network Segmentation
- Security Hardening
