# The MOBBLOC Specification

![MOBBLOC Logo](./assets/mobbloc-logo.png)

> **One theoretical foundation and a shared vocabulary for systems analysts, developers, and AI agents.**

[![Version](https://img.shields.io/badge/Version-0.1.0-orange)](./SPEC.md)
[![Status](https://img.shields.io/badge/Status-Working%20Draft-blue)](./SPEC.md)
[![Blog](https://img.shields.io/badge/Blog-bintree.org-black)](https://bintree.org)

---

## The Problem: Different Languages, No Shared Theory

AI already writes production code across the industry. Yet when teams build complex, evolving business systems, AI-driven development hits a wall: **without a formal, verifiable specification, everything falls apart.**

The root cause is that **systems analysts, developers, and AI agents still operate in different mental models**:

- Analysts write requirements in ambiguous natural language or static process diagrams.
- Developers translate those requirements into language-specific classes, frameworks, and mutable state.
- AI agents guess the missing context from ad-hoc chat prompts and bloated rule files.

Because there is **no unified theoretical foundation** connecting these stages, meaning gets lost at every handoff. And because natural language cannot be verified automatically, engineers are forced to review thousands of lines of AI-generated code by hand—while every new feature risks silently breaking existing behaviour.

**MOBBLOC** solves this by giving everyone—humans and AI alike—**one shared theory and one exact set of terms** for designing software systems.

---

## Why Call It "AI-Native OOP"?

Every business requirement, analytical model, and architectural decision ultimately becomes a software system. Instead of inventing separate notations for analysts, architects, and coders, **MOBBLOC** returns to the original, cybernetic essence of Object-Oriented Programming: **a system is a network of autonomous black boxes communicating strictly through messages.**

Whether you are defining a business capability, designing a module, or generating code with an LLM, the rules and terminology never change:

- **One Shared Vocabulary:** Systems analysts, developers, and AI agents speak in the exact same primitives—**Objects** (black boxes), **Components** (passive data), and **Messages** (contracts). No translation layer is needed between a system spec and its implementation.
- **One Unified Theory at Every Scale:** Grounded in cybernetics (Wiener, Ashby), the same laws govern a function, a domain module, a microservice, and a multi-agent workflow.
- **Verifiable Specifications by Design:** Because everyone defines the system through explicit black-box boundaries and message protocols, **the specification doubles as an acceptance test**. You do not need to inspect the AI-generated internals—you verify the box from the outside against the shared contract.

---

## The Core Model

### 1. The OCM Triad (Not Everything Is an Object)

MOBBLOC drops the dogma that every variable or data structure must be a heavy object. In our shared vocabulary, a system consists of only three elements:

- **Object (Black Box):** An active entity that owns its private state and behaviour, triggered solely by incoming messages.
- **Component (White Box):** Passive, immutable data (DTOs, snapshots, configs) that crosses boundaries by value—never as shared mutable references.
- **Message (White Box):** A discrete command, request, or event with an explicit schema understood equally by analysts, developers, and AI agents.

### 2. The Three Principles of MOBBLOC

- **M — Messaging:** Objects interact exclusively by passing passive messages. Reaching into another box's memory or sharing mutable state is forbidden.
- **OBB — Objects are Black Boxes:** Internal state and logic remain completely hidden. You can rewrite a box from scratch in another language, and nothing outside breaks as long as the contract holds.
- **LOC — Law of Compatibility:** an Object must have a planned, predictable reaction for every valid input, invalid input, and runtime disturbance within its operating scope.

---

## Documentation & Articles

- **[The Formal MOBBLOC Specification (v0.1.0)](./SPEC.md)** — Detailed rules, boundary invariants, and the formal model for analysts, engineers, static analysers, and AI code generation.
- **[AI-Native OOP Series on BinTree](https://bintree.org):**
  - [Part 0: The Blueprint](https://bintree.org/) — Why classic abstractions break down in the AI era.
  - [Part 1: The True Essence of OOP](https://bintree.org/posts/ai-native-oop-part-1-black-boxes/) — Cybernetics, black boxes, and message passing as the scientific base.
  - [Part 2: The MOBBLOC Principles](https://bintree.org/posts/ai-native-oop-part-2-mobbloc/) — The OCM model, formal invariants, and multi-scale architecture.