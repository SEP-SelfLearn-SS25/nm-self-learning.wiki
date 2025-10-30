# Feature Overview

This page provides a detailed description of all main features implemented during the SelfLearn Analytics project.  
It is divided into four sections: the Student Dashboard, the Study Time HeatMaps, the Course Creator Dashboard, and the Data Overview page.  
Each section follows the same structure: Purpose, Design and Functionality, Implementation, and Technology Stack.

---

## 1. Student Dashboard

### Purpose
The Student Dashboard was developed to provide learners with an interactive and visual understanding of their study behavior and progress.  
It enables students to track their learning activities, identify patterns, and reflect on performance across different courses.  
The goal was to transform raw learning data into an intuitive and motivating overview.

### Design and Functionality
The dashboard consists of four analytical components: the **Study HeatMap**, **Personalized Feedback**, **Time Allocation by Course**, and **My Learning Path**.  
Together, they give students a holistic view of both their activity data and their achievements.

- **My Learning Path:**  
  Shows the number of completed courses per subject, including progress bars, completion rates, and a “Continue Learning” button for direct navigation.  

- **Study HeatMap Integration:**  
  Displays study activity over time (daily, weekly, monthly, yearly).  
  Each colored cell represents a level of study intensity, helping learners identify their most productive times.  

- **Personalized Feedback:**  
  Generates tailored insights based on metrics such as average study time, learning consistency, and accuracy.  
  Short feedback messages and visual indicators support learners in recognizing their strengths and areas for improvement.  

- **Time Allocation by Course:**  
  A pie chart visualizes how total study time is distributed across courses.  
  Hovering reveals tooltips with total hours and percentage values, encouraging self-reflection on workload balance.

### Implementation
The dashboard was implemented using **React** for the frontend and **Chart.js** for visualizations.  
Data is retrieved via **tRPC** from a **PostgreSQL** database, accessed through **Prisma ORM**.  
All components are fully responsive, adapting to different screen sizes, and follow the SelfLearn UI design system based on emerald color tones.  

### Technology Stack
React • Chart.js • tRPC • Prisma • PostgreSQL  

---

## 2. Study Time HeatMaps

### Purpose
The Study Time HeatMaps are a central feature of the Student Dashboard.  
They visualize a learner’s study activity over time using color-coded matrices that highlight intensity and patterns.  
Students can switch between four time perspectives — daily, weekly, monthly, and yearly — to gain insights into their consistency and productivity.

### Design and Functionality
Each HeatMap view applies a specific aggregation logic:
- **Daily:** hourly study activity.  
- **Weekly:** morning, day, and evening periods.  
- **Monthly:** total daily study time.  
- **Yearly:** average monthly activity.  

Six shades of green represent increasing activity levels.  
Tooltips and a color legend explain the values and ensure accessibility.  
The layout adjusts automatically: a 2×2 grid on desktop, a 1×4 stack on mobile.

### Implementation
The feature was built as independent **React components** under  
`libs/feature/analysis/src/lib/components/`.  
Initially, the Chart.HeatMap plugin was tested, but due to incompatibility with **Chart.js v4**, the decision was made to adopt **chartjs-chart-matrix**, which is officially supported and actively maintained.  
This decision is documented in an **Architecture Decision Record (ADR)**.  

Data is fetched via **tRPC** endpoints such as  
`getStudentMetric_HourlyLearningTime`, `getStudentMetric_DailyLearningTime`, and `getStudentMetric_HourlyAverageQuizAnswers`.  
The backend aggregates data through **Prisma** queries on **PostgreSQL**.  
A custom normalization function corrects missing time zone data, ensuring accurate global visualization.

### Technology Stack
React • Chart.js (chartjs-chart-matrix) • tRPC • Prisma • PostgreSQL  

---

## 3. Course Creator Dashboard

### Purpose
The Course Creator Dashboard supports instructors in analyzing engagement, completion rates, and learner participation within their courses.  
It provides a clear overview of how courses perform and where improvements can be made.

### Design and Functionality
The dashboard aggregates and visualizes course-related metrics through several components:

- **Average Course Completion Rate:** shows the percentage of students who have completed each course.  
- **Enrollment Overview:** displays total enrollments and completions per course, making it easier to identify popular and low-engagement courses.  
- **Performance Comparison:** compares completion and engagement across multiple courses to highlight performance differences.

All visualizations use a consistent color palette and responsive layout to match the student dashboard’s interface.

### Implementation
The feature was built as independent **React components** under  
`libs/feature/analysis/src/lib/components/`.  
Each component was designed to retrieve and render data dynamically from the backend.  
Initially, multiple visualization approaches were considered; ultimately, **Chart.js** was selected for its flexibility and alignment with the existing Student Dashboard components.  

Data is fetched via **tRPC endpoints** such as  
`getAuthorMetric_CourseEnrollments`, `getAuthorMetric_CourseCompletionRates`, and `getAuthorMetric_AveragePerformance`.  
The backend processes these queries through **Prisma** on the **PostgreSQL** database, where learner activity is aggregated per course and stored as structured metrics.  
A normalization function ensures that course-related statistics remain consistent across time zones and data sources.

During development, an **Architecture Decision Record (ADR)** was created to document the selection of visualization types (bar and line charts) and their mapping logic.  
This ADR ensures future maintainability and clear reasoning behind the adopted architecture.

### Technology Stack
React • Chart.js • tRPC • PostgreSQL  

---

## 4. Data Overview Page