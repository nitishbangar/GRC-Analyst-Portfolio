# 02 – SOC 2 Controls Gap Assessment

**Scenario:** After the risk assessment (Project 01), I compared MapleCloud's current security controls against SOC 2 to find what is missing before its first SOC 2 Type I audit. Each control is also mapped to ISO 27001:2022 and NIST CSF 2.0.

> Simulation using fictional data. Not a real company or audit.

📄 **File:**
- [MapleCloud-SOC2-Gap-Assessment.csv](MapleCloud-SOC2-Gap-Assessment.csv) – full gap assessment (22 controls)

## Method

- Selected 22 key controls from the SOC 2 Common Criteria (CC1–CC9)
- For each control: what an auditor expects vs. what MapleCloud does today
- Status: **Met** (fully in place) · **Partial** (exists but incomplete) · **Not met** (nothing in place)
- Each gap is linked to a risk from Project 01 and mapped to **ISO 27001:2022 Annex A** and **NIST CSF 2.0**, so one fix covers all three frameworks
- Each gap has a remediation, owner and target date, matching the risk register

## Results

| Status | Controls |
|---|---|
| ✅ Met | 0 |
| 🟡 Partial | 16 |
| 🔴 Not met | 6 |
| **Total** | **22** |

## Not met controls

| ID | Control | Owner | Target |
|---|---|---|---|
| C-04 | Security awareness training | Junior GRC Analyst | 6 months |
| C-11 | Least privilege and access reviews | Junior GRC Analyst; CTO | 4 months |
| C-16 | Vulnerability management (SBOM) | CTO | 6 months |
| C-18 | Incident response | Junior GRC Analyst and CTO | 4 months |
| C-21 | Vendor risk management | Junior GRC Analyst | 6 months |
| C-22 | Business continuity and disaster recovery | Junior GRC Analyst; IT Manager | 4 months |

## Key findings

1. **Most controls exist but are informal.** 16 of 22 are Partial: things are done, but not written down, approved, reviewed or recorded. Auditors need proof.
2. **Access control is the weakest area.** All 5 access controls (MFA, provisioning, leavers, least privilege, admin access) have gaps.
3. **No plans for bad days.** There is no incident response, BC/DR or vendor review process, and these are all Not met.
