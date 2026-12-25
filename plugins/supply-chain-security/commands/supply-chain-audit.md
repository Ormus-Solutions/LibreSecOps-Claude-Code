---
description: "Audit a project's dependencies for known vulnerabilities, license risk, integrity issues, and maintainer health, optionally generating an SBOM."
argument-hint: "[--sbom] [--format spdx|cyclonedx] [--deep]"
---

# /supply-chain-audit

> Audit a project's dependencies for known vulnerabilities, license risks, integrity issues, and supply chain health.

## Trigger

Use when you need to assess the security posture of a project's dependency tree. Appropriate for:

- Pre-release security review
- Onboarding to a new codebase
- Periodic dependency hygiene checks
- Compliance requirements (EO 14028, NIS2, FDA cybersecurity)
- After a public supply chain incident to check exposure

## Input

The command operates on the current project directory. It needs:

- **Required**: At least one package manager lockfile or manifest (package-lock.json, yarn.lock, pnpm-lock.yaml, Cargo.lock, go.sum, requirements.txt, poetry.lock, Gemfile.lock, composer.lock, pom.xml, build.gradle)
- **Optional flag**: `--sbom` -- generate a full SBOM in addition to the audit report
- **Optional flag**: `--format [spdx|cyclonedx]` -- SBOM output format (default: CycloneDX 1.5)
- **Optional flag**: `--deep` -- include maintainer health analysis and typosquatting checks (slower, more thorough)

## Process

1. **Ecosystem Detection**: Scan the project root and subdirectories for package manager lockfiles and manifests. Identify all ecosystems in use (monorepos often use multiple).

2. **Dependency Tree Mapping**: Parse lockfiles to build the complete dependency tree including all transitive dependencies. Count direct vs. transitive. Identify maximum depth.

3. **Package Existence Check**: Look up each direct dependency by name on the registry of its ecosystem. AI coding tools can suggest package names that were never published, and an attacker can later register such a name (slopsquatting).
   - npm: `npm view <name> name` prints the name and exits 0 for a known package; for an unknown one it fails with `E404` and exits 1
   - PyPI: `curl -s -o /dev/null -w '%{http_code}' https://pypi.org/pypi/<name>/json` prints `200` for a known project and `404` for an unknown one
   - Flag every name the registry does not know as a possible AI-hallucinated package, and name the manifest line that declares it
   - npm's `E404` text says the package "could not be found or you do not have permission to access it", so check the project's registry configuration (private scopes, a private index) before calling a name unknown
   - Limit: this step only finds names the registry does not know. A name that exists can still be a squatted or malicious package; the Integrity Checks step (with `--deep`) covers that case

4. **Vulnerability Scan**: Cross-reference every dependency and version against:
   - National Vulnerability Database (NVD)
   - OSV (Open Source Vulnerabilities)
   - GitHub Advisory Database
   - CISA Known Exploited Vulnerabilities catalog

5. **Severity Prioritization**: For each finding, assess:
   - CVSS v3.1 base score
   - EPSS (Exploit Prediction Scoring System) probability
   - CISA KEV status (actively exploited in the wild)
   - Whether the vulnerable code path is reachable from the project

6. **License Analysis**: Check each dependency's declared license against:
   - SPDX license identifier validity
   - Copyleft vs. permissive classification
   - License compatibility with the project's own license
   - Missing or ambiguous license declarations

7. **Integrity Checks** (with `--deep`):
   - Check for known typosquatting patterns
   - Verify provenance attestations where available
   - Flag packages with suspicious install scripts
   - Assess maintainer activity and bus factor

8. **SBOM Generation** (with `--sbom`):
   - Generate machine-readable SBOM in the specified format
   - Include all required fields per the standard
   - Embed vulnerability information as VEX (Vulnerability Exploitability eXchange) where applicable

9. **Report Generation**: Compile all findings into a prioritized, actionable report.

## Output

```
# Supply Chain Audit Report
Generated: [timestamp]
Project: [name from manifest]

## Summary
| Metric | Count |
|--------|-------|
| Direct dependencies | X |
| Transitive dependencies | X |
| Total unique packages | X |
| Critical vulnerabilities | X |
| High vulnerabilities | X |
| Medium vulnerabilities | X |
| Low vulnerabilities | X |
| License issues | X |
| Integrity concerns | X |
| Names unknown to the registry | X |

## Unknown Package Names
| Package | Ecosystem | Declared in | Lookup result |
|---------|-----------|-------------|---------------|
| [name] | npm | package.json | E404 -- possible AI-hallucinated package |
| [name] | PyPI | requirements.txt | 404 -- possible AI-hallucinated package |

## Critical & High Findings

### [CVE-XXXX-XXXXX] [Package name]@[version]
- **Severity**: Critical (CVSS 9.8)
- **EPSS**: 87.3% probability of exploitation in next 30 days
- **CISA KEV**: Yes -- actively exploited
- **Introduced via**: [direct dependency] -> [transitive chain]
- **Reachable**: Yes -- called from src/api/handler.ts:42
- **Description**: [brief vulnerability description]
- **Fix**: Upgrade [package] to >= [fixed version]
- **Workaround**: [if no fix available]

[...additional findings...]

## License Summary
| License | Count | Risk |
|---------|-------|------|
| MIT | X | None |
| Apache-2.0 | X | None |
| GPL-3.0 | X | Copyleft -- review required |
| UNLICENSED | X | Unknown -- investigate |

## Dependency Health (--deep only)
[Unmaintained packages, single-maintainer risks, archived repositories]

## Recommendations
1. [Highest priority action]
2. [Second priority action]
3. [...]

## SBOM Location (--sbom only)
Output: ./sbom.[spdx.json|cdx.json]
```
