# The MOBBLOC Specification

> **Version:** 0.1.0  
> **Status:** Working Specification  
> **Article:** [AI-native OOP, Part 2: The MOBBLOC Principles](https://bintree.org/posts/ai-native-oop-part-2-mobbloc/)  
> **Author:** Stas Yankovskiy

![MOBBLOC Logo](./assets/mobbloc-logo.png)

**MOBBLOC** (**M**essaging, **O**bjects are **B**lack **B**oxes, **L**aw **o**f **C**ompatibility) is a cybernetic, language-agnostic foundation for designing, building, and evolving complex systems at any scale. The principles remain identical across the entire software lifecycle, while each discipline—**system analysts**, **software engineers**, and **AI systems**—applies them using its own tools.

---

## 1. Purpose and Scope

To keep system design unambiguous across teams and tools, MOBBLOC separates **paradigm**, **principles**, and **mechanisms**:

- **Paradigm** — defines the overarching goal: **designing, building, and evolving complex systems**.
- **Principles (MOBBLOC)** — universal, language-independent rules grounded in cybernetics that define **what** must hold in a system to achieve that goal at any scale.
- **Mechanisms** — concrete engineering tools that define **how** a specific language, framework, or runtime implements those principles in practice (virtual dispatch, HTTP/gRPC, message queues, `private` fields, OS containers, static types, timeouts, etc.).

### Same Principles, Different Tools

MOBBLOC is **not** a set of code-level rules for programmers alone. It establishes a single set of boundary principles across the whole team, while leaving every role free to use its own tools:

- **System Analysts** apply MOBBLOC using Sequence and C4 diagrams, Bounded Contexts, OpenAPI/AsyncAPI schemas, and boundary/failure tables—specifying black-box interfaces, valid cases, and failure handling without writing code.
- **Software Engineers** apply the exact same principles through Object-Oriented Programming (and any languages or runtimes that support black-box isolation and message passing), translating those specifications into classes, actors, modules, or services.
- **AI Systems and Agents** operate on structured specifications, schemas, and automated contract checks, using MOBBLOC boundaries to generate, integrate, and verify software without architectural drift.

This specification defines the normative boundary model (**OCM**) and the three **MOBBLOC** principles. Any language, framework, or distributed architecture that provides a way to create black boxes whose behaviour is invoked through message passing only qualifies as object-oriented under MOBBLOC.

### Conformance Keywords

The key words **`MUST`**, **`MUST NOT`**, **`SHOULD`**, **`SHOULD NOT`**, and **`MAY`** in this document are to be interpreted as described in [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119) and [RFC 8174](https://datatracker.ietf.org/doc/html/rfc8174) when, and only when, they appear in all capitals, as shown here.

---

## 2. The OCM Model (Object, Component, Message)

Every MOBBLOC system consists of three distinct primitives, divided strictly into **black boxes** and **white boxes**:

1. **Object (Black Box):** An autonomous unit with a unique identity and exclusively owned mutable state. Its internals are hidden behind an impenetrable wall; nothing outside may inspect or mutate its state directly.
2. **Component (White Box — Passive Data / Value):** Immutable or passed-by-value data structures (DTOs, numbers, strings, records, snapshots). Unlike an Object, a Component is a **white box**: its structure is completely transparent, and it carries no hidden mutable state and no external side effects.
3. **Message (White Box — Passive Stimulus):** A transparent, passive carrier—containing only Components (values) and/or opaque handles—sent from one Object to another to invoke behaviour or return an outcome. Like a Component, a Message is a **white box**: it has no hidden internal state or autonomous behaviour of its own.

### Dependency Rule (Opaque Handles)

When one Object needs to collaborate with another Object, it **MUST NOT** receive a raw reference to the collaborator's internal state. Instead, dependencies are passed as **opaque handles** that permit only message passing.

---

## 3. Formal Definition of a Black Box

Each Object $\mathcal{B}_i$ is defined as a 7-tuple:

$$\mathcal{B}_i = (\underbrace{I_i, E_i, O_i}_{\text{contract — visible}}, \quad \underbrace{Q_i, q_i^0, \delta_i}_{\text{engine — hidden}}, \quad \underbrace{H_i}_{\text{wall}})$$

Where:

| Symbol | Role | Visibility | Meaning |
| :--- | :--- | :--- | :--- |
| $I_i$ | Input alphabet | Visible | Finite set of contract cases ($I_i = \{c_1, \dots, c_k\}$) the box accepts, including invalid/rejected cases. |
| $E_i$ | Environmental disturbances | Visible | Finite set of external runtime conditions the environment can impose on the box. |
| $O_i$ | Output alphabet | Visible | Finite set of planned outcomes (responses, events, explicit error results). |
| $Q_i$ | Internal states | Hidden | The box's private state space (may be infinite, $\|Q_i\| = \infty$). |
| $q_i^0$ | Initial state | Hidden | Valid starting state at creation or restart ($q_i^0 \in Q_i$). |
| $\delta_i$ | Transition function | Hidden | Internal logic mapping $(Q_i, I_i \cup E_i) \to (Q_i, O_i)$. |
| $H_i$ | Boundary wall | Boundary | The isolation barrier separating visible contract from hidden engine. |

**Size Asymmetry Invariant:**  
The external contract **MUST** remain finite and bounded ($\lvert I_i \rvert, \lvert E_i \rvert, \lvert O_i \rvert < \infty$) even when the internal state space $Q_i$ is arbitrarily large or infinite.

---

## 4. The Three Normative Principles

### 4.1 M — Messaging

> *Black boxes interact only by passing passive messages across their boundaries.*

$$\forall i \neq j:\ \text{interaction}(\mathcal{B}_i, \mathcal{B}_j) \implies \exists m \in M_{\text{passive}}:\ \mathcal{B}_i \xrightarrow{m} \mathcal{B}_j$$

For synchronous request–response interactions, causality is preserved via happens-before ($\prec$):

$$\text{request}(\mathcal{B}_i \xrightarrow{m_{\text{req}}} \mathcal{B}_j) \prec \text{response}(\mathcal{B}_j \xrightarrow{m_{\text{res}}} \mathcal{B}_i)$$

**Normative Rules:**
- **M-1:** Objects **MUST** communicate exclusively through messages $m \in M_{\text{passive}}$.
- **M-2:** Messages **MUST** be passive (immutable or passed by value); sending a message **MUST NOT** transfer ownership of mutable internal state.
- **M-3:** A sender **MUST NOT** depend on the internal implementation of the receiver; message routing and dispatch **MUST** resolve behind the boundary contract.

---

### 4.2 OBB — Objects are Black Boxes

> *Internal state is hidden, exclusively owned, and shielded from direct external inspection or mutation.*

The boundary wall $H_i$ enforces three strict prohibitions:

1. **No looking in:** External callers **MUST NOT** read internal state $Q_i$ directly.
2. **No reaching in (no aliasing):** External callers **MUST NOT** hold mutable references into $Q_i$. Passive data crossing $H_i$ **MUST** be immutable or passed by value.
3. **No going around:** State transitions **MUST** occur exclusively through $\delta_i$ triggered by $I_i \cup E_i$.

**Normative Rules:**
- **OBB-1:** Every Object **MUST** have a unique identity and exclusive ownership of its mutable state $Q_i$.
- **OBB-2:** Larger Objects **SHOULD** be composed from smaller Objects via opaque handles and delegation, without exposing inner Objects' mutable state to outside callers.
- **OBB-3:** Implementation mechanisms inside $H_i$ are strictly private and **MUST NOT** leak into the external contract.

---

### 4.3 LOC — Law of Compatibility

> *A black box must have enough planned responses to absorb every valid input, invalid input, and environmental failure within its boundary.*

Grounded in W. Ross Ashby's Law of Requisite Variety, the variety of a box's planned responses $R_i$ **MUST** be at least as large as the variety of contract inputs and environmental disturbances it can encounter:

$$V(R_i) \ge V(I_i \cup E_i), \qquad V(I_i \cup E_i) < \infty$$

Where $I_i = \{c_1, \dots, c_k\}$ enumerates all contract cases (valid requests and expected boundary rejections) and $E_i$ enumerates environmental disturbances.

**Normative Rules:**
- **LOC-1:** Every contract case $c \in I_i$ **MUST** have an explicit, planned outcome in $O_i$ (no silent corruption or undefined behaviour).
- **LOC-2:** Invalid inputs **MUST** be rejected at the boundary $H_i$ before mutating internal state $Q_i$.
- **LOC-3:** Environmental disturbances $E_i$ **MUST** have planned responses so the Object degrades, recovers, or terminates safely without corrupting state.
- **LOC-4 (Substitutability):** Any replacement Object $\mathcal{B}_i'$ **MUST** honour at least the same contract $(I_i, E_i, O_i)$ without weakening guarantees or surprising callers.

---

## 5. Scale Invariance (Illustrative Mechanisms)

MOBBLOC is **fractal**: the same OCM model and the same three principles apply unchanged across all levels of abstraction, even though the concrete mechanisms vary by scale:

| Scale | Object ($\mathcal{B}_i$) | Messaging (M) | Black Box Wall (OBB) | Compatibility (LOC) |
| :--- | :--- | :--- | :--- | :--- |
| **Micro:** | Class / Struct / Closure | Method call / Dispatch | `private` fields, lexical scope, immutable DTOs | Types, `Result`, preconditions, exceptions |
| **Meso:** | Module / Package / Actor | Public module API / Mailbox | Package visibility, opaque handles | Module schemas, boundary validation, supervision |
| **Macro:** | Microservice / AI Agent | HTTP / gRPC / Kafka | Process / Container / Network isolation | OpenAPI / Protobuf, timeouts, circuit breakers, `SIGTERM` |

---

## 6. Conformance Checklist

Use this mechanism-agnostic checklist to audit any Object against the MOBBLOC principles:

- [ ] **Message-Only Interaction (M):** Do external callers interact with the Object exclusively by sending passive messages across its boundary?
- [ ] **Passive Boundary Data (M / OBB):** Do all inputs and outputs consist strictly of immutable or by-value Components and/or opaque handles?
- [ ] **Zero Shared Mutable State (OBB):** Is internal state $Q_i$ exclusively owned, hidden behind $H_i$, and inaccessible to direct external inspection or mutation?
- [ ] **Bounded Contract (LOC):** Are all accepted contract cases and explicit error outcomes finitely enumerated in $(I_i, O_i)$?
- [ ] **Boundary Rejection (LOC):** Are malformed or out-of-contract inputs rejected at the boundary before mutating internal state $Q_i$?
- [ ] **Environmental Resilience (LOC):** Does the Object have planned, safe responses for expected environmental disturbances within its operating scope?
- [ ] **Substitutable Internals (OBB / LOC):** Could the internal engine $(Q_i, \delta_i)$ be completely replaced without changing any caller, provided $(I_i, E_i, O_i)$ is preserved?

---

## 7. References

1. Alan Kay, *Prototypes vs Classes / Squeak-dev mailing list* (10 October 1998) — *"The big idea is 'messaging'..."*
2. W. Ross Ashby, *An Introduction to Cybernetics* (1956) — Law of Requisite Variety and Regulation.
3. William R. Cook, *On Understanding Data Abstraction, Revisited* (OOPSLA 2009).
4. Nancy A. Lynch & Mark R. Tuttle, *An Introduction to Input/Output Automata* (1989).
5. John C. Mitchell & Gordon D. Plotkin, *Abstract Types Have Existential Type* (ACM TOPLAS, 1988).
6. Stas Yankovskiy, *AI-native OOP, Part 1: The True Essence of OOP: Black Boxes and Message Passing* (`bintree.org`).
7. Stas Yankovskiy, *AI-native OOP, Part 2: The MOBBLOC Principles — The New Foundation of OOP* (`bintree.org`).
