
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


### Student Profile

During Sprint 1, the Student Profile stored information temporarily. The information was lost when the page was refreshed.

During Deliverable 4, I identified the need to save student information in a database. I connected the existing profile page to the backend and added business logic to check and save student information.

The original design and user requirements stayed the same. The main change was making the profile functional and allowing recommendations to update based on saved information.

### Oppertunity Discovery

After sprint one, the oppertunites were hardcoded. It was all strictly front end as well, not Bussniess logic or peristance layers.

After deliverable 4, the opportunities are now dynamically loaded. Business logic and persistence layer now implemented. Added loading and error handling. Back end repository and database now exists.

Original UI interface remains, only architecture and implementation has been updated.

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
| Python unittest | Used to test the student profile and recommendation business logic. |
| Uvicorn | Used to run the Python backend locally. |

## 3. Contributions and Design Decisions


### Shared Component Contributions

The table below documents the distribution of work for Deliverable 4, including individual features and shared components. For components that multiple team members contributed to, the percentage represents each member's contribution to that specific component.

| Component | Team Member(s) | Contribution |
|---|---|---|
| Personalized Recommendations | Sanaa Karkera | 100% |
| Student Profile | Ridha Mahmood | 100% |
| Shared Backend / FastAPI Setup | Sanaa Karkera, Ridha Mahmood | 50/50|
| Shared Database Infrastructure | Sanaa Karkera, Ridha Mahmood | 50/50 |
| Frontend Integration | Sanaa Karkera, Ridha Mahmood | 40/60 |
| Internship Discovery – Opportunity Details | Trey Irizarry | 100% |
| Opportunity Search and Filtering | Sadia Moi | 100% |
| Saved Opportunities | Taj Dhaliwal | 100% |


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

### Ridha Mahmood - Student Profile

For Deliverable 4, I connected the existing Student Profile page to the backend and database. I added functionality to retrieve, edit, validate, and save student information.

I created ProfileService to handle business logic and extended ProfileRepository to save information to the database. I kept the original interface and separated the UI, business logic, and persistence layers.

I also integrated Sanaa’s code and tested both features together. All six unit tests passed, and recommendations changed when the student profile was updated.

Design Diagrams:

* Conceptual Class Diagram
* Detailed Class Diagram
* Sequence Diagram
* Layered Architecture Diagram

Design Documentation: [Ridha-StudentProfile-Diagrams.md](https://github.com/rmah6390/MasonCompass/blob/deliverable-4/docs/Ridha-StudentProfile-Diagrams.md)

Source Code:

* frontend/src/components/StudentProfile.jsx
* frontend/src/api.js
* backend/main.py
* backend/services.py
* backend/repositories.py
* backend/test_services.py

### Trey Irizarry - Internship Opportunity Discovery 

I was responsible for updating the internship discovery portion of our system. Updated this portion from just a frontend UI layer to now implementing a Business logic and Persistence layer. It now has a working backend integrated into the frontend.

Backend logic is separated into a OppertunityService and OppertunityRepository to handle the business logic. Database model also allows info to be stored.

Design Diagrams:

*Conceptual Class Diagram

*Detailed Class Diagram

*Sequence Diagram

*Layered Architecture Diagram

Source Code:

*frontend/src/services/opportunityService.js
*backend/app/database.py 
*backend/app/models.py 
*backend/app/repository.py
*backend/app/service.py 
*backend/app/main.py 

modified:

*frontend/src/components/OpportunityDetails.jsx
*frontend/src/App.jsx


## 4. Software Reuse


### Personalized Recommendations - Sanaa Karkera

I reused the existing Personalized Recommendations interface, opportunity cards, navigation, and CSS styling from our Sprint 1 MVP.

This was beneficial because I could focus on implementing the business logic and database integration without rebuilding the interface. It also helped maintain a consistent user experience across the application.

I used FastAPI and SQLAlchemy for API communication and database access.

**References:**
- [FastAPI](https://fastapi.tiangolo.com/)
- [SQLAlchemy](https://docs.sqlalchemy.org/)

### Student Profile - Ridha Mahmood

I reused the existing Student Profile interface and CSS created by Sadia Mou during Sprint 1. I also reused the shared backend and database setup created by Sanaa Karkera.

Reusing this code saved time and allowed me to focus on adding business logic and database functionality without changing the original design.

I used FastAPI and SQLAlchemy to connect the frontend to the backend and save student information.

**References:**
* [FastAPI](https://fastapi.tiangolo.com/)
* [SQLAlchemy](https://www.sqlalchemy.org/)

### Internship Opportunity Discovery - Trey Irizarry

Reused the existing react structure from the last deliverable, using the same UI, just with different implementation.

Used FastAPI and SQLAlchemy like my peers to integrate all levels. 

**References:**
- [FastAPI](https://fastapi.tiangolo.com/)
- [SQLAlchemy](https://docs.sqlalchemy.org/)