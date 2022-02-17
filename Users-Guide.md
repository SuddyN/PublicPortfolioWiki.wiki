# UC7 Office Visit & UC17 Ophthalmology Office Visit 

## Documenting Office Visits (HCP)

Users with the HCP role have the ability to document office visits and ophthalmology office visits. To document an office visit or ophthalmology office visit, an HCP must first select "Document Office Visit" in the navigation bar.

![https://github.com/SuddyN/iTrust2/blob/development/images/DocOVUserGuide0.png?raw=true](https://github.com/SuddyN/iTrust2/blob/development/images/DocOVUserGuide0.png?raw=true)

The user is then shown the Document Office Visit page, where they can fill in all of the values for the office visit. The user should first enter the date, time, patient, visit type, and hospital of the office visit. If the user has the Ophthalmologist specialty role, they we be able to choose the "General Ophthalmology" or "Ophthalmology Surgery" visit types. Otherwise, they will only be able to choose the "General Checkup" type.

![https://github.com/SuddyN/iTrust2/blob/development/images/DocOVUserGuide1.png?raw=true](https://github.com/SuddyN/iTrust2/blob/development/images/DocOVUserGuide1.png?raw=true)

### General Checkup

If the user selects a General Checkup, they will be shown the Basic Health Metrics, Diagnosis, Prescriptions, and Lab Procedures panels. 

![https://github.com/SuddyN/iTrust2/blob/development/images/DocOVUserGuide2.png?raw=true](https://github.com/SuddyN/iTrust2/blob/development/images/DocOVUserGuide2.png?raw=true)

Input for each panel should be formatted as follows:

#### Basic Health Metrics
| Field | Format |
|-------|--------|
|Height/Length  |Up to 3-digit number + up to 1 decimal place (inches) **greater than 0**.|
|Weight  |Up to 4-digit number + up to 1 decimal place (pounds) **greater than 0**.|
|Head Circumference  |up to 3-digit number + up to 1 decimal place (inches) **greater than 0**.|
|Blood Pressure  |Systolic is the top value. Diastolic is the bottom value.  Both are positive integers that should be at most three digits. (mmHg)|
|Cholesterol  |HDL [integer between 0 and 90, inclusive], LDL [integer between 0 and 600, inclusive], triglyceride [integer between 100 and 600, inclusive] (mg/dL)|
|Household Smoking Status  | 1 - non-smoking household, 2 - outdoor smokers, 3 - indoor smokers  |
|Patient Smoking Status  |1 - Never smoker; 2 - Former smoker; 3 - Current some days smoker; 4 - Current every day smoker; 5 - Smoker, current status unknown; 9 - unknown if ever smoked  |

#### Diagnosis
Field | Format
------|--------
ICD-10 code | *XYZ.AAAA* where *X* is a capital alphabetic letter and *Y* is a digit. *Z* can be a capital letter or a digit. As are optional and can be a digit or a capital letter. The code must be at least 3 characters long, maximum of 7 (excluding decimal). Decimal only appears if more than 3 characters. 
Description | Up to 250 characters
Date        | 2 digit month/2 digit day/4 digit year
Notes       | Up to 500 characters

#### Prescriptions
Drug

| Field | Format |
|-------|--------|
| name | Non-empty string, up to 50 characters |
| code | String of four digits, a dash, four digits, a dash, and two more digits |
| description | Up to 1024 characters |

Prescription

| Field | Format |
|-------|--------|
| drug | String for NDC code |
| dose | Positive integer | 
| start | Month Day, Year |
| end | Month Day, Year |
| renewals | Positive integer |

### General Ophthalmology

If the user selects General Ophthalmology, they will be shown the Ophthalmology Metrics panel.

![https://github.com/SuddyN/iTrust2/blob/development/images/DocOVUserGuide3.png?raw=true](https://github.com/SuddyN/iTrust2/blob/development/images/DocOVUserGuide3.png?raw=true)

The input for the Ophthalmology Metrics panel should be formatted as follows:

| Field | Format |
|-------|--------|
|Right (OD) visual acuity |Integer value (between 10 and 200)|
|Left(OS) visual acuity |Integer value (between 10 and 200)|
|Right (OD) sphere  |Floating-point values (up to two digits, followed by two decimal places)|
|Left(OS) sphere  |Floating-point values (up to two digits, followed by two decimal places)|
|Right (OD) cylinder |Floating-point values (up to two digits, followed by two decimal places)|
|Left(OS) cylinder |Floating-point values (up to two digits, followed by two decimal places)|
|Right (OD) axis |Integer value (between 1 and 180)|
|Left(OS) axis |Integer value (between 1 and 180)|
|General visit notes  |String (between 0 and 1000 characters)|
|Diseases |List (including one or more of the following Strings: “cataracts", "age-related macular degeneration", "amblyopia", and "glaucoma”)|

After valid values have been added, the user should press Submit to document the office visit.

## Viewing Office Visits (Patient)

Patients have the ability to view their past office visits. To view them, a patient must first select “Past Office Visits” in the navigation bar.

![VOVNB](https://github.com/SuddyN/iTrust2/blob/development/images/ViewOfficeVisitNavBar.jpg)

The user is then given a list of their past office visits in the order in which they were filled out. The user can identify their desired office visit by viewing the visit type, HCP, date, and time. The patient can select their desired office visit by selecting the view button next to each respective office visit.

![VOVScreen](https://github.com/SuddyN/iTrust2/blob/development/images/ViewOfficeVisitScreen.jpg)

When a patient selects to view an office visit, they are given a screen that displays the information that was filled out by an HCP during that visit. They are given information to identify the office visit like date, time, patient, HCP, visit type, and hospital. The patient is shown the health metrics that were filled out for the office visit. The health metrics vary depending on the type of office visit that occurred. Lastly, the user is shown the notes that their HCP wrote for the office visit.

![VOVIS](https://github.com/SuddyN/iTrust2/blob/development/images/ViewOfficeVisitIndivScreen.jpg)

## Viewing Office Visits (HCP)

HCPs have the ability to view their past office visits. To view them, an HCP must first select “View Office Visits” in the navigation bar.

![](https://github.com/SuddyN/iTrust2/blob/development/images/ViewOfficeVisitNavBarHCP.jpg)

The user is then given a list of their past office visits in the order in which they were filled out. The user can identify their desired office visit by viewing the visit type, patient, date, and time. The HCP can select their desired office visit by selecting the view button next to each respective office visit.

![](https://github.com/SuddyN/iTrust2/blob/development/images/ViewOfficeVisitScreenHCP.jpg)

When an HCP selects to view an office visit, they are given a screen that displays the information that was filled out by the HCP during that visit. They are given information to identify the office visit like date, time, patient, HCP, visit type, and hospital. The HCP is shown the health metrics that were filled out for the office visit. The health metrics vary depending on the type of office visit that occurred. Lastly, the user is shown the notes that they wrote for the office visit.

![](https://github.com/SuddyN/iTrust2/blob/development/images/ViewOfficeVistiIndivScreenHCP.jpg)

# UC15 Satisfaction Surveys

## Document Satisfaction Survey (Patient)

Patients can document a satisfaction survey for office visits they have completed. To document a satisfaction survey, the user must select "Document Satisfaction Survey" from the navigation bar.

![https://github.com/SuddyN/iTrust2/blob/development/images/DocSSUserGuide0.png?raw=true](https://github.com/SuddyN/iTrust2/blob/development/images/DocSSUserGuide0.png?raw=true)

After navigating to the Document Satisfaction Survey page, the user will be shown a list of recent office visits as a radio button list. They must select a visit from the list, then fill out the fields in the Satisfaction Survey panel.

![https://github.com/SuddyN/iTrust2/blob/development/images/DocSSUserGuide1.png?raw=true](https://github.com/SuddyN/iTrust2/blob/development/images/DocSSUserGuide1.png?raw=true)

Valid input for the satisfaction surveys fields are as follows:

| Field                 | Format |
|-----------------------|--------|
|Minutes in waiting room | A number greater than 0
|Minutes in examination room | A number greater than 0
|Visit Rating | A number between 1 and 5 (inclusive)
|Treatment Rating | A number between 1 and 5 (inclusive)
|Additional Comments | Up to 255 characters

Once valid values have been inputted for all required fields, the user may click "Submit Satisfaction Survey" to submit the survey.

## Viewing Satisfaction Surveys (Patient)

Patients have the ability to view their completed satisfaction surveys. To view them, a patient must first select “View Satisfaction Surveys” in the navigation bar.

![](https://github.com/SuddyN/iTrust2/blob/development/images/ViewSatSurveyNavBar.jpg)

The user is then given a list of their completed satisfaction surveys. The user can identify their desired survey by viewing the visit type, HCP, date, and time. The patient can select their desired survey by selecting the view button next to each respective survey.

![](https://github.com/SuddyN/iTrust2/blob/development/images/ViewSatSurveyScreen.jpg)

When a patient selects to view a satisfaction survey, they are given a screen that displays the patient’s responses for a particular office visit. They are given information to identify which office visit the survey was for like date, time, patient, hcp, visit type, and hospital. The patient is shown their responses to questions such as wait times and their overall satisfaction for different aspects of the visit. They are also shown the comments they wrote for the survey.

![](https://github.com/SuddyN/iTrust2/blob/development/images/ViewSatSurveyIndivScreen.jpg)

## Viewing HCP Survey Results (Patient)

Patients have the ability to view the survey results of any HCP registered in iTrust2. To view them, a patient must first select “View HCP Survey Results” in the navigation bar.

![](https://github.com/SuddyN/iTrust2/blob/development/images/ViewHCPResultsNavBar.jpg)

The user is then given a radio button list of the HCPs on the left side of the page. The patient can select their desired HCP by selecting the radio button next to each respective HCP. After an HCP is selected, a form is then filled out revealing the average wait times for patients who have had office visits with the selected HCP, average satisfaction ratings for certain aspects of their visit, and the percentage of patients that have completed a satisfaction survey for their office visit with the selected HCP.

![](https://github.com/SuddyN/iTrust2/blob/development/images/ViewHCPResultsScreen.jpg)

## Viewing Satisfaction Surveys (Admin)

Admins have the ability to view the completed satisfaction surveys. To view them, an admin must first select “View Satisfaction Surveys” in the navigation bar.

![](https://github.com/SuddyN/iTrust2/blob/development/images/ViewSatSurveyScreenAdminNavBar.jpg)

A user is then given a radio button list of patients on the left side of the page. The user can select the radio button next to a patient’s name to receive a list of satisfaction surveys filled out by the patient. The user can identify the desired survey by viewing the visit type, patient, HCP, date, and time. The user can select their desired survey by selecting the view button next to each respective survey.

![](https://github.com/SuddyN/iTrust2/blob/development/images/ViewSatSurveyScreenAdmin.jpg)

When an admin selects to view a satisfaction survey, they are given a screen that displays the selected patient’s responses for a particular office visit. They are given information to identify which office visit the survey was for like date, time, patient, hcp, visit type, and hospital. The user is shown the responses to questions such as wait times and their overall satisfaction for different aspects of the visit. They are also shown the comments the patient wrote for the survey.

![](https://github.com/SuddyN/iTrust2/blob/development/images/ViewSatSurveyIndivScreenAdmin.jpg)

## Viewing HCP Survey Results (Admin)

Admins have the ability to view the survey results of any HCP registered in iTrust2. To view them, an admin must first select “View HCP Survey Results” in the navigation bar.

![](https://github.com/SuddyN/iTrust2/blob/development/images/ViewHCPResultsScreenAdminNavBar.jpg)

The user is then given a radio button list of the HCPs on the left side of the page. The user can select their desired HCP by selecting the radio button next to each respective HCP. After an HCP is selected, a form is then filled out revealing the average wait times for patients who have had office visits with the selected HCP, average satisfaction ratings for certain aspects of their visit, the percentage of patients that have completed a satisfaction survey for their office visit with the selected HCP, and anonymous comments patients left in their surveys.

![](https://github.com/SuddyN/iTrust2/blob/development/images/ViewHCPScreen.jpg)


