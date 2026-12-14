---
name: qosami-source-audit
description: Audit QOSAMI repositories, agents, bots, mirrors, manifests, licenses, signatures, and claims. Use when cataloging systems or reviewing ownership, naming, capabilities, or provenance.
---

# QOSAMI Source and Agent Audit

1. Confirm the current repository, provider, account permissions, default branch, and source/upstream relationship.
2. Read repository instructions, agent instructions, manifests, package metadata, license, README, workflow definitions, and the source files that implement the claimed feature.
3. Record agent, bot, group, and team names as candidates. A matching repository name is not proof that a live agent exists.
4. Classify each project as original, fork, mirror, imported copy, or unknown using provider metadata and repository history. Preserve upstream attribution and licensing.
5. Apply the QOSAMI naming rule only to new QOSAMI-owned artifacts. For existing names, produce a migration table and identify URL, workflow, package, deployment, signing, and mirror dependencies before any rename.
6. Separate verified provider facts from operator-provided identity and claims. Admin permission is not proof of authorship or legal ownership. Hardware IDs are inventory identifiers, not signing credentials.
7. Verify signatures over the exact files or commits they cover. Do not infer that a signature covers unrelated files, a whole repository, a device, or a legal owner.
8. Report what was read, what was not reachable, evidence and confidence, and the smallest safe next source change. Never invent wallet, payment, mining, blockchain, quantum, AI, or agent functionality.
9. Do not expose secrets. Do not run repository code or install dependencies unless the task requires it and the active environment permits it.
