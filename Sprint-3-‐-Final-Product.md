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

### Risk Analysis Notes

- Acceptance threshold: Risks with "High" impact and "High/Medium" likelihood must be addressed before a broad rollout. Some medium-risk items (e.g., performance on low-end devices) can be addressed via mitigations and a documented "limited mode" for launch.

- Top priorities for Sprint 3 final delivery: (1) Fix critical usability bugs (e.g., data refresh issue documented in Sprint 2); (2) Ensure robust caching and graceful degradation for cloud dependencies; (3) Improve labeling and retraining plan for ML model or reduce the recognized building scope.

## 9. Conclusion — Project Viability

This section synthesizes technical, economic, and operational evidence to assess whether SpectRA is viable as a pilot at EAFIT and as a product to scale to other universities.

### Technical viability

- **Current status:** Core MVP features exist: a Unity-based Android build that integrates ML-based building recognition, AR overlays, and Firebase-backed content. Some functional gaps remain **(e.g., recognition coverage beyond Building 19, schedule refresh bug)**. Automated testing strategy and CI are in place.

- **Main technical risks:** model accuracy, device performance, backend dependency. Mitigations are feasible within the project scope (dataset expansion, model optimization, caching). The product is technically viable for a controlled pilot if the recognized building set is limited to validated targets or if additional labeling is prioritized immediately.

### Economic viability

**Budget & revenue model:** The pre-operation budget (~35–40 million COP estimated across contributions and university support) and the monthly fixed cost (~3.85 million COP) present a modest runway for a university pilot. The pricing model (pilot license, standard and premium institutional licenses, one-time 3D model fees, and support subscriptions) projects first‑year revenue sufficient to cover operational costs by mid-year if institutional sales materialize (as projected in Sprint 2 finances). Break-even appears achievable under the assumptions already documented (landing several institutional contracts).

**Recommendation:** Proceed with a low-cost pilot that minimizes early infrastructure expenses and focuses on value demonstration to university decision makers. Use pilot data and testimonials to support institutional license sales.

### Operational viability

**Team & processes:** The team has a clear Agile cadence, GitHub-based version control, CI with static analysis, and a testing plan. For production-like pilot operations, allocate a small part-time role for content management and support (to handle verified entries, respond to user reports, and monitor cloud costs).

**Support & maintenance:** Implement a monitoring dashboard for backend costs and usage; set a small monthly budget for ongoing cloud services (as estimated). Plan a content onboarding workshop with the university’s admin staff.

### Viability verdict

**Subject to the mitigations recommended above, SpectRA is viable for a controlled campus pilot at EAFIT. The pilot should:**

- Limit the initial recognition scope to validated buildings OR deliver a fast dataset-collection campaign to reach acceptable accuracy for a broader set.

- Fix high-priority usability bugs (notably the real-time refresh issue) before the pilot launch.

- Provide a clear set of expected device specifications and a low-power mode for older devices.

- Use the pilot to validate the pricing assumptions and to collect adoption and conversion KPIs.

**If these conditions are met, SpectRA can deliver the expected educational and navigational value to the campus community and collect the evidence needed to pursue institutional sales, additional funding, or expansion.**

---

# Usability Testing Results

# User Manual

# Code development

# Deployment
