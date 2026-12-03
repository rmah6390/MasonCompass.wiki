# Deliverable 5 – Endgame Sprint

**Project:** MasonCompass  
**Course:** CS 321 – Software Engineering  
**Semester:** Fall 2026

**Team Members:** Ridha Mahmood, Sanaa Karkera, Sadia Rahman Mou, Taj Dhaliwal, and Trey Irizarry

## Change Log

During the development of MasonCompass, our team improved the original frontend prototype by implementing and integrating backend business logic and database operations.

The following changes were completed during Deliverable 4:

- **Student Profile:** Added backend validation and database storage so students can save and update their profile information.
- **Personalized Recommendations:** Connected recommendations to saved student profiles and added rule-based opportunity ranking.
- **Opportunity Search and Filtering:** Connected keyword, category, major, and location filtering to the backend.
- **Opportunity Details:** Added an API endpoint for retrieving individual opportunity information from the database.
- **Saved Opportunities:** Connected bookmarking functionality to the backend and database so saved opportunities persist after refreshing the application.
- **System Architecture:** Integrated the React frontend, Python business logic, and SQLAlchemy database repositories.
- **Testing:** Completed 25 backend unit tests and a successful frontend production build during Deliverable 4.
- **Documentation:** Updated our README files, design diagrams, and implementation documentation to match the integrated application.

For Deliverable 5, the team is completing the Endgame documentation, reviewing the application, and preparing the final demonstration.

**Final feature agreement:** The team requested clarification regarding the final feature and Patriot AI requirements. An approved exemption or alternative feature agreement has not yet been confirmed.

## Technology Used

MasonCompass follows a layered software architecture that separates the user interface, business logic, and database operations.

| Technology | Purpose |
|---|---|
| React | Builds the student-facing application interface |
| JavaScript and JSX | Implements frontend components and interactions |
| Vite | Runs and builds the frontend application |
| Python | Implements backend business logic |
| FastAPI | Provides API endpoints connecting the frontend and backend |
| SQLAlchemy | Manages database models and repository operations |
| SQLite | Stores student profile information, opportunities, and saved bookmarks |
| Git and GitHub | Supports version control and team collaboration |
| GitHub Issues and Projects | Organizes project tasks and implementation work |
| Mermaid | Documents software design using class, sequence, and architecture diagrams |

### Software Architecture

The application is organized around three main layers:

1. **Presentation Layer:** React components display student profiles, recommendations, opportunities, search results, and saved bookmarks.
2. **Business Logic Layer:** Python service classes validate information, rank recommendations, filter opportunities, and manage bookmarks.
3. **Persistence Layer:** SQLAlchemy repositories interact with SQLite to retrieve and store application data.

Keeping these responsibilities separate helped the team integrate features developed by different members.

### Running and Testing the Application

Detailed instructions are available in the [Backend README](https://github.com/rmah6390/MasonCompass/blob/deliverable-4/backend/README.md).

The backend runs through FastAPI, while the frontend runs through Vite.

During Deliverable 4, the team successfully completed 25 backend unit tests and a frontend production build. These results describe the previously tested version.

## Contributions and Design Decisions

Each team member contributed to the implementation and design documentation for their assigned functionality.

### Ridha Mahmood — Student Profile and Integration

Ridha implemented Student Profile business logic, supported backend and database integration, connected application features, and participated in testing.

The Student Profile functionality uses a service to validate student information and a repository to store and retrieve saved data.

**Design documentation:** [Ridha's Four Student Profile Diagrams](https://github.com/rmah6390/MasonCompass/blob/deliverable-4/docs/Ridha-StudentProfile-Diagrams.md)

**Peer review:** Approved by Sanaa Karkera, with approval documented in GitHub Issue #10.

### Sanaa Karkera — Personalized Recommendations

Sanaa implemented the personalized recommendation logic, contributed to backend and database work, and coordinated project activities.

The recommendation service compares student profile information with available opportunities. Its ranking uses major, skills, and interests to calculate relevance.

**Design documentation:** [Sanaa's Four Personalized Recommendations Diagrams](https://github.com/rmah6390/MasonCompass/blob/deliverable-4/docs/Sanaa-PersonalizedRecommendations-Diagrams.md)

**Peer review:** Reviewed and approved by Ridha Mahmood on November 12, 2026. Approval is documented in GitHub Issue #8.

### Sadia Rahman Mou — Opportunity Search and Filtering

Sadia implemented the backend search and filtering logic and connected search selections to opportunity data.

Students can search using keywords and filter opportunities by category, major, and location.

**Design documentation:** [Sadia's Four Search and Filtering Diagrams](https://github.com/rmah6390/MasonCompass/blob/deliverable-4/docs/Sadia-SearchFilter-Diagrams.md)

**Peer review:** Reviewed and approved by Trey Irizarry, as documented in the design file.

### Taj Dhaliwal — Saved Opportunities

Taj developed Saved Opportunities business logic, allowing students to save, retrieve, and remove bookmarked opportunities.

Saved opportunities are stored in the database, allowing them to remain available after refreshing the website.

**Design documentation:** [Taj's Four Saved Opportunities Diagrams](https://github.com/rmah6390/MasonCompass/blob/deliverable-4/docs/Taj-SavedOpportunities-Diagrams.md)

Peer review: Completed. Reviewed and approved by Trey Irizarry

### Trey Irizarry — Opportunity Details

Trey developed Opportunity Details functionality to display descriptions, requirements, organizations, and other available information for selected opportunities.

The feature retrieves opportunity information through the backend rather than relying only on static frontend content.

**Design documentation:** [Trey's Four Opportunity Details Diagrams](https://github.com/rmah6390/MasonCompass/blob/deliverable-4/docs/Trey-InternshipDiscovery-Diagrams.md)

Peer review: Completed. Reviewed and approved by Taj Dhaliwal.

### Design Decisions

The team made several important implementation decisions:

- Use a layered architecture to separate frontend, business logic, and database responsibilities.
- Use SQLite for local development and demonstration.
- Use a demo student while real university authentication remains outside the current implementation.
- Use sample opportunity listings until real external data integrations become available.
- Store profile information and bookmarks in the database rather than relying only on browser state.
- Use rule-based recommendations to provide explainable opportunity matches.
- Test individual service classes before demonstrating the integrated application.

The final team contribution percentages should match the approved contribution record and GitHub Wiki.

## Software Reuse

Software reuse helped the team develop MasonCompass without rebuilding every component from the beginning.

### Reused Frontend Components

The team retained and integrated existing React components from earlier development, including:

- `StudentProfile.jsx` — Student Profile interface
- `PersonalizedRecommendations.jsx` — Recommendation display
- `OpportunityCard.jsx` — Reusable opportunity cards
- `OpportunityFilters.jsx` — Opportunity filtering controls
- `OpportunityDetails.jsx` — Opportunity Details interface
- `App.jsx` — Shared application navigation and integration

These components were integrated with backend functionality rather than recreated from scratch.

### Reused Backend Structure

The team reused its shared FastAPI application and repository structure for multiple features.

For example, Opportunity Details, Search and Filtering, and Personalized Recommendations use the shared opportunity data access structure rather than maintaining entirely separate opportunity databases.

Saved Opportunities also uses the existing opportunity repository to retrieve and validate opportunities before bookmarking them.

### Open-Source Libraries and Frameworks

MasonCompass uses established software libraries, including React, FastAPI, and SQLAlchemy. These third-party technologies provide reusable functionality for building interfaces, API endpoints, and database operations.

### Benefits of Software Reuse

Reusing existing components and shared services helped the team:

- Reduce duplicate code.
- Maintain more consistent behavior.
- Integrate features developed by different members.
- Simplify testing and maintenance.
- Build on functionality completed in earlier sprints.

**Related source code:** [MasonCompass Integrated Implementation](https://github.com/rmah6390/MasonCompass/tree/deliverable-4)

## GTA Agreement Minutes – November 20, 2026

**Meeting date:** November 20, 2026  
**Project:** MasonCompass  
**Team representative:** Trey Irizarry

### Discussion Summary

Based on the team's report of the meeting, the discussion focused on reviewing the existing application and locating documentation from Deliverable 4.

The GTA initially reported difficulty finding the Software Reuse documentation.

A team member directed the GTA to the Deliverable 4 materials containing the information. According to student, the GTA subsequently updated the grade.


### Final Feature Discussion

 We did not recall a specific agreement being finalized for an additional Deliverable 5 feature during the meeting.

The team subsequently requested clarification about the final feature expectations, including the Patriot AI requirement mentioned in the written instructions.

**Agreement status:** A specific final feature agreement or exemption from the Patriot AI requirement has not been independently confirmed.

The team will report any official clarification accurately rather than assume that a requirement was waived.

## UX, Software Design, and Implementation Takeaways

### UX Design Takeaways

Our team learned that a working application must also provide a clear and consistent user experience.

Students need to understand how to navigate between profile information, recommendations, opportunity discovery, details, and saved bookmarks.

We also learned that clear labels, consistent layouts, and useful feedback help reduce confusion when users interact with the application.

### Software Design Takeaways

Separating the presentation, business logic, and persistence layers made it easier to organize our code.

Each team member could work on assigned functionality while using shared backend services and database repositories.

The design diagrams helped document how components communicate and how information moves through the system.

### Implementation Takeaways

One of our biggest challenges was integrating independently developed features into one working application.

Features that worked separately also needed to operate together without interfering with one another.

Testing helped us verify business logic and confirm that user actions such as editing a profile or saving an opportunity were connected to backend operations.

During Deliverable 4, 25 backend unit tests passed, and the frontend production build was successful.

### Product Screenshots

**Screenshot 1 — Student Profile**

<img width="798" height="879" alt="Screenshot 2026-12-02 at 11 50 42 PM" src="https://github.com/user-attachments/assets/7259be8e-73b3-4060-a679-b1b90cfc54c5" />

Show the profile editing interface and explain how student information is saved.

**Screenshot 2 — Opportunity Discovery and Recommendations**

<img width="1119" height="805" alt="Screenshot 2026-12-02 at 11 51 34 PM" src="https://github.com/user-attachments/assets/09023bf6-999c-42b7-b498-d0735df9bb3b" />


Show available opportunities, search filters, or personalized recommendation results.

**Screenshot 3 — Saved Opportunities**

<img width="1085" height="820" alt="Screenshot 2026-12-02 at 11 52 04 PM" src="https://github.com/user-attachments/assets/d976a2cd-ddb1-4af5-a384-dec189a0481e" />

Show bookmarked opportunities retrieved from the database.

### Design Problem Example 1 — Inconsistent Interface Layouts

During our UX evaluation, we noticed differences between the Discover page and the Opportunity Details page.

The Discover page uses a light background, rounded opportunity cards, and a consistent navigation bar. The Opportunity Details page uses a gray background, a much larger heading, and a different two-column layout.

Although both pages work, these differences make the transition between searching for opportunities and viewing their details feel less consistent.

**Design Lesson:** Related pages should use consistent colors, spacing, headings, and navigation to create a better user experience.

**Future Improvement:** We plan to update the Opportunity Details page so its design matches the Discover page more closely.

**Status:** Identified during UX evaluation. This improvement has not yet been implemented.

<img width="1115" height="880" alt="Screenshot 2026-12-02 at 11 52 48 PM" src="https://github.com/user-attachments/assets/80fa8e7f-d5b1-4453-abd8-0053646d273f" />

<img width="1582" height="642" alt="Screenshot 2026-12-02 at 11 54 56 PM" src="https://github.com/user-attachments/assets/883dbccc-296a-4c7f-8935-fb6dc005ad46" />


### Design Problem Example 2 — Search Results Wording

During our UX evaluation, we identified inconsistent wording in the search results counter.

When we searched for "AI Engineering," the application displayed "1 result found" below the heading but "1 RESULTS" in the result-count badge.

This is a small usability problem because the badge uses plural wording even when only one opportunity is displayed.

**Design Lesson:** User-facing labels should accurately reflect the number of results and use clear, consistent wording.

**Future Improvement:** Update the results counter to display "1 RESULT" for one matching opportunity and "RESULTS" for multiple matches.

**Status:** Identified during UX evaluation and documented for future improvement.

<img width="1119" height="832" alt="Screenshot 2026-12-02 at 11 53 33 PM" src="https://github.com/user-attachments/assets/a91bd2f1-328d-4956-aaa6-6abc995e0a05" />


## What's Next for MasonCompass

The current MasonCompass implementation provides a foundation for future development.

Potential improvements include:

1. **GMU Authentication:** Integrate authorized university sign-in so students can securely access individual accounts.
2. **Real Opportunity Listings:** Replace demonstration data with current internship, research, and scholarship opportunities from approved sources.
3. **Improved Recommendation Explanations:** Make opportunity ranking reasons easier for students to understand.
4. **Interface Consistency:** Improve visual consistency between Discover, Opportunity Details, Profile, and Saved pages.
5. **Expanded Testing:** Add more integration and end-to-end tests to verify complete student workflows.
6. **Error Handling:** Improve user-facing messages when data is missing or a request cannot be completed.
7. **Contextual AI Assistance:** Explore Patriot AI integration for helping students understand opportunity requirements and recommendations, subject to the course requirements and successful implementation.

### Final Reflection

MasonCompass gave our team hands-on experience in software requirements, UX design, software architecture, implementation, databases, testing, and collaboration.

Our biggest takeaway was learning how to bring separate features into one application while maintaining shared data and consistent behavior.

The completed MVP provides a starting point for further development, and the team identified several improvements that would make MasonCompass more useful in a real university environment.

---

**GitHub Repository:** https://github.com/rmah6390/MasonCompass

**Integrated Implementation:** https://github.com/rmah6390/MasonCompass/tree/deliverable-4