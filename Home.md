This page collects all key artifacts, tools, and references for the **SelfLearn Analytics** project in one place for quick access.

---

## Project Overview
The **SelfLearn Analytics Dashboard** is an extension of the existing SelfLearn platform at the University of Hildesheim.  
It enhances both the learning and teaching experience through data-driven insights and interactive visualizations.  

By providing dashboards tailored to Students and Course Creators, the system makes learning behavior transparent, supports self-reflection, and enables data-informed teaching.

---

## Project Goal
The main goal of this project is to provide **analytics and insights** that empower both students and course creators to make informed decisions based on learning data.  

- **For Students:** Track study patterns, progress, and time allocation.  
- **For Course Creators:** Monitor engagement, completion rates, and learner behavior to improve course design.

---

## System Context
The Analytics Dashboard is integrated into the broader **SelfLearn ecosystem**, which manages course enrollment, quizzes, and progress tracking.  
The analytics layer builds on these data sources and connects via **tRPC API endpoints**, ensuring real-time synchronization between backend and frontend.

Access is provided through `/learning-analytics`, with **role-based rendering**:
- Students → personal dashboard  
- Course creators → aggregated course analytics  

---

## Scope

### In Scope
- Development of two role-based dashboards: **Student** and **Course Creator**  
- Implementation of data visualizations (Heatmaps, Pie Charts, Progress Bars)  
- Integration of **i18next** for bilingual support (English/German)  
- Alignment with UI/UX design standards and accessibility requirements  
- Traceability between requirements, Jira tickets, and tests  

### Out of Scope
- Core SelfLearn functionalities (quizzes, enrollment, content creation)  
- Authentication and user management  
- i18n for non-analytics modules  
- Any redesign of existing SelfLearn components outside analytics  

---

## Dashboard Designs

- **Student Dashboard (Figma)**  
  [View Design](https://www.figma.com/design/U1GJQeQmbp3AcmOMozhqGE/Student-Dashboard?node-id=0-1&p=f&t=eRXB8hcNknkesBrr-0)

- **Course Creator Dashboard (Figma)**  
  [View Design](https://www.figma.com/design/oenFfYCgXZjbozNfgoqY63/Course-Creator-Dashboard?node-id=107-9&p=f&t=HU1eg1ldYDyjiGof-0)

- **Project Documentation & Meetings (Figma Board)**  
  [View Board](https://www.figma.com/board/wm4MEQTmqaMmUcKDLn8Gzo/General?node-id=82-1093&t=L3a5lZV33ILyCrY7-0)

---

## Development Repository

- **SelfLearn GitHub Repository**  
  [Access Repo](https://github.com/SEP-SelfLearn-SS25/nm-self-learning)

- **Infrastructure Devenv GitHub Repository**  
  [Access Repo](https://github.com/SEP-SelfLearn-SS25/infrastructure-devenv)

---

## Project Management

- **Jira Board (SCRUM)**  
  [Access Jira](https://sep-selflearn.atlassian.net/jira/software/projects/SCRUM/boards/1)

---

## Project Documentation

- **Lessons Learned**  
  [View Lessons Learned](./Lessons-Learned)

- **Decision Log (by Roles)**  
  [View Decision Log](./Project-Roles-and-Decision-Log)

- **Further Requirements Documentation**  
  [View Requirements](./Further-Requirements-Documentation)

- **Further Architecture Documentation**  
  [View Architecture](./Further-Architecture-Documentation)

- **Further Infrastructure Documentation**  
  [View Infrastructure](./Further-Infrastructure-Documentation)

- **Further Quality Assurance Documentation**  
  [View Further Quality Assurance Documentation](./Further-Quality-Assurance-Documentation)

- **Feature Overview**  
  [View Feature Overview](./Feature-Overview)

- **Data Catalog**  
  [View Data Catalog](./Data-Catalog)

- **Student & Author (Course Creator) Metrics**  
  [View Student & Author (Course Creator) Metrics](./Student-&-Author-(Course-Creator)-Metrics)

- **E2E Tests with Cypress**  
  [View E2E-Tests-with-Cypress](./E2E-Tests-with-Cypress)

- **Support after Project Submission**  
  [View Support after Project Submission](Support-after-Project-Submission)