# E2E Tests with Cypress

End-to-end (E2E) tests in SelfLearn are used to validate that all core functionality works correctly from the perspective of a user — for example, metrics display, dashboards, and navigation.

Cypress was already part of the project but had not been used for a long time, so the setup was outdated and tests were throwing errors.

---

## 1. Fixing outdated Cypress setup

To resolve errors and bring Cypress up-to-date:

- Basic dependencies were added to the base image using a fork of the development environment:  
    [https://github.com/SEP-SelfLearn-SS25/infrastructure-devenv](https://github.com/SEP-SelfLearn-SS25/infrastructure-devenv)
    
- This allowed the Cypress environment to build correctly and run tests.
    

---

## 2. CI/CD for Cypress packages

To handle updates and new package builds:

- A **GitHub Actions CI/CD pipeline** was set up.
    
- This pipeline automatically builds and publishes updated Cypress packages when dependencies are upgraded.
    

---

## 3. Dependency upgrades

- Using **npm-check-updates** and related libraries, most outdated dependencies were upgraded.
    
- The goal was to use the **latest possible Cypress version**, which is **Cypress 14**.
    
- This ensures compatibility with modern browser versions and Node.js runtime.
    

---

## 4. Running the tests

Tests are executed from the root of the repository using `npx cypress run` with the project and spec file specified:

### Student Metrics E2E Test

```bash
npx cypress run --project=apps/site-e2e --spec "apps/site-e2e/src/e2e/student-metrics.cy.ts"
```

### Author Metrics E2E Test

```bash
npx cypress run --project=apps/site-e2e --spec "apps/site-e2e/src/e2e/author-metrics.cy.ts"
```

- These commands run the respective E2E tests in headless mode and generate a test report.
    
- They are currently the recommended way for developers to verify metric functionality after changes.
    