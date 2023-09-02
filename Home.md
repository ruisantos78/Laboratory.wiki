# Rui Santos’s Laboratory

## Introduction
This document outlines the functional requirements for Rui Santos’s Laboratory. These requirements have been identified based on the  “Backend Test” document and an analysis of the project scope.

## Scope
Rui Santos’s Laboratory is a service that allows patients to schedule medical appointments with doctors from different specialties, depending on the doctor's availability. The patient must be able to view all of their appointments and must be able to change and cancel appointments. The doctor must be able to view their patient’s appointments for the day.

## User Requirements
### User Roles
1. **Administrator**: 
\
Responsible for managing the medical specialties and other domain information necessary for the process.

2. **Doctor**: 
\
Responsible for managing your personal information and querying the appointments requested by the patients.

3. **Patient**: 
\
Responsible for managing your personal information and creating, canceling, or querying its appointments. The patient can also search for available doctors by specialty on a specific date.

### User Stories
1. **Medical specialties management**.
\
As an administrator, I want to be able to add medical specialties.

Acceptence Conditions:
- The medical specialties should be available in the system
- A log should be written when failing to add medical specialties

\
As an administrator, I want to be able to remove medical specialties.

Acceptence Conditions:
- The specialties should be removed from the system
- A log should be written when fail to remove medical specialties

2. **Doctor’s information management**.
\
As a doctor, I want to register and update my personal information as my contact numbers and email.
 
3. **Doctor’s office hours management**.
\
As a doctor, I want to be able to define and manage my work hours.

4. **Doctor’s appointments report**.
\
As a doctor, I want to be able to query all my appointments, for a given date, with the patient's information allocated to each appointment.

5. **Patient information management**.
\
As a patient, I want to register and update my personal information as my contact numbers and email.

6. **Patient’s appointment report**.
\
As a patient, I want to be able to query all my appointments with the doctor’s information and contacts.

7. **Search availability of doctors by specialty**.
\
As a patient, I want to search all available doctors with a specific medical specialty and free agenda on a given date.

8. **Create appointments**.
\
As a patient, I want to be able to create an appointment with a doctor given a free date and time as its identification as a medical license number.

9. **Cancel appointments**.
\
As a patient, I want to be able to cancel an appointment.
