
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

### Saved Opportunities

During Sprint 1, the Saved Opportunities feature used temporary React state to track bookmarked opportunities. Bookmarks were not stored in the database, so they could be lost when the application refreshed.

For Deliverable 4, I implemented the Saved Opportunities backend using a dedicated business logic and persistence layer. I added a SQLAlchemy database model, repository operations, and service methods for saving, retrieving, and removing bookmarked opportunities.

I also added three FastAPI endpoints to expose this functionality. The service validates opportunity IDs, checks for duplicate bookmarks, and associates saved opportunities with the demonstration student.

The original frontend interface remains unchanged. Frontend integration and runtime testing are still pending.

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
| Opportunity Search and Filtering | Sadia Mou | 100% |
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
'docs/Trey-InternshipDiscovery-Diagrams.md'
Design Diagrams: [Diagrams](https://github.com/rmah6390/MasonCompass/blob/deliverable-4/docs/Trey%20Irizarry%20-%20Internship%20Discoverty%20Oppertunity)

* Conceptual Class Diagram:[Click here](https://github.com/user-attachments/assets/6a592e68-a0b2-4665-887e-209a98ffbf64)

* Detailed Class Diagram: [Click here](https://github.com/user-attachments/assets/eb890272-b180-4c59-a0c4-4124bfdc4984)

* Sequence Diagram: [Click here](https://github.com/user-attachments/assets/869695a5-90d7-4abc-ae6e-eebbdd49d8db)

* Layered Architecture Diagram: [Click here](https://github.com/user-attachments/assets/d010b467-f74c-4574-a0d6-c104a9a0a8ef)


Source Code:

* frontend/src/services/opportunityService.js
* backend/app/database.py 
* backend/app/models.py 
* backend/app/repository.py
* backend/app/service.py 
* backend/app/main.py 

modified:

* frontend/src/components/OpportunityDetails.jsx
* frontend/src/App.jsx

### Taj Dhaliwal - Saved Opportunities

For Deliverable 4, I implemented the Saved Opportunities backend to support persistent student bookmarks.

I added a `SavedOpportunity` database model and a `SavedOpportunityRepository` to handle database operations. I also implemented `SavedOpportunityService` to validate opportunities, prevent duplicate saves, retrieve saved opportunities, and remove bookmarks.

The feature exposes three FastAPI endpoints: `GET /api/saved`, `POST /api/saved/{opportunity_id}`, and `DELETE /api/saved/{opportunity_id}`.

**Design Decisions:**

- Separated business logic from database access using the repository pattern.
- Reused the existing opportunity repository to validate and retrieve opportunities.
- Used the existing `demo-student` identifier for consistency with the MVP.
- Preserved the existing frontend interface for integration.

**Design Diagrams:**

- Conceptual Class Diagram
- Detailed Class Diagram
- Sequence Diagram
- Layered Architecture Diagram

**Design Documentation:** `docs/Taj-SavedOpportunities-Diagrams.md` (pending upload)

**Source Code:**

- `backend/database.py`
- `backend/repositories.py`
- `backend/services.py`
- `backend/main.py`

**Integration Status:** Backend files sent to Ridha. Frontend integration, runtime testing, and peer review have not yet been confirmed.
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


### Change Log — Sadia Mou
Opportunity Search & Filtering

* Added search and filtering business logic using SearchFilterService.
* Added a FastAPI endpoint for searching opportunities.
* Prepared frontend integration to display opportunities based on selected filters.
* Added support for keyword, category, major, and location filtering.
* Prepared unit tests for the search and filtering functionality.
* Added four design diagrams describing the feature’s structure and behavior.

Contributions and Design Decisions

For Deliverable 4, my assigned feature was Opportunity Search & Filtering. I worked on connecting the frontend search interface with the backend so students can find opportunities based on their interests.

I used a separate SearchFilterService class to handle the filtering logic instead of placing everything inside the API endpoint. I chose this approach because it keeps the code organized and makes it easier to test.

I also designed the feature to use the existing database repository rather than creating another way to access the data.

Software Reuse:

I reused several existing parts of the MasonCompass project, including:

* The OpportunityFilters React component for the search interface.
* The OpportunityRepository class for retrieving database records.
* The existing FastAPI backend structure.
* The existing SQLAlchemy database models.
* The team’s frontend styling and navigation structure.

Reusing these components helped keep my feature consistent with the rest of the application and avoided unnecessary duplicate code.

Design Diagrams

My four diagrams are included in the following file:

Search & Filtering Design Diagrams

The file includes:

1. Conceptual Class Diagram
2. Detailed Class Diagram
3. Sequence Diagram
4. Layered Architecture Diagram

Peer Review

Reviewer: completed

Review status: completed 
Approval: Received by Trey



### Saved Opportunities - Taj Dhaliwal

I reused the existing MasonCompass FastAPI backend, SQLAlchemy database configuration, and database session management rather than creating a separate backend system.

I also reused the existing `OpportunityRepository` to retrieve opportunity information and verify that opportunities exist before they are saved.

The Saved Opportunities implementation follows the same service and repository architecture used by the Personalized Recommendations and Student Profile features.

This reduced duplicated code, maintained consistency across the application, and made the new functionality easier to integrate with the existing frontend.

**References:**
- [FastAPI](https://fastapi.tiangolo.com/)
- [SQLAlchemy](https://docs.sqlalchemy.org/)
- [React](https://react.dev/)
