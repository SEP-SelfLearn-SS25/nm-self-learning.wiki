This page describes the Quality Assurance (QA) framework, processes, tools, and testing practices applied during the development of the project.  
It consolidates all QA-related concepts from the project documentation and team reports.

---

## 1. Quality Assurance Overview

Quality Assurance (QA) in this project aimed to ensure the reliability, functionality, and usability of all implemented features while maintaining traceability between requirements, architecture, and tests.  

**Main QA objectives:**
- Ensure all requirements (functional and non-functional) are correctly implemented and verifiable.  
- Maintain high code quality through automated testing, reviews, and CI pipelines.  
- Guarantee usability and accessibility through adherence to UI/UX guidelines.  
- Continuously detect, document, and resolve issues through Jira and GitHub.

---

## 2. Quality Management Framework

### 2.1 Quality Management Plan
In line with university QA guidelines, the quality management plan covered:

| QA Aspect | Description |
|------------|--------------|
| **Test Methods** | Unit testing, integration testing, and end-to-end (E2E) testing were applied. |
| **Coverage Criteria** | Targeted 100% C0 and C1 statement/branch coverage for core logic; UI coverage verified through E2E scenarios. |
| **Definition of Ready (DoR)** | A feature could enter development only when the requirement, acceptance criteria, and data availability were clearly defined in Jira. |
| **Definition of Done (DoD)** | A feature was considered complete when all acceptance criteria were met, code was reviewed, linted, and successfully passed automated tests. |
| **Change Management** | Changes to requirements or architecture were discussed in team meetings and documented in Jira or ADRs (Architecture Decision Records). |

---

## 3. QA Activities and Tools

| Category | Example Activities | Purpose / Outcome |
|-----------|-------------------|-------------------|
| **Automated Testing** | Jest unit tests, Cypress end-to-end tests | Validated backend logic and frontend user interactions. |
| **Code Review** | GitHub pull requests, peer reviews | Ensured code quality, consistency, and early bug detection. |
| **Bug Tracking** | Jira issues, “Bug” label tracking | Structured bug management and prioritization. |
| **CI/CD** | GitHub Actions integration | Automated test execution and lint checks before merging. |
| **Documentation Review** | GitHub Wiki and ADR updates | Maintained alignment between documentation, implementation, and testing outcomes. |

---

## 4. Test Strategy

### 4.1 Unit and Integration Testing
- **Framework:** Jest  
- **Scope:** Functions and modules handling data aggregation, transformation, and API interaction.  
- **Goal:** Validate data accuracy and consistency, ensuring metrics (e.g., completion rates, study times) are correctly calculated.

Example:
- Testing `getStudentMetric_DailyLearningTime` ensured correct aggregation of study timestamps and valid JSON formatting for the frontend.  
- Unit tests confirmed correct time normalization (fixing UTC vs. browser local time discrepancies).

### 4.2 End-to-End Testing (E2E)
- **Framework:** Cypress  
- **Scope:** Simulated real user interactions across dashboards.  
- **Scenarios Tested:**  
  - Login and role-based navigation (`/learning-analytics` routing).  
  - Heatmap metric selection and filter behavior.  
  - Modal pop-ups opening/closing per UI guidelines.  
  - Responsiveness on desktop and mobile layouts.  

E2E tests verified that UI behavior matched Figma designs and acceptance criteria.

### 4.3 Manual Testing
In addition to automated tests, manual testing sessions were conducted before each sprint review.  
Focus areas:
- Visual consistency with Figma prototypes.  
- i18n verification (German/English text consistency).  
- Tooltip and color scale accuracy in HeatMaps and Pie Charts.  

### 4.4 View Testing
To validate the correctness of metric query results inside the Data View / Prisma layer, dedicated view tests were executed. These tests ensure that extracted metric values from the database match the expected computed outcomes based on persisted event data.  
Focus areas:
- Verification of View Logic (e.g. aggregation correctness for Learning Time, Completion Rates, etc.).
- Validation against realistic demo user scenarios (login/logout events, course completion sequences, quiz attempts).
- Database availability checks (tests only execute if demo DB is running).
- Cleanup and controlled test setup to ensure reproducibility and isolation of results.  

The tests directly interact with Prisma views and assert that returned values match expected model-level semantics (e.g. 30 minutes learning time based on two event boundaries). 

---

## 5. Quality Assurance Roles and Responsibilities

| Role | Responsibilities |
|------|------------------|
| **Quality Engineer / Developer (Shared)** | Implemented Jest and Cypress tests, reviewed pull requests, fixed bugs. |
| **Requirement Engineer** | Ensured traceability between requirements, tests, and Jira tasks. |
| **UI/UX Designer** | Verified that all visual elements comply with the UI/UX Design Guidelines. |
| **Project Manager** | Oversaw QA processes, enforced Definition of Done, monitored Jira QA tickets. |

---

## 6. Testing Coverage

| Feature | QA Method | Tools Used | Status |
|----------|------------|-------------|--------|
| **My Learning Path** | Unit + Integration Tests | Jest, React Testing Library | Passed |
| **Study HeatMap** | Unit + E2E | Jest, Cypress | Passed (Timezone normalization verified) |
| **Personalized Feedback** | Unit Tests | Jest | Passed |
| **Time Allocation Chart** | Unit + Manual UI Testing | Jest, Figma Review | Passed |
| **Creator Completion Rates** | Unit + Integration | Jest, tRPC Mock | Passed |
| **Creator Overview & Analysis** | Manual UI Testing + Cypress | Cypress | Passed |

---

## 7. Bug Tracking and Fix Management

Bug management followed a structured workflow using **Jira**:

1. Each issue was logged with type “Bug” and linked to the corresponding requirement ID.  
2. Severity levels were assigned: *Low*, *Medium*, *High*.  
3. Fixes were verified by a peer and closed only after passing QA review.  
4. Regression tests ensured that fixes did not affect other components.

Common bugs encountered:
- Incorrect timezone rendering in HeatMap (`timestamp without timezone` handling).  
- Incompatibility between `chartjs-heatmap` and Chart.js v4 → resolved by switching to `chartjs-chart-matrix`.  
- Missing data propagation between tRPC queries and Chart components.  

---

## 8. Usability and Accessibility Testing

- All components were checked against UI/UX Design Guidelines:  
  - Buttons, modals, and icons followed prescribed colors and structures.  
  - Accessibility labels and ARIA attributes were included for charts and tooltips.  
- Responsiveness was verified using Chrome DevTools (desktop, tablet, mobile views).  
- Color contrast and font readability were validated using WCAG AA standards.

---

## 9. Traceability and Documentation

Every QA artifact was linked to:
- A **Jira Ticket** (SCRUM-IDs)  
- A **Requirement ID** (e.g., REQ-S-010 → Heatmap Implementation)  
- A **GitHub Pull Request** or **Commit Hash**  
- A **Cypress Test ID** or Jest file reference  

This ensures full traceability from requirement → implementation → test → validation → documentation.
