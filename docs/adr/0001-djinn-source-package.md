<!-- Copyright (C) 2008 - 2026 Execute Software.  All rights reserved.
SPDX-License-Identifier: MIT -->

# ADR 0001 — Package HAG sources with Djinn

Status — Proposed

## Context

Reviewers need a repeatable selection of the Rust memory budget library, C
interface and public headers. Copying an entire worktree can include files that
do not belong in a distributable archive.

## Decision

Use the Execute project driver and an explicit selection in `djinn.hag.nildata`.
Keep the existing project structure and native tooling. Verify the external kit
revision before invoking it.

The launcher and guide refer to the public Execute starter. Record its
repository name alongside the other verified public dependencies in
the [publication checker](../../scripts/check_public_tree.py). Keep the
HAG copyright notice in the manifest as data so the NILData header
remains the first line.

## Tradeoffs

The kit can be shared across checkouts. Offline development requires a
preloaded copy. Adding a new source directory may require a manifest update.
A reproducible source archive alone gives no runtime compatibility guarantee.

## Verification

Follow the [Djinn guide](../djinn.md) in a fresh checkout. Run the package
command twice and compare the archive hashes. Check the member list and
confirm that changing a selected file without staging it fails packaging.

Run provider-specific tests on the intended host before changing the C ABI.
