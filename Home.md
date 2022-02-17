# Goals
### Enhancements
* New User Role -> Personnel - Ophthalmologists
    * An ophthalmologist should be a HCP, and have access to everything they can do, in addition to their new functionality
    * Be able to add a new user that is an ophthalmologist
    * Be able to log in as an ophthalmologist
    * Patients can request ophthalmology appointments with ophthalmologists and *only* ophthalmologists
    * Ophthalmologists can view requested appointments, and approve or deny each one.
    * Ophthalmologists can document Ophthalmology Office Visits
* New Appointment Type: Ophthalmology Appointments
    * Patients can make an appointment for an Ophthalmology Office Visit with an HCP who has the ophthalmologist specialty.
    * Ophthalmologists can view requested appointments, and approve or deny each one.
* New Office Visit Type: Ophthalmology Office Visits
    * Ophthalmologist HCPs should be able to document a new type of office visit: Ophthalmology Office Visits. This option should be available while documenting an office visit, but should not be available to HCPs lacking the appropriate role.
    * Ophthalmologist HPCs must enter ophthalmology-specific data for the office visit
* New Data Type: Satisfaction Surveys
    * Patients can complete satisfaction surveys after an office visit. One satisfaction survey can be completed per office visit.
    * Patients can view the surveys that are available to complete, as well as ones they have completed.
    * Administrators can view surveys completed by any patients, as well as overall response rates per HCP. They can also view average results (for all numerical fields) and individual comments (unaggregated, but anonymised).
    * Patients may also search for average satisfaction results for HCPs in the system. 
* New Wiki Page: User's Guide
    * Describes how all users (various HCPs, Admins, Patients, Pharmacists) interact with the new functionality.
### Maintenances
* Refactor Cucumber Tests
    * Refactor the existing tests to use the existing helper methods consistently to cut down on the amount of duplicate code & improve test maintainability and readability.
* ~~Spring Actuator **or**~~ Database Versions & Error Handling
    * *Need to decide which task we are most capable to complete*
### Extra Credit
* Intercept and log API requests
* ~~New Functionality~~
* ~~Refactoring *(possibly, if we can find a significant change to make before the end of Iteration 1)*~~
# Benefits
* The system will be able to handle all of the necessary operations for ophthalmology-related activities, from the staff to the appointments to the ophthalmology data for patients.
* The system delineates between other types of HCPs (currently represented as un-specialized HCPs) and ophthalmologist HCPs so that the ophthalmology-specific functionality is hidden from standard HCPs so as to not clutter up the user interface and prevent erroneous data entry.
* The system will provide the functionality to survey how the medical staff are performing, both for a specific office visit as well as a running average, while still maintaining anonymity between patients and the administrative staff and HCPs.
# Feature-based Roles
## Iteration 1
Team 1: Ben Hicks, AJ Bulthuis, David Bass
* Frontend data-entry: Ben Hicks
* Frontend data-reporting: AJ Bulthuis
* Backend: David Bass

Team 2: Nathan Sudduth, Siqi Yu, Sam Klotz
* Frontend data-entry: Nathan Sudduth
* Frontend data-reporting: Sam Klotz
* Backend: Siqi Yu

## Iteration 2
Team 1: Ben Hicks, AJ Bulthuis, David Bass
* Frontend data-entry: Ben Hicks
* Frontend data-reporting: AJ Bulthuis
* Backend: David Bass

Team 2: Nathan Sudduth, Siqi Yu, Sam Klotz
* Frontend data-entry: Nathan Sudduth
* Frontend data-reporting: Sam Klotz
* Backend: Siqi Yu

# Process Plan 
***TODO,*** but basically identical to the listed technical processes (using GitHub branches, issues, and bug reports)
# Development Plan
Each feature should have a separate branch for 
* feature-backend
* feature-frontend-data-entry
* feature-report

* Ophthalmologist backend (modify personnel model, JUnit tests, database stuff)
* Ophthalmologist frontend (creating a new user, Cucumber/Selenium tests)
* Ophthalmology Appointment Request backend (modify API controller for new error handling, JUnit tests)
* Refactor Office Visit into parent class and two child classes: Basic Office Visit and Ophthalmology Office Visit
* Visual Acuity backend (model, JUnit tests, database stuff)
* Create Ophthalmology Office Visit Frontend (webpage, modify API controller, Cucumber/Selenium tests)
* View Ophthalmology Office Visit Frontend (webpage, modify API controller)
* Satisfaction Surveys backend (model, JUnit tests, database stuff, API Controller)
* Satisfaction Surveys frontend (navigation, webpage for creating, webpage for searching/viewing, Cucumber/Selenium tests)
* Refactor Cucumber Tests
* Database Versions & Error Handling
* Intercept and log API requests


## Iteration 1 Tasks
| Task                                                | Issue # | Owner    | Status     | Estimated Person Hours| Actual Person Hours | Comments |
|-----------------------------------------------------|--------:|-------   |------------|----------------------:|--------------------:|--------- |
| Modify personnel model, hibernate annotations       | #1      | debass   | incomplete | 1                     |                     |          |
| Testing personnel model and hibernate changes       | #1      | bhicks2  | complete   | 1                     | 0.5                 |          |
| Creating a new user (frontend data entry)           | #2      | bhicks2  | complete   | 1.5                   | 0.1                 |          |
| Creating a new user (FDE) cucumber/selenium tests   | #2      | ajbulthu | complete   | 2.5                   | 0.5                 |          |
| Displaying OP type (FDR)                            | #3      | ajbulthu | complete   | 0.5                   | 0.1                 |          |
| Displaying OP type cucumber/selenium tests          | #3      | debass   | incomplete | 1                     |                     |          |
| Modify API OP appointment request backend           | #4      | bhicks2  | complete   | 1                     | 0.1                 |          |
| JUnit tests API OP appointment request backend      | #4      | debass   | incomplete | 1                     |                     |          |
| OP office visit backend model and hibernate         | #5      | syu17    | complete   | 3                     | 3.0                 |          |
| OP JUnit tests for office visit backend             | #5      | ajbultu  | complete   | 2                     | 1.0                 |          |
| OP office visit FDE webpage                         | #6      | ncsuddut | complete   | 3.5                   | 3.0                 |          |
| OP office visit FDE API modifications               | #6      | syu17    | complete   | 2                     | 2.0                 |          |
| OP office visit FDE API JUnit tests                 | #6      | sjklotz  | complete   | 1.5                   | 1.0                 |          |
| OP office visit FDE cucumber/selenium tests         | #6      | ncsuddut | complete   | 3                     | 1.5                 |          |
| OP office visit FDR webpage                         | #7      | sjklotz  | complete   | 3                     | 2                   |          |
| OP office visit FDR API modifications               | #7      | syu17    | complete   | 2.5                   | 2.0                 |          |
| OP office visit FDR API JUnit tests                 | #6      | sjklotz  | complete   | 1.5                   | 1.5                 |          |
| OP office visit FDR selenium/cucumber tests         | #7      | bhicks2  | complete   | 3                     | 4                   |          |
| ~~Propose password functionality~~                      | #14     | team     | incomplete | 2                     |                     |          |

## Iteration 2 Tasks
| Task                                               | Issue # | Owner     | Status     | Estimated Person Hours | Actual Person Hours | Comments |
|-----------------------------------------------------|--------:|-------   |------------|----------------------: |------------------: |--------- |
| Satisfaction surveys model, hibernate               | #8      | syu17    | complete | 4                     | 4                   |          |
| Satisfaction surveys API                            | #8      | sjklotz  | complete   | 3.5                   | 3                   |          |
| Satisfaction surveys JUnit tests                    | #8      | syu17    | complete | 2                     | 2                   |          |
| Satisfaction surveys FDE webpage                    | #9      | ncsuddut | complete | 4                     | 4                    |          |
| Satisfaction surveys FDE cucumber/selenium tests    | #9      | ncsuddut | complete | 3.5                   | 2                    |          |
| Satisfaction surveys FDR webpage to view data       | #10     | sjklotz  | complete   | 5                     | 4                   |          |
| Satisfaction surveys FDR cucumber/selenium tests    | #10     | ajbulthu | complete   | 3.5                   | 3                   |          |
| Refactor cucumber tests                             | #11     | bhicks2  | complete   | 6                     | 3                   |          |
| Database versions & error handling                  | #12     | bhicks2 | complete    | 6                     | 6.5                 |          |
| EC: Intercept and log API requests                  | #13     | bhicks2  | complete | 5                     |  5                   |          |
| ~~EC: Password checker (additional functionality)~~     | #14        | debass   | incomplete | 5                     |                     |          |