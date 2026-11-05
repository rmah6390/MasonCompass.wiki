# MasonCompass Wiki

Welcome to the MasonCompass project Wiki for CS321 – Software Engineering at George Mason University.

## Project Overview

MasonCompass is a proposed student resource and opportunity discovery platform designed to help GMU students find internships, research opportunities, scholarships, campus events, and academic resources in one place.

## Core Features

1. **Personalized Opportunity Discovery**: Discover opportunities relevant to student profiles and interests.
2. **Opportunity Search & Filtering**: Search and filter opportunities by category, major, and deadline.
3. **Eligibility Checker & Pathway Planner**: Check eligibility requirements and identify steps toward qualifying for opportunities.
4. **Saved Opportunities & Deadline Tracking**: Save opportunities and keep track of important deadlines.

## System Overview and Architecture

MasonCompass currently implements a React/JavaScript frontend for the Sprint 1 MVP. The proposed full system architecture includes a Python/FastAPI backend and PostgreSQL database, which are planned for later development.

For the complete architecture diagram, component descriptions, and system workflow, see the [System Overview and Architecture](System-Overview-and-Architecture) page.
  
## Use Case Diagram
The use-case diagram illustrates how different users interact with MasonCompass. The main actor is the GMU Student, who can create and update a profile, receive personalized recommendations, search and filter opportunities, check eligibility, and save opportunities to track deadlines.

The diagram also includes the Opportunity Provider and System Administrator as supporting actors responsible for managing opportunity information, subject to the team's agreed system scope.

The diagram shows the main interactions between these actors and the MasonCompass system.

Use Case Diagram: 
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/9524aadc-8545-4e4e-a188-3ba2a4f5e26d" />

User Workflow:

The MasonCompass workflow begins when a GMU student accesses the platform and creates a profile by entering their major, interests, skills, and career goals. After saving the profile, the student can view personalized opportunity recommendations based on their information.

Students can also search for opportunities and apply filters to find internships, scholarships, research opportunities, and campus resources. After selecting an opportunity, they can review its details, check eligibility requirements, and view suggested steps to meet any missing qualifications.

Students can save opportunities they are interested in and track upcoming deadlines. They can also return to their profile at any time to update their information, which helps keep future recommendations relevant.

Workflow:

Open MasonCompass → Create or Update Profile → View Recommendations → Search and Filter Opportunities → View Opportunity Details → Check Eligibility → View Pathway → Save Opportunities → Track Deadlines

Task Responsibility: Sadia Mou


## Revised Use Case Diagram – Sprint 1
I updated the use case diagram to show the main features of MasonCompass, including student profile creation and updates, opportunity discovery, searching and filtering, and personalized recommendations.

The revised diagram shows how users interact with the system and how the features connect. For Sprint 1, our team focused on building the user interfaces and navigation. Database integration and full backend functionality will be addressed in later sprints.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/d2a73366-337b-4f71-92a9-2d245497ce9d" />


### Related GitHub Issues

The revised Sprint 1 use cases correspond to the following development issues:

- [[#9 – Create Student Profile Form](https://github.com/rmah6390/MasonCompass/issues/9)](https://github.com/rmah6390/MasonCompass/issues/9)
- [[#12 – Display Personalized Recommendations](https://github.com/rmah6390/MasonCompass/issues/12)](https://github.com/rmah6390/MasonCompass/issues/12)
- [[#23 – Search Opportunities by Keyword](https://github.com/rmah6390/MasonCompass/issues/23)](https://github.com/rmah6390/MasonCompass/issues/23)
- [[#24 – Filter Opportunities by Category and Major](https://github.com/rmah6390/MasonCompass/issues/24)](https://github.com/rmah6390/MasonCompass/issues/24)
- [[#25 – View Opportunity Details and Deadlines](https://github.com/rmah6390/MasonCompass/issues/25)](https://github.com/rmah6390/MasonCompass/issues/25)




## Sprint 1: Story Boards

Refining the Opportunity Discovery Feature:

Internship Discovery Story Board:
[Internships](https://www.figma.com/make/NNOFUiy5sYneuBr7FEUg8l/Internship-Discovery-Storyboard?t=FpJAwuuW7orbbCnd-1)

Student Profile Creation and Updates:
[Student Profile](https://www.figma.com/make/FkfLsNtpjL8LSIIKSAVXTo/MasonCompass-Profile-Storyboard?code-node-id=0-6&p=f&t=6AzLzaG5wl1XGAS6-0&fullscreen=1)

Scholarship Discovery:
[Scholarship](https://www.figma.com/design/qAUOrV5NGVBfN3QK1KA4vK/MasonCompass---Scholarship-Discovery-Storyboard?node-id=1-352&t=Pmf58aLkqRc7FZrf-1)

Personalized Recommendations:
[Reccomendations](https://www.figma.com/design/vr35KEuIloFaXY4fSuvW8M/MasonCompass-%E2%80%93-Personalized-Recommendations-Storyboard.?node-id=0-1&t=vp0mRcK8tOTpjgmu-1)

Research Opportunity Discovery:
[Research](https://private-user-images.githubusercontent.com/340214635/688307430-6ea75ce4-a493-4f70-9731-7563d25b0280.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTMyNDA1MjMsIm5iZiI6MTc5MzI0MDIyMywicGF0aCI6Ii8zNDAyMTQ2MzUvNjg4MzA3NDMwLTZlYTc1Y2U0LWE0OTMtNGY3MC05NzMxLTc1NjNkMjViMDI4MC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMDI5JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTAyOVQwMjE3MDNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0xMjlkNDY3ZDUzM2Y3NjU1OGNjYTgzYWQwOGQ2MWMyZTQzYjM5ZTYzMzE5YzQ4NmU5ODJkMzNlZWI3MWVmY2VjJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.wfrc_4Jf2xDnVv8Edi__9nGHcw-sVVDWsiSN_QoS_Ow)

Consolidated Story Board:
[Story Board](https://www.figma.com/design/60JUgbnONd0KDSPOPXR3rW/Untitled?node-id=0-1&t=95s3o4kDhBqdNMwP-1)

## Challenges

**Refining Requirements**
As this is a self-designed system, we are constantly refining the features to best serve the student body of George Mason. We will continue to identify what is important to students and their need as we develop.

**Complexity**
This is a system that at its core is combining many different systems into one as well as take in lots of data and info. because of this, while the UI will be easy, the back end will be highly convoluted. 

**Time Management and Communication**
Us as full time students are balancing a large number of responsibilities and other projects. Because if this time management will be crucial to our success and meeting deadlines. Communication and sprints will allow us to manage these conflicts and allow us the flexibility to complete all responsibilities.

**Security**
This system will take in a large amount of personal data. Not only student profiles, emails, phones and other identifiable information. Protecting data will be a high priority and imperative if we want students to use the system comfortably.


## Sprint 1 Implementation Summary

For Sprint 1, our team developed a working frontend MVP of MasonCompass using React, JavaScript (JSX), CSS, and Vite. The application integrates our individual interfaces into one system with functional navigation and user interactions.

**Main Source Files:**

- **App.jsx:** Connects the application's main pages using React Router and manages navigation, selected opportunities, and saved opportunity state.
- **StudentProfile.jsx:** Implements the student profile form, allowing users to enter, save, and edit their academic information and preferences.
- **PersonalizedRecommendations.jsx:** Displays sample opportunity recommendations with fit explanations and navigation to opportunity details.
- **TajOpportunityDiscovery.jsx:** Implements the opportunity discovery interface with categories, searching, filtering, and opportunity selection.
- **OpportunityCard.jsx and OpportunityFilters.jsx:** Provide reusable opportunity display and filtering components.
- **OpportunityDetails.jsx:** Contains the original opportunity details interface. The integrated application also renders selected opportunity details through App.jsx.
- **App.css and component CSS files:** Define the shared styling and individual page layouts.


**Implemented Functionality:**

Students can navigate between Home, Recommendations, Discover, Saved, and Profile. They can create and edit a profile, browse sample opportunities, filter results, view opportunity details, and save or remove opportunities.

The team tested the integrated frontend locally and confirmed that the application runs successfully and completes a production build.

The current MVP uses sample opportunity data and frontend state. Database persistence, authentication integration, and automated recommendation algorithms are not implemented in this sprint and remain part of future development.



## Project Management

[View MasonCompass Scrum Development Project](https://github.com/users/rmah6390/projects/4/views/4)

[View GitHub Repository](https://github.com/rmah6390/MasonCompass)