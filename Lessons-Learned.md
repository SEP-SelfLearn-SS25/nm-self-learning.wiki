# Lessons Learned

## Overview
During the development of the **Student Analytics** and **Study Time HeatMaps** features for the SelfLearn platform at the University of Hildesheim, we gained extensive insights into both technical and organizational aspects of collaborative software development.  

Our work combined backend integration, frontend visualization, UX design, and agile teamwork within a **modular Nx monorepo environment**. Throughout the process, we encountered several challenges related to environment setup, requirements engineering, architectural decisions, data modeling, quality assurance, and cross-team communication.  

This page summarizes the key lessons we learned and the recommendations we would make for future development projects of similar complexity.

---

## 1. Environment Setup and Technical Foundations

### Initial Challenges
Setting up the environment turned out to be significantly more difficult and time-consuming than expected.  
Configuring the Docker-based remote development server, database connections, and VS Code setup took several iterations before the project ran smoothly. The lack of detailed setup documentation and inconsistent communication between stakeholders slowed down our initial progress.

Understanding the **Nx monorepo structure** and how the different parts — frontend, backend, and shared libraries — interacted with each other was another early challenge. Since the SelfLearn system was already a large and modular platform, even small configuration issues could affect multiple areas at once.

### Lessons
- Environment setup should never be underestimated. It requires dedicated time and clear documentation.  
- We learned that establishing a **shared, reproducible setup guide** (including credentials, Docker commands, and server configuration) prevents individual blockers.  
- It is crucial to test the environment early with simple end-to-end runs to confirm that all dependencies are connected correctly.  
- Pair setup sessions and joint debugging helped us resolve configuration issues faster.

---

## 2. Requirements Engineering and Data Modeling

### Dependencies and Complexity
At the beginning of the project, we underestimated how interconnected the different features and datasets would be.  
Designing a clear **Entity-Relationship Model (ERM)** and class structure for new analytics features initially seemed straightforward. However, once the frontend was connected to real backend data, we realized that even small design changes had major downstream effects.

Metrics such as learning time, average completion rate, and consistency of study habits required data from multiple sources. These had to be aggregated, normalized, and transformed before the frontend could visualize them correctly.

### Lessons
- We learned that **requirements engineering** is not a one-time task but an ongoing process throughout development.  
- More time should be spent early on defining **data flows**, identifying dependencies, and aligning frontend and backend expectations.  
- A well-documented data model and clear communication between developers helped avoid mismatches.  
- Future projects should include a dedicated phase for **requirements refinement** before implementation begins.

---

## 3. Architectural and Technical Decisions

### Choosing Sustainable Tools
One of the most significant technical lessons came from our work on the HeatMaps feature.  
We initially chose the `Chart.HeatMap` plugin for Chart.js but later discovered it was no longer maintained and incompatible with **Chart.js v4**.  
After multiple integration failures, we switched to **`chartjs-chart-matrix`**, the officially supported and actively maintained library, which resolved our compatibility issues and allowed for a more stable visualization setup.

This change demonstrated how essential it is to evaluate the **long-term maintainability and support** of third-party libraries before integrating them.

### Documenting Decisions
To ensure technical traceability, we documented the decision in an **Architecture Decision Record (ADR)** titled “Frontend Library Decision.”  
Having such documentation helped maintain a clear record of why specific decisions were made, which improved transparency for future developers.

### Lessons
- We learned to always verify library compatibility with the project’s current framework versions.  
- Architectural decisions should be **documented and reviewed collectively** to ensure team-wide understanding.  
- Choosing well-maintained tools saves significant rework later in the project.  
- Regular ADRs provide a reliable reference for future architectural discussions.

---

## 4. Data Handling and Time Zone Management

### Time Zone Issue
While integrating backend data, we encountered a subtle but impactful problem related to **timestamps without time zones** in the PostgreSQL database.  
Browsers automatically converted these values to local times (UTC+1/UTC+2), which led to incorrect activity visualizations. For example, study sessions appeared shifted by one or more hours.

### Our Solution
We implemented a **normalization logic** to ensure consistent time display across all devices and time zones. This fix required a deeper understanding of how JavaScript handles time values and how the backend structures timestamps.

### Lessons
- Small data-handling details can have significant implications on user-facing results.  
- Time zone management must be considered early, especially for platforms with international users.  
- Testing data output with real examples revealed these issues faster than mock data would have.

---

## 5. Collaboration and Project Management

### Communication and Coordination
Our team worked in an agile setup using **Jira** for task management, **Discord** for weekly team meetings, and **WhatsApp** for quick coordination.  
This combination allowed us to communicate effectively and ensure transparency in progress tracking. We created tickets for each feature (e.g., SCRUM-21 to SCRUM-39 for the HeatMap component) and regularly updated their status during sprints.

Having members with different technical backgrounds also encouraged knowledge sharing — for example, frontend and backend developers supporting each other through code reviews and pair programming sessions.

### Lessons
- Regular meetings and structured sprint reviews helped us identify issues early and improve continuously.  
- Clearly defining responsibilities (e.g., for requirements, testing, or documentation) prevented confusion.  
- Using shared boards and communication tools ensured everyone had access to the same information.  
- Documentation in GitHub Wiki and ADRs kept progress traceable for supervisors and team members.

---

## 6. User Experience and Information Design

### Clarity Over Quantity
We initially assumed that providing more data would make the dashboard more useful. However, we learned that **more information does not necessarily mean better understanding**.  
The challenge was to design visualizations that remain clear and interpretable even as complexity grows.

In the analytics dashboards, we focused on creating meaningful visual feedback instead of overwhelming users with too many metrics. For example, the HeatMaps were accompanied by a color legend, concise tooltips, and adaptive layouts for different screen sizes.

### Lessons
- A good overview is more valuable than excessive information.  
- Designing from the **user’s perspective** helped us identify which insights were truly relevant.  
- Responsive layouts (2×2 on desktops, 1×4 on mobile) and consistent color usage improved usability.  
- Visual clarity, contrast, and consistent UX patterns are critical for user engagement and comprehension.

---

## 7. Quality Assurance and Testing

### Testing Approach
Throughout the project, we integrated **Jest** for unit tests and **Cypress** for end-to-end tests.  
Automated testing allowed us to verify critical components such as API calls, chart rendering, and user interactions.  
In addition, peer reviews on GitHub pull requests helped maintain code quality and consistency between contributors.

### Lessons
- Testing should be included from the very beginning, not only at the end of implementation.  
- Writing tests early helped us detect breaking changes in APIs or data structures quickly.  
- Continuous integration with automated test runs (via GitHub Actions) ensured a stable main branch.

---

## 8. Organizational and Interpersonal Lessons

### Working as a Diverse Team
We worked with team members of different technical levels and specializations, which required clear communication and mutual support.  
We learned that sharing knowledge — for example, explaining complex API logic or frontend state management — strengthened the whole team.  
Regular retrospectives allowed us to reflect on collaboration and improve how we divided responsibilities and supported each other.

### Lessons
- Effective teamwork depends on **open communication** and mutual respect.  
- Pair programming and shared debugging sessions were key to solving problems faster.  
- Diversity in experience led to more creative solutions and broader learning for everyone.

---

## 9. Key Takeaways
- Environment setup takes more effort than expected — plan time and document everything.  
- Requirements engineering is the foundation of smooth implementation.  
- Architectural decisions must be recorded and revisited as the project evolves.  
- Clear data handling rules prevent subtle but serious visualization errors.  
- Good UX means clarity and simplicity, not data overload.  
- Regular communication and structured teamwork are essential for success.  
- Testing and documentation should be integral parts of the workflow from day one.  

---

## Summary
Overall, the project taught us that successful software development requires not only technical expertise but also structured planning, communication, and user-centered design.  
We learned to navigate complex architectures, make sustainable technical decisions, and translate large data structures into intuitive and meaningful visualizations.  
These experiences form a valuable foundation for our future projects and professional development as a team.
