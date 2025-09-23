Work in Progress Document
# Requirements Specification

This document outlines the detailed requirements for the new dashboard features. Its structure is designed to ensure clarity, prioritization, and traceability to project management (Jira) and quality assurance (Acceptance Criteria), as per the project guidelines.

### Assumptions and Dependencies

**1. Data Availability Assumption:** The requirements and designs outlined in this document are based on the assumption that specific student data points (e.g., study timestamps, module progress) are available from the `self-learn` platform's backend.

**2. Dependency on Existing Data Structure:** The final implementation of the data visualizations is **dependent** on the actual data schema and/or API endpoints available to us. The designs may need to be modified if the required data is not available.

---

## Feature 1: Student Dashboard

### Functional Requirements

| ID      | Requirement Description                                                                 | Priority | Jira Ticket      |
| :------ | :-------------------------------------------------------------------------------------- | :------- | :--------------- |
| SD-FR1  | Display a "My Learning Path" widget showing the user's currently active course and progress. | High     | (To be created) |
| SD-FR2  | Display a "Study Time Heatmap" with weekly, monthly, and yearly views.                  | High     | (To be created) |
| SD-FR3  | Display a "Student Progress by Module" view with color-coded bar charts.                | High     | (To be created) |
| SD-FR4  | Display an "Achievements" widget showing earned badges and streaks.                      | Medium   | (To be created) |
| SD-FR5  | Provide a "Recommendation" widget with personalized suggestions.                        | Low      | (To be created) |

### Acceptance Criteria (Traceability to Tests)

| ID      | Scenario                                                        | Expected Result                                                                    |
| :------ | :-------------------------------------------------------------- | :--------------------------------------------------------------------------------- |
| SD-AC1  | A student logs in and lands on the main dashboard page.           | All primary widgets (Learning Path, Heatmap, Achievements) are visible.            |
| SD-AC2  | A student clicks on the "Study Time Heatmap" widget.              | The user is navigated to the detailed heatmap page.                                |

---

## Feature 2: Course Creator Dashboard

### Functional Requirements

| ID      | Requirement Description                                                                 | Priority | Jira Ticket      |
| :------ | :-------------------------------------------------------------------------------------- | :------- | :--------------- |
| CC-FR1  | Display a key metric showing "Total Student Enrollments" across all courses.            | High     | (To be created) |
| CC-FR2  | Provide a list of all courses with their individual enrollment numbers.                 | High     | (To be created) |
| CC-FR3  | Display a chart showing new enrollment trends over time.                                | Medium   | (To be created) |

### Acceptance Criteria (Traceability to Tests)

| ID      | Scenario                                                        | Expected Result                                                                    |
| :------ | :-------------------------------------------------------------- | :--------------------------------------------------------------------------------- |
| CC-AC1  | A course creator logs in and navigates to their dashboard.        | They see the total enrollment number and the list of their courses.                |