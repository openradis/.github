# OpenRADIS

**RADIS is the contract. OpenRADIS is the commons around it.**

Applications declare delivery semantics once — how a response may be
cached, what it depends on, when that dependency changed — using open HTTP
fields. Infrastructure can implement that contract directly, or optional
OpenRADIS tooling can bridge the CDNs you already run, without those
bridges becoming part of RADIS.

The declaration vocabulary is published IETF HTTP fields and nothing else:
RFC 9111, RFC 9213, RFC 9875, RFC 9211, RFC 9651. Where those standards
deliberately stop, at out-of-band invalidation, the 0.1 profile adds a
small provisional binding of its own — one well-known path and one header
field, both marked provisional in the normative text, neither an IETF
standard.

| Repository | The one question it answers |
| --- | --- |
| [`radis-spec`](https://github.com/openradis/radis-spec) | What is RADIS? *(the delivery profile + conformance suite)* |
| [`radis-check`](https://github.com/openradis/radis-check) | Does this consumer pass the behavioral suite? *(project-authored black-box checker; imports no RADIS crate)* |
| [`radis`](https://github.com/openradis/radis) | How does a Rust application produce RADIS intent? |
| [`radis-edge`](https://github.com/openradis/radis-edge) | How do I operate a sovereign RADIS consumer? |
| [`radis-sync`](https://github.com/openradis/radis-sync) | How do I propagate intent across many sovereign edges? |

Those five are the whole of RADIS. Everything below is optional.

### Adjacent experimental tooling

| Repository | What it is |
| --- | --- |
| [`radis-vendor`](https://github.com/openradis/radis-vendor) | Bridge RADIS intent into proprietary CDN purge APIs. |
| [`radis-evidence`](https://github.com/openradis/radis-evidence) | Record what delivery infrastructure actually acknowledged. |

Both are **experimental and unreleased**: source projects, no stable tag, no
published crate. They exist to make the contract useful in infrastructure
that exists today. Neither gets normative authority by living under
OpenRADIS, neither is required to implement or operate RADIS, and neither
carries a conformance claim. An implementer who never opens them is missing
nothing.

Three principles: **the application owns the semantics · the operator owns
the infrastructure · HTTP is the interoperability boundary.**

No hosted service required. No permission required. No Rust required.

---

A `RADIS Consumer Behavioral Suite 0.1: PASS` is a pass of the 24
behavioral scenarios — not the full named **RADIS Consumer Profile 0.1**,
which additionally requires the static parsing suite run through your own
parser against the same build and effective configuration, in one composite
report (§8.4, §8.5), and every applicable normative obligation. Consumers that
emit profile fields also have the applicable emission obligations (§8.2).
The checker itself prints both lines and marks the full profile `NOT EVALUATED`;
it does not turn into a full-profile verifier when a separate report exists.

`radis-check` is a **project-authored black-box checker**: it imports no RADIS
crate. It compares observable HTTP behavior with a controlled origin and its
counters. The same project wrote the prose, scenarios and runner, so shared
interpretation errors remain possible. Separately authored implementations
and reviews would provide additional evidence, not a guarantee of correctness.

> **Does your edge speak RADIS?** Point
> [`radis-check`](https://github.com/openradis/radis-check) at a cache you
> control, configured to use the checker's own origin, and it reports PASS,
> FAIL or INCOMPLETE for the behavioral suite — the behavioral half of the
> claim above, not the full profile.
