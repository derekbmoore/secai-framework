# SecAI Framework

**Security Assessment AI-Assisted Framework for Azure Enterprise Environments**

Version: 2.0  
Last Updated: October 17, 2025  
Status: Production Ready

---

## 🎯 Overview

The **SecAI Framework** is a comprehensive, systematic approach to assessing the security posture of enterprise Azure tenants, particularly during transitions from Cloud Service Provider (CSP) management to Microsoft Customer Agreement (MCA) with Azure Landing Zones.

### Purpose

This framework enables security architects and teams to:
- **Assess** the current security state of Azure tenants with 34+ subscriptions
- **Document** configurations, processes, and adherence to best practices
- **Identify** gaps during CSP-to-MCA transitions
- **Evidence** compliance across 12 security domains
- **Report** findings to stakeholders with actionable recommendations

### Key Differentiator

Unlike configuration-only assessments, the SecAI Framework evaluates **three critical dimensions**:

1. **Configuration** - Technical settings, policies, and resource deployments
2. **Process** - Operational procedures, workflows, and governance
3. **Best Practices** - Industry standards, compliance frameworks, and security principles

---

## 📋 Framework Components

### 1. Data Collection (PowerShell + Azure CLI)

Automated scripts that gather comprehensive security data using:
- Azure CLI commands
- Microsoft Resource Graph queries
- Azure Policy evaluations
- RBAC and IAM assessments

**Coverage:**
- Management Groups & Subscriptions
- Resources & Inventory (5,000+ resources)
- Network Security (VNets, NSGs, Firewalls, Load Balancers)
- Identity & Access (RBAC, PIM, Service Principals)
- Data Protection (Storage, Key Vaults, SQL)
- Logging & Threat Detection (Log Analytics, Sentinel)
- Backup & Recovery
- Security Posture (Defender for Cloud, Secure Score)
- Azure Firewalls & Load Balancers
- Private Endpoints & Network Architecture

### 2. Data Transformation (Python)

Python scripts that transform raw JSON data into structured formats:
- Parse and normalize Azure API responses
- Calculate metrics and aggregations
- Generate CSV files for analysis
- Map evidence to compliance frameworks

### 3. Analysis & Reporting

Multi-format reporting capabilities:
- **HTML Dashboards** - Interactive team-specific views
- **Excel Workbook** - Azure_Framework_2025.xlsx with 12 security domains
- **CSV Exports** - For integration with other tools
- **Power BI** (Roadmap) - Comprehensive visual analytics

### 4. Assessment Matrix

Structured evaluation across **12 Security Domains**:

1. **Identity and Access Management** - RBAC, PIM, Entra ID
2. **Network Security** - VNets, NSGs, Firewalls, Load Balancers
3. **Data Protection** - Encryption, Key Vaults, Storage Security
4. **Threat Detection** - Defender for Cloud, Sentinel
5. **Logging and Monitoring** - Log Analytics, Diagnostic Settings
6. **Backup and Recovery** - Recovery Vaults, Backup Policies
7. **Compliance and Governance** - Azure Policy, Regulatory Standards
8. **Vulnerability Management** - Security Assessments, Secure Score
9. **Application Security** - App Services, Container Security
10. **DevSecOps** - CI/CD Security, IaC Scanning
11. **Incident Response** - Playbooks, Response Plans
12. **Business Continuity** - DR Plans, High Availability

---

## 🚀 Quick Start

### Prerequisites

- **Azure CLI** installed and authenticated
- **PowerShell 5.1+** (Windows) or **PowerShell Core 7+** (macOS/Linux)
- **Python 3.8+** with standard libraries
- **Azure Permissions:**
  - Reader role at tenant root (for discovery)
  - Policy Reader at Management Groups/Subscriptions
  - Privileged Identity Management (PIM) access for full RBAC data

### Step 1: Authenticate

```powershell
cd SecAI-Framework/2-Scripts/Collection
.\00_login.ps1
```

### Step 2: Discover Scope

```powershell
.\01_scope_discovery.ps1
```

This creates `scope.json` with all management groups and subscriptions.

### Step 3: Run Collection Scripts

Execute scripts in order (01-09):

```powershell
# Foundation
.\02_inventory.ps1              # Resources, Resource Groups

# Security Assessment
.\03_policies_and_defender.ps1  # Policies, Defender for Cloud
.\04_identity_and_privileged_NO_AD_BYPASS_SSL.ps1  # RBAC, Identity
.\05_network_security.ps1       # Networks, Firewalls, Load Balancers
.\06_data_protection.ps1        # Storage, Key Vaults, SQL
.\07_logging_threat_detection.ps1  # Logging, Sentinel
.\08_backup_recovery.ps1        # Backup Vaults, Policies
.\09_posture_vulnerability.ps1  # Secure Score, Assessments
```

**Estimated Total Time:** 3-4 hours for 34 subscriptions

### Step 4: Count Evidence

```powershell
cd ../
python Collection/10_evidence_counter.py
```

### Step 5: Transform Data

```powershell
python Transformation/11_transform_security.py
python Transformation/12_transform_inventory.py
python Transformation/13_transform_rbac.py
python Transformation/14_transform_network.py
python Transformation/15_transform_data_protection.py
python Transformation/16_transform_logging.py
python Transformation/17_transform_policies.py
```

### Step 6: Analyze

```powershell
python Analysis/18_analyze_top_risks.py
python Analysis/19_analyze_subscription_comparison.py
```

### Step 7: Review Reports

Open the generated reports:
- `5-Reports/SECURITY_TEAM_ACTION_DASHBOARD.html`
- `5-Reports/NETWORK_TEAM_FINDINGS.html`
- `5-Reports/IDENTITY_TEAM_RBAC_REVIEW.html`
- `5-Reports/EXECUTIVE_SUMMARY_REPORT.html`

---

## 📁 Directory Structure

```
SecAI-Framework/
├── 1-Documentation/           # All framework and assessment documentation
│   ├── README.md
│   ├── EXECUTION_GUIDE.md
│   ├── FRAMEWORK_OVERVIEW.md
│   ├── CONFIGURATION_ASSESSMENT.md
│   ├── PROCESS_ASSESSMENT.md
│   ├── BEST_PRACTICES_ASSESSMENT.md
│   ├── SSL_PROXY_ISSUE_REPORT.md
│   └── [All other documentation]
│
├── 2-Scripts/                 # All automation scripts
│   ├── Collection/            # PowerShell data collection (00-10)
│   │   ├── 00_login.ps1
│   │   ├── 01_scope_discovery.ps1
│   │   ├── 02_inventory.ps1
│   │   ├── 03_policies_and_defender.ps1
│   │   ├── 04_identity_and_privileged_NO_AD_BYPASS_SSL.ps1
│   │   ├── 05_network_security.ps1        # Includes Azure Firewalls + Load Balancers
│   │   ├── 06_data_protection.ps1
│   │   ├── 07_logging_threat_detection.ps1
│   │   ├── 08_backup_recovery.ps1
│   │   ├── 09_posture_vulnerability.ps1
│   │   └── 10_evidence_counter.py
│   │
│   ├── Transformation/        # Python data transformation (11-17)
│   │   ├── 11_transform_security.py
│   │   ├── 12_transform_inventory.py
│   │   ├── 13_transform_rbac.py
│   │   ├── 14_transform_network.py
│   │   ├── 15_transform_data_protection.py
│   │   ├── 16_transform_logging.py
│   │   └── 17_transform_policies.py
│   │
│   └── Analysis/              # Python analysis & reporting (18-19)
│       ├── 18_analyze_top_risks.py
│       └── 19_analyze_subscription_comparison.py
│
├── 3-Data/                    # All data files
│   ├── Input/                 # Customer-specific input data (kept in secure environment)
│   └── Output/                # Generated JSON/CSV files (800+ files)
│       ├── scope.json
│       ├── subscriptions.json
│       ├── management_groups.json
│       ├── {subscription}_*.json
│       └── evidence_counts.csv
│
├── 4-Templates/               # Assessment templates and frameworks
│   ├── assessment_matrix.csv
│   ├── excel_sheet_names.txt
│   └── Azure_Framework_2025.xlsx    # Master assessment workbook
│
├── 5-Reports/                 # Generated reports and dashboards
│   ├── EXECUTIVE_SUMMARY_REPORT.html
│   ├── SECURITY_TEAM_ACTION_DASHBOARD.html
│   ├── NETWORK_TEAM_FINDINGS.html
│   └── IDENTITY_TEAM_RBAC_REVIEW.html
│
└── Archive/                   # Historical files and old versions
    ├── archive/               # Original project files
    └── Old-Workspace-Files/   # Deprecated materials
```

---

## 🔐 Security Considerations

### Data Sanitization

This framework is designed to be **customer-agnostic**:
- No customer-specific data in the framework repository
- All customer data remains in secure SharePoint/OneDrive
- Scripts are sanitized and portable
- Documentation uses generic examples

### SSL Proxy Issues

In corporate environments with SSL-inspecting proxies:

```powershell
# Enable SSL bypass (temporary workaround)
$env:AZURE_CLI_DISABLE_CONNECTION_VERIFICATION = "1"
```

**Note:** This is only for trusted corporate networks. Long-term solution: Install corporate proxy certificate in Azure CLI.

See `1-Documentation/SSL_PROXY_ISSUE_REPORT.md` for details.

### Privileged Access

- **PIM (Privileged Identity Management)** access required
- **8-hour maximum** window per request
- Re-authentication needed for each session
- Document all privileged access in audit logs

---

## 📊 Three-Dimensional Assessment

### 1. Configuration Assessment

**What:** Technical settings, resource configurations, policy assignments

**How:** Automated data collection via Azure CLI and Resource Graph

**Evidence:**
- Azure Policy assignments and compliance
- Resource configurations (NSGs, firewalls, storage)
- RBAC role assignments
- Network architecture
- Encryption settings

**Output:** JSON files, CSV exports, configuration matrices

---

### 2. Process Assessment

**What:** Operational procedures, workflows, change management, governance

**How:** Interviews, documentation review, runbook analysis

**Evidence:**
- Change management procedures
- Incident response playbooks
- Backup and recovery processes
- Access request workflows
- Security review procedures
- Approval workflows

**Output:** Process maturity ratings, gap analysis, recommendations

**Key Questions:**
- How are changes approved and deployed?
- What is the incident response procedure?
- How is access provisioned and deprovisioned?
- Who reviews security alerts and how often?
- What is the patching cadence?

---

### 3. Best Practices Assessment

**What:** Alignment with industry standards and security frameworks

**How:** Comparative analysis against benchmarks

**Frameworks:**
- **CIS Azure Foundations Benchmark**
- **NIST Cybersecurity Framework**
- **Azure Well-Architected Framework** (Security Pillar)
- **Microsoft Cloud Security Benchmark**
- **ISO 27001 Controls**
- **HIPAA/PCI-DSS** (if applicable)

**Evidence:**
- Compliance dashboard from Defender for Cloud
- CIS benchmark compliance percentage
- Security control coverage matrices
- Gap analysis reports

**Output:** Compliance scorecards, control mappings, remediation roadmaps

---

## 🎓 Use Cases

### CSP to MCA Migration

**Challenge:** Moving from CSP subscriptions (in tenant root, no policies) to MCA subscriptions (with Azure Landing Zones and ~1,000 Defender policies)

**Solution:**
1. Collect current state from CSP subscriptions
2. Identify policy gaps vs. MCA target state
3. Document remediation actions
4. Provide migration roadmap

### Multi-Subscription Enterprise Assessment

**Challenge:** 34+ subscriptions across dev, test, UAT, prod environments with inconsistent configurations

**Solution:**
1. Inventory all subscriptions and resources
2. Compare configurations across environments
3. Identify security drift and non-compliance
4. Standardize security baselines

### Landing Zone Readiness

**Challenge:** Ensuring new Azure Landing Zones meet security requirements before production workloads

**Solution:**
1. Assess current hub-spoke architecture
2. Validate network segmentation (VNets, NSGs, firewalls)
3. Verify policy assignments and governance
4. Confirm logging, monitoring, and backup coverage

### Active-Active Edge Firewall Discovery

**Challenge:** Discovering Palo Alto firewalls in load balancer sandwich configuration at the edge

**Solution:**
- Enhanced script 05 now discovers Azure Load Balancers
- Collects load balancer configurations and backend pools
- Identifies edge firewall architectures

---

## 📈 Reporting Capabilities

### HTML Dashboards

Role-based views for different teams:
- **Executive Summary** - High-level risks and recommendations
- **Security Team Dashboard** - Action items across all domains
- **Network Team Findings** - Network security configurations
- **Identity Team Review** - RBAC and access management

**Advantage:** Quick visual review, no scrolling required for key metrics

**Limitation:** Information "below the fold" requires page scrolling

### Excel Workbook

**Azure_Framework_2025.xlsx** includes:
- 12 security domain worksheets
- Assessment questions matrix
- Evidence tracking
- Compliance scoring
- Pivot tables and charts

**Advantage:** Comprehensive, customizable, shareable

**Limitation:** Manual data entry for some fields

### Power BI (Roadmap)

**Future Enhancement:** Unified Power BI Desktop dashboard

**Benefits:**
- All information in one interactive view
- Drill-down capabilities
- Real-time filtering
- Export to PDF/PowerPoint
- No "below the fold" limitations

**Status:** Planned for future release

---

## 🛠️ Troubleshooting

### Common Issues

#### 1. SSL Certificate Errors

**Symptom:** `InsecureRequestWarning` or certificate verification failures

**Solution:**
```powershell
$env:AZURE_CLI_DISABLE_CONNECTION_VERIFICATION = "1"
```

See: `1-Documentation/SSL_PROXY_ISSUE_REPORT.md`

#### 2. PIM Access Expired

**Symptom:** "Insufficient permissions" errors during script execution

**Solution:**
1. Request PIM elevation (8-hour window)
2. Re-run `.\00_login.ps1`
3. Continue with interrupted script

#### 3. Management Group Mapping Failures

**Symptom:** 0 subscriptions mapped to management groups

**Solution:**
- Request "Management Group Reader" role
- See: `1-Documentation/PERMISSION_REQUEST_TEMPLATE.md`

#### 4. Script Appears Frozen

**Symptom:** No output for several minutes

**Solution:**
- Scripts show progress: `[X/34] Processing...`
- Network and policy scripts take longest (1-2 hours)
- Be patient, check for progress counter

---

## 📞 Support & Contributions

### Documentation

All documentation is in `1-Documentation/`:
- `EXECUTION_GUIDE.md` - Detailed step-by-step instructions
- `SCRIPT_REVIEW.md` - Technical script analysis
- `FIXES_APPLIED.md` - Changelog and bug fixes
- `POWERSHELL_README.md` - PowerShell usage guide

### Known Limitations

1. **Azure AD Queries:** May be slow for large tenants (10+ min)
2. **Management Group Access:** Requires additional permissions
3. **Defender for Cloud:** Free tier has limited data
4. **HTML Reports:** Information requires scrolling and multiple pages

### Roadmap

- [ ] Power BI dashboard integration
- [ ] Automated report generation
- [ ] Azure DevOps pipeline integration
- [ ] GitHub Actions workflow
- [ ] Real-time monitoring integration
- [ ] Compliance framework expansion (NIST 800-53, FedRAMP)

---

## 📜 License & Usage

### Usage Guidelines

This framework is designed for:
- **Enterprise security assessments**
- **Azure tenant security reviews**
- **CSP to MCA migration planning**
- **Landing Zone validation**
- **Compliance audits**

### Customer Data

**IMPORTANT:** 
- Keep this framework **sanitized** (no customer data)
- Customer data remains in secure customer environment (SharePoint/OneDrive)
- Use generic examples in documentation
- Sanitize any screenshots or examples

---

## 🏆 Success Metrics

After completing a SecAI Framework assessment, you will have:

- ✅ **Complete inventory** of all Azure resources across 34+ subscriptions
- ✅ **Evidence** for 12 security domains with 800+ data files
- ✅ **Configuration assessment** across network, identity, data protection
- ✅ **Process evaluation** of operational security procedures
- ✅ **Best practices alignment** with CIS, NIST, and Azure benchmarks
- ✅ **Gap analysis** with prioritized remediation actions
- ✅ **Executive report** with findings and recommendations
- ✅ **Team-specific dashboards** for security, network, and identity teams
- ✅ **Compliance tracking** in Excel workbook
- ✅ **Migration roadmap** for CSP to MCA transition

---

## 🎯 Next Steps

1. **Review** `1-Documentation/EXECUTION_GUIDE.md`
2. **Set up** Azure CLI and authenticate
3. **Request** PIM access (8-hour window)
4. **Run** collection scripts (01-09)
5. **Transform** data with Python scripts (11-17)
6. **Analyze** with analysis scripts (18-19)
7. **Generate** reports and dashboards
8. **Present** findings to stakeholders

---

**Framework Version:** 2.0  
**Last Updated:** October 17, 2025  
**Maintained By:** Security Architecture Team  
**Status:** ✅ Production Ready

---

## 📧 Contact

For questions, issues, or contributions, refer to project documentation or contact the Security Architecture team.

**Remember:** Security first. Always. 🛡️

