# Work in Progress Document  
# Requirements Specification  

This document outlines the detailed requirements for the new dashboard features. Its structure is designed to ensure clarity, prioritization, and traceability to project management and quality assurance (Acceptance Criteria), as per the project guidelines.  

---

## 1. Assumptions and Dependencies  

**1.1 Data Availability Assumption**  
The requirements and designs outlined in this document are based on the assumption that specific student data points (e.g., study timestamps, module progress, enrollment data) are available from the `self-learn` platform's backend.  

**1.2 Dependency on Existing Data Structure**  
The final implementation of the data visualizations is dependent on the actual data schema and/or API endpoints available to us. The designs may need to be modified if the required data is not available.  

---

## 2. Actors and Roles  

- **Student (USER)**  
  - Has access to the **Student Dashboard** and the **Detailed Heatmap** page.  
  - Can see their own progress, study behavior, recommendations, and time allocation.  

- **Course Creator (ADMIN/CREATOR)**  
  - Has access to the **Course Creator Dashboard**.  
  - Can see aggregated statistics across their courses such as completion rates and enrollment data.  

---

## 3. Navigation & URLs  

- Both roles access the analytics page via:  
  - **`/learning-analytics`**  

- The system decides which dashboard to render based on user role:  
  - **Student (USER)** → Student Dashboard  
  - **Course Creator (ADMIN/CREATOR)** → Course Creator Dashboard  

- The **Study Heatmap widget** on the Student Dashboard is clickable and redirects to:  
  - **`/learning-analytics/heatmap`** → Detailed Heatmap Page (Student-only).  

---

## 4. Feature 1: Student Dashboard  

### Functional Requirements  

| ID      | Requirement Description                                                                                               | Priority |
| :------ | :-------------------------------------------------------------------------------------------------------------------- | :------- |
| SD-FR1  | Display a **My Learning Path** widget showing the user’s currently active courses with progress bars, percentages, and a “Continue Learning” button. | High     |
| SD-FR2  | Display a **Study Time Heatmap** widget with filters: (a) Time Studied, (b) Problem-Solving Attempts, (c) Correct Answers. Data should be viewable daily, weekly, monthly, and yearly. | High     |
| SD-FR3  | Provide a **Recommendation** widget that suggests study improvements based on data.                                   | Medium   |
| SD-FR4  | Display a **Time Allocation Pie Chart** showing how study time is distributed across modules, with percentages.        | Medium   |

### Detailed Heatmap Page (Student-only)  

| ID      | Requirement Description                                                                 | Priority |
| :------ | :-------------------------------------------------------------------------------------- | :------- |
| SD-FR5  | Clicking the “Study Heatmap” widget opens the **Detailed Heatmap** page at `/learning-analytics/heatmap`. | High     |
| SD-FR6  | Detailed Heatmap displays four separate heatmaps (Day, Week, Month, Year).               | High     |
| SD-FR7  | A filter at the top allows switching between: Time Studied, Problem-Solving Attempts, and Correct Answers. | High     |

### Acceptance Criteria (Pending)  

| ID      | Scenario                                                        | Expected Result                                   |
| :------ | :-------------------------------------------------------------- | :------------------------------------------------ |
| SD-AC1  | A student logs in and lands on the main dashboard page.          | My Learning Path, Study Heatmap, Recommendations, and Time Allocation are visible. |
| SD-AC2  | A student clicks on the “Study Time Heatmap” widget.             | The system navigates to the Detailed Heatmap page at `/learning-analytics/heatmap`. |
| SD-AC3  | The Detailed Heatmap filter is applied.                          | Data updates according to the selected filter.    |  

⚠️ **Note:** Acceptance criteria are yet to be implemented, as the project has not entered the testing phase. Requirements may be refined once data endpoints are finalized.  

---

## 5. Feature 2: Course Creator Dashboard  

### Functional Requirements  

| ID      | Requirement Description                                                                 | Priority |
| :------ | :-------------------------------------------------------------------------------------- | :------- |
| CC-FR1  | Display a **Completion Rate** component showing course modules and their completion percentages in bar charts. | High     |
| CC-FR2  | Display an **Average Completion Rate** for each course, only if more than 5 students are enrolled. | High     |
| CC-FR3  | Provide an **Analysis Component** that shows insights and trends derived from student data. | Medium   |
| CC-FR4  | Provide an **Overview Component** summarizing key metrics across all courses.            | Medium   |

### Acceptance Criteria (Pending)  

| ID      | Scenario                                                        | Expected Result                                   |
| :------ | :-------------------------------------------------------------- | :------------------------------------------------ |
| CC-AC1  | A course creator logs in and navigates to their dashboard.       | Completion Rate, Average Completion Rate, Analysis, and Overview components are visible. |
| CC-AC2  | A course has fewer than 5 students enrolled.                     | Average Completion Rate for that course is not displayed. |

⚠️ **Note:** Acceptance criteria are yet to be implemented, as the project has not entered the testing phase. Requirements may be refined once data endpoints are finalized.  

---

## 6. Non-Functional Requirements (NFRs)  

- **Performance**: Dashboards must load within **5 seconds** for typical data sets.  
- **Usability**:  
  - Must be responsive for desktop and mobile.  
  - Visualizations must meet accessibility standards (color contrast, screen-reader labels).  
- **UI/UX Guidelines**:  
  - Development must follow the project’s agreed **UI/UX design system** for layout, typography, spacing, and color schemes.  
  - Any new component must be consistent with existing reusable components (buttons, cards, charts).  
- **Security**:  
  - Students can only access their own data.  
  - Course creators can only access data from their own courses.  
- **Scalability**:  
  - The system should handle a growing number of students, courses, and events without significant performance issues.  

---

## 7. Risks and Open Issues  

- **Data Endpoint Availability**: Some backend APIs may not yet provide all required data (e.g., detailed study breakdowns).  
- **Testing Pending**: Acceptance criteria cannot yet be validated as testing has not started.  
- **Evolving Requirements**: Requirements may need revision once integration with live data is tested.  

---