# AINETOPS BoF Proposal for IETF 128

Draft for discussion. We’re proposing a WG-forming BoF at IETF 128. We want to find out if operators see the same problem, if there’s a small piece of work the IETF should take on, and who would help do it.

**Name:** AI-enabled Network Operations (AINETOPS)  
**Requested area:** OPS, subject to AD confirmation  
**Duration:** 120 minutes proposed  
**Planning estimate:** 80–120 attendees, carried over from IETF 127; confirm before filing  
**Proponents, session chairs and conflicts:** Confirm before filing. Check NMOP, OPSAWG, NETCONF, NETMOD, and any ICON or AGENTPROTO session with overlapping participants.  
**Deadlines:** [January 12 initial request; January 22 at 23:59 UTC for revised requests](https://datatracker.ietf.org/meeting/128/important-dates/).

## What problem are we trying to solve?

Say one agent proposes a network change, a controller applies it, and another system checks the result. If those pieces come from different implementations, can the last system tell what was approved, whether the plan was still safe when it ran, what the device actually committed, and whether the service recovered? A task marked complete doesn’t tell me all of that. The [AINETOPS problem statement, revision 01](https://datatracker.ietf.org/doc/html/draft-rqd-ainetops-problem-statement-01) describes the use case and maps the requirements to work that already exists.

## What we’ve tried so far

At the IETF 127 Hackathon, we used A2A to hand a capacity-planning task from one team’s agent to another and MCP to read the network data. One of the more useful results was a failed test: the request passed the schema check but referred to the wrong active plan, so the planner rejected it. We could exchange the task and the simulated result. We didn’t test what happens when the change is applied to a network. [Hackathon results](https://datatracker.ietf.org/meeting/127/materials/slides-127-hackathon-sessd-ainetops-network-management-agent-interoperability-00) · [Test cases](https://mailarchive.ietf.org/arch/msg/ainetops/17k5F8IK0411Q47vZNHvy9ug_RM/)

That’s what we’d like to test next. At the side meeting, we heard similar questions about verifying recovery across vendors and domains. China Unicom has since offered operator cases, and the drafts give us a starting point for the VPN example. We could use that example to show what we can already do today and what we’d actually need to standardize: can a second implementation tell which change was approved, which edit the device committed or reversed, and whether the measurement that shows recovery came from the right service after the change? If existing mechanisms are enough, we should use them. If something is missing, the BoF can decide where that work belongs. [Side-meeting recap](<https://mailarchive.ietf.org/arch/msg/ainetops/GrEz20AC1Y57ajpq8A_64XVezqs/?utm_source=chatgpt.com>) · [Operator input](https://mailarchive.ietf.org/arch/msg/ainetops/eDHP30Lb074f_cQ7F285-IbMR_M/) · [VPN gap analysis](https://mailarchive.ietf.org/arch/msg/ainetops/MAjiSxKY4Ru1uuTDc0Ty0wDNuJs/)

## A VPN change in practice

Say we approve moving a VPN to get its one-way delay below 20 ms. Before the change goes in, another VPN uses the headroom the plan counted on. The executor should hold the change and ask for a fresh validation. Now take a second run where we’ve committed both the path change and a separate queue change. In [Venkat’s example](https://datatracker.ietf.org/doc/html/draft-chintha-ainetops-change-handoff-00#section-4.7), we want to undo just the queue change and keep the path. Before doing that, check what’s running now, what depends on the queue, and whether the reversal is authorized. If someone asks to undo the path instead and the queue depends on it, hold that request and replan. Afterward, check both settings and measure the VPN separately. If we see 18 ms from the wrong interface, or from a sample taken before the change and exported later, we still can’t say the VPN recovered.

## What we’d work on

1. **Start with operator cases.** Use them to show what existing mechanisms already cover and where two implementations still can’t agree on what a change or its evidence means.

2. **One candidate Standards Track item: what to exchange about a network change.** Can the next system identify the exact change and target, link it to the existing approval, see what state the validation relied on, and distinguish what was requested, committed, reversed and observed? We’d define only what the VPN test shows is missing. Start with the interfaces we already have before choosing a binding. No new protocol or common graph is assumed.

3. **Try it with two independently built implementations.** Show a valid change, then try an approval for the wrong proposal, a stale plan, a reversal that would break a dependency, and a stale or wrong-interface reading. Check that the system either stops the unsafe change or says it can’t verify the result, as appropriate. If the existing interfaces can already do this unambiguously, we should use them.

## What we can reuse and where ICON fits

Keep the authorization and device controls we already have. [AGENTPROTO -01 §§5–6](https://datatracker.ietf.org/doc/html/draft-ietf-agentproto-usecases-requirements-01#section-5) already lists authorization checkpoints and reporting whether cancellation took effect, and relies on OAuth/WIMSE work for authorization. The question we’re asking is what happened to the network after the agent stopped: did the device commit the change, what’s still in effect, and do we have fresh evidence that the service recovered? We’d check the existing task and result interfaces with NMOP and coordinate any management bindings with NETCONF, NETMOD and OPSAWG as needed. We’re not proposing changes to MCP or A2A.

**Proposed wording to agree with ICON before filing:** ICON may observe an agent or ask it to stop. AINETOPS would cover what systems need to exchange about the specific network change and its result. If a device already committed the change, stopping the agent doesn’t undo it. Reversing it is a separate network change: check current state and use the existing authorization process. There’s no need for a new authorization protocol in this case. See [Mahesh’s guidance](https://mailarchive.ietf.org/arch/msg/ainetops/HTt_jE4J2hBKI8QGd_JG36sunrY/).

## Proposed agenda

- 10 min: Note Well, purpose and changes since IETF 127

- 20 min: Operator problems and implementation experience

- 25 min: VPN walkthrough and what existing mechanisms cover

- 20 min: Proposed charter and the AINETOPS/ICON boundary

- 30 min: Open discussion: remaining gap, deliverables and venue

- 15 min: Sense of the room and contributor commitments

## What we want to ask the room

Do operators see a gap that needs IETF work? Is this scope narrow enough, and should a new WG or an existing one do it? Who can bring an operator case, help write or review the text, or build an independent implementation for the test? We should record those commitments separately from general support. [Mailing list archive](https://mailarchive.ietf.org/arch/browse/ainetops/) · [IETF 127 proposal](https://datatracker.ietf.org/doc/bofreq-schott-ainetops/01/).
