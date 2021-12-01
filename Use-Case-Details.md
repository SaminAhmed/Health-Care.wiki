## Title: Login

**Actor:** Doctor, patient, Admin  

**Scenario:**

 1.	Doctor can view the login page.
 2.	Patients can view the login page.
 3.	Admin can view the login page.

**Exception:**

1.	Handling unregistered users & redirecting them to the register page.

**Precondition:**

1.	Doctors have a device with internet connectivity.
2.	Admins have a device with internet connectivity.
3.	Patients have a device with internet connectivity.
4.	Doctors are registered.
5.	Users are registered.
6.	Hospitals are registered.

**Postcondition:**

1.	Successful: Doctors, Admin, Patients can log in to the site.
2.	Unsuccessful: Due to network error or internet connectivity, users, doctors, hospitals are unable to log in.
3.	Exception: Redirect the unregistered users to the register page.

## Title: Make Appointment

**Actor:** Patient

**Scenario:**

1.	Patient can make an appointment by entering a name, age, email.
2.	Patient can fix their preferable time for the appointment
3.	They also will have a logout option here.

**Exception:**

1.	The server cannot handle an excessive number of requests.
2.	If there are too many users online at the same moment, the server may become overburdened.
3.	User Input error. 

**Precondition:**

1.	Patients have devices with internet connections.
2.	Patients are registered. 
3.	Patients are logged in.

**Postcondition:**

1.	Successful: Patients have made appointments
2.	Unsuccessful: patients are unable to make appointments due to network errors or excessive traffic.
3.	Exception: If possible, remain on the same page.

## Title: View Appointment List

**Actor:** Patient

**Scenario:**

1.	Patient can view the appointment lists.  
2.	Patients can check the list to be sure if they are added or not.

****Exception:****

1.	The server cannot handle an excessive number of requests.
2.	If there are too many users online at the same moment, the server may become overburdened.
3.	User Input error. 

**Precondition:**

1.	Patients have devices with internet connections.
2.	Patients are registered. 
3.	Patients are logged in.

**Postcondition:**

1.	Successful: Patients have viewed the appointment list.
2.	Unsuccessful: patients are unable to see the appointment list due to network errors or excessive traffic.
3.	Exception: If possible, remain on the same page.


## Title: Search Suitable Doctor

****Actor:**** Patient

**Scenario:**

1.	Patients can search for suitable doctors.
2.	Some suggestions will be popped up.
3.	Patients can search for doctors by name. 

**Exception:**

1.	The server cannot handle an excessive number of requests.
2.	Patients have entered the wrong name for searching. 
3.	If there are too many users online at the same moment, the server may become overburdened.
4.	User Input error.
 
**Precondition:**

1.	Patients have devices with internet connections.
2.	Patients are registered. 
3.	Patients are logged in.
4.	Patients have written the correct names of doctors. 


**Postcondition:**

1.	Successful: Patients have searched for suitable doctors.
2.	Unsuccessful: Patients are unable to search for suitable doctors due to network errors or excessive traffic.
3.	Exception: If possible, remain on the same page.



## Title: Search by Specialization

**Actor:** Patient

**Scenario:**

1.	Patients can search for doctors by specialization. 
2.	Patients can search for doctors according to their complexity or problem.  

**Exception:**

1.	The server cannot handle an excessive number of requests.
2.	Patients have entered the wrong name for searching. 
3.	If there are too many users online at the same moment, the server may become overburdened.
4.	User Input error. 

**Precondition:**

1.	Patients have devices with internet connections.
2.	Patients are registered. 
3.	Patients are logged in.
4.	Patients have written the correct name of doctors. 

**Postcondition:**

1.	Successful: Patients have searched for suitable doctors by specialization. 
2.	Unsuccessful: Patients are unable to search for doctors by specialization due to network errors or excessive traffic.
3.	Exception: If possible, remain on the same page.



## Title: Mention Symptoms

****Actor:**** Patient

**Scenario:**

1.	Patients have the opportunity to mention their symptoms.
2.	 According to the symptoms, searching for a specialized doctor's list will be updated.
 
**Exception:**

1.	The server cannot handle an excessive number of requests.
2.	If there are too many users online at the same moment, the server may become overburdened.
3.	User Input error. 

**Precondition:**

1.	Patients have devices with internet connections.
2.	Patients are registered. 
3.	Patients are logged in.

**Postcondition:**

1.	Successful: Patients have mentioned their symptoms. 
2.	Unsuccessful: Patients are unable to mention symptoms due to network errors or excessive traffic.
3.	Exception: If possible, remain on the same page.

## Title: View Profile

**Actor:** Doctor, patient

**Scenario:**

1.	Doctor can view his/her profile.
2.	Patients can view his/her profile

**Exception:**

1.	Handling unregistered users & redirecting them to the register page.

**Precondition:**

1.	Doctors have a device with internet connectivity.
2.	Patients have a device with internet connectivity.
3.	Doctors are registered and logged in.
4.	Users are registered and logged in.

**Postcondition:**

1.	Successful: Doctors, Patients can log in to the site.
2.	Unsuccessful: Due to network error or internet connectivity users and doctors are unable to log in.
3.	Exception: Redirect the unregistered users to the register page.




## Title: View Appointment Patients List

**Actor:** Doctor

**Scenario:**

1.	Doctors can check the list of successfully appointed patients. 
2.	They will be able to check the detail of the patients. 

****Exception:****

1.	The server cannot handle an excessive number of requests.
2.	If there are too many users online at the same moment, the server may become overburdened.
3.	User Input error. 

**Precondition:**

1.	Doctors have devices with internet connections.
2.	Doctors are registered. 
3.	Doctors are logged in.
4.	Hospitals have the patient’s information.

**Postcondition:**

1.	Successful: Doctors have checked the appointment list. 
2.	Unsuccessful: Doctors are unable to check the list due to network errors or excessive traffic.
3.	Exception: If possible, remain on the same page.



## Title: View the Symptoms

****Actor:**** Doctor, Admin

**Scenario:**

1.	Doctors, Admin both can check the symptoms of individual patients who are appointed.
2.	Only the doctor for whom the patient has been appointed can check it.
3.	Doctors can decide whether he or she is for the department according to the symptom. 

**Exception:**

1.	The server cannot handle an excessive number of requests.
2.	If there are too many users online at the same moment, the server may become overburdened.
3.	User Input error. 

**Precondition:**

1.	Doctors and Admin have devices with internet connections.
2.	Doctors are registered. 
3.	Doctors and Admin are logged in.
4.	Hospitals have the patient’s information.

**Postcondition:**

1.	Successful: Doctors and admin have checked the symptoms of appointed patients.
2.	Unsuccessful: Doctors are unable to check the list due to network errors or excessive traffic.
3.	Exception: If possible, remain on the same page.


## Title: Consultation with Patients 

**Actor:** Doctor

**Scenario:**

1.	Doctors can browse a list of requests by kind of emergency to determine which patient to see first.
2.	Depending on the sort of emergency, doctors can confirm any request.
3.	Doctors can transmit prescriptions in the form of a text message.

**Exception:**

1.	Frequent data requests might cause the server to slow down.

**Precondition:**

1.	Doctors have a device with internet connectivity.
2.	Doctors are registered.
3.	Doctors are logged in.
4.	Hospitals have the patient’s information.


**Postcondition:**

1.	Successful: Doctors can consult with patients.
2.	Unsuccessful: Due to network error or internet connectivity, doctors can’t consult with the patients.
3.	Exception: Stay on the same page if possible.


## Title: Add Doctor Information

**Actor:** Admin

**Scenario:**

1.	Admin goes to the page of adding doctors.
2.	Admin can add a doctor to the server.
3.	Admin can register a doctor with all of his details like name, age, gender, qualification, email, specialization sector.

**Exception:**

1.	Frequent data requests might cause the server to slow down.

**Precondition:**

1.	Admin has a device with internet connectivity.
2.	Admin is logged in.
3.	Admin has the vacant post for doctors.

**Postcondition:**

1.	Successful: Admin has added doctors to the server.
2.	Unsuccessful: As there is no vacant post for new doctors, they can not be added at this moment.
3.	Exception: Stay on the same page if possible.


## Title: View Added Doctor list

**Actor:** Admin

**Scenario:**

1.	Admin can view the added doctor list.
2.	Admin can view the detail of doctors who are added.

**Exception:**

1.	Frequent data requests might cause the server to slow down.

**Precondition:**

1.	Admin has a device with internet connectivity.
2.	Admin is logged in.
3.	Admin has added doctors already.

**Postcondition:**

1.	Successful: Admin has added doctors to the server.
2.	Unsuccessful: As there is no vacant post for new doctors, they cannot be added at this moment.
3.	Exception: Stay on the same page if possible.

## Title: Search the Doctor

**Actor:** Admin

**Scenario:**

1.	Admin can search the doctor.
2.	The name of doctors alphabetically will be popped up. As suggestion.
3.	Admin can also search for the doctors by specialization. 

**Exception:**

1.	Frequent data requests might cause the server to slow down.

**Precondition:**

1.	Admin has a device with internet connectivity.
2.	Admin is logged in.
3.	Admin has added doctors already for whom he is searching.

**Postcondition:**

1.	Successful: Admin has searched for the doctors.
2.	Unsuccessful: As there is no name of doctors similar to the search, the doctor cannot be found.
3.	Exception: Stay on the same page if possible.

## Title: View all Appointments

**Actor:** Admin

**Scenario:**

1.	Admin can view all the appointment lists of patients.
2.	Admin can’t take action seeing the information if he wants.

**Exception:**

1.	Frequent data requests might cause the server to slow down.

**Precondition:**

1.	Admin has a device with internet connectivity.
2.	Admin is logged in.
3.	Make sure that patients made appointments.

**Postcondition:**

1.	Successful: Admin has viewed the list of appointments. 
2.	Unsuccessful: As there is a network issue, the action cannot be done.
3.	Exception: Stay on the same page if possible.




## Title: Delete Doctor

**Actor:** Admin

**Scenario:**

1.	Admin has the option to delete a doctor from the server.
2.	Admin can search for the doctor and remove them.
3.	Once a doctor is removed, every information of the doctor will be removed.

**Exception:**

1.	Frequent data requests might cause the server to slow down.

**Precondition:**

1.	Admin has a device with internet connectivity.
2.	Admin is logged in.
3.	Admin has added doctors already whom he is removing.

**Postcondition:**

1.	Successful: Admin has deleted the profile of doctor.
2.	Unsuccessful: As there is a network issue, the action cannot be done.
3.	Exception: Stay on the same page if possible.


## Title: Convert File Types

**Actor:** Admin

**Scenario:**

1.	Admin can convert the information file into pdf, jpg files.
2.	Admin can do it for both Doctors and receptionists. 
3.	Admin has the option to print the file.

**Exception:**

1.	Frequent data requests might cause the server to slow down.


**Precondition:**

1.	Admin has a device with internet connectivity.
2.	Admin is logged in.
3.	Admin has added doctors and receptionists already with information file for whom he is taking this action.

**Postcondition:**

1.	Successful: Admin has converted the file of doctors or receptionists.  
2.	Unsuccessful: As there is a network issue, the action cannot be done.
3.	Exception: Stay on the same page if possible.


## Title: Add Receptionist Information

**Actor:** Admin

**Scenario:**

1.	Admin can add receptionists for the hospital.
2.	Admin will add receptionists by entering their name, age, gender, Gmail, experience, and so on.

**Exception:**

1.	Frequent data requests might cause the server to slow down.

**Precondition:**

1.	Admin has a device with internet connectivity.
2.	Admin is logged in.
3.	Hospital has a vacant post for a new receptionist.

**Postcondition:**

1.	Successful: Admin has added new receptionists.
2.	Unsuccessful: As there is a network issue, the action cannot be done.
3.	Exception: Stay on the same page if possible.


## Title: View Receptionist Information

**Actor:** Admin

**Scenario:**

1.	Admin can view the existing receptionist’s information.
2.	Admin can take action seeing the information if he wants.

**Exception:**

1.	Frequent data requests might cause the server to slow down.

**Precondition:**

1.	Admin has a device with internet connectivity.
2.	Admin is logged in.
3.	The receptionist is already added to the hospital.

**Postcondition:**

1.	Successful: Admin has viewed the information of the receptionists. 
2.	Unsuccessful: As there is a network issue, the action cannot be done.
3.	Exception: Stay on the same page if possible.


## Title: Delete Receptionist 

**Actor:** Admin

**Scenario:**

1.	Admin has the access to delete the profile of a receptionist.
2.	Admin can search for the receptionist and remove them.
3.	Once a receptionist is removed, every information of the doctor will be removed

**Exception:**

1.	Frequent data requests might cause the server to slow down.

****Precondition:****

1.	Admin has a device with internet connectivity.
2.	Admin is logged in.
3.	The receptionist is already added to the hospital.

**Postcondition:**

1.	Successful: Admin has successfully deleted the profile of the receptionist.
2.	Unsuccessful: As there is a network issue, the action cannot be done.
3.	Exception: Stay on the same page if possible.


## Title: View all Receptionist 

**Actor:** Admin

**Scenario:**

1.	Admin can view the list of receptionists.
2.	Admin can view the full information of a receptionist.

****Exception:****

1.	Frequent data requests might cause the server to slow down.

**Precondition:**

1.	Admin has a device with internet connectivity.
2.	Admin is logged in.
3.	The receptionist is already added to the hospital server.

**Postcondition:**

1.	Successful: Admin has successfully viewed the profile of the receptionist.
2.	Unsuccessful: As there is a network issue, the action cannot be done.
3.	Exception: Stay on the same page if possible.


## Title: Logout

**Actor:** Doctor, Admin, Patient.

**Scenario:**

1.	Doctor can view the logout page and leave the site
2.	Users can view the logout page and leave the site
3.	Hospitals can view the logout page and leave the site

**Exception:**

1.	Unregistered users will be handled and redirected to the registration page.

**Precondition:**

1.	Doctors have logged in to this website using a device with internet connectivity already.
2.	Patients have logged in to this website using a device with internet connectivity already.
3.	Admin has logged in to this website using a device with internet connectivity already.

**Postcondition:**

1.	Successful: Doctors, Patients, and Admin have left the site.
2.	Unsuccessful: Admin, doctors, and Patients are unable to do the action due to an internet issue.
3.	Exception: Redirect the unregistered users to the register page.



