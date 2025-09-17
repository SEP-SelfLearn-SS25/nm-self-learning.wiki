
This page outlines the **staging concept** for the **OpenMetadata Data Catalog** in the SelfLearn project. It ensures that metadata management is consistent across different environments while supporting development workflows.

## Environments

OpenMetadata should ideally be deployed alongside the main **SelfLearn environments**:

|Environment|Purpose|Notes|
|---|---|---|
|**Development (dev)**|Developers can test metadata ingestion and cataloging on experimental features.|Optional for temporary branches.|
|**Integration (int / staging)**|Validate OpenMetadata configurations and ingestion pipelines with a near-production dataset.|Mirrors production setup but with safe, anonymized data.|
|**Production (prod)**|Live metadata catalog used by all stakeholders for data discovery and governance.|High availability and backups required.|

> Optional deployments can also be created for **feature branches**, allowing developers to test new ingestion pipelines or schema changes without affecting shared environments.

---

## Deployment & Branching Strategy

We use **Jenkins** for branch management and CI/CD. OpenMetadata deployments can be tied to the branch strategy:

1. **Main Branches**
    
    - `dev` → OpenMetadata Dev instance
        
    - `int` → OpenMetadata Integration/Staging instance
        
    - `prod` → OpenMetadata Production instance
        
2. **Feature Branches (optional)**
    
    - When a developer creates a new feature branch, a temporary OpenMetadata instance can be spun up using Docker Compose.
        
    - Jenkins pipelines can automate:
        
        - Container deployment
            
        - Metadata ingestion jobs
            
        - Cleanup after feature merge
            

---

## Benefits of This Staging Concept

- **Safe testing:** Developers can experiment without impacting production metadata.
    
- **Consistent governance:** All environments maintain the same catalog structure and policies.
    
- **CI/CD integration:** Jenkins pipelines automate deployments, ensuring reproducibility and traceability.
    
- **Scalable feature testing:** Feature branches can optionally run isolated OpenMetadata instances for testing new integrations or ingestion logic.
    

---

## Suggested Implementation Notes

- Use **Docker Compose** for spinning up temporary instances for dev, int, or feature branches.
    
- Use **Airflow** to schedule ingestion pipelines consistently across environments.
    
- Optionally, enable **branch-based cleanup** in Jenkins to remove temporary OpenMetadata instances once feature work is merged.
    

---

This concept ensures that **metadata governance and discovery are maintained across all stages**, while also allowing safe experimentation for development and feature work.

