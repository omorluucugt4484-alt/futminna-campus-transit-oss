# Business and Sustainability Plan

## 1. Context
Target customers are Nigerian universities, starting with a pilot proposal for FUT Minna. Constraints include unreliable power and internet, costly mobile data, limited campus IT staff, slow procurement and naira exchange-rate risk.

## 2. Strategy A: Open-Core
The core (tracking API, mobile client, routes and arrival times) is free under AGPLv3. Enterprise modules are sold under a commercial license:
- Single sign-on (SSO) with university accounts
- Audit logs
- High-availability clustering
- Advanced fleet analytics

**Strengths:** recurring license income; universities can host on their own servers and keep data locally.
**Weaknesses:** few universities may need enterprise features at first; each installation is costly to support; the community may feel useful features are being withheld.

## 3. Strategy B: Managed SaaS and support
We host and operate the platform for each university for an annual fee, covering updates, backups, monitoring, a service level agreement (SLA), training and custom integrations.

**Strengths:** little IT work for the university; one shared system is cheaper to maintain; all code can stay open.
**Weaknesses:** we carry hosting costs and uptime risk; dependence on reliable internet; others may host the same code and compete.

## 4. Comparison
| Criterion | Open-Core | Managed SaaS |
|---|---|---|
| Time to first income | Slow | Faster |
| Campus IT skill needed | High | Low |
| Our operating cost | Lower | Higher |
| Community trust | At risk if features are gated | Easier to keep |
| Data control by university | High | Depends on contract |

## 5. Recommendation
Start with **Managed SaaS and support**. Add dual licensing for institutions that want to modify and host the software without AGPL obligations. Consider Open-Core enterprise modules only when customers ask for SSO, audit logs or clustering.

### Illustrative annual pricing
These are planning assumptions, not market research. They must be tested against real hosting quotes and university interviews.

| Plan | Includes | Price per university |
|---|---|---|
| Community | Self-hosted, community support | Free |
| Managed | Hosting, updates, backups, email support | ₦1,500,000 |
| Enterprise | Managed plus SLA, SSO, audit logs, high availability, training | ₦4,000,000 |

Custom integrations are quoted separately.

### Rollout
1. Months 1 to 3: build the minimum product.
2. Months 4 to 6: pilot on one campus.
3. Months 7 to 12: convert the pilot to a paid plan and approach two more universities.

### Break-even estimate (Managed plan)
These figures are planning assumptions to be checked against real quotes.

| Item | Per year |
|---|---|
| Revenue per university | ₦1,500,000 |
| Hosting and maps per university | ₦400,000 |
| Support and training per university | ₦500,000 |
| Contribution per university | ₦600,000 |
| Shared fixed costs (development and administration) | ₦1,800,000 |

Break-even is ₦1,800,000 ÷ ₦600,000 = **3 paying universities**. This requires converting the pilot and signing both of the other universities approached. Year-one income will be lower because of the build and pilot period, so initial funding such as a grant or sponsorship is needed.

## 6. IP protection
- AGPLv3 requires those who offer a modified version over a network to make its source available to users.
- A CLA gives the maintainer the rights needed for dual licensing.
- The project name and logo should be registered as trademarks in Nigeria.
- Third-party dependencies must have compatible licenses.
- Ownership should be checked against university IP policy before commercial use.

## 7. Community trust and data protection
- Features already released as open source will not be moved behind a paywall.
- Security fixes are free for everyone.
- Roadmap and decisions are discussed publicly.
- Universities can export their data and move to self-hosting.
- Location data is handled in line with the Nigeria Data Protection Act 2023: collect only what is needed, limit retention and control access. Passenger tracking is not required.

## 8. Risks
| Risk | Response |
|---|---|
| Power or network outages | Cloud hosting, offline caching, low-data mode |
| Late payment | Annual agreements with staged invoicing |
| Single maintainer | Document everything and recruit student contributors |
| A competitor hosts our code | Compete on support, local knowledge and trademark |
