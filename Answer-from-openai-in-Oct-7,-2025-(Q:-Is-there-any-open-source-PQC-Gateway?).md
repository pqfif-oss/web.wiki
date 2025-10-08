Yes — there are a number of open-source projects and tools around Post-Quantum Cryptography (PQC), some of which are gateway-like or provide protocol integrations. It depends on what you mean by “gateway” (e.g. TLS/SSL gateway, VPN gateway, API gateway, etc.). Here are some relevant ones, and some gaps to watch out for.

---

## What is out there

Here are some open-source PQC or quantum-safe cryptography tools/projects:

| Project                                   | What it does                                                                                                                                                                                                                   | Relevant for “gateway” type uses?                                                                                       |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| **Open Quantum Safe (OQS)**               | An open source project (part of the Linux Foundation’s PQC Alliance) that provides a library (liboqs) of quantum-resistant algorithms, plus prototype integrations into OpenSSL etc. ([[Post-Quantum Cryptography Alliance](https://pqca.org/projects/open-quantum-safe/?utm_source=chatgpt.com)][1]) | Yes — since OpenSSL with OQS can be used in TLS gateways / load balancers etc to provide PQC or hybrid PQC + classical. |
| **Rosenpass**                             | Adds post-quantum key-exchange using Kyber / Classic McEliece on top of WireGuard. ([[Rosenpass](https://rosenpass.eu/?utm_source=chatgpt.com)][2])                                                                                                                            | Yes — kind of a gateway/VPN use case, integrating PQC into secure tunnel setup.                                         |
| **libpki-pqc**                            | A tool / repo for building LibPKI + OpenSSL with OQS support (post-quantum / composite crypto). ([[GitHub](https://github.com/opencrypto/libpki-pqc?utm_source=chatgpt.com)][3])                                                                                                                  | Useful infrastructure for gateways/certificates.                                                                        |
| **ZoTrus HTTPS Automation Gateway**       | They have a “HTTPS PQC-algorithm gateway” that supports hybrid PQC + classical certs, automatic deployment etc. ([[zotrus.com](https://zotrus.com/en/pqc/?utm_source=chatgpt.com)][4])                                                                                              | This is very close to what one might call a “PQC gateway” — for HTTPS / SSL / TLS.                                      |
| **Microsoft PQCrypto-VPN** (experimental) | A fork of OpenVPN that integrates PQC algorithms to test performance, etc. ([[GitHub](https://github.com/microsoft/PQCrypto-VPN?utm_source=chatgpt.com)][5])                                                                                                                                       | Yes — if you consider VPN services as “gateway”-type network transit.                                                   |

---

## Gaps / What seems missing

* Many of the PQC tools are still in *prototype*, experimental, or research stages. They may not yet have hardened production-grade gateway offerings.
* Performance / compatibility / interoperability issues are common when adopting PQC.
* Standardization is still catching up: PQC algorithms have been standardized (or near standardized by NIST) but full ecosystem (client + server + device support) is uneven.
* For specific gateway types (like API gateways, reverse proxy gateways, edge proxies, etc.) there are fewer ready-made open source “drop in” solutions that provide PQC hybrid TLS etc.

---

## Conclusion & Suggestion

Yes — there *are* some open source PQC gateway-like options (e.g. TLS gateways, VPNs, HTTPS automation gateways). But depending on your use case (what kind of traffic, what protocols, performance constraints, backwards compatibility), you may need to assemble pieces (e.g. use OpenSSL+liboqs in your TLS server, or integrate Rosenpass for VPNs) or adapt existing gateway/proxy code to support PQC.

If you tell me more about what kind of gateway you want (protocol, scope, performance, in-cloud vs edge, etc.), I can try to find specific projects that match your needs more exactly.

[1]: https://pqca.org/projects/open-quantum-safe/?utm_source=chatgpt.com "Open Quantum Safe – Post-Quantum Cryptography Alliance"
[2]: https://rosenpass.eu/?utm_source=chatgpt.com "Rosenpass"
[3]: https://github.com/opencrypto/libpki-pqc?utm_source=chatgpt.com "GitHub - opencrypto/libpki-pqc: LibPKI repository with support for Post-Quantum and Composite Crypto"
[4]: https://zotrus.com/en/pqc/?utm_source=chatgpt.com "Embracing the Post-Quantum Cryptography (PQC) Revolution - ZoTrus"
[5]: https://github.com/microsoft/PQCrypto-VPN?utm_source=chatgpt.com "GitHub - microsoft/PQCrypto-VPN: Post-quantum Cryptography VPN"