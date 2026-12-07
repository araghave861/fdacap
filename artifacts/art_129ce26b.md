<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width">
<title>FDE Capstone — Step 1 Design Package</title>
<style>body{font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,sans-serif;max-width:760px;margin:2rem auto;padding:0 1rem;line-height:1.6;color:#333}
pre{background:#f6f8fa;padding:1rem;overflow-x:auto;border-radius:4px}code{font-size:.9em}
img{max-width:100%}table{border-collapse:collapse;width:100%}td,th{border:1px solid #ddd;padding:.5rem}</style>
</head><body>
# FDE Capstone — Step 1 Design Package

## Purpose
This package defines the enterprise-grade, multi-agent foundation for reducing repeat L0/L1 support tickets. It supports grounded answers, guided troubleshooting, approved standard catalog requests, and structured ticket handoff—without unapproved production changes.

## Design artifacts
| Area | Deliverable | Outcome |
|---|---|---|
| Schema | [Enterprise support-domain schema](enterprise-support-domain-schema.md) | Entities, relationships, lifecycles, integrity rules, audit, retention, and storage boundaries. |
| Context | [Knowledge & context architecture](knowledge-context-architecture.md) | Approved source model, ingestion metadata, authorization-first retrieval, citations, and context packets. |
| MCP | [MCP server interfaces](mcp-server-interface-specifications.md) | Guarded ServiceNow, Confluence/SharePoint, and Slack/Teams tools with scopes, errors, approval and audit controls. |
| Skills | [Agent skill specifications](agent_skill_specifications.md) | Specialized capabilities, I/O contracts, escalation, safety gates, handoff, and measurement. |

## Coherent operating flow
1. **Receive and normalize** an interaction from portal, chat, Slack, Teams, ticket, or standard request.
2. **Understand intent and context** using the user profile, role, entitlements, channel, and request entities.
3. **Retrieve approved context** only after authorization filtering; assemble a bounded, cited context packet from knowledge, FAQs, runbooks, catalog data, known errors, and relevant ticket history.
4. **Provide grounded guidance** for eligible troubleshooting. Sensitive or low-confidence cases must be reviewed or routed to Triage.
5. **Validate standard requests** against catalog requirements, entitlement, required fields, and approvals.
6. **Initiate only approved fulfillment workflows** through ServiceNow. The solution never directly performs an unapproved production change or changes ticket priority.
7. **Resolve or hand off** by updating/creating a ticket and sending a structured summary to Triage.
8. **Capture outcome** with citations, feedback, deflection result, knowledge gaps, and immutable audit events.

## Implementation-ready low-code logic interfaces
A low-code workflow engine can orchestrate the following callable logic blocks. Each block consumes and returns the shared envelope defined in the Skills specification.

| Logic block | Trigger | Guarded inputs | Outputs/actions |
|---|---|---|---|
| `classify_and_route` | Any new interaction | text, channel, user ID, source ticket/request ID | intent, entities, confidence, one clarifying question or route decision |
| `assemble_authorized_context` | Intent accepted | user identity, role, entitlements, intent, entity filters | cited context packet; denied-source decisions; retrieval audit |
| `guide_troubleshooting` | Supported incident/question | context packet, troubleshooting state, confidence | ordered steps, completion signals, escalation recommendation |
| `validate_catalog_request` | Catalog intent | catalog item, form fields, entitlement snapshot | validation result, missing fields, entitlement/approval status |
| `initiate_approved_request` | Validation passes | approved request payload, approval binding, idempotency key | ServiceNow request reference; workflow status; audit event |
| `create_or_update_ticket` | No self-service resolution | structured triage summary, correlation ID, permitted ticket fields | ticket reference and routed handoff; no priority override |
| `evaluate_guardrails` | Before every external action | intended tool action, sensitivity/confidence, approval state | allow, ask, human-review, reject, or triage decision |
| `capture_outcome` | Interaction closure/update | resolution, citations, feedback, deflection, knowledge-gap signal | audit event, metrics event, feedback/knowledge-gap record |

### Low-code implementation pattern
- Use visual workflow nodes for triggers, branching, approval waits, human-review tasks, ServiceNow actions, notifications, and metric events.
- Implement each logic block above as a small custom-code action (Python, JavaScript/TypeScript, or platform-native expression) with versioned JSON input/output.
- Require a `correlation_id`, `actor_id`, `policy_decision`, source citations, and idempotency key on state-changing flows.
- Treat MCP calls as tool nodes; map structured tool errors to retry, clarification, human review, or Triage—not silent failure.
- Persist workflow state using the schema lifecycles; append audit events rather than overwriting decision history.

## Mandatory control gates
- Approved sources and citations only for user-facing knowledge answers.
- Authorization and entitlement checks occur before retrieval of restricted content and before catalog initiation.
- Required approvals must be present and bound to the exact request before fulfillment begins.
- Low confidence, sensitive topics, non-catalog, and non-entitled cases receive an explainable rejection or human/Triage route.
- No direct production changes, ACL changes, publishing, CAB transitions, or ticket-priority overrides.
- PII follows policy-aware minimization, redaction, retention, and legal-hold requirements.

## Step 1 acceptance checklist
- [ ] Control owners confirm approved knowledge sources and sensitive-topic taxonomy.
- [ ] Service owners confirm catalog eligibility, entitlement rules, and approval bindings.
- [ ] Security confirms OAuth scopes, data classification, retention, legal hold, and audit requirements.
- [ ] Triage agrees the structured handoff contract and acknowledgment path.
- [ ] Platform team selects the low-code workflow runtime and implements the eight logic interfaces.
- [ ] QA validates groundedness, request accuracy, audit completeness, access isolation, and escalation behavior.

## Measures
Track self-service/deflection rate, answer groundedness and accuracy, fulfillment accuracy, user satisfaction, escalation rate, clarification rate, and knowledge-gap volume.

</body></html>