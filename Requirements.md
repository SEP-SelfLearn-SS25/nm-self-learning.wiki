# Requirements Specification

This document specifies the detailed functional, non-functional, and design requirements for the project. 

---

## 1. Assumptions and Dependencies

### 1.1 Data Availability
All requirements assume that learning-related data (timestamps, task results, enrollment progress, etc.) are accessible through the SelfLearn backend.

### 1.2 Backend Dependency
The implementation of data visualizations depends on the **existing data schema and API endpoints**.  
Designs may be adjusted if data availability changes.

---

## 2. Actors and Roles

| Role | Description | Permissions |
|------|--------------|--------------|
| **Student (USER)** | Can view their learning analytics, time allocation, progress, and feedback. | Access to `/learning-analytics` (Student Dashboard) and `/learning-analytics/heatmap` (Detailed Heatmap). |
| **Course Creator (ADMIN/CREATOR)** | Can view aggregated data across all managed courses. | Access to `/learning-analytics` (Course Creator Dashboard). |

---

## 3. Navigation & URLs

- Common access point:  
  `/learning-analytics`

- Role-based routing:
  - **Student** → Student Dashboard  
  - **Creator** → Course Creator Dashboard  

- The **Heatmap widget** redirects to:
  - `/learning-analytics/heatmap` → Detailed Heatmap Page (Student only)

---

## 4. Functional Requirements

### 4.1 General Functional Requirements

| ID | Requirement | Priority | Explanation |
|----|--------------|-----------|-------------|
| REQ-G-001 | Provide a “Learning Analytics” button in the user’s profile navigation menu. | MUST | Main entry point to the analytics feature. |
| REQ-G-002 | The analytics button must redirect based on role (Student → Student Dashboard, Creator → Creator Dashboard). | MUST | Ensures correct user flow. |

---

### 4.2 Student Analytics Dashboard

The Student Dashboard provides individual learning insights and visual feedback on study habits.

#### Functional Requirements

| ID | Requirement Description | Priority |
|----|--------------------------|----------|
| REQ-S-001 | Display a personalized greeting using the student’s name. | MUST |
| REQ-S-002–008 | Provide a **My Learning Path** widget showing each enrolled subject, progress bars, completion percentage, text summary, and navigation arrows. Include a “Continue Learning” button linking back to the course. | MUST |
| REQ-S-010–023 | Implement a **Study Time Heatmap** widget that displays study activity for multiple time periods (daily, weekly, monthly, yearly). It must include dropdown filters for “Time Spent”, “Tasks Completed”, and “Correct Answers”. All blocks are color-coded, include a legend, and allow hover tooltips. A detailed modal view shows hourly or daily breakdowns with navigation arrows and an “X” close icon. | MUST |
| REQ-S-024–027 | Add a **Personalized Feedback** widget providing automated feedback based on user performance. Include a “Show More” button that opens a modal with additional insights. | SHOULD |
| REQ-S-028–034 | Include a **Time Allocation Pie Chart** widget showing the distribution of total learning time across courses, with tooltips, legends, and total hours displayed below. | MUST |

#### Acceptance Criteria (Pending)
| ID | Scenario | Expected Result |
|----|-----------|----------------|
| SD-AC1 | Student logs in and accesses the main dashboard. | All main widgets (My Learning Path, Study Heatmap, Recommendations, Time Allocation) are visible. |
| SD-AC2 | Student clicks the Heatmap widget. | Redirects to `/learning-analytics/heatmap`. |
| SD-AC3 | Student applies filter in Detailed Heatmap. | Visualization updates accordingly. |

---

### 4.3 Course Creator Analytics Dashboard

The Course Creator Dashboard provides aggregated course insights and completion metrics.

| ID | Requirement Description | Priority |
|----|--------------------------|----------|
| REQ-C-001 | Display a personalized greeting using the creator’s name. | MUST |
| REQ-C-002–004 | Provide a **Completion Rate by Subject** component with a bar chart for each subject and navigation arrows to switch between subjects. | MUST |
| REQ-C-005–006 | Include an **Average Completion Rate by Courses** component showing completion percentages across all courses. | MUST |
| REQ-C-007–010 | Add **Analysis** and **Overview** components that display engagement metrics, average lesson completion, and overall performance summaries. | MUST |

#### Acceptance Criteria (Pending)
| ID | Scenario | Expected Result |
|----|-----------|----------------|
| CC-AC1 | Course Creator logs in and accesses their dashboard. | All main widgets are displayed. |
| CC-AC2 | A course has fewer than 5 enrolled students. | Average Completion Rate is hidden for that course. |

---

## 5. Non-Functional Requirements (NFRs)

| ID | Category | Requirement Description | Priority |
|----|-----------|--------------------------|-----------|
| NFR-001 | Internationalization (i18n) | All text must use i18next and exist in `student-analytics.json` for EN/DE. | SHOULD |
| NFR-002 | Traceability | Each requirement must link to a Jira task and test case. | MUST |
| NFR-003 | Code Quality | Code must be linted, reviewed, and free of merge conflicts before merging. | MUST |
| NFR-004 | Testing | All new features must include Jest or Cypress tests. | MUST |
| NFR-005 | Performance | Dashboards should load within 5 seconds; loading skeletons or spinners must be shown while fetching data. | SHOULD |
| NFR-006 | Reusability | Use existing shared libraries (e.g., `date-fns`) where possible. | MUST |
| NFR-007 | Usability | Dashboards must be responsive and accessible. Charts must include legends, tooltips, and screen-reader labels. | MUST |
| NFR-008 | Security | Users can only access their own data; creators see data for their courses only. | MUST |
| NFR-009 | Scalability | System should handle increased data and users without performance degradation. | SHOULD |

---

## 6. User Interface & Design Requirements

### 6.1 UI/UX Guidelines
All components must follow the official **UI-UX-Design-Guidelines.pdf**.

**Key rules:**
- Primary buttons → `emerald-500`  
- Destructive actions → `TrashIcon` or `XMarkIcon`  
- Modals → Closed only via top-right “X”, no footer “Close” button  
- Icons → From `heroicons/react/24/solid` or `outline`  
- Layout → Follow official spacing, typography, and color standards  
- All dashboards must match the **Figma high-fidelity prototypes** created for this project.

### 6.2 Design Artifacts
- All Figma prototypes are available on the GitHub Wiki under `/Design-Prototypes`.  
- Each widget design (Heatmap, Pie Chart, Feedback, etc.) has a dedicated Figma frame serving as the “source of truth”.

---

## 7. Risks and Open Issues

| ID | Risk | Impact | Mitigation |
|----|------|---------|-------------|
| R1 | Missing or incomplete backend endpoints. | High | Align early with backend team; create mock data for testing. |
| R2 | Testing pending for acceptance criteria. | Medium | Add automated tests as soon as data endpoints are finalized. |
| R3 | Possible UI inconsistencies across roles. | Medium | Regular design reviews and UI testing. |
| R4 | Performance under large datasets unknown. | Medium | Include synthetic load testing during QA phase. |

---

## 8. Traceability and Documentation
Each requirement in this document is traceable to:
- **Jira Ticket IDs** for task management  
- **GitHub Wiki Pages** for feature documentation  
- **Cypress/Jest Tests** for validation  
- **Architecture Decision Records (ADRs)** for design rationale
