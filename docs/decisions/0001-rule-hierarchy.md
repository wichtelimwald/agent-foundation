# 0001 — Rule hierarchy and scope

Status: Accepted (design); harness enforcement not yet validated.

## Context

Multiple agent environments need consistent guidance without loading all methods for every task. Duplicated rules drift, and tool-specific instructions can conflict.

## Decision

Use an always-on operating contract, local project refinements and task-specific skills. The contract defines permissions and hard boundaries; project guidance may strengthen or specialize it; skills provide methods. Personal context remains in user-owned configuration or appropriately scoped content repositories. One canonical location per principle. ADRs explain rationale and are read when relevant, not routinely.

## Alternatives and consequences

A monolithic prompt increases context cost; a collection of independently authoritative skills risks contradiction. The chosen design keeps the common contract small and allows selective disclosure. Materialized snapshots are distribution copies, not independent sources. Actual loading and precedence must be tested per harness; Markdown alone does not enforce security.

Revisit if a required harness cannot reliably load the contract and task guidance.
