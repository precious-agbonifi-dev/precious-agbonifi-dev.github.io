# Before Go-Live | Resilient AI Service Lab

[Run the interactive lab](https://precious-agbonifi-dev.github.io/before-go-live/) · [Read the simulator source](index.html)

Independent portfolio project. This is a fictional referral service with synthetic counts and a rule-based exercise, not a live AI integration, client delivery, or proof of regulatory compliance.

## Decision brief

The service receives referrals, reviews them and assigns each to a team. Delay may come from incomplete referrals or from cases waiting for a decision. The first step is to map both queues with frontline staff and service users, then baseline time to first decision, rework, incomplete referrals and staff effort.

Compare three options: simplify the form and name a queue owner; use deterministic routing for clear cases; or trial AI suggestions for ambiguous referrals. Start with the least complex option that addresses the observed delay. The proposed AI pilot only suggests a route. Staff keep authority over acceptance, eligibility and final routing.

## Delivery and programme governance

| Stage | Workstream and accountable role | Evidence to advance |
| --- | --- | --- |
| Discover | Service owner: define the problem, baseline and minimum service | Process map; evidence of the bottleneck; definition of a successful outcome |
| Design | Delivery lead: sequence workflow, data, security, continuity and training work | Agreed scope; dependencies and decision log; proposed impact threshold |
| Pilot | Operations lead: one team, staffed manual lane and trained deputies | Rehearsal; accessible intake; clear feedback route; named escalation cover |
| Assure | Security and privacy leads: check data boundaries and recovery evidence | Access review; supplier review; privacy assessment; passed recovery exercise |
| Scale or stop | Sponsor: decide with the service owner using pilot evidence | Compare with baseline, check adverse outcomes, resourcing and ongoing ownership |

Weekly workstream review tracks decisions, dependencies and overdue actions. The sponsor resolves trade-offs at each gate rather than treating the pilot demo as permission to roll out.

## Cybersecurity, data protection and AI governance

- Keep optional sensitive narrative out of the assistance boundary. Permit only necessary structured attributes. Review purpose, lawful basis, retention, supplier processing and any need for a privacy impact assessment before real deployment.
- Use least-privilege, separate human and service identities, defined retention, and access review. Monitor anomalies. A real design would separate the case store from the assistant and constrain its access; this browser prototype does not implement an enterprise control environment.
- Treat suggestions as advice. Record the human decision, provenance, overrides and escalation without copying unnecessary personal data into logs. Monitor incorrect routes and whether outcomes differ by intake channel or user needs.
- Keep a named owner, pause authority for the duty lead, and a clearly documented restart gate. An access alert warrants investigation and evidence preservation, not simply restarting the supplier.

## Business continuity, operational and cyber resilience

The example minimum service is accepting referrals and enabling staff to review urgent cases through a manual queue. For this exercise the target is 30 simulated minutes to activate that fallback. This is a design assumption, not a measured recovery time or a regulated impact tolerance.

| Exercise | Containment | Recovery evidence |
| --- | --- | --- |
| Supplier outage | Hold assistance; switch to manual handling | Dependency restored and verified; compare pending cases against intake |
| Unreliable suggestions | Hold recommendations; use staff judgment | Review a synthetic sample, document the issue and confirm human override still works |
| Unexpected data access alert | Suspend assistance; continue minimum service manually | Confirm the trigger was resolved, check access evidence and get the service owner's sign-off |

Exercise capacity is intentionally simplified: every 15 minutes six referrals arrive; staff review ten in assisted mode, seven in manual mode and zero while holding without fallback. Start with 18 cases. A useful failure run waits three rounds before switching to manual: 36 pending, the 30-minute fallback target missed, and 35 pending one round after fallback. Redeploying AI does not eliminate the need to reconcile cases.

## Adoption and go-live decision

Measure actual use, not training attendance: proportion of referrals following the agreed route, override rates, rework, case age, staff confidence and accessibility of the manual route. Sample misroutes alongside speed. Train staff to pause and take over without the project team. Scale only if the service improves without worse access or errors and if recovery remains achievable. Refine if the evidence is mixed; stop if an eligibility decision becomes automated or cases cannot be reconciled.

## Verification and limitations

The demo model was tested for all three incident types, queue arithmetic, immediate and late fallback, the two-step restart gate and reset. It does not use a backend, load a model, collect form inputs or store visitor data. Recovery checks and owner approval are role-play actions. No employer or ICV material is used.
