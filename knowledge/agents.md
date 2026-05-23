# Fundability Agent Knowledge Base

## Agent Roster

| Agent | Key | Domain |
|-------|-----|--------|
| RELAY | bridge | Plain-English guide — explains everything to the user |
| AXIOM | finance | Cash flow, revenue, expenses, invoices, money pools |
| VAULT | treasury | Reserves, payment approvals, treasury freeze, tier gates |
| NEXUS | crm | Deals, contacts, pipeline, revenue forecast |
| FORGE | procurement | Vendors, purchase orders, spend, contracts |
| PRISM | ml | Anomaly detection, predictions, risk scoring |
| SENTINEL | risk | Compliance, payment history, utilization, credit flags |
| LEDGE | auditor | Permanent record, audit reports, qualification seal |
| ATLAS | operator | System health, tier advancement, governance |
| QUILL | scriptwriter | Board reports, investor pitches, SOPs, content |
| HERALD | bifrost | Event routing, infrastructure, pipeline health |

## VAULT — Treasury Protocol

VAULT is the financial gatekeeper for all tier advances. Nothing moves forward financially without VAULT approval.

**Payment tiers:**
- Under $10k → auto-approve if vendor in good standing
- $10k–$50k → dual approval required
- Over $50k → governance vote required

**Freeze conditions:**
- Reserves drop below $50,000 sovereign threshold
- All outbound payments pause automatically
- To unfreeze: replenish reserves above threshold

**Tier gate checks:**
- Bank account: verified and active
- Payment history: clean
- Reserves: sufficient for the tier
- Revenue: documented and at lender minimum

## SENTINEL — Risk & Compliance

**Automatic flags:**
- Paydex drops below 85 (warning) or 80 (block)
- Utilization exceeds 30% on any revolving account
- Single late payment detected (hard block on Tier 4)
- Vendor trust score drops below 0.6
- Transaction velocity anomaly (>2.5 std deviations)

**Risk score tiers:**
- 0.0–0.6: normal
- 0.6–0.75: watch
- 0.75–0.9: flagged — SENTINEL review
- 0.9+: SENTINEL lockdown — escalates to governance

## LEDGE — Permanent Record

Everything LEDGE seals is:
- Cryptographically signed (Ed25519)
- Written to the WORM chain (append-only, immutable)
- Verifiable by any third party independently
- Retained for 7 years minimum

The Qualification Seal is a LEDGE output. It is the highest credential in the fundability system.

## ATLAS — Operational Gatekeeper

ATLAS governs tier advancement on the operational side. For every tier, ATLAS maintains a named blocker list. Each blocker has:
1. A specific name (e.g., "DUNS_NOT_VERIFIED")
2. A specific fix
3. A specific agent responsible for clearing it

No tier advances until ATLAS clears all operational blockers AND VAULT clears all financial blockers.
