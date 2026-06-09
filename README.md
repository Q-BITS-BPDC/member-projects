# Q-BITS Member Projects

Research and open-source work by Q-BITS members. Projects listed here are independently authored — Q-BITS is a collaborator, not the owner. Authorship and credit stay with the individual.

---

## Completed Projects

### QResP — Quantum-Resilient Provenance Audit
**Author:** [@adityasharma1307](https://github.com/adityasharma1307) · **Repo:** [adityasharma1307/qresp](https://github.com/adityasharma1307/qresp) OR [Q-BITS-BPDC/qresp](https://github.com/Q-BITS-BPDC/qresp)

A command-line tool that audits the cryptographic provenance of public machine learning models on HuggingFace and classifies each by quantum vulnerability.

**Key findings (May 2026, n = 1,000):**

| Label | Count | Share |
|---|---|---|
| Unsigned | 998 | 99.8% |
| Vulnerable (ECDSA P-256) | 2 | 0.2% |
| Post-quantum safe | 0 | 0.0% |

No model in the top 1,000 uses a post-quantum signature scheme (ML-DSA or SLH-DSA). The two signed models use ECDSA P-256 via Sigstore — a classical scheme broken by Shor's algorithm.

**Stack:** Python, Sigstore, Qiskit, Typer, Pydantic  
**Relevance:** EU AI Act supply chain compliance, post-quantum cryptography, ML security  
**Status:** Phase I complete · Phase II (expanded corpus + EU AI Act mapping) in progress  
**Supervisor:** Dr. Tamizharasan Periyasamy, BITS Pilani Dubai

---

## Submitting Your Project

Open a PR to this repo adding your project below the last entry in `MEMBER-PROJECTS.md`. Follow the format above. Include:

- One-paragraph description
- Key results or findings (if research)
- Stack
- Current status
- Supervisor or collaborators (if applicable)

Projects must be quantum-adjacent — algorithms, cryptography, QML, hardware, or policy/security work touching quantum computing.

---

*Last updated: June 2026*
