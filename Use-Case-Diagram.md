# MasonCompass Use Case Diagram
<img width="1774" height="887" alt="diagram" src="https://github.com/user-attachments/assets/abfee350-f421-4e91-aef3-a27bac670d3e" />


**CS321 – Deliverable 1**

**Responsible Team Member:** Taj Dhaliwal

## UML Use Case Diagram

The MasonCompass use case diagram illustrates how students, administrators, and external opportunity providers interact with the platform. The system helps GMU students discover academic and career opportunities while allowing administrators to manage listings.

## Actors

1. GMU Student

The primary user of MasonCompass. Students can create profiles, discover personalized opportunities, search for internships and research positions, view details, and save opportunities they are interested in.

2. System Administrator

Responsible for managing opportunity listings, reviewing submitted information, and ensuring that opportunities displayed on MasonCompass are accurate and appropriate.

3. External Opportunity Provider

Represents university departments, employers, or organizations that provide internship, research, scholarship, and other opportunity information for students.

## Use Case Descriptions

UC1 – Manage Student Profile

Actor: GMU Student

Goal: Create and update personal and academic information.

Description: Students enter their major, skills, and interests into MasonCompass. The system saves this information and uses it to support personalized opportunity discovery.

UC2 – Discover Opportunities

Actor: GMU Student

Goal: Find opportunities relevant to academic and career interests.

Description: Students browse opportunities displayed by MasonCompass, including internships, research positions, and scholarships. The system uses student preferences to help present relevant listings.

UC3 – Search and Filter Opportunities

Actor: GMU Student

Goal: Narrow down available opportunities.

Description: Students enter keywords or select filters such as opportunity type, academic interest, or application deadline. MasonCompass displays listings that match the selected criteria.

UC4 – View Opportunity Details

Actor: GMU Student

Goal: Understand the requirements of an opportunity.

Description: Students select an opportunity to view its description, qualifications, application deadline, and original application link.

UC5 – Save Opportunities

Actor: GMU Student

Goal: Keep track of opportunities for future reference.

Description: Students can save opportunities they are interested in and return to them later without searching again.

UC6 – Manage Opportunity Listings

Actor: System Administrator

Goal: Maintain accurate opportunity information.

Description: Administrators can add, update, or remove opportunity listings to help keep information relevant and organized.

UC7 – Review and Approve Listings

Actor: System Administrator

Goal: Verify submitted opportunities before publication.

Description: Administrators review new opportunity submissions and approve appropriate listings for students to view.

UC8 – Submit Opportunity Listings

Actor: External Opportunity Provider

Goal: Provide new opportunities to GMU students.

Description: University departments, employers, and other organizations submit opportunity details for review and possible publication.

## UML Relationships

1. Discover Opportunities and View Opportunity Details – <<include>>

For the modeled discovery workflow, viewing opportunity details is treated as a required step in completing the discovery process.

2. Save Opportunities and View Opportunity Details – <<extend>>

Saving an opportunity is an optional action students can take while viewing its details.

3. Manage Opportunity Listings and Review and Approve Listings – <<include>>

The modeled listing-management workflow includes reviewing and approving submitted opportunities before they become available to students.