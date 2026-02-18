# System Design Decisions

This page documents architectural reasoning behind key system choices.

---

## Independent Question Processing

Each question is evaluated independently.

Reason:
- Prevent unintended context carryover
- Maintain predictable behavior
- Preserve clarity in exam-focused learning

---

## Authentication Strategy

Learn Mode:
- Soft authentication gate
- Allows limited exploration before login

Doubt Mode & Teach-Back Mode:
- Strict authentication required
- These modes involve deeper engagement and logging

Reason:
Controlled access without harming learning flow.

---

## No Multi-Turn Memory (Current Architecture)

The system intentionally avoids persistent conversational memory.

Reason:
- Prevent dependency on AI memory
- Encourage explicit questioning
- Maintain exam-relevant clarity

---

## Core Points Extraction

Learn Mode includes optional “core points” extraction.

Reason:
- Reinforce mental model building
- Separate explanation from abstraction

---

## Cognitive Load Reduction (v2.1.0)

Version 2.1.0 refined:

- Mode descriptions
- Navigation clarity
- Structural entry flow

Goal:
Reduce noise.
Increase intentional learning transitions.
