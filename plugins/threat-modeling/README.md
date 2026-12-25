# Threat Modeling

> STRIDE methodology, attack trees, MITRE ATT&CK mapping, abuse-case analysis. The discipline of asking "what could go wrong here?" systematically, not ad-hoc.

## Install

```
/plugin install threat-modeling --marketplace Ormus-Solutions/LibreSecOps-Claude-Code
```

From a terminal: `claude plugin install threat-modeling --marketplace Ormus-Solutions/LibreSecOps-Claude-Code`. Once installed, its command runs under the plugin's name: `/threat-modeling:threat-model`.

## Overview

Threat modeling is the security practice with the highest leverage per hour. A 4-hour threat modeling session on a new feature surfaces issues that would otherwise leak through to production and be discovered by an attacker or auditor. This plugin encodes structured methodologies (STRIDE, PASTA, attack trees, MITRE ATT&CK) so the agent reasons about threats systematically.

## Contents

### Agents

| Agent | File | Purpose |
|-------|------|---------|
| Attack Tree Builder | `agents/attack-tree-builder.md` | Decomposes one concrete attacker objective into an annotated AND/OR attack tree with cost, skill, and detection estimates. Finds the cheapest and the uncontrolled paths, maps nodes to MITRE ATT&CK, and recommends controls. |
| Threat Modeler | `agents/threat-modeler.md` | Builds a structured threat model for a feature, an architecture change, or a pre-launch or audit review: trust boundaries, data flows, a STRIDE walk, DREAD or CVSS ranking, verifiable mitigations, and detection plans for accepted risks. |

### Commands

| Command | File | Purpose |
|---------|------|---------|
| `/threat-modeling:threat-model` | `commands/threat-model.md` | Produces a structured threat model for the described system or feature: scope, data flows, STRIDE threats ranked by DREAD, mitigations, accepted risks, and open questions. |

### Skills

| Skill | Directory | Purpose |
|-------|-----------|---------|
| Attack Trees | `skills/attack-trees/SKILL.md` | Attack tree methodology: notation, AND/OR decomposition, reusable tree templates, path analysis, and using trees to make defense decisions. |
| STRIDE Methodology | `skills/stride-methodology/SKILL.md` | STRIDE-per-element analysis with threat catalogs and mitigation patterns for web applications, APIs, databases, message queues, and cloud services, plus an incremental threat modeling process. |
| Threat Modeling | `skills/threat-modeling/SKILL.md` | Compact checklist reference: STRIDE and DREAD summaries, a trust boundary checklist, common STRIDE threats per component, frequent MITRE ATT&CK techniques, example attack trees, and a catalog of common threat modeling mistakes. |

## Key capabilities

- **STRIDE methodology**: Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege per data flow
- **Attack tree construction**: root attacker goal → AND/OR decomposition → leaf attack steps with cost/skill estimates
- **MITRE ATT&CK mapping**: identified threats mapped to TTPs for detection planning
- **Abuse case enumeration**: "what could a malicious user/insider/competitor/state actor do?"
- **Risk scoring**: DREAD or CVSS-derived risk per threat
- **Mitigation design**: pair each threat with concrete controls + verification

## When to use

- New feature design (do this BEFORE coding, not after)
- Pre-launch security review
- Post-incident retrospective ("we missed this; build threat-modeling muscle so we don't miss it next time")
- Architecture changes (auth migration, data store migration)
- Compliance audits (SOC 2 + ISO 27001 expect documented threat models)

## When NOT to use

- Bug fixes (overkill)
- Documentation changes
- Trivial UI work without security impact

## Compatibility

- Any tech stack
- Any cloud provider (cloud-specific threats covered in cloud-security-* plugins)
- Compliance frameworks: maps to SOC 2 CC4 (Risk Assessment), ISO 27001 A.6 (Information Security Policies)
