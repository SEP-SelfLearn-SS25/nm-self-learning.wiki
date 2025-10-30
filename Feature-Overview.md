# Feature Overview

This page provides a detailed description of all main features implemented during the SelfLearn Analytics project.  
It is divided into four sections: the Student Dashboard, the Study Time HeatMaps, the Course Creator Dashboard, and the Data Overview page.  
Each feature section outlines its purpose, design, and technical implementation.

---

## 1. Student Dashboard (Jay)

### Purpose
The Student Dashboard was developed to give learners an interactive and visual understanding of their study progress and activity patterns.  
It provides insight into how students distribute their study time, how consistent they are, and how they perform across different courses.  
The main objective was to transform raw learning data into a clear, accessible, and motivating overview.

### Overview
The dashboard is composed of multiple analytical components: the **Study HeatMap**, **Personalized Feedback**, **Time Allocation**, and the **My Learning Path** view.  
Together, they create a comprehensive and user-friendly interface that helps learners track both quantitative and qualitative aspects of their learning journey.

### My Learning Path
This component visualizes how many courses a student has completed within each subject area.  
It includes progress bars and percentages to indicate overall completion, along with a “Continue Learning” button that lets users jump directly back into their current courses.  
The goal was to keep learners motivated and engaged by highlighting their accomplishments in a clear visual form.

### Study HeatMap Integration
The HeatMap (implemented by Marie) is embedded directly within the Student Dashboard.  
It enables students to see when and how intensively they studied over different time spans (daily, weekly, monthly, yearly).  
Each colored cell represents a period of activity, helping students identify their most productive times and maintain consistent learning habits.

### Personalized Feedback
This section provides individualized feedback derived from aggregated learning metrics.  
The system calculates and evaluates indicators such as:
- average daily study time,  
- learning consistency,  
- task completion and accuracy,  
- comparison with overall course averages.  

From these calculations, the dashboard generates short feedback messages and visual indicators.  
They help students identify learning strengths and potential areas for improvement.

### Time Allocation by Course
This pie-chart visualization shows how total study time is distributed across courses.  
Each slice represents a course, and hovering reveals detailed tooltips with percentages and total time.  
This allows learners to balance their workload and reflect on where they spend most of their time.

### Technical Implementation
The Student Dashboard is implemented in **React** using **Chart.js** for data visualization and **tRPC** for backend communication.  
Data is retrieved via **Prisma ORM** from a **PostgreSQL** database.  
All charts are responsive, adapting their layout depending on screen size.  
A color scheme based on the project’s UI design system (emerald shades) ensures consistency across components.  

---

## 2. Study Time HeatMaps (Marie)

### Purpose
The Study Time HeatMaps are a key analytical feature within the Student Dashboard.  
They help learners visualize their study activity at a glance by turning time-based learning data into color-coded matrices.  
Students can choose between four time views — daily, weekly, monthly, and yearly — to analyze study patterns on different levels.

### Design and Visualization
Each HeatMap view follows a specific aggregation logic:
- **Daily:** study activity per hour.  
- **Weekly:** aggregated morning, day, and evening segments.  
- **Monthly:** total study time per day.  
- **Yearly:** average monthly study activity.  

Activity is represented in six shades of green ranging from very light (low activity) to dark green (high activity).  
An info legend and hover tooltips provide clarity and accessibility.

### Technical Decisions
At first, the Chart.HeatMap plugin was considered for visualization.  
However, due to incompatibility with **Chart.js v4**, the team decided to switch to the **chartjs-chart-matrix** library.  
This change ensured full integration, active maintenance, and long-term stability.  
The decision was recorded as an **Architecture Decision Record (ADR)**.

### Implementation
The HeatMaps were implemented as **React components** under  
`libs/feature/analysis/src/lib/components/`.  
They are connected to the backend via **tRPC**, which fetches pre-processed learning metrics from the database.  
Data endpoints include:
- `getStudentMetric_HourlyLearningTime`  
- `getStudentMetric_DailyLearningTime`  
- `getStudentMetric_HourlyAverageQuizAnswers`

The backend aggregates user activity data via **Prisma** queries on the **PostgreSQL** database.  
A custom normalization function corrects timestamp inconsistencies (caused by missing time zones), ensuring accurate and consistent visualization across browsers and regions.

### Layout and Responsiveness
The HeatMap automatically adjusts to the device viewport:  
desktop displays a 2×2 layout, while mobile displays a stacked 1×4 layout.  
Text color adapts dynamically to background intensity to maintain contrast and readability.  

### Technology Stack
React • Chart.js • chartjs-chart-matrix • tRPC • Prisma • PostgreSQL  

---

## 3. Course Creator Dashboard (Anush)

### Purpose
The Course Creator Dashboard allows instructors to analyze course engagement and completion data.  
Its purpose is to help creators understand how their courses perform, how actively students participate, and where improvements might be needed.  

### Features
- **Average Course Completion Rate:**  
  Displays the overall percentage of students who finished a given course.  
- **Enrollment Overview:**  
  Shows total enrollments and completions per course, enabling instructors to spot popular or underperforming topics.  
- **Performance Comparison:**  
  Visualizes differences in completion rates and engagement across multiple courses.  

These views enable creators to quickly grasp the success and participation level of their offerings.

### Technical Implementation
The Course Creator Dashboard was implemented using **React** and **Chart.js** (bar and line charts).  
Data is retrieved via **tRPC endpoints** from the **PostgreSQL** database and processed in real time.  
Charts automatically update as new metrics are recorded, maintaining color and design consistency with the Student Dashboard.

---

## 4. Database

