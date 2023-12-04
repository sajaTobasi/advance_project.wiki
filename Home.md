[API Document Postman Link](https://documenter.getpostman.com/view/30663966/2s9YeLXp4j)
***
Our project is about EcoTrack (Environmental Monitoring and Reporting Platform), so we created a number of tables to describe this operation, and these tables are shown below:

***
# CommunityReports
 CommunityReports Table connects to the userprofile table by UserID, which means that only the user can add a report 
| ReportID | UserID | ReportType | Description | ReportTime |
|----------|----------|----------|-------------|------------|
| Int | Int | Varchar (50) | Text | timestamp |


***
# datacollection
datacollection Table connects to the userprofile table by UserID, which means that only the user can add data and also connect to the EducationalResources table by ResorceID to make sure when the user adds data this data has resources
| data_id | user_id| resource_id | airquality | temperature | humidity | waterquality | biodiversitymetrics | submissiontime | total |
|----------|----------|----------|-------------|------------|----------|----------|----------|-------------|-----------|
| Int | Int | Int | Float | Float | Float | Float | Float | timestamp |Float|

***
# SustainabilityScore
SustainabilityScore Table connects to the userprofile table by UserID,  and it has a TotalPoints (sum of all data in the datacollection table and have the same UserID ) when the user edit, delete, and add the TotalPoints will change
| UserID | TotalPoints | LastUpdate |
|----------|----------|----------|
| Int | Float | timestamp |

***
# EducationalResources
EducationalResources Table connects to the userprofile table by UserID and has the contents of the resources like shown in the table below:
| ResourceID | UserID | Title | Category | Content| Link | PublicationDate |
|----------|----------|----------|-------------|------------|----------|----------|
| Int | Int | Varchar(255)| Varchar(50) | Text | Varchar(255)| timestamp |

***
# Userprofiles
The Userprofiles Table is the main table in the project everything the user does will make changes all over the tables
| UserID  | Username | Email | Location | Interests | ContributionPoints | SustainabilityScoreID | password |
|----------|----------|----------|-------------|------------|----------|----------|-----------|
| Int | Varchar(50) | Varchar(100) | Varchar(100) | Varchar(255) | Int| Int |varchar(100)|

***
# EnviramentAlerts 
EnviramentAlerts Table connects to the userprofile table by UserID and has the contents of the Alert shown in the table below:
and when the user changes in data the Alert will Treger
| AlertID | UserID | Alertmessage | Threshold | Triggered_At|
|----------|----------|----------|-------------|------------|
| Int | Int | Text | Float | timestamp |
