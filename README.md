# Ibrahim Keskin

**Senior .NET Developer · Backend & System Integration**  
Bremen, Germany · [LinkedIn](https://www.linkedin.com/in/ibrahim-keskin-04)

I build APIs and connect business systems with C# and .NET. In more than 12 years as a developer, I’ve integrated patient portals with hospital systems, modernized payment services and built ERP software. I’ve also led development teams in healthcare.

My core stack is C#, ASP.NET Core, SQL Server, JavaScript, AWS and Azure.

## Selected projects

### [Street geometry API](https://github.com/brhm/PTV_DEMO) · C# and PostGIS

When extending a street on a map, which end should a new point join? A feature flag lets me compare both approaches. The [C# service](https://github.com/brhm/PTV_DEMO/blob/master/src/PTV.Application/Services/StreetService.cs) uses NetTopologySuite to find the nearer end. The [PostGIS query](https://github.com/brhm/PTV_DEMO/blob/master/src/PTV.Infrastructure/Repositories/StreetRepository.cs) appends the point to the end of the line.

### [Deploying a web app to Amazon EKS](https://github.com/brhm/devops_todo) · AWS and Terraform

I used a small React and Node.js app to practice deploying both services to Kubernetes. [Terraform](https://github.com/brhm/devops_todo/tree/master/terraform) provisions the infrastructure. [GitHub Actions](https://github.com/brhm/devops_todo/blob/master/.github/workflows/ci.yml) builds the Docker images, deploys them to EKS and checks both deployments. A separate workflow runs [k6](https://github.com/brhm/devops_todo/blob/master/load-test.js) against the API.

### [Recipe API](https://github.com/brhm/recipe-app-api) · Python and Django REST Framework

Users can upload photos and filter their own recipes by ingredients or tags. I used PostgreSQL for storage and Docker Compose for local development. The [API tests](https://github.com/brhm/recipe-app-api/blob/main/app/recipe/tests/test_recipe_api.py) check that one user’s recipes stay out of another user’s results.

### [Auto Gallery](https://github.com/brhm/spring_autogallery) · Java 21 and Spring Boot

I built this practice project to learn Spring Boot and Spring Data JPA. The [purchase workflow](https://github.com/brhm/spring_autogallery/blob/master/src/main/java/com/brhmkskn/service/impl/SaledCarServiceImpl.java) checks vehicle availability, converts the buyer’s balance to US dollars and records the sale.

## What I plan to build with AI

I want to run and manage AI models on my own PC. My first goal is a local assistant that can search my personal documents, answer questions and point me to the exact passage in the original file.

For businesses, I plan to build custom AI infrastructure that runs on each company’s own systems. It would connect to internal documents and applications while respecting the access permissions employees already have.
