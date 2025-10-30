# Requirements Specification

This document specifies the detailed **functional**, **non-functional**, and **design requirements** for the **SelfLearn Analytics Dashboard** project.

---

## 1. Assumptions and Dependencies

### 1.1 Data Availability
All requirements assume that learning-related data (timestamps, task results, enrollment progress, etc.) are accessible through the SelfLearn backend.

### 1.2 Backend Dependency
The implementation of data visualizations depends on the existing **data schema and API endpoints**.  
Designs may need to be adjusted if the required data is not available.

---

## 2. Functional Requirements

This section defines all functional requirements of the SelfLearn Analytics Dashboard.  
Each requirement follows the MoSCoW prioritization model:

- **MUST:** Mandatory requirement; the project fails without it.  
- **SHOULD:** High-priority feature that should be included.  
- **MAY:** Optional or nice-to-have feature.

---

### 2.1 General Functional Requirements

| ID | Requirement | Priority | Explanation |
|----|--------------|-----------|-------------|
| REQ-G-001 | The system must provide a “Learning Analytics” button within the user’s profile navigation menu. | MUST | Primary entry point for the analytics feature. |
| REQ-G-002 | The “Learning Analytics” button must be role-based: if the user is a Student, redirect to the Student Dashboard; if a Course Creator, redirect to the Creator Dashboard. | MUST | Ensures correct navigation flow based on role. |

---

### 2.2 Student Analytics Dashboard

The system shall provide a dedicated dashboard for users with the **Student** role.

| ID | Requirement | Priority | Explanation |
|----|--------------|-----------|-------------|
| REQ-S-001 | Display a page header that greets the user by their dynamic username. | MUST | Personalizes the dashboard. |
| REQ-S-002 | Display a subject progress tracking widget. | MUST | Tracks subject-specific progress. |
| REQ-S-003 | Show the title of one enrolled subject at a time. | MUST | Indicates which subject’s data is visible. |
| REQ-S-004 | Display a visual progress bar for each subject. | MUST | Provides visual representation of completion. |
| REQ-S-005 | Display a completion percentage. | MUST | Quantifies progress visually represented by the bar. |
| REQ-S-006 | Display a text summary of course completion. | MUST | Provides a written summary of progress. |
| REQ-S-007 | Include navigation arrows (left/right) to switch between subjects. | MUST | Allows browsing between enrolled subjects. |
| REQ-S-008 | Display a “Continue Learning” button. | MUST | Encourages ongoing study engagement. |
| REQ-S-009 | The “Continue Learning” button should redirect to the main course page of the currently selected subject. | SHOULD | Enables seamless navigation back to learning content. |
| REQ-S-010 | Display a learning activity **Heatmap** widget. | MUST | Visualizes study activity patterns. |
| REQ-S-011 | The Heatmap must include a dropdown menu for metric selection. | MUST | Allows the user to choose which metric to visualize. |
| REQ-S-012 | The dropdown must include options for “Time”, “Completed Tasks”, and “Correct Tasks”. | MUST | Defines core metrics for visualization. |
| REQ-S-013 | Display summary views for daily, weekly, monthly, and yearly activity. | MUST | Provides multiple time perspectives. |
| REQ-S-014 | Color-code all heatmap blocks according to selected metrics. | MUST | Uses color intensity to represent activity. |
| REQ-S-015 | Include a legend explaining color intensity. | MUST | Ensures comprehensibility of color mapping. |
| REQ-S-016 | Provide a link to open a detailed heatmap view. | MUST | Allows deeper exploration of activity data. |
| REQ-S-017 | Open the detailed heatmap in a modal pop-up. | MUST | Follows UX design guidelines. |
| REQ-S-018 | (Optional) Display tooltips on hover with specific data. | MAY | Adds detail-on-demand interaction. |
| REQ-S-019 | The detailed modal must also include the metric dropdown. | MUST | Enables metric switching inside the modal. |
| REQ-S-020 | The detailed modal must support granular views (hourly, daily, weekly, monthly). | MUST | Provides detailed breakdowns of user activity. |
| REQ-S-021 | (Optional) Display tooltips in detailed modal as well. | MAY | Keeps consistency with general Heatmap behavior. |
| REQ-S-022 | Include navigation arrows in the detailed view to move through past data (e.g., previous days/weeks). | SHOULD | Enables comparison with historical data. |
| REQ-S-023 | Include an “X” icon in the top-right corner of the modal to close it. | MUST | Complies with modal design rules. |
| REQ-S-024 | Display a personalized feedback widget. | MUST | Provides tailored, data-driven insights to students. |
| REQ-S-025 | Display a summary list of feedback items. | SHOULD | Keeps layout clean and scannable. |
| REQ-S-026 | Include a “Show More” mechanism to access additional feedback. | SHOULD | Allows viewing complete feedback if desired. |
| REQ-S-027 | The “Show More” modal must have an “X” icon for closing. | MUST | Complies with UI/UX modal rules. |
| REQ-S-028 | Display a **Time Allocation** widget. | MUST | Shows how study time is distributed. |
| REQ-S-029 | Use a **Pie Chart** for time allocation visualization. | MUST | Chosen chart type for clarity. |
| REQ-S-030 | Each pie slice must represent time spent per subject with unique colors. | MUST | Ensures visual distinction and understanding. |
| REQ-S-031 | Include a color legend for subject-color mapping. | MUST | Makes the chart readable. |
| REQ-S-032 | Each slice must include a tooltip on hover. | MUST | Provides details on demand. |
| REQ-S-033 | Tooltips must display subject name and percentage. | MUST | Improves interpretability. |
| REQ-S-034 | Display “Total Learning Time” in hours and minutes. | MUST | Summarizes total activity in a clear format. |

---

### 2.3 Course Creator Analytics Dashboard

The system shall provide a dedicated dashboard for users with the **Course Creator** role.

| ID | Requirement | Priority | Explanation |
|----|--------------|-----------|-------------|
| REQ-C-001 | Display a personalized greeting using the creator’s username. | MUST | Personalizes the dashboard. |
| REQ-C-002 | Display a **Completion Rate by Subject** widget. | MUST | Shows average completion per subject. |
| REQ-C-003 | The “Completion Rate by Subject” widget must display a bar graph showing completion percentages. | MUST | Provides visual comparison. |
| REQ-C-004 | Include navigation arrows to switch between subjects. | MUST | Enables browsing of subject data. |
| REQ-C-005 | Display an **Average Completion Rate by Courses** widget. | MUST | Shows overall course performance. |
| REQ-C-006 | Use bar charts to represent average completion for each course. | MUST | Provides clear at-a-glance data. |
| REQ-C-007 | Display an **Analysis** widget showing calculated metrics (e.g., average lesson completion). | MUST | Highlights key engagement statistics. |
| REQ-C-008 | The Analysis widget must include multiple key metrics. | MUST | Offers deeper insight into course performance. |
| REQ-C-009 | Display an **Overview** widget summarizing overall content performance. | MUST | Provides a general snapshot. |
| REQ-C-010 | The Overview widget must show a high-level metric summarizing total performance. | MUST | Acts as a key performance indicator for creators. |

---

## 3. Non-Functional Requirements (NFRs)

| ID | Category | Requirement Description | Priority |
|----|-----------|--------------------------|-----------|
| NFR-001 | Internationalization (i18n) | All user-facing text should use **i18next** with entries in `student-analytics.json` for English and German. | SHOULD |
| NFR-002 | Traceability | All requirements must be traceable to project management tasks (e.g., Jira tickets) and test cases. | MUST |
| NFR-003 | Code Quality | All code must be linted, reviewed, and free of merge conflicts before merging. | MUST |
| NFR-004 | Testing | All new features must include corresponding tests (Jest/Cypress) to ensure functionality and prevent regressions. | MUST |
| NFR-005 | Performance | Dashboard data should load quickly; loading skeletons or spinners must appear while fetching data. | SHOULD |
| NFR-006 | Reusability | Use existing libraries (e.g., `date-fns`) instead of creating redundant functionality. | MUST |

---

## 4. User Interface & Design Requirements

### 4.1 UI/UX Guidelines
All components must adhere to the official **UI-UX-Design-Guidelines.pdf**.  

**Key rules:**
- **Primary Buttons:** Use `emerald-500`  
- **Destructive Buttons:** Use `TrashIcon` or `XMarkIcon`  
- **Modals:** Must not include a footer "Close" button; only closable via an `XMarkIcon` in the top-right corner  
- **Icons:** Must come from `heroicons/react/24/solid` or `outline` libraries  

### 4.2 High-Fidelity Prototypes (Figma)
High-fidelity designs in **Figma** serve as the official visual prototype and the *source of truth* for all UI elements.  
All implementation must strictly follow these designs.  
Design artifacts are available on the project’s GitHub Wiki.

---

## 5. Traceability and Documentation
Each requirement in this document is traceable to:
- **Jira Ticket IDs** for task management  
- **GitHub Wiki Pages** for feature documentation  
- **Cypress/Jest Tests** for validation  
- **Architecture Decision Records (ADRs)** for design rationale
