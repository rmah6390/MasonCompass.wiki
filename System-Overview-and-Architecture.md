<img width="2188" height="1270" alt="Architecture diagram " src="https://github.com/user-attachments/assets/1cf2e4c5-18ef-410d-9f0b-ede9b7f8da2e" />
## System Overview

MasonCompass is a proposed web-based platform designed to help George Mason University students discover academic, professional, and extracurricular opportunities through one centralized dashboard. It brings together information about internships, research positions, scholarships, campus events, and academic resources.

## Proposed System Architecture

MasonCompass follows a three-tier architecture separating the frontend, backend, and database.

### Frontend – Presentation Layer
**Technologies:** React, TypeScript, Tailwind CSS

The frontend provides the student dashboard, profile management, opportunity discovery, search and filtering, and opportunity details interfaces.

### Backend – Application Layer
**Technologies:** Python, FastAPI

The backend processes student requests, retrieves opportunity listings, applies search filters, and supports personalized recommendations using Python-based rule matching.

### Database – Data Layer
**Technology:** PostgreSQL

The database is planned to store student profiles, opportunity listings, eligibility information, and saved opportunities.

### Authentication and External Data
GMU Single Sign-On is proposed, subject to authorization. The initial prototype will use sample or curated opportunity data. External GMU system integrations depend on available APIs and permissions.

## Research Opportunity Discovery Workflow

1. The student opens Research Opportunities from the MasonCompass dashboard.
2. The student enters keywords or selects research filters.
3. The frontend sends the search request to the backend.
4. The backend retrieves matching opportunity information.
5. The frontend displays relevant research listings.
6. The student selects a listing to review its description and requirements.
7. The student follows the original opportunity link to the university or department website.

This workflow corresponds to the Research Opportunity Discovery storyboard in [GitHub Issue #4](https://github.com/rmah6390/MasonCompass/issues/4).

## Connection to Deliverable 02

The architecture supports the user interactions illustrated in the team's storyboards, including profile creation, personalized recommendations, internship discovery, scholarship discovery, and research opportunity discovery. The consolidated Feature 1 storyboard is maintained separately in the Wiki.

**Architecture Documentation:** Taj Dhaliwal | CS 321 – Deliverable 02