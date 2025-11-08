This page documents team role responsibilities and all key decisions made throughout the project.  
Decisions are organized by role for clarity and traceability.

---

## Team Role Assignments

| Role                | Main Contact Person | Second Contact Person |
|---------------------|---------------------|------------------------|
| Requirements        | Jay                 | Marie                  |
| Architecture        | Erik                | Jay                    |
| Infrastructure      | Erik                | Jay                    |
| Quality Assurance   | Anush               | Marie                  |
| Project Management  | Marie               | Anush                  |

---

## Role-Based Decision Logs

### 1. Requirements

The Requirements role focused on identifying, structuring, and documenting stakeholder needs for the SelfLearn Analytics extension.  
The main objective was to ensure that both students and course creators could visualize and analyze learning activities in a meaningful and user-friendly way.  
Early in the project, the team decided to emphasize data transparency and interactivity as central design principles, forming the foundation for all subsequent architectural and implementation choices.  

All requirements were managed and refined within [Jira](https://sep-selflearn.atlassian.net/jira/software/projects/SCRUM/summary), ensuring full traceability across project management, architecture, and testing tasks.  
Each requirement was linked to its corresponding epic. To fulfill an epic, smaller features were created, each containing development tickets and implementation components, enabling the team to maintain alignment between user expectations and technical implementation. Team discussions were held weekly via Discord, complemented by daily coordination through WhatsApp, ensuring rapid feedback cycles and quick clarification of evolving needs.  

To make stakeholder expectations tangible, the Requirements team created paper prototypes and Figma wireframes of the analytics dashboard and its key components, such as the Study HeatMaps and Personalized Feedback sections.  
These visualizations helped the development team understand the intended interaction flow and served as a bridge between conceptual requirements and final UI implementation.  

---

### 2. Architecture

The Architecture role focused on designing a scalable, maintainable, and technically consistent solution within the existing SelfLearn monorepo.  
Since the platform already used an Nx-based structure, all new components were integrated into this environment to ensure long-term maintainability.  
The team decided to implement the analytics features—such as the Study HeatMaps, Personalized Feedback, and Time Allocation views—using React, Chart.js, and tRPC, ensuring consistency with the platform’s frontend and backend technologies.  

During early development, several visualization libraries were evaluated.  
Initially, the Chart.HeatMap plugin was chosen, but it was later discovered that this library was incompatible with Chart.js v4.  
The team therefore decided to migrate to the actively maintained chartjs-chart-matrix plugin, which offered stable support and ensured long-term compatibility.  
This decision was formally documented in an [Architecture Decision Record](https://github.com/SEP-SelfLearn-SS25/nm-self-learning/blob/master/docs/arch/0011-Frontend-Decision.md) (ADR) to provide technical traceability and justification.  

Another architectural challenge arose with the handling of timestamps from the PostgreSQL database, which were stored without time zone information.  
This caused browsers to automatically convert timestamps to local times, resulting in incorrect displays in the frontend.  
To resolve this issue, a time normalization logic was implemented, ensuring consistent visualization across different time zones and devices.  

The architecture also followed modular design principles: all analytics components were built as independent, reusable React modules located in  
`libs/feature/analysis/src/lib/components`.  
This ensured clear data flow between the frontend and backend via tRPC APIs, improved scalability, and simplified testing and maintenance.  

The team evaluated options for a centralized overview of all data assets, including DataHub, OpenMetadata, Amundsen, and a simple spreadsheet. Based on criteria like setup effort, scalability, ingestion flexibility, and educational value, OpenMetadata was chosen. This provided a future-proof, extendable metadata catalog without the overhead of heavier platforms. The decision was documented as an [ADR](https://github.com/SEP-SelfLearn-SS25/nm-self-learning/blob/master/docs/arch/0009-data-catalog-for-data-overview.md) for transparency.

Another decision concerned where to calculate KPI metrics for the dashboard: in the database, backend, or frontend. Considering performance, consistency, maintainability, and frontend complexity, KPIs were calculated in the database layer using views/materialized views. This ensures a single source of truth, reduces duplication, and allows optimized execution close to the data. The decision was also documented as an [ADR](https://github.com/SEP-SelfLearn-SS25/nm-self-learning/blob/master/docs/arch/0010-Location-of-KPI-Calculation.md).

---

### 3. Infrastructure

The Infrastructure role was responsible for setting up and maintaining the technical environment that supported the development process.  
Since the project extended an existing platform, we created our own GitHub organization and forked the original SelfLearn repository to ensure independent development and full control over project updates.

To provide a consistent and reliable setup, the team used Docker and VS Code Remote Containers, ensuring identical development environments for all contributors. Initially, the provided setup only worked for the [Main SelfLearn repository](https://github.com/e-Learning-by-SSE/nm-self-learning). Therefore, the team needed to update the Service Daemon on the Linux server to use the [Forked SelfLearn repository](https://github.com/SEP-SelfLearn-SS25/nm-self-learning).

To fulfill quality assurance requirements, end-to-end tests with Cypress needed to be implemented. However, the current Cypress setup wasn’t working due to missing base libraries. Therefore, the team created a [fork](https://github.com/SEP-SelfLearn-SS25/infrastructure-devenv) of the [Base-Image repository](https://github.com/e-Learning-by-SSE/infrastructure-devenv) and included the missing libraries. To make use of these newly added base libraries, the services on the Linux server had to be updated again to use the new Base-Image.

The latest broken version of Cypress was version 12. To ensure stable and reliable end-to-end testing, Cypress was upgraded to version [14](https://github.com/SEP-SelfLearn-SS25/nm-self-learning/blob/master/package.json). Due to peer dependency requirements, an upgrade of NX to version 21 was also necessary. In parallel, a few other libraries were updated as well to maintain compatibility and improve overall stability.

Since the new image needed to be built and uploaded to GitHub Packages, a [CI/CD pipeline](https://github.com/SEP-SelfLearn-SS25/infrastructure-devenv/blob/main/.github/workflows/publish-dev-env.yml) using GitHub Actions was implemented to automatically rebuild the [package](https://github.com/SEP-SelfLearn-SS25/infrastructure-devenv/pkgs/container/infrastructure-devenv) whenever there is a new commit on the master branch.

During the project’s early phase, the setup of the remote development server was delayed due to missing technical details and unclear communication.  
After several iterations and team discussions, a stable and reproducible setup was achieved, which allowed smooth development and collaboration across all roles.  

Adding new views to an existing database required using Prisma migrations to ensure that the database schema remained consistent and up-to-date with the application models.

---

### 4. Quality Assurance

The Quality Assurance role ensured that all new analytics features met functional, technical, and usability standards.  
The QA process combined automated testing, peer reviews, and visual consistency checks to maintain a high level of software quality.  

Unit tests with Jest were used to validate [student](https://github.com/SEP-SelfLearn-SS25/nm-self-learning/blob/master/libs/data-access/database/src/lib/access/metrics/student-metrics.spec.ts)
 and [course creator](https://github.com/SEP-SelfLearn-SS25/nm-self-learning/blob/master/libs/data-access/database/src/lib/access/metrics/author-metrics.spec.ts)
 metrics at the component level, ensuring individual functions behaved as expected. For end-to-end validation, Cypress tests were implemented for [student](https://github.com/SEP-SelfLearn-SS25/nm-self-learning/blob/master/apps/site-e2e/src/e2e/student-metrics.cy.ts)
 and [course creator](https://github.com/SEP-SelfLearn-SS25/nm-self-learning/blob/master/apps/site-e2e/src/e2e/author-metrics.cy.ts)
 workflows, verifying that key features such as HeatMaps, tooltips, and interactive charts functioned correctly in real-world scenarios. Additionally, [view tests](https://github.com/SEP-SelfLearn-SS25/nm-self-learning/tree/master/libs/data-access/database/src/lib/access/metrics/view-tests)
 were added to confirm that the database view logic executed as intended and returned accurate results.

To support more effective development and testing, a substantial amount of [seed data](https://github.com/SEP-SelfLearn-SS25/nm-self-learning/tree/master/libs/data-access/database/src/lib/demo/metrics) was added. This allowed developers to simulate realistic scenarios, verify application behavior, and ensure that features such as metrics, views, and interactive components functioned correctly under various conditions.

In addition to functional testing, the team defined a color threshold system to guarantee consistent user experience within the HeatMaps.  
Six activity levels were implemented, following the SelfLearn design system’s color palette (based on emerald-500).  
The dynamic color mapping provided a clear distinction between low and high activity levels, while accessibility was ensured by automatically adjusting font colors depending on background contrast.  

Peer reviews were conducted for every pull request within GitHub before merging changes into the main branch.  
This ensured that all contributions met the agreed quality standards and followed the project’s coding conventions.  
Together, these measures established a transparent and collaborative quality culture, where early error detection and design consistency were continuously emphasized.  

---

### 5. Project Management

The Project Management role ensured structured collaboration, transparent communication, and continuous alignment of tasks and milestones.  
The project followed agile principles, managed primarily through Jira, where all tasks were organized into sprints.  
Tickets such as SCRUM-22 (Create Prototype of HeatMap), SCRUM-39 (ADR Frontend Library Decision), and SCRUM-8 (Implement Study Time HeatMap) provided clear links between planning, architecture, and testing. By connecting Jira and GitHub, it was also possible to backtrack from development to ticket and thus to the requirement at any time.  

At the beginning of the project, we created an availability schedule in FigJam to record everyone's personal exams and vacation times. We updated this schedule at regular intervals.

Weekly Discord meetings served to synchronize progress, clarify blockers, and discuss implementation details.  
In addition, WhatsApp was used for day-to-day coordination, enabling quick updates and informal communication.  
This hybrid approach allowed both structured planning and flexible problem-solving, which proved particularly valuable in remote collaboration.  

Visual collaboration was also supported through Figma boards, which contained design prototypes, workflow diagrams, and meeting notes.  
These boards facilitated cross-role coordination and ensured that all team members maintained a shared understanding of priorities and visual direction.  

Through this combination of agile task management, clear documentation, and ongoing communication, the project management role ensured that all development activities remained transparent, traceable, and well-aligned with the project’s overall objectives.  

---

## Notes

This log consolidates all major decisions made by the respective roles during the SelfLearn Analytics feature development.  
It provides a traceable overview of the reasoning, methods, and tools used throughout the project.  
The log will be continuously updated as new decisions are made.  
All individual reflections and takeaways are documented separately in the Lessons Learned report, as required by the project guidelines.  