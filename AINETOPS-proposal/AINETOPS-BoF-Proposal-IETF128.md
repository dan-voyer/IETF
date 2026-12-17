# AINETOPS BoF Proposal for IETF 128

Draft for discussion. We’re proposing a WG-forming BoF at IETF 128. We want to find out if operators see the same problem, if there’s a small piece of work the IETF should take on, and who would help do it.

AINETOPS is about using AI to operate networks. ICON is about observing and controlling the agents themselves.

**Name:** AI-enabled Network Operations (AINETOPS)  
**Requested area:** OPS, subject to AD confirmation  
**Duration:** 120 minutes proposed  
**Planning estimate:** 80–120 attendees, carried over from IETF 127; confirm before filing  
**Responsible AD and proponents:** To be confirmed before filing.  
**BoF chairs:** TBD.  
**Technical overlap to review:** NMOP, OPSAWG, NETCONF, NETMOD, AGENTPROTO, AUDIT, and ICON.  
**Scheduling conflicts:** Confirm chair and key participant conflicts separately before filing.  
**Deadlines:** [January 12 initial request; January 22 at 23:59 UTC for revised requests](https://datatracker.ietf.org/meeting/128/important-dates/).

## What problem are we trying to solve?

Say one agent proposes a network change, a controller applies it, and another system checks the result. If those pieces come from different implementations, can the last system tell what was approved, whether the plan was still safe when it ran, what the device actually committed, and whether the service recovered? A task marked complete doesn’t tell me all of that. The [AINETOPS problem statement, revision 01](https://datatracker.ietf.org/doc/html/draft-rqd-ainetops-problem-statement-01) describes the use case and maps the requirements to work that already exists.

For the VPN walkthrough, we’d map four roles: an agent proposes the change, a validator checks the plan against current state, an existing controller applies it, and a separate system verifies the result. These are roles, not a prescribed architecture or a requirement to deploy four separate components. The [Network Management Agent architecture draft](https://datatracker.ietf.org/doc/draft-zhao-nmop-network-management-agent/) gives us one way to describe where the roles fit with existing management and control systems.

## What we’ve tried so far

At the IETF 127 Hackathon, we used A2A to hand a capacity-planning task from one team’s agent to another and MCP to read the network data. One of the more useful results was a failed test: the request passed the schema check but referred to the wrong active plan, so the planner rejected it. We could exchange the task and the simulated result. We didn’t test what happens when the change is applied to a network. [Hackathon results](https://datatracker.ietf.org/meeting/127/materials/slides-127-hackathon-sessd-ainetops-network-management-agent-interoperability-00) · [Test cases](https://mailarchive.ietf.org/arch/msg/ainetops/17k5F8IK0411Q47vZNHvy9ug_RM/)

That’s what we’d like to test next. At the side meeting, we heard similar questions about verifying recovery across vendors and domains. China Unicom has since offered operator cases, and the drafts give us a starting point for the VPN example. We could use that example to show what we can already do today and what we’d actually need to standardize: can a second implementation tell which change was approved, which edit the device committed or reversed, and whether the measurement that shows recovery came from the right service after the change? If existing mechanisms are enough, we should use them. If something is missing, the BoF can decide where that work belongs. [Side-meeting recap](<https://mailarchive.ietf.org/arch/msg/ainetops/GrEz20AC1Y57ajpq8A_64XVezqs/?utm_source=chatgpt.com>) · [Operator input](https://mailarchive.ietf.org/arch/msg/ainetops/eDHP30Lb074f_cQ7F285-IbMR_M/) · [VPN gap analysis](https://mailarchive.ietf.org/arch/msg/ainetops/MAjiSxKY4Ru1uuTDc0Ty0wDNuJs/)

## A VPN change in practice

Say we approve moving a VPN to get its mean one-way delay below 20 ms over an agreed measurement window. Before the change goes in, another VPN uses the headroom the plan counted on. The executor should hold the change and ask for a fresh validation.

In a second run, we apply the path change and a separate queue change in the same maintenance window. The VPN meets its delay target, but the queue change starves another traffic class. As in [Venkat’s example](https://datatracker.ietf.org/doc/html/draft-chintha-ainetops-change-handoff-00#section-4.7), we want to restore the old queue settings and keep the new path. Before reversing the queue change, check what’s running now, what depends on it, and whether that specific reversal was authorized.

Give a second implementation the record of the queue rollback. Then repeat the test with a record that points to the path change instead. Can the verifier tell the difference using the records we already have? If it can identify only the maintenance window and not the specific edit, it should say it can’t verify the rollback. For the valid rollback, check that the queue settings were restored and the new path stayed in place. Check separately that the affected traffic class recovered and the VPN still meets its delay target. A fresh 18 ms median on the right VPN doesn’t tell us whether the mean is below 20 ms, or whether the other class recovered. See [RFC 9375’s delay reporting](https://www.rfc-editor.org/rfc/rfc9375.html#section-4.4) and [China Unicom’s verification draft, §§4.5.1 and 4.7](https://datatracker.ietf.org/doc/html/draft-zhsp-ainetops-ai-agent-behavior-verification-00#section-4.5.1).

## What we’d work on

1. **Start with operator cases.** Use them to show what existing mechanisms already cover and where two implementations still can’t agree on what a change or its evidence means.

2. **One candidate Standards Track item: what to exchange about a network change.** Can the next system identify the exact change and target, link it to the existing approval, see what state the validation relied on, and distinguish what was requested, committed, reversed and observed? We’d define only what the VPN test shows is missing. Compare the [NTI/YANG proposal](https://datatracker.ietf.org/doc/html/draft-zhao-nmop-nma-nti-yang-00) and the [A2A schema proposal](https://datatracker.ietf.org/doc/html/draft-huang-ainetops-agent-schema-interfaces-01) alongside existing management records. At each step, show what those mechanisms already carry and what an independent receiver still can’t establish, if anything. The drafts are inputs to the walkthrough; we’re not choosing a binding, defining a general agent architecture, or assuming a new protocol or common graph.

3. **Candidate follow-up if the BoF goes ahead.** Try it with two independently built implementations. Show a valid change, then try an approval for the wrong proposal, a stale plan, a reversal that would break a dependency, a rollback record that points to the wrong edit in the same window, and a reading that is stale, from the wrong interface, or reports the wrong statistic. Check that the system either stops the unsafe change or says it can’t verify the result, as appropriate. If the existing interfaces can already do this unambiguously, we should use them.

## What we can reuse and where ICON fits

Keep the authorization and device controls we already have. [AGENTPROTO -01 §§5–6](https://datatracker.ietf.org/doc/html/draft-ietf-agentproto-usecases-requirements-01#section-5) already lists authorization checkpoints and reporting whether cancellation took effect, and relies on OAuth/WIMSE work for authorization. The question we’re asking is what happened to the network after the agent stopped: did the device commit the change, what’s still in effect, and do we have fresh evidence that the service recovered? We’d check the existing task and result interfaces with NMOP and coordinate any management bindings with NETCONF, NETMOD and OPSAWG as needed. We’re not proposing changes to MCP or A2A.

**Proposed wording to agree with ICON before filing:** ICON may observe an agent or ask it to stop. AINETOPS would cover what systems need to exchange about the specific network change and its result. If a device already committed the change, stopping the agent doesn’t undo it. Reversing it is a separate network change: check current state and use the existing authorization process. There’s no need for a new authorization protocol in this case. For the background, see [Adrian Farrel’s side-meeting follow-up](https://mailarchive.ietf.org/arch/msg/ainetops/gjceCW1LIKd_98bj6a-ucN-Y5ls/) and [Mahesh’s guidance](https://mailarchive.ietf.org/arch/msg/ainetops/HTt_jE4J2hBKI8QGd_JG36sunrY/).

## Information for IAB/IESG

1. **What already exists?** NETCONF and NACM provide configuration operations and access controls; YANG-Push can report observations. Generic task, authorization, and audit mechanisms can carry parts of the workflow. The [Task and Evidence Information Model](https://datatracker.ietf.org/doc/draft-sun-ainetops-task-and-evidence-model/01/) and [China Unicom’s verification draft](https://datatracker.ietf.org/doc/draft-zhsp-ainetops-ai-agent-behavior-verification/00/) are inputs for testing how much can be reused.
2. **What changes to existing protocols are needed?** None are proposed at this stage. Test existing interfaces and extension points first. If the VPN case identifies a change to a protocol or model owned elsewhere, take it to the group or organization that owns it.
3. **What would be new?** No new protocol is proposed. The candidate work is the network-specific information a receiver needs to match evidence to the exact change and tell whether it still applies. Use [the VPN gap analysis](https://datatracker.ietf.org/doc/draft-chintha-ainetops-change-handoff/00/) to test that gap before choosing a binding or format.
4. **What has been implemented?** IETF 127 demonstrated the A2A planning handoff and read-only MCP access, including rejection of a request that named the wrong active plan. If the BoF goes ahead, a follow-up test could check independent verification across implementations after applying a change in a lab. This test is not a prerequisite for the January 12 request. We are not claiming live deployment or a second verifier.

**Why a WG, and where?** If existing mechanisms suffice and only the operational experiment remains, consider NMOP or another existing venue. If the experiment exposes a standards gap, compare the scope with existing OPS and related WG charters before deciding whether a dedicated WG is needed. The [proposed IETF 128 charter](AINETOPS-Proposed-Charter-IETF128.md) describes what a dedicated WG would do if that is the outcome.

## Proposed agenda

- 10 min: Note Well, purpose and changes since IETF 127

- 20 min: Operator problems and implementation experience

- 15 min: VPN walkthrough: agent and controller roles, what existing interfaces cover, and what remains to test

- 30 min: Proposed charter and the AINETOPS/ICON boundary

- 30 min: Open discussion: remaining gap, deliverables and venue

- 15 min: Sense of the room and contributor commitments

## What we want to ask the room

1. Do operators see a network-change interoperability gap that needs IETF work?
2. Is the proposed charter scoped to that gap? Should it go to an existing WG, a new WG, or stay an experiment for now?
3. Who will bring an operator case, edit or review text, or implement an independent verifier? Record those commitments separately from general support.

[Mailing list archive](https://mailarchive.ietf.org/arch/browse/ainetops/) · [IETF 127 proposal](https://datatracker.ietf.org/doc/bofreq-schott-ainetops/01/).
