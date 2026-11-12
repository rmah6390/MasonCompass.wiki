
# MasonCompass - Deliverable 4

## Business Logic Mini-Sprint

CS 321 - Software Engineering  
George Mason University

---

## 1. Change Log

### Personalized Recommendations

During Sprint 1, the Personalized Recommendations feature used hardcoded student information and sample opportunities.

For Deliverable 4, we identified the need to separate the UI, business logic, and persistence layers. The feature was updated to retrieve student profiles and opportunities from a database and generate recommendations through a dedicated service.

The original user-facing requirements and interface remained unchanged. The main changes were to the software architecture and implementation.

*Add Your Sections Here*

## 2. Technology Used


The following technologies and design patterns were used to refine the MasonCompass MVP for Deliverable 4:

| Technology / Pattern | Purpose |
|---|---|
| React | Frontend framework used to build the existing user interface and display dynamic data. |
| JavaScript | Handles frontend functionality and communication with the backend. |
| Vite | Development server and build tool for the React application. |
| Python | Programming language used to implement backend functionality and business logic. |
| FastAPI | Backend framework used to provide API endpoints and connect the frontend with the application layer. |
| SQLAlchemy | Handles database access and object-relational mapping. |
| SQLite | Local database used to store student profiles and opportunities during development. |
| REST API | Enables communication between the frontend and backend using HTTP and JSON. |
| Layered Architecture | Separates the user interface, application logic, and persistence responsibilities. |
| Repository Pattern | Separates database operations from business logic. |
| Git and GitHub | Version control, team collaboration, documentation, and code review. |
| Mermaid | Used to create and document software design diagrams. |

## 3. Contributions and Design Decisions


### Sanaa Karkera - Personalized Recommendations

For Deliverable 4, I refined the Personalized Recommendations feature from our Sprint 1 MVP to follow a three-layer architecture. I kept the existing React interface and connected it to a FastAPI backend that retrieves student profiles and opportunities from a database.

I implemented the recommendation business logic, which compares a student's major, skills, and interests with available opportunities, calculates match scores, and returns ranked recommendations to the frontend.

I separated the business logic into a RecommendationService and used repositories to handle database access. This keeps the UI, business logic, and persistence layers separate and makes the feature easier to maintain and test.

**Design Diagrams:**
- Conceptual Class Diagram
- Detailed Class Diagram
- Sequence Diagram
- Layered Architecture Diagram

**Design Documentation:**
`docs/Sanaa-PersonalizedRecommendations-Diagrams.md`

**Source Code:**
- `backend/services.py`
- `backend/repositories.py`
- `backend/database.py`
- `backend/main.py`
- `backend/seed.json`
- `backend/test_services.py`
- `frontend/src/api.js`
- `frontend/src/App.jsx`
- `frontend/src/components/PersonalizedRecommendations.jsx`


## 4. Software Reuse


### Personalized Recommendations - Sanaa Karkera

I reused the existing Personalized Recommendations interface, opportunity cards, navigation, and CSS styling from our Sprint 1 MVP.

This was beneficial because I could focus on implementing the business logic and database integration without rebuilding the interface. It also helped maintain a consistent user experience across the application.

I used FastAPI and SQLAlchemy for API communication and database access.

**References:**
- [FastAPI](https://fastapi.tiangolo.com/)
- [SQLAlchemy](https://docs.sqlalchemy.org/)

