Actors:
* Administrator
* Doctors
* Patients

Preconditions:
* The user must have access to the system.

Postconditions:
* The user has successfully retrieved a list of all medical specialties available on the application.

Main Flow:
1. The user requests a list of the medical specialties.
2. The application returns a list describing all medical specialties in alphabetic order.

Alternative Flow:
> 2a. The application cannot find any medical specialty, and the system returns a not found code.