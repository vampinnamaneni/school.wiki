# School Application
This application is developed with Angular 8 and Spring boot (Java 8) it could accommodate multiple schools at once.

I have covered most common functions that are required by a school to manage their own online portal.

Application is designed to be Resilient with Kubernetes Autos-scalling and recovery features.

If you want to try the application i have also created docker-compose file which is simpler to start with.

## Setup
Docker container with pre-configured application are available in public repository, you can use those images or rebuild based on your requirement.
* [Build application](https://github.com/karthiksurabathula/school/wiki/Build-application)
* [Docker-compose](https://github.com/karthiksurabathula/school/wiki/docker-compose-setup-instructions) (Not recommended for high availability environment)
* [Kubernetes](https://github.com/karthiksurabathula/school/tree/master/kubernetes) (High availability cluster)

## Features

* City
* School
* Class
* Section
* Subject
* Subject Class Mapping
* Staff
* Class Subject to Staff Mapping: Mapping for Subject to Staff
* Student
* Period
* Timetable: Daily schedule per section
* Exam
* Exam timetable: Exam schedule
* Marks
* Attendance tracker with ability to add notes
* Marks and timetable completion tracking
* Syllabus updates
* Announcements
* User Management
* Dummy data creation option (only available for Super user)

## User Types
There are 4 types of users, based on the user type Options and UI will differ
* Super user - One only user per deployment (password: 123)
* Admin - Multiple Admins per school
* Teacher - Assigned to staff working in school
* Student

## Dummy Data Setup
For demo purpose dummy data can be created using "Sample Data" in side navbar. For users ID's check "User management" in side navbar for userid and reset password for user u want to login.

Default Pass for Dummy Data
* Admin: 123
* Student: 1234
* Teacher: 1234
