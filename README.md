# APRA CPS 234 and CPS 230: AWS Assurance custom frameworks

Two custom frameworks for [AWS Assurance](https://docs.aws.amazon.com/assurance/latest/userguide/what-is-service.html)
that express APRA **CPS 234** (Information Security) and **CPS 230** (Operational
Risk Management) as controls you can assess your AWS estate against. Import them
as-is, or fork them as the starting point for your own.

> *This AWS Sample is provided for informational and educational purposes only and does not constitute legal or other professional advice. It is provided "as is", without any representations or warranties of any kind, express or implied, including as to accuracy, completeness or fitness for a particular purpose. To the maximum extent permitted by law, AWS excludes all liability for any loss or damage arising from the use of, or reliance on, this AWS Sample. Using this AWS Sample does not make an organisation compliant with APRA CPS 230, CPS 234 or any other standard, and APRA has not reviewed or endorsed it. You are solely responsible for ensuring that your use complies with all applicable laws, regulations and third-party terms and should consult your own advisers. APRA prudential standards are © Australian Prudential Regulation Authority and are used under the Creative Commons Attribution 4.0 International licence.*

## What this is

Two AWS Assurance custom frameworks that map APRA CPS 234 (Information Security)
and CPS 230 (Operational Risk Management) to controls AWS Assurance can assess.
Import a framework to assess your AWS estate against the standard, or fork it as a
starting point for your own.

- **Shared responsibility.** AWS evidences security *of* the cloud; you own
  security *in* the cloud, and all scoping, materiality, and risk judgments.
- **You keep the judgment.** The frameworks assess configuration and collect
  evidence; whether a control is sufficient for your risk is your decision.
  Importing them does not make you compliant (see the disclaimer above).

## What's included

| File | Framework |
|---|---|
| `cps-234.json` | APRA CPS 234 Information Security |
| `cps-230.json` | APRA CPS 230 Operational Risk Management |

Each file defines control groups, controls, requirements, workflow types, and the
AWS Assurance control intents that drive automated evaluation.

## Coverage at a glance

**CPS 234: 9 groups, 47 controls, 106 requirements.** Scan-led: the technical
Implementation-of-controls section is mostly automated.

| Group | Covers | Evaluation |
|---|---|---|
| RR | Board accountability and defined security roles | attest |
| CAP | Security capability, including third parties | attest |
| POL | Policy framework and org-level enforcement guardrails | attest + scan |
| ACL | Inventory and classification of information assets, including AI models and agents | scan + attest |
| IC | Technical controls: identity, encryption, network, hardening, vulnerability and patch, change control, malware, data protection, plus AI guardrails, memory, and lineage, and AWS/third-party assurance | mostly scan |
| IM | Threat and AI-adversarial detection, security-activity monitoring, incident response | scan + attest |
| TEST | Systematic control-testing program | attest + scan |
| IA | Audit logging and internal-audit review | scan + attest |
| NOT | Notification readiness and the 72-hour / 10-business-day APRA notifications | scan + attest |

**CPS 230: 8 groups, 40 controls, 95 requirements.** Governance-led: automated
evidence concentrates in business continuity; the rest is attested.

| Group | Covers | Evaluation |
|---|---|---|
| RMF | Operational risk management framework and resilience principles | attest |
| RR | Board and senior-manager accountability for operational risk | attest |
| ORM | Managing the full range of operational risks, including AI and technology | attest |
| ORP | Operational risk profile, scenario analysis, pre-service assessment | attest |
| ORC | Designing, testing, and remediating controls | attest |
| ORI | Incident identification and APRA notification | attest |
| BC | Business continuity: resilient architecture, backup and disaster recovery, and resilience testing (scan), plus the critical-operations register, tolerances, the BCP, and internal-audit review (attest) | scan + attest |
| SP | Service-provider policy, register, agreements, and monitoring, including AWS as a material service provider | attest |

CPS 230 relies on CPS 234 for information security and does not restate it, so
use the two together.

## How coverage works

Every control has one evaluation style:

- **Automated scan:** scored entirely by scanning your AWS resources against
  AWS-maintained control intents. Nothing to upload.
- **Hybrid:** the scan answers the technical requirements; you upload evidence
  for the rest.
- **Document (attest):** no scan; scored from documents you upload, such as
  policies, approvals, and assurance reports.

A control whose underlying service isn't in your account is assessed **not
applicable** automatically and left out of your readiness score. It is not a
failure. So a framework scores against what you actually run.

## Applies to AI and agents

APRA treats its existing standards as applying to AI rather than issuing AI-specific
ones. These frameworks follow suit: AI models and agents are information assets and
software, so the existing controls reach them, and dedicated controls assess AI
model and agent inventory (ACL), guardrails and evaluation, agent-memory protection
and training-data lineage (IC), and AI-adversarial threat detection (IM).

## How to adopt

1. Set up an AWS Assurance environment and a project. See
   [Getting started](https://docs.aws.amazon.com/assurance/latest/userguide/getting-started.html).
2. Create the framework from the JSON. The fields map directly to the AWS Assurance
   API: `CreateFramework`, then `CreateControlGroup` and `CreateControl` for each
   group and control, then `PublishFramework`. See
   [Custom frameworks and controls](https://docs.aws.amazon.com/assurance/latest/userguide/custom-frameworks.html).
   The web application can also build a framework from an uploaded document.
3. Enable the framework in your project (`EnableFramework`). AWS Assurance assesses
   the automated controls against your in-scope resources.
4. Review results, upload evidence for the document requirements, and mark any
   control not applicable (with a justification) where it genuinely doesn't apply.

Publishing locks a framework version; to change controls, create a new version.

## How references work

Each control names the enforceable **Standard** and, separately, the supporting
**Guidance**, for example `Standard (enforceable): CPS 234 para 21-22. Guidance:
CPG 234 - Implementation of controls`. CPS is the binding standard and takes
precedence; CPG is informative and cited at section or attachment level.

## Extending the frameworks

If you fork a framework, follow the conventions the files already use so your changes score consistently:

- **Control group:** one CPS section, for example IC for CPS 234 para 21-22.
- **Control:** one coherent duty within that section.
- **Requirement:** the unit that gets scored. Each APRA obligation becomes one or more requirements. Where an obligation contains a list, each item is its own requirement under the same control.
- **Control intents:** attach only to requirements AWS Assurance can scan. Document requirements have none.
- **Guidance (CPG):** cited in the control description and never scored.

Keep the `Standard (enforceable): ... Guidance: ...` reference on every control you add or split, so each control still traces back to its source paragraphs.

## Licensing and attribution

- The sample code and framework definitions are licensed MIT-0 (see `LICENSE`).
- APRA prudential standards are © Australian Prudential Regulation Authority and
  are used under the Creative Commons Attribution 4.0 International licence. See
  `THIRD-PARTY-LICENSES`. APRA has not reviewed or endorsed this sample.
