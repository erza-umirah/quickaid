
# quickaid
QuickAid was developed as the capstone project for the Microsoft Full Stack Developer Program. The application was originally on Microsoft Azure, with Azure Static Web Apps for the frontend, Azure Functions for the Python backend, and Azure Cosmos DB for data storage.

The original Azure deployment is no longer active because the Azure for Students subscription used during development has expired.

To keep the project accessible, the frontend has been redeployed as a static website using GitHub Pages. 

# QuickAid – Smart Campus Helpdesk

Beginner-friendly Azure-based helpdesk app using:
- Static HTML frontend
- Python Azure Functions backend
- Cosmos DB for data storage

## Initial Deployment

### 1. Frontend
Deploy `frontend/index.html` to Azure App Service.

### 2. Backend
Deploy `api/` using VS Code Azure Functions extension.

### 3. Cosmos DB
Create:
- Database: `QuickAidDB`
- Container: `Tickets` with partition key `/id`
Add `COSMOS_ENDPOINT` and `COSMOS_KEY` to Azure Function App settings.

## Current Deployment
Frontend: GitHub Pages

Backend: Azure Functions (original deployment no longer active)

Database: Azure Cosmos DB (original deployment no longer active)

The currently hosted version provides the frontend interface. Features that require the backend API or database may not be fully functional.

### Project Background
This capstone project was developed as part of the Microsoft Full Stack Developer Program, where I applied my learning in web development, REST API development, database integration, and cloud deployment to build a Smart Campus Helpdesk application. 
