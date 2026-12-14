---
name: qosami-duplicate-triage
description: Find and safely resolve duplicate files and folders in an explicitly approved QOSAMI workspace. Use when the user asks to reduce clutter or consolidate copies.
---

# QOSAMI Duplicate Triage

1. Confirm the exact approved root folders and whether the task is read-only inventory, quarantine, or deletion. Never infer a whole-disk scope from a request about clutter.
2. Start with a read-only inventory. Exclude system folders, application data, credentials, private keys, wallet data, browser profiles, caches, package stores, and Git internals unless the user names a specific safe target.
3. Treat files as exact duplicates only when their sizes and cryptographic content hashes match. Similar names or similar text are candidates, not duplicates.
4. For each duplicate set, show paths, sizes, hashes, timestamps, and repository or application context. Identify likely canonical copy from source control, active configuration references, or user designation—not from recency alone.
5. Preserve at least one verified canonical copy. Do not alter files inside repositories or mirrors during general cleanup.
6. Prepare a reversible plan using a dated quarantine folder only if that exact destination is authorized. Do not permanently delete or move files without approval of the listed paths.
7. After an approved move, verify the kept copy's hash and report every moved path. If a file is in use or provenance is unclear, leave it untouched and explain why.
8. Never print secrets while hashing or inventorying; report paths and hashes only when useful.
