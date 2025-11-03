# Data Catalog

The Data Catalog in SelfLearn is used to document and centralize our project’s metrics and make them understandable, transparent, and searchable for the team.

An author in our context = **course creator**.

Unlike large enterprise systems where the concept of a data catalog is obvious from the start → in SelfLearn the need emerged as we proactively defined a set of new metrics for the project. To avoid those metrics becoming tribal knowledge later, we documented them in the catalog **from the start**.

---

## 1. What is a Data Catalog?

A data catalog organizes, describes, and documents datasets, metrics, and metadata so they become understandable and usable for humans.

It helps answer:

- what do we measure?
    
- where does the data come from?
    
- how is the value computed?
    
- what is the meaning and business definition behind it?
    

It simplifies onboarding, metric evolution, and communication.

---

## 2. What problem does the Data Catalog solve in SelfLearn?

- We defined a set of **new metrics** for SelfLearn during this project.
    
- The catalog captures these definitions now so that their calculation logic, owners, and purpose are clear from day one.
    
- This prevents future confusion if contributors change or the project scales, and it makes metric evolution traceable and auditable.
    

Short version: **we document proactively so the metrics never become undocumented tribal knowledge.**

---

## 3. Which Data Catalog was chosen?

We selected **OpenMetadata**.

The decision and reasoning are recorded in the project ADR:  
👉 [ADR: Data catalog for data overview (OpenMetadata)](https://github.com/SEP-SelfLearn-SS25/nm-self-learning/blob/master/docs/arch/0009-data-catalog-for-data-overview.md)

---

## 4. How is the Data Catalog set up?

- Runs on our Linux server via Podman using the project Dockerfile.
    
- OpenMetadata is connected to our project database by entering the database connection information during service setup.
    
- Setup was kept intentionally lightweight to match the project’s voluntary nature.
    

Note: configuration details (DB host, credentials, connection strings) are stored in the deployment config and not included here.

---

## 5. Accessing the Data Catalog

Example guest account (replace with real credentials as needed):

| Field    | Value                     |
| -------- | ------------------------- |
| Username | `guest@uni-hildesheim.de` |
| Password | `X1$7Fd!q`                |

Guests can browse metadata and read metric definitions — they do not have destructive permissions.

The catalog can be accessed (internal/VPN) at: [http://147.172.178.48:8585](http://147.172.178.48:8585/)

---

## 6. Feedback from the SelfLearn project team

Current practical status:

- The team is **not yet actively using** the catalog as part of daily workflow.
    
- Main reasons: documentation effort is perceived as high for a small voluntary project; contributors prioritized coding features over cataloging.
    
- That said, documentation was created proactively to ensure future clarity and smoother onboarding.
    

---

## Lessons Learned

- Document metrics **from the start** when you define them — proactive documentation is easier than retroactive cleanup.
    
- A data catalog only delivers value when _multiple people_ contribute and keep entries updated.
    
- For voluntary student projects, lower the friction to document (templates, automations) or adoption will lag.
    
- The catalog investment pays off later — especially for handovers, scaling, or semester-to-semester continuity.
    