### Version Management

GitHub was used as the central version control system for collaborative development. Branch workflows and Pull Requests ensured traceable, reviewable evolution of the codebase.

### Documentation Systems

Documentation was maintained in GitHub Wiki, Jira and FigJam. Architecture decisions, meeting notes, refinement results and domain modeling were stored in these systems to ensure transparency and traceability.

### Build Management

NPM and NPX were used for dependency management, build execution and script orchestration. They ensured reproducible builds and consistent developer workflows across environments.

### CI/CD Infrastructures

GitHub Actions automated build, tests and linting pipelines on every Pull Request. This enabled fast feedback cycles and prevented breaking changes from entering the main branch.

### Defect Tracking

Defects, bugs and regressions were logged and managed in Jira. Issues were linked to feature epics and user stories to preserve traceability from defect → cause → resolution.

### Demo- and production systems

We reused an existing Demo System to speed up integration and validation testing during development. A new dedicated Demo Instance of the Data Catalog was created to test data-driven views and metrics independently of production data.