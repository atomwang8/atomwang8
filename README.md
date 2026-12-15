# Hi, I'm Atom Wang (`atomwang8`)

Senior Java Backend Engineer focused on **Enterprise Security, Identity & Access Management (IAM), Privacy-Preserving Computation, and AI Engineering Governance** in regulated industries (insurance, banking, and healthcare).

This GitHub is a curated collection of **clean-room reference implementations** — runnable, test-verified, and free of proprietary dependencies. Each repository isolates one architectural problem and proves both the happy path and the security failure modes with automated tests.

---

## Enterprise Security & AI Governance Reference Series

```mermaid
flowchart LR
    A["1. Authentication<br/><b>saml-sso-reference</b><br/>SAML 2.0 + BFF + PKCE + XSW Tests"]
    B["2. Authorization<br/><b>rbac-authorization-reference</b><br/>Group Mapping + Contextual ABAC + Audit"]
    C["3. AI Tool Mediation<br/><b>rbac-aware-mcp-reference</b><br/>MCP Server + RBAC + PII Redaction + HITL + SMC"]
    D["4. Cryptographic Privacy<br/><b>hibe-smc-rbac-reference</b><br/>HIBE Key Tree + RBAC + SMC + Hash-Chain Audit"]
    E["5. SDLC Governance<br/><b>ai-agent-governance-kit</b><br/>Risk Tiers + Secret/PII Scan + PR Policy"]

    A -- "Verified identity & groups" --> B
    B -- "Contextual policy & SoD" --> C
    B -- "Hierarchical policy & privacy" --> D
    D -. "SMC + HIBE federated risk" .-> C
    E -. "Governs agent-assisted changes" .-> A
    E -. "Governs agent-assisted changes" .-> B
    E -. "Governs agent-assisted changes" .-> C
    E -. "Governs agent-assisted changes" .-> D
```

| # | Repository | Focus | Stack | Demo |
|---|---|---|---|---|
| 1 | [`saml-sso-reference`](https://github.com/atomwang8/saml-sso-reference) | Enterprise SAML 2.0 SSO with BFF token mediation, one-time handoff code + PKCE, hardened assertion validation, and XSW1–XSW6 E2E attack tests | Java 21, Spring Boot 3, Spring Security 6, Redis, Keycloak | [Walkthrough](https://github.com/atomwang8/saml-sso-reference/blob/main/docs/demo.md) |
| 2 | [`rbac-authorization-reference`](https://github.com/atomwang8/rbac-authorization-reference) | Post-login authorization: IdP group mapping, permission-based `@PreAuthorize`, branch/ownership/threshold scoping, separation of duties, and decision audit | Java 21, Spring Boot 4, Spring Security, Vue 3, Vite | [Walkthrough + Screenshots](https://github.com/atomwang8/rbac-authorization-reference/blob/main/docs/demo.md) |
| 3 | [`rbac-aware-mcp-reference`](https://github.com/atomwang8/rbac-aware-mcp-reference) | Policy-enforced Model Context Protocol (MCP) server: caller-scoped tool discovery, PII redaction, Tier-3 HITL approval, SMC/HIBE federated risk, and SHA-256 audit chain | Java 21, Spring Boot 3, MCP (JSON-RPC 2.0), Docker | [Walkthrough](https://github.com/atomwang8/rbac-aware-mcp-reference/blob/main/docs/demo.md) |
| 4 | [`hibe-smc-rbac-reference`](https://github.com/atomwang8/hibe-smc-rbac-reference) | Privacy-preserving multi-party computation combining HIBE-inspired hierarchical key delegation, RBAC, additive secret sharing (SMC), and tamper-evident audit trails | Java 21, Spring Boot 3, Crypto (`BigInteger` / AES-GCM), Docker | [Walkthrough](https://github.com/atomwang8/hibe-smc-rbac-reference/blob/main/docs/demo.md) |
| 5 | [`ai-agent-governance-kit`](https://github.com/atomwang8/ai-agent-governance-kit) | Machine-checkable governance for AI coding agents in regulated teams: 4 risk tiers, secret & Taiwan-ID/Luhn PII scanner, `AGENTS.md`, and CI enforcement | Python (stdlib-only), JSON Policy, GitHub Actions | [Walkthrough](https://github.com/atomwang8/ai-agent-governance-kit/blob/main/docs/demo.md) |

---

## Engineering Principles

- **Clean-room & runnable.** Every repo runs locally via Docker Compose or a single command with synthetic data and self-contained fixtures.
- **Proof over prose.** Security controls are backed by executable tests (XML Signature Wrapping attacks, authorization matrices, PII redaction, SMC share reconstruction, and hash-chain tamper checks).
- **Proportional controls.** Governance and authorization scale with risk tier—fast for low-risk reads, strict with maker-checker / human-in-the-loop gates for critical actions.
- **Bilingual documentation.** Most projects include both English and Traditional Chinese (`README.zh-TW.md`) guides.
