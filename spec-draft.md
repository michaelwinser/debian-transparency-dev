# Transparency Logs for Reproducible Builds in Debian

**A Specification and Implementation Proposal**

- **Authors:** Jochen Sprickerhof (jochen@sprickerhof.de), Holger Levsen (holger@layer-acht.org)
- **Organization:** reproducible-builds.org
- **Budget:** $12,000 USD
- **Date:** March 2026
- **Status:** DRAFT — for community review

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement & Goals](#2-problem-statement--goals)
3. [Background & Context](#3-background--context)
4. [Evaluation of Transparency Log Systems](#4-evaluation-of-transparency-log-systems)
5. [Proposed Architecture](#5-proposed-architecture)
6. [Integration with Debian's apt](#6-integration-with-debians-apt)
7. [Community Evaluation Plan](#7-community-evaluation-plan)
8. [Implementation Proposal & Milestones](#8-implementation-proposal--milestones)
9. [Open Questions](#9-open-questions)
10. [References](#10-references)

---

## 1. Executive Summary

Debian's reproducible builds effort has reached a critical milestone: over 93% of packages in unstable build reproducibly, and reproduce.debian.net continuously verifies official binaries against independent rebuilds. However, there is currently no tamper-proof, publicly verifiable mechanism to make rebuilder results transparent and actionable for end users.

This proposal defines requirements, evaluates transparency log technologies (sigsum, Sigstore/Rekor, Trillian Tessera, and approaches used in other communities), and outlines how to integrate transparency logs into Debian's package verification pipeline. The goal is a concrete implementation proposal that enables apt to verify that packages have been independently reproduced before installation, using cryptographic transparency to detect compromise or tampering.

---

## 2. Problem Statement & Goals

### 2.1 Why Are We Doing This?

Reproducible builds solve the problem of *verifiability*: given the same source, any builder should produce bit-for-bit identical binaries. Debian has made significant progress here. But verifiability without *transparency* leaves critical gaps:

1. **Rebuilder results are not tamper-proof.** Results from reproduce.debian.net and other rebuilders are currently published on web pages and in databases. A compromised rebuilder, or a compromised server hosting results, could silently alter attestations without detection.

2. **No split-view detection.** A compromised archive mirror could serve different packages to different users. Without a transparency log, there is no mechanism for users to verify they received the same binaries as everyone else.

3. **No integration into the user's trust path.** Even when rebuilders confirm a package is reproducible, apt does not check this. Users must trust the archive signing key as a single point of authority. A compromise of the archive infrastructure can override all reproducibility guarantees.

4. **Rebuilder attestations lack a standard verifiable format.** Different rebuilders produce results in different formats. There is no agreed-upon cryptographic attestation format that can be logged, distributed, and verified offline.

### 2.2 Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| R1 | Rebuilder attestations MUST be recorded in an append-only, tamper-evident transparency log | Must |
| R2 | Logged attestations MUST be publicly auditable by any party | Must |
| R3 | End users MUST be able to verify inclusion proofs offline (after initial fetch) | Must |
| R4 | The system MUST support multiple independent rebuilders submitting attestations | Must |
| R5 | The system MUST detect split views (different data served to different users) | Must |
| R6 | Integration with apt SHOULD be feasible without requiring changes to dpkg | Should |
| R7 | The log infrastructure SHOULD be operable by the Debian community (not dependent on a single vendor) | Should |
| R8 | The system SHOULD be compatible with existing .buildinfo files | Should |
| R9 | The system SHOULD support policy-based verification (e.g., "N of M rebuilders agree") | Should |
| R10 | The log format SHOULD be minimalist and long-term stable | Should |
| R11 | The system MAY integrate with existing Debian infrastructure (dak, wanna-build) | May |

### 2.3 Goals

1. **Define** a standard attestation format for rebuilder results, suitable for logging.
2. **Select** a transparency log technology appropriate for Debian's needs.
3. **Prototype** a pipeline: rebuilder → log submission → proof distribution → apt verification.
4. **Propose** an integration path into Debian's apt that is realistic and incremental.
5. **Gather feedback** from the reproducible-builds and transparency.dev communities before implementation.

### 2.4 Non-Goals

- Replacing Debian's existing GPG-based archive signing (this is complementary).
- Achieving 100% reproducibility of all packages (that is ongoing, separate work).
- Building a general-purpose transparency log service for arbitrary data.

---

## 3. Background & Context

### 3.1 Current State of Reproducible Builds in Debian

- **~93% of packages** in Debian unstable/sid build reproducibly on amd64 and arm64.
- **reproduce.debian.net** continuously rebuilds packages as distributed by ftp.debian.org across six architectures (amd64, arm64, armhf, i386, ppc64el, riscv64).
- **.buildinfo files** (generated by `dpkg-genbuildinfo`) record exact build inputs: toolchain versions, dependency versions, build flags, and architecture. These are the foundation for reproducibility verification.
- **buildinfo.debian.net** is a proof-of-concept server for collecting and distributing .buildinfo files.
- **debrebuild** generates instructions for reproducing Debian binaries from .buildinfo files.

### 3.2 Current apt Verification Model

Debian's apt uses a three-level hash chain:

```
GPG signature → Release/InRelease → Packages index → individual .deb hashes
```

This provides integrity and authenticity anchored to the archive signing key. However:

- It is a **single point of trust**: compromise of the archive signing key (or the infrastructure that produces signed Release files) defeats all verification.
- There is **no transparency**: users cannot detect if they are being served a different Release file than other users.
- There is **no rebuilder verification**: apt does not check whether independent rebuilders have confirmed the binary matches the source.

### 3.3 Existing Work

- **apt-transport-in-toto**: An apt transport method (available since Debian bullseye) that fetches and verifies signed build attestations from rebuilders. Demonstrates the feasibility of apt-level verification but does not use transparency logs.
- **rbtlog**: A transparency log framework specifically for reproducible build attestations (initially targeting Android APKs), developed within the reproducible builds community.
- **in-toto**: A framework (NYU Secure Systems Lab) for recording and verifying software supply chain steps. Defines attestation formats and verification policies.

---

## 4. Evaluation of Transparency Log Systems

### 4.1 Sigsum

**Overview:** Sigsum (Signed Checksums) is a minimalistic transparency log designed for key-usage transparency. It logs signed SHA256 checksums using Ed25519 signatures.

**Architecture:**
- Log server accepts signed checksums (4 fields per leaf: shard_hint, checksum, signature, key_hash)
- Witnesses independently verify append-only property and cosign tree heads
- Anti-spam via DNS TXT record proof of key ownership
- 5-minute merge intervals; witnesses poll at least once per minute
- Offline verification: signature + inclusion proof + cosigned tree head

**Strengths for Debian's use case:**
- Minimalist design reduces attack surface and implementation complexity
- Witness-based split-view detection is built into the protocol
- Already being packaged for Debian (ITP filed for `log-go`)
- Compatible with transparency.dev witness ecosystem (Omniwitness)
- Ed25519-only simplifies implementation and avoids cryptographic agility pitfalls
- Shard intervals prevent indefinite log growth
- Low operational complexity

**Weaknesses:**
- Stores only checksums, not rich metadata — attestation details must be distributed out-of-band
- Relatively small deployment base compared to Sigstore
- DNS-based anti-spam requires rebuilders to control a domain

**Fit assessment:** Strong fit for logging rebuilder attestations. The minimalism aligns well with Debian's preference for simplicity and long-term stability. The checksum-only design means the log remains small and fast, with attestation details distributed via existing Debian infrastructure.

### 4.2 Sigstore (Rekor)

**Overview:** Sigstore provides keyless signing and transparency logging, built around three components: Fulcio (ephemeral certificates via OIDC), Rekor (transparency log), and Cosign (signing/verification CLI).

**Architecture:**
- Rekor v2 uses tile-based logs (Trillian Tessera backend)
- Fulcio issues short-lived certificates bound to OIDC identities
- Supports multiple artifact types and rich metadata in log entries
- Keyless model: no long-lived signing keys to manage

**Strengths:**
- Large and growing ecosystem (PyPI, npm, CPython, Kubernetes, Homebrew)
- Rich tooling and client libraries
- Rekor v2's tile-based design is modern and efficient
- Keyless signing simplifies key management

**Weaknesses for Debian's use case:**
- OIDC-based identity model does not map well to Debian's existing GPG web of trust
- Significantly more complex than what is needed for logging rebuilder attestations
- Dependency on external identity providers (Google, GitHub) conflicts with Debian's self-sovereignty principles
- Fulcio's short-lived certificates add operational complexity without clear benefit for long-lived distribution packages
- Heavier infrastructure requirements

**Fit assessment:** Rekor v2 as a standalone transparency log is technically capable, but the full Sigstore stack introduces unnecessary complexity. The keyless/OIDC model is a poor fit for Debian's trust model where builders have long-lived GPG keys and established identities within the project.

### 4.3 Trillian Tessera

**Overview:** Next-generation Go library for building tile-based transparency logs. Successor to Trillian (which powers Certificate Transparency and Go's checksum database).

**Architecture:**
- Library, not a service — operators build their own log personality on top
- Supports GCP, AWS, MySQL, and POSIX filesystem backends
- Implements C2SP tlog-tiles specification
- Compatible with the transparency.dev witness ecosystem

**Strengths:**
- Maximum flexibility: Debian could define its own log personality tailored to rebuilder attestations
- Production-proven lineage (Trillian powers billions of CT entries)
- Multiple storage backends, including simple filesystem (good for Debian infrastructure)
- Tile-based design is efficient and mirrors Go's checksum database approach

**Weaknesses:**
- Library approach requires more development effort (must build the service layer)
- Need to define a custom log personality (attestation format, submission API, verification logic)

**Fit assessment:** Good option if Debian wants maximum control over the log design. The development overhead is justified if the community wants to define a Debian-specific attestation log that can evolve with Debian's needs. The POSIX filesystem backend means it could run on existing Debian infrastructure without cloud dependencies.

### 4.4 Go Module Transparency (sum.golang.org)

**Relevance as a model:** The Go checksum database is the most mature non-CT transparency deployment. Every public Go module version's checksums are logged, and the `go` command verifies inclusion proofs before accepting modules. This model — where the package manager itself enforces transparency — is directly analogous to what we want for apt.

**Key design decisions applicable to Debian:**
- Tile-based log (efficient distribution via static files / CDN)
- Client-side proof verification (the `go` command verifies, not a server)
- Fail-open initially, fail-closed once established (GONOSUMCHECK for opt-out during transition)

### 4.5 Comparison Summary

| Criterion | Sigsum | Sigstore/Rekor | Tessera | Go sumdb |
|-----------|--------|----------------|---------|----------|
| Complexity | Low | High | Medium | Medium |
| Operational burden | Low | High | Medium | Medium |
| Debian self-sovereignty | High | Low (OIDC deps) | High | High |
| Split-view detection | Built-in (witnesses) | Rekor v2 (witnesses) | Via witnesses | Via auditors |
| Ecosystem/tooling | Growing | Mature | Growing | Go-specific |
| Fit for rebuilder attestations | Strong | Moderate | Strong | Model only |
| Being packaged for Debian | Yes | Partial | No | N/A |
| Rich metadata in log | No (by design) | Yes | Customizable | No |

### 4.6 Recommendation

We recommend evaluating **sigsum** as the primary candidate, with **Trillian Tessera** as the alternative if richer in-log metadata proves necessary. The rationale:

1. Sigsum's minimalism matches the requirement: we need to log cryptographic attestations (signed checksums of build outputs), not rich metadata. Attestation details (.buildinfo files) are already distributed via Debian infrastructure.
2. Sigsum's witness protocol provides split-view detection without additional infrastructure.
3. Sigsum is being packaged for Debian, aligning with the goal of Debian self-sufficiency.
4. The sigsum team has expressed interest in the reproducible builds use case.

Sigstore/Rekor is not recommended as the primary option due to its OIDC dependency and higher complexity, but its ecosystem learnings (especially around attestation formats and verification policies) should inform the design.

---

## 5. Proposed Architecture

### 5.1 Overview

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Rebuilder 1 │     │  Rebuilder 2 │     │  Rebuilder N │
│  (reproduce  │     │  (independent│     │  (community  │
│   .debian    │     │   rebuilder) │     │   rebuilder) │
│   .net)      │     │              │     │              │
└──────┬───────┘     └──────┬───────┘     └──────┬───────┘
       │                    │                    │
       │ signed attestation │                    │
       ▼                    ▼                    ▼
┌──────────────────────────────────────────────────────┐
│                  Transparency Log                     │
│            (sigsum or Tessera-based)                  │
│                                                       │
│  ┌─────────────────────────────────────────────────┐ │
│  │  Leaf: hash(attestation) + rebuilder_signature  │ │
│  └─────────────────────────────────────────────────┘ │
│                                                       │
│  Witnessed by: witness_1, witness_2, ..., witness_k  │
└──────────────────────────┬───────────────────────────┘
                           │
              inclusion proofs + cosigned tree heads
                           │
                           ▼
┌──────────────────────────────────────────────────────┐
│              Proof Distribution Layer                 │
│                                                       │
│  Option A: Alongside .buildinfo files on             │
│            buildinfo.debian.net                        │
│  Option B: As part of Release/InRelease metadata     │
│  Option C: Dedicated proof server (mirrors friendly) │
└──────────────────────────┬───────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────┐
│                    apt client                         │
│                                                       │
│  1. Fetch package as usual                           │
│  2. Fetch attestation proofs for package             │
│  3. Verify: inclusion proof, witness cosignatures,   │
│     rebuilder signatures, policy (N-of-M)            │
│  4. Install (or warn/refuse based on policy)         │
└──────────────────────────────────────────────────────┘
```

### 5.2 Attestation Format

A rebuilder attestation binds a source package to a binary output:

```
attestation = {
  source_package: "package_name",
  source_version: "1.2.3-4",
  architecture: "amd64",
  binary_hashes: {
    "package_1.2.3-4_amd64.deb": "sha256:abcdef...",
    "package-dev_1.2.3-4_amd64.deb": "sha256:123456..."
  },
  buildinfo_hash: "sha256:fedcba...",
  rebuilder_id: "reproduce.debian.net",
  result: "reproducible",       // reproducible | unreproducible | ftbfs
  timestamp: "2026-03-30T12:00:00Z"
}
```

For sigsum, the log entry would be:
- **checksum:** SHA256 of the canonical serialization of the attestation
- **signature:** Ed25519 signature by the rebuilder over the checksum
- **key_hash:** SHA256 of the rebuilder's Ed25519 public key

The full attestation document would be distributed out-of-band (e.g., via buildinfo.debian.net or a dedicated attestation server).

### 5.3 Rebuilder Workflow

1. Rebuilder fetches source package and .buildinfo from the archive.
2. Rebuilder performs the build in a controlled environment.
3. Rebuilder compares output hashes against the official binary hashes.
4. Rebuilder creates an attestation document (as above).
5. Rebuilder signs the attestation checksum and submits to the transparency log.
6. Rebuilder receives inclusion proof and cosigned tree head from the log.
7. Rebuilder publishes: attestation document + inclusion proof.

### 5.4 Witness Infrastructure

Witnesses are independent parties that verify the log's append-only property. For Debian's deployment:

- Debian should operate at least one witness.
- reproducible-builds.org should operate at least one witness.
- Additional witnesses should be operated by independent organizations (universities, other Linux distributions, civil society organizations).
- A policy of requiring cosignatures from at least 2 of N witnesses provides distributed trust.

### 5.5 Monitoring

A **log monitor** (e.g., `sigsum-monitor`) continuously watches the log for:

- Unexpected key usage (a rebuilder key used in an unauthorized context)
- Attestations that contradict other attestations (one rebuilder says reproducible, log shows an inconsistent entry under the same key)
- Anomalous patterns (sudden burst of attestations, attestations for packages that were not recently uploaded)

Monitoring is separate from verification and serves as an early warning system.

---

## 6. Integration with Debian's apt

### 6.1 Integration Options

#### Option A: apt hook (minimal integration)

An apt hook or post-download script that fetches and verifies attestation proofs after apt downloads packages but before installation. This requires no changes to apt itself.

- **Pros:** Can be shipped as a standalone package; immediate deployability.
- **Cons:** Not enforced by default; users must opt in; can be bypassed.

#### Option B: apt transport method (moderate integration)

Similar to `apt-transport-in-toto`, a custom apt transport that wraps HTTP(S) fetches with transparency verification. Configured in `sources.list`.

- **Pros:** Integrates into apt's existing transport architecture; per-repository configuration.
- **Cons:** Still opt-in per repository; transport methods are not the most natural fit for post-download verification.

#### Option C: Native apt integration (deep integration)

Modify apt to natively support transparency log verification as part of its existing verification pipeline (alongside GPG signature checks). This would add a new verification stage between "verify Release signature" and "install packages."

- **Pros:** Enforced by default; consistent UX; strongest security guarantees.
- **Cons:** Requires changes to apt; longer development and review cycle; needs buy-in from apt maintainers.

### 6.2 Recommended Approach: Incremental

1. **Phase 1:** Ship an apt hook package (`apt-transparency-verify` or similar) that performs attestation verification and reports results. Default mode: warn-only (log to syslog, print warnings). This allows testing without breaking installations.

2. **Phase 2:** Develop an apt transport method or acquire method extension that integrates attestation verification into the apt pipeline. Default mode: warn, with opt-in enforcement.

3. **Phase 3:** Propose native apt integration based on Phase 1-2 experience. Target: enforced by default in a future Debian release, with policy knobs (minimum number of agreeing rebuilders, trusted rebuilder keys, etc.).

### 6.3 Verification Policy

apt (or its hook/transport) should support configurable policies:

```
# /etc/apt/transparency.conf (example)

# Minimum number of rebuilders that must attest reproducibility
min-rebuilders = 2

# Trusted rebuilder keys (Ed25519 public keys or key hashes)
trusted-rebuilder = reproduce.debian.net  sha256:aabbcc...
trusted-rebuilder = rebuilder.example.org sha256:ddeeff...

# Action on verification failure
on-failure = warn    # warn | refuse | prompt

# Minimum number of witness cosignatures
min-witnesses = 2
```

### 6.4 Graceful Degradation

Not all packages will have transparency attestations initially. The system must handle:

- Packages with no attestations (e.g., packages not yet rebuilt, new uploads): proceed with existing GPG verification only.
- Packages that are known to not be reproducible: skip reproducibility check but still verify log inclusion of the "unreproducible" attestation.
- Transitional period: warn-only mode by default until attestation coverage is sufficient.

---

## 7. Community Evaluation Plan

This specification will be evaluated in cooperation with the wider reproducible-builds and transparency.dev communities before implementation begins.

### 7.1 Feedback Process

1. **Publish draft** on the reproducible-builds mailing list (rb-general@lists.reproducible-builds.org) and transparency.dev channels.
2. **Present** at a Reproducible Builds IRC/Matrix meeting and at relevant events (Debian MiniConf, FOSDEM Reproducible Builds devroom if timing allows).
3. **Collect structured feedback** over a 4-week review period, focusing on:
   - Is the transparency log technology choice appropriate?
   - Is the attestation format sufficient and compatible with existing tools?
   - Is the apt integration approach realistic?
   - Are there security considerations we have missed?
4. **Iterate** on the specification based on feedback.
5. **Seek endorsement** from the Debian Security Team and apt maintainers for the integration approach.

### 7.2 Key Stakeholders to Engage

- **Sigsum developers** (Rasmus Dahlberg et al.) — log technology alignment
- **transparency.dev / Google TrustFabric team** — witness ecosystem compatibility
- **Debian apt maintainers** — feasibility of apt integration
- **Debian Security Team** — security model review
- **Debian FTP Masters / dak maintainers** — archive-side integration
- **Existing rebuilder operators** — attestation format and workflow fit
- **in-toto project** — compatibility with in-toto attestation framework
- **Other distribution reproducible builds teams** (Arch, Alpine, Fedora) — cross-distribution applicability

---

## 8. Implementation Proposal & Milestones

### 8.1 Work Split

| Area | Lead | Collaborator |
|------|------|--------------|
| Transparency log evaluation & selection | Jochen Sprickerhof | Holger Levsen |
| Attestation format design | Jochen Sprickerhof | Holger Levsen |
| Rebuilder integration & testing | Holger Levsen | Jochen Sprickerhof |
| apt integration prototype | Jochen Sprickerhof | Holger Levsen |
| Community coordination & feedback | Holger Levsen | Jochen Sprickerhof |

### 8.2 Milestones

#### Milestone 1: Requirements & Specification (Months 1-2)

**Deliverables:**
- Finalized requirements document (this document, after community review)
- Detailed evaluation report on sigsum, Sigstore/Rekor, and Tessera with hands-on testing
- Selected transparency log technology with documented rationale

**Budget:** $2,400

**Activities:**
- Deploy test instances of sigsum and (optionally) a Tessera-based log
- Test submission and verification workflows with sample attestations
- Engage with sigsum developers and transparency.dev community
- Publish evaluation findings to reproducible-builds mailing list

#### Milestone 2: Attestation Format & Rebuilder Integration (Months 3-4)

**Deliverables:**
- Specified attestation format (canonical serialization, signing scheme)
- Prototype integration with reproduce.debian.net (at minimum one rebuilder submitting attestations to a test log)
- Monitor deployment watching the test log

**Budget:** $3,000

**Activities:**
- Define attestation format in collaboration with in-toto project and rebuilder operators
- Implement attestation creation in rebuilderd or as a wrapper
- Implement log submission tooling (leveraging `sigsum-submit` or equivalent)
- Deploy a test log instance and at least 2 test witnesses
- Implement and deploy a log monitor

#### Milestone 3: apt Integration Prototype (Months 5-7)

**Deliverables:**
- Working apt hook package (`apt-transparency-verify`) that verifies attestation proofs
- Proof distribution mechanism (server or static files)
- Documentation for users and rebuilder operators
- Testing on Debian trixie/sid

**Budget:** $4,200

**Activities:**
- Implement proof fetching and offline verification in the apt hook
- Implement policy engine (N-of-M rebuilders, trusted keys, warn/refuse modes)
- Set up proof distribution alongside buildinfo.debian.net or as a standalone service
- Package for Debian and test with real-world package installations
- Coordinate with apt maintainers on longer-term native integration path

#### Milestone 4: Community Review & Proposal (Month 8)

**Deliverables:**
- Complete implementation proposal for production deployment
- Presentation at a Reproducible Builds event or Debian event
- Roadmap for native apt integration and production log operation
- Final report

**Budget:** $2,400

**Activities:**
- Present prototype and findings to reproducible-builds and Debian communities
- Collect and incorporate final round of feedback
- Write implementation proposal for production deployment with timeline
- Identify operational requirements (who runs the log, witnesses, proof distribution)
- Propose governance for trusted rebuilder key management

### 8.3 Budget Summary

| Milestone | Description | Budget |
|-----------|-------------|--------|
| M1 | Requirements & Specification | $2,400 |
| M2 | Attestation Format & Rebuilder Integration | $3,000 |
| M3 | apt Integration Prototype | $4,200 |
| M4 | Community Review & Proposal | $2,400 |
| **Total** | | **$12,000** |

### 8.4 Timeline

```
Month 1-2:  M1 — Requirements, evaluation, technology selection
Month 3-4:  M2 — Attestation format, rebuilder integration prototype
Month 5-7:  M3 — apt hook prototype, proof distribution, testing
Month 8:    M4 — Community review, final proposal, presentation
```

---

## 9. Open Questions

1. **Attestation granularity:** Should attestations be per source package (covering all binary outputs) or per individual .deb? Per-source is simpler but per-binary allows finer-grained policy.

2. **Key management for rebuilders:** How should rebuilder Ed25519 keys be distributed and trusted? Options include: Debian keyring package, DNS (DNSSEC-signed), or a separate transparency log for key registration.

3. **Log operation:** Who operates the production transparency log? Debian? reproducible-builds.org? A consortium? What are the availability and funding requirements?

4. **Witness recruitment:** How many independent witnesses are needed for meaningful security? Who should operate them?

5. **Interaction with Debian Secure APT (2.0):** Are there planned changes to apt's verification model that this work should align with?

6. **Cross-distribution compatibility:** Should the attestation format and log protocol be designed for use by other distributions (Arch, Fedora, Alpine), or should Debian-specific needs take priority?

7. **Archive-side integration:** Should the Debian archive (dak) produce its own attestations (e.g., "this binary was uploaded by DD X at time T"), and should those also be logged?

8. **Buildinfo file availability:** The current buildinfo infrastructure is a proof-of-concept. Does this proposal depend on a production-quality buildinfo distribution system, and if so, how does that interact with the transparency log?

9. **Handling of non-reproducible packages:** For the ~7% of packages that do not build reproducibly, what should the attestation say? "Unreproducible" is useful information that should also be transparent.

10. **Performance impact on apt:** How much latency does attestation verification add to `apt install`? Can proofs be bundled with repository metadata to minimize additional network requests?

---

## 10. References

- [Reproducible Builds](https://reproducible-builds.org/) — project homepage
- [reproduce.debian.net](https://reproduce.debian.net/) — Debian rebuilder instance
- [Sigsum](https://www.sigsum.org/) — minimalist transparency log
- [Sigstore](https://www.sigstore.dev/) — keyless signing and transparency
- [transparency.dev](https://transparency.dev/) — transparency log ecosystem
- [Trillian Tessera](https://github.com/transparency-dev/trillian-tessera) — tile-based transparency log library
- [Go Checksum Database](https://sum.golang.org/) — Go module transparency
- [in-toto](https://in-toto.io/) — software supply chain attestation framework
- [apt-transport-in-toto](https://packages.debian.org/bullseye/apt-transport-in-toto) — apt transport for in-toto verification
- [C2SP tlog-tiles](https://c2sp.org/tlog-tiles) — tile-based transparency log specification
- [Sigsum design document](https://www.sigsum.org/specs/) — sigsum protocol specification
- [rbtlog](https://github.com/nickcash/rbtlog) — transparency log for reproducible builds
- [diffoscope](https://diffoscope.org/) — in-depth comparison of files and archives
- [rebuilderd](https://github.com/kpcyrd/rebuilderd) — independent package verification
- Nowhere to Hide: Using Transparency Logs to Secure Your Supply Chain (ACM SCORED 2024)
