# Open Questions

**Status:** 🚧 Live register, October 2026; S1, S2 and S3 rechecked 20 December 2026; S6 and S8 answered 27 December 2026. Questions the research could not settle, and what would settle each one. Questions about the fictional company are answered by assumption in later work and labelled synthetic.

## Standards and products to recheck

| # | Question | Why it matters | What settles it | Recheck |
|:---|:---|:---|:---|:---|
| S1 | **Answered 20 December 2026.** NIST IR 8547 is final (27 October 2026). The 2030 and 2035 dates stand, and the 2030 date is now wider: the draft deprecated 112-bit algorithms after 2030, the final version deprecates all quantum-vulnerable ones. | The NIST timeline can now be quoted as final | [CSRC page for IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) | If revised |
| S2 | Has the FAR proposed rule from EO 14412 been published, and how does it define "covered contractor"? | Turns guidance into a contract requirement for vendors to federal agencies by 2030-12-31 | Federal Register search. **20 December 2026: not published.** [FAR Case 2027-002](https://www.acq.osd.mil/dpap/dars/opencases/farcasenum/far.pdf) opened; a team was tasked on 16 December to draft the rule, report due 20 January 2027. "Covered contractor" is still undefined | After 2027-01-20, then monthly |
| S3 | When do draft-ietf-tls-mldsa and draft-ietf-tls-mlkem publish as RFCs? | Starts the clock on TLS authentication planning | RFC Editor queue. **20 December 2026: neither published**; both are in the queue, "Awaiting First editor" | Monthly; next about 2027-01-20 |
| S4 | When do Merkle Tree Certificates leave working-group draft, and do browsers put dates on their roadmap? | Public web authentication cannot move before this | IETF datatracker; Chromium roadmap page. **27 December 2026: in working-group last call** (version 09, 2 December) | Quarterly |
| S5 | Is Google Cloud KMS ML-KEM generally available or still Preview? | The release notes and a product blog disagree | Release notes entry for KEMs | At next check |
| S6 | **Answered 27 December 2026.** Envoy 1.40 shipped on 13 October 2026 with X25519MLKEM768 in the default curves, upstream and downstream. | Moves the mesh path from "build from main" to "upgrade" | [Envoy 1.40 release notes](https://github.com/envoyproxy/envoy/releases/tag/v1.40.0) | Closed |
| S7 | Which HSM lines have a CMVP certificate listing ML-KEM and ML-DSA? | Only one line is validated today; root keys live in HSMs | CMVP search, vendor by vendor | Quarterly |
| S8 | **Answered 27 December 2026.** An OpenSSL FIPS provider listing ML-KEM, ML-DSA and SLH-DSA was first validated on 13 November 2026. Still to confirm: which provider version it covers. | Many FIPS-scoped services run on it | [CMVP certificate 5586](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5586) and its security policy | Once, for the version |
| S9 | Are FN-DSA (FIPS 206) and HQC drafts published? | Smaller signatures; a backup KEM | CSRC FIPS list | Quarterly |
| S10 | What did the 2022 CNSA 2.0 per-category timeline say, and is it still current? | Some vendors still quote 2033 dates from it | The archived NSA advisory. **27 December 2026:** NSA's current FAQ (v2.2, October 2026) has no 2033 date; its dates are 2027, 2030 and 2031. What the 2022 timeline said is still unchecked | Once |
| S12 | Which cryptography is affected by the AI-found discoveries the US government reported on 2026-12-02, and does it include any of the replacement algorithms? | Decides whether the first cohort changes, and whether a replacement algorithm is itself at risk | A NIST, NSA or CISA advisory that names algorithms; the issuers' pages in [sources.md](sources.md) section 3. **27 December 2026: still open.** NSA's December advisory (PP-26-4956) lists algorithms to look for, but does not say which ones the discoveries affect | Weekly until named |
| S13 | Have the October rows (S1 to S10) changed? | Every status row was checked on 12 October 2026 and is due for its quarterly recheck | Each row's own source | By 2027-01-12 |
| S11 | What does OMB M-26-15 mean by "Symmetric-key-based protocols should also be avoided" (Appendix A)? | It contradicts the memo's own algorithm list and NSA's guidance | Quote it as written; watch for an errata or FAQ | When seen |

## Engineering questions a lab can answer

| # | Question | What settles it |
|:---|:---|:---|
| E1 | How much do larger handshakes raise latency and failure rates on real networks, mobile and middleboxes included? | A test plan run against isolated endpoints, with p50, p95 and p99 |
| E2 | Does a central mesh change cover service-to-service traffic for most workloads, and what does it miss (non-mesh, custom TLS, external calls)? | A three-hop lab path with negotiated-group logging on each hop |
| E3 | What breaks when a private CA issues ML-DSA certificates to internal relying parties? | A sandbox CA and a compatibility matrix by client library |
| E4 | How does a key ceremony change when the root is ML-DSA, including backup and recovery? | A rehearsal plan with synthetic keys and dual control |
| E5 | Can classical-only fallback be detected and reported without new tooling? | Telemetry design using the platforms' existing negotiated-group fields |

## Questions the company has to answer for itself

These cannot be researched. In this lab they get synthetic answers, clearly labelled.

| # | Question |
|:---|:---|
| C1 | Which data classes must stay confidential for 10 years or more? |
| C2 | How much of the estate is unassessed, and how many services have no owner? |
| C3 | Which HSMs, CAs, appliances and acquired products are in the fleet, at what versions? |
| C4 | Which customers pin certificates, run old clients, or bring their own keys? |
| C5 | Is the company a federal contractor, a FedRAMP provider, or a supplier to national security systems? Each changes the deadlines. |
| C6 | Which shared teams (PKI, HSM, mesh, SRE) are already at capacity? |
| C7 | What does doing nothing cost, in Finance's terms: exposure of long-lived data, contracts and regulated customers that will require the change, and the cost of migrating later under a deadline? |
| C8 | How long would it take today to replace an algorithm across the highest-risk systems and prove it worked? The headline question; estimated at day 30, measured at day 90 |
