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
| UserID | TotalPoints | LastUpdate |
|----------|----------|----------|
| Int | Float | timestamp |

***
# EducationalResources
| ResourceID | UserID | Title | Category | Content| Link | PublicationDate |
|----------|----------|----------|-------------|------------|----------|----------|
| Int | Int | Varchar(255)| Varchar(50) | Text | Varchar(255)| timestamp |

***
# Userprofiles
| UserID  | Username | Email | Location | Interests | ContributionPoints | SustainabilityScoreID |
|----------|----------|----------|-------------|------------|----------|----------|
| Int | Varchar(50) | Varchar(100) | Varchar(100) | Varchar(255) | Int| Int |

***
# EnviramentAlerts 
| AlertID | UserID | Alertmessage | Threshold | Triggered_At|
|----------|----------|----------|-------------|------------|
| Int | Int | Text | Float | timestamp |
