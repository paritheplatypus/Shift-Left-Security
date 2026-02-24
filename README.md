# Shift-Left-Security

# Module Outline: Shift-Left Security for the Software Supply Chain

---

## Module Overview

**Target audience:** Upper-division undergrad or grad students in a cloud/DevOps track  
**Estimated time:** 2–3 class sessions + 1 lab  
**Prerequisites:** Basic CI/CD familiarity, some experience with containers and package managers

---

## Learning Objectives

By the end of this module, students will be able to:

- Explain the key attack vectors in a modern software supply chain
- Integrate dependency and image scanning into a CI/CD pipeline
- Generate and query an SBOM to trace vulnerability exposure
- Apply hardening practices to CI/CD pipeline inputs (actions, plugins, base images)
- Distinguish between direct and transitive dependency risk

---

## Part 1: Understanding the Supply Chain Threat Landscape

### 1.1 What is the software supply chain?

Define the full scope — source code, dependencies, build tools, CI/CD systems, registries, deployment infrastructure. Most developers only think about their own code; this reframes the attack surface.

### 1.2 Real-world case studies

Walk through 2–3 incidents that illustrate different attack vectors:

- **XZ Utils (2024)** — a long-game social engineering attack on a maintainer
- **event-stream (2018)** — malicious code injected into a legitimate npm package
- **SolarWinds (2020)** — build system compromise, not source code

Each case study should map to a specific supply chain stage so students can see *where* in the pipeline the attack entered.

### 1.3 Anatomy of a transitive dependency attack

Show concretely how a vulnerability in a dependency-of-a-dependency reaches production. Visualize the dependency tree. Introduce the concept of blast radius.

### 1.4 The shift-left principle applied to supply chain

Explain why catching supply chain issues early (at PR time or build time) is dramatically cheaper than discovering them post-deployment. Contrast with a traditional "scan before release" approach.

---

## Part 2: Dependency Risk Management

### 2.1 Evaluating dependencies before adoption

Introduce the habit of vetting a package before adding it — maintenance health, download trends, number of transitive deps, published security policy. Tools: `deps.dev`, Snyk Advisor.

### 2.2 SCA (Software Composition Analysis) in the PR pipeline

How SCA tools work — they parse manifest files, match versions against CVE databases (NVD, OSV, GitHub Advisory), and surface findings. Hands-on with Snyk or OWASP Dependency-Check integrated into GitHub Actions. Discuss blocking vs. warning policy and how to manage that tradeoff.

### 2.3 Lock files as a security control

Why lock files exist, what they contain (exact versions + hashes), and how enforcing them prevents silent dependency upgrades. Cover what happens when lock files are absent or not committed.

### 2.4 Managing the long tail: vulnerability triage and prioritization

In a real project, SCA tools generate a lot of noise. Teach students how to prioritize — CVSS score, exploitability, whether the vulnerable code path is actually reachable. Introduce the concept of an allow-list with documented justification.

---

## Part 3: Container Image Supply Chain

### 3.1 Base image risk

Why `FROM ubuntu:latest` is a supply chain risk. Discuss image tagging vs. digest pinning, base image drift, and the concept of a "golden base image" maintained by a platform team.

### 3.2 Image scanning with Trivy or Grype

How image scanners work — they unpack the image layers and match installed OS packages and application dependencies against CVE databases. Integrate a scan step into a build pipeline that blocks on critical findings.

### 3.3 Minimal and distroless images

Reducing attack surface by reducing image contents. Distroless images, scratch builds, and multi-stage builds as supply chain hardening techniques.

---

## Part 4: CI/CD Pipeline as a Supply Chain Input

### 4.1 Why your pipeline is part of your supply chain

The build system has privileged access — it can read secrets, write to registries, deploy to production. A compromised CI/CD plugin is as dangerous as compromised source code.

### 4.2 Pinning GitHub Actions and third-party plugins

Mutable tags (`@v3`) vs. immutable commit SHAs. Walk through a real example of how a tag-based action could be silently updated. Policy: require SHA pinning, use tools like `pin-github-action` or Dependabot for Actions updates.

### 4.3 Least-privilege pipeline credentials

CI/CD jobs should have only the permissions they need for that specific job. Short-lived credentials (OIDC-based auth) over long-lived secrets. Scoped registry push permissions.

---

## Part 5: SBOMs and Artifact Provenance

### 5.1 What is an SBOM and why does it matter?

Define SBOM, cover the two main formats (SPDX, CycloneDX), and explain the use case: when a new CVE drops, you can query your inventory to know which artifacts are affected in minutes rather than hours.

### 5.2 Generating SBOMs at build time with Syft

Practical walkthrough — generate an SBOM for a container image and a source repo. Attach the SBOM to the artifact in the registry. Discuss when to generate (build time vs. after push).

### 5.3 Querying SBOMs with Grype

Use Grype to match a generated SBOM against a CVE database. Simulate a "new CVE drops" scenario and trace which build artifacts are affected using the SBOM inventory without re-scanning everything.

### 5.4 Introduction to SLSA (Supply Chain Levels for Software Artifacts)

Overview of the SLSA framework as a maturity model for supply chain security. Cover what each level requires and where most organizations realistically sit today. Tie back to provenance — SLSA is fundamentally about being able to prove *how* an artifact was built.

---

## Part 6: Lab

**Scenario:** Students are given a deliberately vulnerable sample application with a known CVE in a transitive dependency, a `FROM ubuntu:latest` base image, and GitHub Actions pinned to mutable tags.

**Tasks:**

1. Add Snyk or Trivy dependency scanning to the GitHub Actions pipeline and observe findings
2. Generate an SBOM with Syft at build time and attach it as a pipeline artifact
3. Scan the container image and identify findings originating from the base image vs. the application
4. Pin all GitHub Actions in the workflow to commit SHAs
5. Simulate a new CVE by downgrading a dependency, then use the SBOM to identify the affected build without re-scanning
6. Swap the base image for a distroless or minimal alternative and compare the scan results before and after

---

## Suggested Reading & Resources

- [SLSA Framework](https://slsa.dev) — slsa.dev
- [OpenSSF Scorecard](https://securityscorecards.dev) — for evaluating open source dependency health
- [CISA Software Supply Chain Security Guidance](https://www.cisa.gov/resources-tools/resources/software-supply-chain-security)
- **XZ Utils backdoor writeup** (Openwall mailing list, March 2024) — assigned reading before Part 1
