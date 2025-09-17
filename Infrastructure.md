This page documents the infrastructure setup for SelfLearn
---
## ⚙️ Setting up OpenMetadata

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
        

---

## 🔗 Connecting Postgres Database to OpenMetadata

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
        

---

✅ With this setup:

- OpenMetadata runs in a **dedicated containerized environment** (with MySQL as backend).
- Our **SelfLearn Postgres database** is connected as a data source.
- Metadata ingestion is managed and scheduled via **Airflow**.
