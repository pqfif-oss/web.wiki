While a complete, dedicated "PQC Gateway" as a single, fully-packaged open-source product might not be widely known or established yet, the **core open-source components** and **integration projects** necessary to *build* a PQC-ready gateway are available and actively being developed.

The term "PQC Gateway" typically refers to a component (like a load balancer, reverse proxy, or VPN server) that terminates TLS/SSL and other cryptographic protocols and is configured to use Post-Quantum Cryptography (PQC) algorithms.

Here are the key open-source projects that enable the creation of a PQC gateway:

### 1. Open Quantum Safe (OQS) Project

The **Open Quantum Safe (OQS)** project is the most prominent open-source effort driving the transition to quantum-resistant cryptography. It provides the essential building blocks:

* **liboqs:** This is an **open-source C library** that implements various quantum-resistant cryptographic algorithms, including the NIST-standardized algorithms like **ML-KEM (Kyber)** and **ML-DSA (Dilithium)**.
* **Prototype Integrations:** OQS develops and maintains **prototype integrations** of `liboqs` into widely used protocols and applications, making it possible to create a PQC-enabled "gateway."
    * **OQS Provider for OpenSSL 3.x:** This is perhaps the most relevant component for building a PQC Gateway. It allows the OpenSSL library (which powers popular web servers and proxies like **NGINX** and **Apache** for TLS termination) to be used with PQC algorithms. Once integrated, a server using OpenSSL with the OQS provider can perform a quantum-safe TLS handshake, effectively acting as a PQC-capable gateway for web traffic.
    * **OQS-OpenSSH:** A snapshot integration for securing SSH connections.

### 2. PQC Support in Major Open-Source Cryptographic Libraries

Many critical open-source cryptographic libraries are actively integrating or have plans to integrate the final NIST PQC algorithms directly into their mainline releases. These libraries form the foundation of any application or gateway.

* **OpenSSL:** The OpenSSL project is incorporating the NIST PQC standard algorithms (ML-KEM, ML-DSA, SLH-DSA) natively. As PQC support becomes fully incorporated into mainline OpenSSL, any application or gateway built on it will naturally become PQC-capable.
* **BoringSSL** (Google's fork of OpenSSL, used in Chrome and Google services) has also implemented PQC standards like ML-KEM.

### How to Achieve an Open-Source PQC Gateway

Instead of a single, named "PQC Gateway" product, an open-source solution typically involves a **hybrid approach** by leveraging the projects above:

1.  **Select a Standard Gateway Software:** Choose an open-source gateway or reverse proxy like **NGINX**, **Apache HTTP Server**, or a **VPN solution** (like OpenVPN or strongSwan).
2.  **Integrate PQC Cryptography:** Compile or configure the chosen gateway software to use an underlying cryptographic library that supports PQC:
    * Currently, the most direct open-source path is using **OpenSSL 3.x with the OQS Provider** to enable hybrid (classic + quantum-safe) TLS key exchange (e.g., using **X25519 + Kyber**).
3.  **Deployment and Testing:** Deploy and test the PQC-enabled gateway to ensure compatibility, performance, and correct implementation of the new protocols (like post-quantum key exchange in TLS 1.3).

In summary, **yes, you can build an open-source PQC Gateway** today, primarily by using the **Open Quantum Safe (OQS) project** to integrate PQC algorithms into established open-source TLS/VPN infrastructure like OpenSSL.