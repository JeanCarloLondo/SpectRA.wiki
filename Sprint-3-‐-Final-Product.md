# Third version of the Business Plan

## 8. Risks & Contingencies

Below we identify the principal risks that could affect SpectRA’s implementation or success, with proposed mitigations and contingency plans. The list is ordered roughly by priority for the Sprint 3/final delivery.

### Risk Management Plan

| **Risk** | **Description** | **Likelihood** | **Impact** | **Mitigation** | **Contingency Plan** |
|-----------|----------------|----------------|-------------|----------------|----------------------|
| **ML recognition accuracy too low** | The computer-vision model does not reach the target accuracy (>90%) for many campus buildings (currently ~70% for Building 19). | High | **High** — affects core product value and user trust. | Expand training dataset; add data augmentation; refine labeling; adopt transfer learning; run more offline validation. | If accuracy cannot be improved before release, limit recognition to a smaller validated set of buildings and present a clear “limited coverage” mode. Plan a focused dataset-collection sprint after pilot. |
| **App performance & battery/thermal issues on target devices** | AR + ML can be CPU/GPU intensive, causing low FPS, crashes, or battery drain on older phones. | Medium | **High** — leads to poor UX and negative adoption. | Profile and optimize (reduce model size, lower render complexity, use efficient shaders, lazy-load assets). Provide recommended device list. | Provide a lightweight “low-power” UX mode (no 3D models, simplified overlays) and recommend a minimum device spec in marketing material. |
| **Dependency on Firebase / cloud outages** | Backend unavailability may break content retrieval, authentication, or updates. | Medium | Medium | Implement caching and local fallbacks for critical content; monitor service status; store last-known-good content on-device. | Graceful degraded mode: app works in offline mode using cached building metadata and informs users about limited features. |
| **Data privacy & legal issues (images / data rights)** | Use of photos, user-generated content or personal data without proper consent or licenses. | Low | **High** — legal exposure and reputational harm. | Adopt consent flows; audit asset provenance; keep metadata of rights and contributors; use university agreements for campus assets. | Remove disputed content immediately, notify legal/coordination contact, and replace with verified alternatives. |
| **Low adoption among students & staff** | Install and engagement rates are below expectations. | Medium | Medium | Use ambassadors, campus events, university channels; make onboarding frictionless; include live demos and incentives. | Reassess go-to-market, allocate extra budget for additional pilot events, and collect qualitative feedback to pivot messaging. |
| **Funding / institutional support reduced** | University funding or access resources are reduced before scaling. | Low | **High** | Maintain clear communications with sponsor offices; prepare a minimal-cost pilot plan. | Offer a limited-time discounted institutional license in exchange for pilot access; seek small grants or industry partnerships. |
| **Security vulnerabilities (auth / data leaks)** | Weak authentication flows or misconfigured cloud rules exposing data. | Low | **High** | Security review, enforce least privilege, use Firebase rules, validate inputs, require authentication for admin actions. | Immediately roll back to read-only mode and trigger an incident response plan; notify stakeholders and patch vulnerabilities. |
| **Team availability / turnover** | Key contributors leave or lose availability near delivery. | Medium | Medium | Cross-train team members; document critical processes; keep code and deployment scripts up-to-date. | Re-scope the release to core features and defer non-critical features to Sprint 4. Recruit temporary support if needed. |
| **Regulatory / institutional constraints (campus rules)** | Restrictions on AR usage in certain spaces or on capturing images of people. | Low | Medium | Coordinate with campus administration, define acceptable zones, add clear notices and guidance in the app. | Disable capture features in restricted areas and provide alternative descriptive content. |
| **Content maintenance burden** | Admins may not update building info regularly, causing stale data. | Medium | Medium | Build easy CMS workflows; provide staff workshops and small incentives to keep entries up-to-date. | Introduce content verification badges and a feedback mechanism for users to report outdated info; prioritize in support roadmap. |
| **Scaling technical debt** | As features accumulate, code complexity slows development. | Medium | Medium | Enforce coding standards, CI checks, and scheduled refactor time. | Plan a technical-debt sprint after the pilot to consolidate the codebase. |

---

# Usability Testing Results

# User Manual

# Code development

# Deployment
