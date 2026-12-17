# AINETOPS proposed charter for IETF 128

Draft for discussion. The venue, charter text, and milestones are proposed. The boundary with ICON still needs agreement.

## Problem

When independently built systems plan, apply, and verify a network change, the system receiving the result needs to know which change was approved, what the device committed, and which observations show the effect on the service. For example, a VPN move may pass a capacity check and then become unsafe when another VPN uses the same headroom. A task marked complete does not tell a verifier whether the device applied the intended edit or whether a latency sample came from the right service after the change.

## Scope and deliverable

AINETOPS focuses on what independently built systems need to exchange about a network change and its verified outcome. The VPN walkthrough can show how planning, validation, execution, and verification fit with existing management and control systems. That workflow is reference material for the reuse and gap analysis. The one candidate Standards Track deliverable is a specification for the information those implementations need to exchange about that change:

- The exact change and affected network resources, with a reference to the existing approval.
- The network state used to validate the change and enough context to tell whether that validation still applies.
- What the device or controller reports as applied or reversed, and evidence of the observed service outcome, including its source and measurement interval. If the evidence is insufficient, the receiver must be able to distinguish that from failure or success.

Start with existing mechanisms and test the VPN case with two independent implementations. Use relevant proposals, including NTI/YANG and A2A schemas, as inputs to determine what existing interfaces and records can already carry. The work does not select a required binding in advance. Cover a mismatched approval, a stale capacity check, selective reversal with a dependency, and a post-change observation from the wrong interface or time window. A new specification should address only a demonstrated gap. If existing mechanisms suffice, report the result rather than define a new format. The BoF should assess whether this work needs a new WG or fits an existing one.

## Coordination and exclusions

Coordinate with NMOP and OPSAWG on operator cases and with NETCONF and NETMOD on reuse of management protocols and models. Reuse existing identity and authorization mechanisms as applicable. Coordinate with AGENTPROTO and AUDIT on task handling and records so we do not specify the same information twice. Existing MCP and A2A mechanisms can be used in the experiment; changing either protocol is out of scope.

**Proposed ICON boundary:** An agent supervisor may request a stop. If a device has committed a change, stopping the agent does not reverse it. AINETOPS would cover the information about the network change and its result. Any reversal is a separate network change subject to current-state checks and existing authorization. A general Network Management Agent architecture, generic agent supervision, governance, lifecycle, discovery, new authorization mechanisms, new transports, common knowledge graphs, and planning algorithms are out of scope.

## Proposed milestones

- Within 3 months of charter approval: publish an operator scenario and reuse/gap analysis, with test cases for two independent implementations.
- Within 12 months of charter approval: if the tests show a remaining gap, produce a WG document for the scoped Standards Track deliverable and record the interoperability results. Otherwise document what was reused and close the item without a new specification.
