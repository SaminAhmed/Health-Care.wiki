Software Requirements Specification
    for
Health Care
-------------------------------------
**Prepared by**

Prity Chowdhury;          Id: 1821719042

MD. SAMIN AHMED;          Id: 1821734042

Pritthika Dhar;	          Id: 1813221042

Md. Saidur Rahman Chy;    Id: 1812574042

Afsana Khandaker Taposhi; Id: 1821278042




***


**North South University**

**Software Engineering (CSE - 327)**

**Section: 4**

**Group  : 8**

**15 November 2021**

# Revision History
| Revision |  Date |  Author(s)	|  Description  |
|:--------:|:-----:|:----------:|:-------------:|
|1.0|	13.11.2021|	Prity Chowdhury|	
|2.0|	14.07.2021|	MD. SAMIN AHMED|	
|3.0|	15.07.2021|	Md. Saidur Rahman Chy|	
|4.0|	15.07.2021|	Pritthika Dhar|
|5.0|	15.07.2021|	Afsana Khandaker Taposhi|
	
# Chapter 1


## Introduction


**1.1     Purpose**


“Health care” is basically a web based application which is necessary for people around the world for getting fast treatment. By using health care system, many health care services could be easier to get.
The website was created to relieve the general public of the hassles associated with getting appointments by standing in lines, checking doctor availability without visiting the hospital, learning about all of the available doctors' information without having to ask anyone, receiving fast service in an emergency situation with a single click, and communicating with the doctor at any time. By removing all obstacles, a patient's and family's medical life would become significantly more peaceful and secure, allowing the patient to heal swiftly and without difficulty.




**1.2    Intended Audience**


This Software Requirements Specification is intended for:
* 	Developers
* 	End users
* 	Marketing department



**1.3     Intended Use**


**Developers:** The developers who can evaluate the project's capabilities and more easily determine where their effort should be focused to enhance or extend its capabilities (design and code the application - it creates the framework for future development). They may enhance this project by updating it. 

**End-users**: This application's end-users who want to learn more about what this project can do. This is the user handbook for them to properly operate this application.

**Marketing Department:** The marketing department can utilize this SRS to get a sense about what they are going to advertise, as well as what the project's features are and how they will help clients or user 

**1.4     Product Scope**


In Bangladesh, residents must travel to hospitals to schedule visits with doctors, and the vast majority are uninformed of the doctor's credentials. As a result, individuals are forced to cope with a range of challenges, and in the midst of a pandemic, it is impossible to attend hospitals for appointments, and even their mobile services are substandard. Individuals can use this site to locate the nearest hospital and learn about the doctors who work there. They may instantly schedule an appointment with the physician and learn more about the practitioner.

**Benefits of this web application**

* 	Users can make appointments and cancel appointments.
* 	Users can search doctors and find out their area and specialization.
* 	Users can specify their symptoms while making appointment and the doctor can view that.
* 	Users can see appointment history.
* 	Users can view their own profile information.
* 	Admin can add doctors by filling up a form with doctors’ information.
* 	Admin can add receptionist by filling up a form with receptionists’ information.
* 	Admin can view all the doctors and receptionists.
* 	Admin can download all the doctors and receptionists information in any file format.
* 	Admin can delete added doctors and receptionists when needed.
* 	Admin can view all the appointments taken under added doctors.

**Objectives**

* 	Give online health service to patients.
* 	Give the opportunity of finding doctors and taking appointments to patients.

**Goals**

* 	User can take appointments from Doctors online that would save their time.
* 	We are providing online service so that user can take instant health care.
* 	Our goal is to ensure that, no one would die for want of a health service.


**1.5     Risk Definition**


Due to time constraints, managing project scope may be difficult, resulting in the requested features staying incomplete. Furthermore, a web-based application exposes the user to the danger of inadequate internet access. This could be fatal in an emergency case where the user is unable to use the web platform. As a result, customers must have a reliable internet connection and should not rely on the web platform for emergency doctor consultations. Furthermore, there is a possibility of a data breach, in which the attacker may gain access to sensitive patient information. Finally, in the event of a database failure, the primary functionalities that rely on it will not function. In such tragic circumstances, our design would return an internal server error while also attempting to reconnect to the database in brief bursts.






# Chapter  2



## Overall Description





**2.1     User Classes and Characteristics**



| User |         |
|:-----:|:-----:|
| Doctor |After creating an account on our website he/she can sign in, can view his/her profile, can view appointments.|
|Patient| He/she can also create an account on our website so that he/she can sign in, can view his/her profile, can  make a doctor’s appointment, from the appointment section he/she can select a specialist doctor and also there is a box where the patient can give his/her symptoms, can view the appointment.|
| Admin |Can add doctors, can view all the list of the doctors, can add receptionist, view all the list of the receptionist and can view all the appointments. Basically, the admin's job is to manage the system.|


**2.2     User Needs**


Doctors and patients are the two main categories of our users. Based on our users, user needs are listed below: 
Doctor: Doctors have access to a list of upcoming appointments. They can see the patient's name, age, email, appointment date, appointment time, symptoms, etc. from the appointment list.
Patient: Patients can simply find out what kind of doctor they require. He or she will choose the type of doctor they want based.  Our system makes it easy for patients to schedule appointments with doctors.



**2.3   Operating Environment**


**Operating System:** Windows.

**Database:** Django Database.

**Platform:** Web.

**System:** Server system.








**2.4    Constraints**

There are various limitations and risks associated with any project, which we must take into account if we are assure the final outcome of our project. The three most important limitations to keep
in mind are: time, scope, and cost.
1. 	Completing the entire project in such a short period of time is a challenge. Each step of the project must be completed by the specified deadlines, and the final deadline must be followed to as well. To achieve our objectives, we must be extremely conscientious about time
management and hold regular meetings to split up the work equitably.

2. 	The scope of our web application includes the precise objectives of our web application, the development process, features and functionalities, as well as the needed tasks we must perform in order to construct our application.

The cost of our project includes not only the cost of the resources, but also the fixed and variable expenses of various supplies, licensing, quality control, labor, and the financial impact exerted by our team members. However, we will encounter challenges in the design of the database system, the implementation of suitable API usage, and the design of complicated relational data dependencies that we will need to fix and handle as we go along the project timeline.

**2.5     Assumptions**


* 	Due to the fact that the program is web-based, it is expected that the user is familiar with the web browser.
* 	For the purpose of creating an account on our website, we assume that the user is fluent in English.
* 	It is assumed that the user has a smartphone, laptop, or desktop computer, or some other desired electronic device, as well as a reliable internet connection in order to use the web browser.
* 	In addition, the user will need to have an email address or phone number in order to get confirmation of the appointment booking.
 


# Chapter  3



## Requirements

   Basically, there are two types of requirements that we are going to talk about
*	Functional Requirement 
*	Non-Functional Requirements



**3.1     Functional Requirements**


System Features:

1.	As an admin
I can manage this system so that the system can be run with proper management.
 
   **Confirmation:**
* 	Admin have to login with Gmail and password.
* 	Admin can add doctor and also can view them.
* 	Admin can add receptionist and also can view them.
* 	Admin can view the appointments making by patients.  
* 	Admin also have logout option.

2.	As an admin
I can add doctor with proper information so that the patients can get exact info about the doctors.
 
   **Confirmation:**
* 	Admin can add doctor’s full name.
* 	Admin can add password for the doctor.
* 	Admin can add gender, blood group and phone number of the doctor.
* 	Admin can add birthdate and also can add the field of the doctor in which he or she is specialist.
* 	Admin can delete a doctor’s profile.
* 	Also, he has the access to print the list of doctors.

3.	As an admin
I can add receptionist with proper information.
 
   **Confirmation:**
*	Admin can add receptionist ’s full name.
* 	Admin can add password for the receptionist.
* 	Admin can add gender, blood group and phone number of the receptionist.
* 	Admin can add birthdate of the receptionist.
* 	Admin can delete the information of a receptionist.

4.	As an admin
I have the access to see the appointments made by patients.
 
   **Confirmation:**
* 	Admin can see the appointment information where he can see everything of an appointment.
* 	Admin has the access to take action against particular appointment.
* 	Also, Admin can print the copy of appointment list. He has the access to print it into pdf format or excel.


5.	As a user (patient/doctor)
I must register my identity by creating profile in order to access all of the online application's features.
 
   **Confirmation:**
* 	Users(patients/doctors) must enter their name, email, password, repeat password, gender, blood group, birthdate, phone number, address.
* 	Users can delete the existing profile.
* 	For further login, he has to use this Gmail and password. 

6.	As a patient,
I need a separate profile as a result, I can manage information about myself. 
 
   **Confirmation:**
* 	A patient can update information in their profile. 
* 	A patient can change his email or password.


7.	As a patient, 
I'd like to see a list of doctors and make appointments.
 
   **Confirmation:**

* 	Users (patient) can make appointments.
* 	Users (patient) can fix their preferable time for the appointment and they will able to get suggestions. 
* 	Users (patient) can see doctor suggestion from list.
* 	Users (patient) can add symptoms they are having. 
* 	Users (patient) will have logout option.

8.	As a patient, 
I can want to know about the confirmation of my appointment.
 
   **Confirmation:**
* 	User(patient) can know whether the appoint is confirmed or not
* 	User(patient) can view his current and previous appointments and also can cancel it. 

9.	As a doctor,
I'd like to see my separate profile so that I can make change.
 
   **Confirmation:**
* 	Doctors can update information in their profile. 
* 	Doctors can change their email or password.

10.	As a doctor,
I'd like to see my appointment list so that I can get confirmation 
 
   **Confirmation:**
* 	Doctor can see the appointment list.
* 	Doctor can confirm or cancel the appointment if it is not on his preferable time.





**3.2    Non Functional Requirements**

*	**Performance:** Our web application will be available to users all over the world and will be meticulously maintained by our administrative team. As a result, our software, with all of its capabilities, can be used by multiple clients at the same time. At the same time, the performance of our system will be unaffected.

*	**Safety:** This part describes the user's interaction with the software in detail, as well as the time measurement based on the system's performance. To avoid data loss, all data must be moved to a cloud storage provider that has backup and restoration capabilities. If a user's device is lost or destroyed, or if he moves devices, he can log into his account and retrieve all of his data. This cloud service can offer secure and convenient access from anywhere, as well as the capacity to recover lost or damaged data.

*	**Security:** The system will not divulge any of the users' personal information. Personal data shall be kept safe and secure, and should be saved in encrypted form in the system. Unauthorized visitors will be denied access by the system. Furthermore, several visitors will not be allowed entry at the same time. The system cannot be accessed by any unauthorized device. A user will be automatically logged out of the system after a period of inactivity.

* 	**Quality:**

          1. Maintainability:  
*	If a database failure occurs, the admin staff will keep a close eye on it.
*	In the event of a data breach, the team will take appropriate security steps.
*	The staff will double-check the information provided by the users.
*	The staff will make sure that the users follow the community norms set forth by the web platform.
*	More hospitals will be added to the platform as time goes on.

          2. Reliability: 
*	In the event of unforeseeable faults, the system must be promptly recoverable.

          3. Scalability: 
*	System must be easily extendible.
*	System must be able to cope with increasing load. 

          4.      Usability: 
*	The admin team will push updates and continue towards making the interface more user-friendly.

# Appendix A
## Glossary
**SRS:** A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction.