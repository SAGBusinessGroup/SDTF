# SAG Directory Transition Framework (SDTF)

*Cloud-first identity and a minimized Active Directory footprint: transition, migration and modernization to Microsoft Entra.*

SDTF is a Microsoft-focused framework from [SAG Business Group](https://www.sagbusinessgroup.com) for planning and governing the transition from on-premises Active Directory to Microsoft Entra ID and related Microsoft cloud services. It helps organizations adopt a cloud-first model and shrink the on-premises Active Directory footprint step by step. It organizes the work into 9 domains and 40 architecture patterns, a seven-stage transition model with evidence gates, and a four-way decision for every dependency: retain, reduce, replace or retire.

SDTF comes from SAG's experience assessing Active Directory security, analyzing Group Policy, planning migrations and integrating Microsoft Entra ID, together with recognized security practices. It complements Microsoft's published guidance and does not replace it. It is a Microsoft-specific companion to the vendor-neutral [SAG Identity Architecture Framework (SIAF)](https://github.com/SAGBusinessGroup/SIAF).

**Version:** 1.0 | **Maintained by:** SAG Business Group | **Edition in this repository:** SDTF Free

## Contents

- [Highlights](#highlights)
- [Cloud-first, with a smaller AD footprint](#cloud-first-with-a-smaller-ad-footprint)
- [What is in SDTF Free](#what-is-in-sdtf-free)
- [Getting started](#getting-started)
- [Core principles](#core-principles)
- [One decision for every dependency](#one-decision-for-every-dependency)
- [Transition model](#transition-model)
- [Pattern catalog](#pattern-catalog)
- [SDTF Free and SDTF Pro](#sdtf-free-and-sdtf-pro)
- [License](#license)
- [How to cite](#how-to-cite)
- [Feedback and contributing](#feedback-and-contributing)
- [About SAG Business Group](#about-sag-business-group)

## Highlights

- Adopts a cloud-first model: new applications, devices and identities start in Microsoft Entra ID and Intune.
- Measures and reduces the on-premises Active Directory footprint with baseline, current and target indicators.
- Builds the migration plan from a dependency register, not from a project assumption.
- Records one decision per dependency, with an owner, evidence and validation criteria.
- Uses a seven-stage transition model, and each stage ends with an evidence gate.
- Treats the end state as a decision. Hybrid, minimized and cloud-only outcomes are all valid when justified.

![40 patterns across 9 domains](docs/images/sdtf-1-domains.png)

## Cloud-first, with a smaller AD footprint

A cloud-first model means new applications, devices and identities start in Microsoft Entra ID and Intune, and Active Directory serves only what cannot yet move. Over time the on-premises footprint shrinks until what remains is small, hardened and justified, or until nothing remains. The path follows Microsoft's road to the cloud stages: cloud attached, hybrid, cloud-first, AD minimized and cloud only. The stage descriptions in the diagram are SDTF's interpretation.

![Cloud-first path to a minimized AD footprint](docs/images/sdtf-4-footprint-path.png)

### How the footprint shrinks

- Stop creating new on-premises dependencies
- Move applications to modern authentication or replace them
- Join new devices to Microsoft Entra ID and move policy to Intune
- Replace service accounts and secrets with managed or workload identities
- Retire federation servers and unused trusts
- Consolidate domains, sites and domain controllers
- Reduce privileged accounts and hybrid attack paths
- Harden and monitor what must remain

### How SDTF measures it

SDTF tracks footprint indicators with a baseline, a current value and a target. Typical indicators are:

- Domain controllers and sites
- Domain-joined and hybrid-joined devices
- Applications using Kerberos, NTLM or LDAP
- Group Policy objects in active use
- Service accounts with AD dependency
- Privileged AD accounts and groups (Tier 0)
- Trusts and federation servers (AD FS)
- AD-integrated infrastructure (AD CS, NPS, file and print)
- Synchronization components and sync scope

## What is in SDTF Free

- **Dependency register template** (`SDTF-Dependency-Register.xlsx`): one row per dependency, dropdown lists, a decision summary, a gate checklist, footprint indicators and a pattern index.
- **Pattern index:** the names of all 40 patterns, listed below.
- **Gate checklist:** entry and exit criteria for the seven stages.
- This documentation of the models and terms.

The full pattern descriptions, evidence-based assessment and customer-specific deliverables are part of SDTF Pro. See [SDTF Free and SDTF Pro](#sdtf-free-and-sdtf-pro).

## Getting started

1. Open `SDTF-Dependency-Register.xlsx` and read the Instructions sheet.
2. Record your baseline on the Footprint_Indicators sheet.
3. Add one row to the Dependency_Register sheet for each application, service account, script, device configuration and infrastructure service that depends on Active Directory.
4. Record the authentication method, evidence source, evidence date and an accountable owner for each row.
5. Choose a decision: retain, reduce, replace or retire. Add the target approach, target wave, validation criteria and rollback plan.
6. Review the Decision_Summary sheet, use the Gate_Checklist sheet before moving to the next stage, and update the footprint indicators as dependencies are removed.

A decision recorded without evidence is a hypothesis. Keep the evidence reference and date for every row.

## Core principles

- **Cloud-first for new capability.** New applications, devices and identities start in Microsoft Entra ID and Intune unless a documented reason requires on-premises Active Directory.
- **Minimize the footprint, then decide on retirement.** Every dependency removed makes the remaining directory smaller, easier to secure and cheaper to run. Full retirement is a decision, not an assumption.
- **Transition, not a big bang.** Phased coexistence keeps Active Directory and synchronization available for applications that still need them, and retires dependencies one at a time.
- **User identity and device join are separate decisions.** Where identities are authoritative and how devices are joined and managed are planned independently.
- **Evidence before every cutover.** Decisions rest on authentication logs, telemetry and application-owner confirmation, not assumptions.
- **Security improves during the move.** Tier 0 exposure, privileged access, monitoring and Conditional Access are designed into the transition, and what remains on premises is hardened and monitored.

## One decision for every dependency

| Decision | Meaning |
|---|---|
| Retain | Keep on Active Directory for now, with an owner and a review date. |
| Reduce | Shrink the footprint, exposure or privilege of the dependency. |
| Replace | Move to Microsoft Entra ID or another supported target. |
| Retire | Remove it because the dependency is no longer needed. |

Dependencies on third-party applications, identity governance and privileged access tools are assessed too.

![One decision for every dependency](docs/images/sdtf-3-four-decisions.png)

## Transition model

| Stage | Gate |
|---|---|
| 1. Discover | Dependencies evidenced and owned |
| 2. Decide | Decision recorded for every dependency |
| 3. Design | Target design approved |
| 4. Pilot | Acceptance criteria met |
| 5. Scale | Cohort gates passed |
| 6. Cut over | Rollback tested |
| 7. Retire | No remaining use confirmed |

The stages map to Microsoft's five-stage road to the cloud, and the gates add the evidence and rollback checks.

![Transition model with evidence gates](docs/images/sdtf-2-transition-gates.png)

## Pattern catalog

SDTF organizes 40 architecture patterns into 9 domains. Each pattern names a business risk, a proposed design, prerequisites, an accountable owner and a validation gate. SDTF Free lists the pattern names. Detailed designs are part of SDTF Pro.

### DSC: Discovery and dependency mapping

- **DSC1** Authentication dependency discovery
- **DSC2** Application-to-directory dependency register
- **DSC3** Service account and scheduled task inventory
- **DSC4** Directory footprint baseline and targets

### IDN: Identity and source of authority

- **IDN1** Source of authority decision
- **IDN2** Synchronization architecture
- **IDN3** Group and role model rationalization
- **IDN4** Identity data quality and lifecycle alignment

### AUT: Authentication modernization

- **AUT1** Kerberos and NTLM reduction
- **AUT2** LDAP dependency remediation
- **AUT3** Passwordless and Windows Hello for Business transition
- **AUT4** Federation retirement
- **AUT5** Conditional Access foundation

### APP: Application modernization

- **APP1** Application classification and modernization path
- **APP2** SaaS and modern authentication migration
- **APP3** Legacy application bridge
- **APP4** Application owner validation and sign-off

### DEV: Device and policy transition

- **DEV1** Device join strategy
- **DEV2** Group Policy analysis and disposition
- **DEV3** Intune baseline and policy design
- **DEV4** Device provisioning and refresh waves
- **DEV5** Machine-identity dependency remediation

### SVC: Service accounts and non-human identities

- **SVC1** Service account disposition
- **SVC2** Credential and secret remediation
- **SVC3** Workload identity replacement
- **SVC4** Scheduled task and script ownership

### INF: Infrastructure services

- **INF1** Certificate services and PKI transition
- **INF2** Network authentication transition
- **INF3** File and print services transition
- **INF4** Core network service dependencies

### SEC: Security during transition

- **SEC1** Tier 0 exposure reduction
- **SEC2** Privileged access during transition
- **SEC3** Hybrid attack path review
- **SEC4** Monitoring and detection continuity
- **SEC5** Security baseline continuity

### GOV: Governance and decommission

- **GOV1** Transition governance and ownership
- **GOV2** Pilot and cohort gates
- **GOV3** Rollback and recovery planning
- **GOV4** Decommission readiness criteria
- **GOV5** Post-transition review and evidence

## SDTF Free and SDTF Pro

| Consideration | SDTF Free (this repository) | SDTF Pro |
|---|---|---|
| Purpose | Education and self-service planning | Architecture assessment and professional services |
| Audience | Practitioners and organizations | Organizations working with SAG Solutions |
| Assessment | Self-completed register and checklist | Consultant-led evidence review |
| Patterns | Pattern index | Full pattern designs and validation gates |
| Recommendations | General next steps | Actions specific to the organization |
| Deliverables | Register, checklist, footprint indicators and index | Agreed reports and architecture deliverables |
| Support | Public resources | Engagement support |

SDTF Pro is the proprietary framework SAG Solutions uses to structure consulting engagements. Typical deliverables include a current-state directory and dependency map, footprint baseline and targets, a dependency register with decisions, a target-state architecture, a Group Policy disposition plan, a pilot plan, a security plan for the transition, a cutover and rollback plan, and decommission readiness criteria.

[Learn about SDTF](https://www.sagbusinessgroup.com/sdtf.html) | [Contact SAG Solutions](https://www.sagbusinessgroup.com/contact.html)

## License

`[LICENSE-NAME]`. See [LICENSE](LICENSE) for the terms. SDTF Pro materials are proprietary and are not included in this repository.

## How to cite

GitHub reads the [CITATION.cff](CITATION.cff) file and shows a "Cite this repository" option.

> SAG Business Group. *SAG Directory Transition Framework (SDTF)*, version 1.0.

## Feedback and contributing

- Open an [issue](../../issues) for questions, corrections or suggestions.
- See [CONTRIBUTING.md](CONTRIBUTING.md) for the kinds of changes SAG accepts and how to submit them.
- For consulting questions, contact SAG Solutions instead of opening an issue.

## About SAG Business Group

SAG Business Group is an identity and security consulting and education firm. SAG Solutions delivers assessments, design reviews and modernization planning.

- Website: [www.sagbusinessgroup.com](https://www.sagbusinessgroup.com)
- Companion framework: [SIAF](https://www.sagbusinessgroup.com/siaf.html)

---

*SDTF complements vendor guidance and does not replace it. Product capabilities change, so validate designs against current vendor documentation. SDTF is not a compliance standard or certification, and an assessment does not replace a formal audit. SAG Business Group provides technical and advisory services and is not a law firm. Nothing in this repository is legal advice.*
