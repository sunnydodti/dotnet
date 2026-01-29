# Behavioral Questions & STAR Stories

[Back to Index](README.md)

## STAR Method
Situation, Task, Action, Result. Use this structure for stories.

### 1. Serverless Migration
- **S**: Infrastructure costs were high for idle staging environments.
- **T**: Reduce monthly AWS/Azure bill.
- **A**: Migrated microservices to AWS Lambda / Azure Functions. Implemented auto-scaling rules.
- **R**: Reduced infrastructure cost by **40%**.

### 2. Performance Optimization
- **S**: Search API was taking 3s due to N+1 queries.
- **T**: Improve retrieval speed.
- **A**: Implemented Redis caching for frequent queries and optimized EF Core queries using `.Include()` and `AsNoTracking()`.
- **R**: Improved retrieval speed by **40%** (3s -> ~1.8s) and reduced DB load.

### 3. Legacy Upgrade
- **S**: Legacy Web Forms app was hard to maintain and deploy.
- **T**: Upgrade to modern stack.
- **A**: Incrementally strangled the monolith into .NET 8 modules using YARP (Reverse Proxy).
- **R**: Reduced maintenance overhead by **30%** and enabled cross-platform hosting.

### 4. CI/CD Automation
- **S**: Manual deployments took 1 hour and were error-prone.
- **T**: Automate the release pipeline.
- **A**: Built GitHub Actions/Azure DevOps pipelines with automated testing and blue-green deployment.
- **R**: Deployment time reduced to **15 minutes**.

### 5. Code Quality
- **S**: High bug rate in production.
- **T**: Improve stability.
- **A**: Introduced mandatory Unit Testing (xUnit) and code coverage gates (SonarQube). Wrote 1000+ tests.
- **R**: Reduced production bugs by **35%**.

## Common Questions

- **Why BNP Paribas?**: Focus on their reputation in fintech, commitment to innovation (if applicable), or specific tech stack alignment.
- **Biggest Technical Challenge**: Pick one of the STAR stories (e.g., Performance or Migration).
- **Conflict Handling**: "I focus on the problem, not the person. I listen to understand their perspective, present data/evidence, and look for a compromise that benefits the project."
- **Ensuring Code Quality**: "Code Reviews, Static Analysis (SonarQube), Unit Tests, and following SOLID principles."
