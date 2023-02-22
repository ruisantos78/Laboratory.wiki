## FR1: Create one or more medical specialties
Description:\
The administrator can input a list of medical specialties on the application.
 
Acceptance Criteria:\
Must have all medical specialties stored on the application and available to doctors and patients.

## FR2 Remove an existing medical specialty
Description:\
The administrator can remove a medical specialty from the application.

Acceptance Criteria:\
It must remove the medical specialty of the application.

## FR3: Get all available medical specialties
Description:\
All users can retrieve a list of all medical specialties available on the application.

Acceptance Criteria:\
Must list all medical specialties stored on the application.

## FR4: Create a new doctor
Description:\
The doctors can create a new record on the application to inform their personal information, such as their contact numbers and email.

Acceptance Criteria:\
Must have a doctor's record containing personal information, contact number, and email stored on the application.

## FR5: Get information about a doctor
Description:\
All users can retrieve the doctor’s personal information, contact numbers, and email by their medical license identification.

Acceptance Criteria:\
Must return the doctor’s information when a valid medical license is given.

## FR6: Set the office hours of a doctor
Description:\
The doctors can inform and update their working hours, and these hours will be available to be scheduled by the patients.

The doctors must inform a weekday and a list of hours; if the list that informed does not contain previous working hours, all appointments for this period will be canceled.

Acceptance Criteria:\
Must set a list of work hours for each given weekday; if an office hour was removed, all its appointments must be canceled.

## FR7: Get the appointments of a doctor
Description:\
The doctors can retrieve the appointments with the patients for a given date.

Acceptance Criteria:\
Must return a list of all appointments to a doctor, with the patient's information for each scheduled hour on a given date.

## FR8: Create a new patient
Description:\
The patients can create a new record on the application to inform their personal information, such as their contact numbers and email.

Acceptance Criteria:\
Must have a patient’s record containing personal information, contact number, and email stored on the application.

## FR9: Get information about a patient
Description:\
All users can retrieve the patient’s personal information, contact numbers, and email by their social security number.

Acceptance Criteria:\
Must return the patient’s information when a valid social security number is given.

## FR10: Get the appointments of a patient
Description:\
The patients can retrieve the appointments with the doctors for a given date.

Acceptance Criteria:\
Must return a list of all patient appointments, with the doctor's information for each scheduled hour on a given date.

## FR11: Get the doctor’s schedules
Description:\
The patients can search for a medical available on a given date, filtering by their medical specialties.

Acceptance Criteria:\
Must return a list of doctors with a medical specialty with free office hours on a given they; must also return the available hours with the doctor's personal information, contact numbers, and email.

## FR12: Set a new appointment
Description:\
The patients can set an appointment with a doctor given their social security number, the doctor’s license identification, and an available office hour.

Acceptance Criteria:\
Must create a new appointment on the agendas of the doctor and the patient for the given date and time.

## FR13: Delete an appointment
Description:\
The patients can cancel an existing appointment with a doctor, given their social security number, the doctor’s license identification, and the appointment date and time.

Acceptance Criteria:\
Must remove the appointment from the agendas of the doctor and the patient. This hour must be available for other appointments.
