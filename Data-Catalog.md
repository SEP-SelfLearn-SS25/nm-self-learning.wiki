The Data Catalog in SelfLearn is used to document and centralize our project’s metrics and make them understandable, transparent, and searchable for the team.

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

Example guest account:

| Field    | Value                     |
| -------- | ------------------------- |
| Username | `guest@uni-hildesheim.de` |
| Password | `X1$7Fd!q`                |

Guests can browse metadata and read metric definitions.

The catalog can be accessed (internal/VPN) at: [http://147.172.178.48:8585](http://147.172.178.48:8585/)

---

## 6. Feedback from the SelfLearn project team

Current practical status:

- The team is **not yet actively using** the catalog as part of daily workflow.
    
- Main reasons: documentation effort is perceived as high for a small voluntary project; contributors prioritized coding features over cataloging.
    
- That said, documentation was created proactively to ensure future clarity and smoother onboarding.
    

---

## 7. Setting up OpenMetadata

1. **Create a directory for OpenMetadata**

    `mkdir openmetadata-docker && cd openmetadata-docker`
2. **Download the Docker Compose file from GitHub Releases**

    `curl -sL -o docker-compose.yml https://github.com/open-metadata/OpenMetadata/releases/download/1.9.7-release/docker-compose.yml`
    > **Note:** OpenMetadata requires a **MySQL database** for its internal metadata storage.  
    > We use MySQL here because our Postgres instance is already in use by SelfLearn.
    
3. **Start the Docker Compose services**
    
    `podman-compose -f docker-compose.yml up --detach`
    
    > **Important:** Make sure you are running this outside of a container environment.
4. **Log in to OpenMetadata**
    - URL: [http://147.172.178.48:8585](http://147.172.178.48:8585)    
    - Username: `admin@open-metadata.org`    
    - Password: `admin`
5. **Log in to Airflow** (for scheduling metadata ingestion jobs)
    - URL: [http://147.172.178.48:8080](http://147.172.178.48:8080)    
    - Username: `admin`
    - Password: `admin`

### Connecting Postgres Database to OpenMetadata

1. **Log in to OpenMetadata**
    - URL: [http://147.172.178.48:8585](http://147.172.178.48:8585)        
    - Username: `admin@open-metadata.org`        
    - Password: `admin`    
2. **Navigate through the UI**    
    - `Settings` → `Services` → `Databases` → `Add New Service` → `Postgres`      
3. **Configure the service** 
4. **Enter connection details**    
    - **Username:** `username`      
    - **Password:** `password`       
    - **Host and Port:** `host.docker.internal:5432`
    - **Database:** `SelfLearningDb` _(select “Ingest All Databases” if multiple schemas should be included)_

### With this setup:

- OpenMetadata runs in a **dedicated containerized environment** (with MySQL as backend).
- Our **SelfLearn Postgres database** is connected as a data source.
- Metadata ingestion is managed and scheduled via **Airflow**.

    