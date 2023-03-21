# 1. Introduction
## 1.1 Purpose
This document represents the specification of software requirements for a software intended for recording appliance of the students to chose their wanted university for the Erasmus program. The requirements specification was created based on the initial user requirements submitted by the course teacher. The target group of the requirements specification is project managers who wil manage the dynamics of solution creation, programmers who need to implement a software solution, and testers who will verify that the solution truly meets the set requirements. In addition to being a basis for further development of the software solution.
## 1.2 Extent
When students will need to make their wish list in foreign schools offered during the Erasmus program. The project offer a list of partner universities and faculties with their country. They will need to apply it somewhere to communicate with the international relation of their school.

With this project, students will be able to log in and create their wish list of maximum 3 choices. This page will be shared with the university so it can be signed and validated by the Eramsus Office of Student Mobility.

It also offers a page for the student to do his motivation letter to be chosen for the student mobility program, this document, when filled, is sent to the faculty's responsible programme administrator.

When the student filled everything well and have been chosen for the Erasmus Program, he will be able to access to a Mobility Program Acceptance document which he has to sign to accept it.

The verification of ECTS Points and Academic Records is also supported by this project in a way to follow on every point of his study program in his foreign school.
Foreign schools also have a place on this project, they are able to use it for the Faculty Affiliation and Designation Form to make new relations.
## 1.3 Definitions, acronyms and abbreviations
* _EOSM_ - the European Office of Student Mobility

* _FPA_ - Faculty Programme Administator
## 1.4 References
1. User Requirements, G7, Handling ERASMUS Students (FINAL version) : https://elf.foi.hr/pluginfile.php/202943/mod_resource/content/5/User%20Requirements%20-%20Handling%20ERASMUS%20Students.pdf
## 1.5 Document structure
In chapter 2, we put Erasmus StudyAbroad Platform in context and describe the interaction with users but also with other systems, software solutions, hardware, and communication technologies. Next, we briefly describe the basic functions that the Erasmus StudyAbroad Platform will perform, the characteristics of the users who will use the software, and the limitations that may affect the development of the software solution itself.

In chapter 3, we define the functional requirements for Erasmus StudyAbroad Platform at a level of detail that is sufficient for developpers to begin implementing solutions, and for testers to design test cases.

In chapter 4, we define the non-functional requirements for Erasmus StudyAbroad Platform that developers should consider when choosing implementation technologies and approaches.

In chapter 5, we visualize how users interact with Erasmus StudyAbroad Platform by sketching a graphical user interface.
# 2. General description
## 2.1 Product perspective
Erasmus StudyAbroad Platform is designed as an independent software solution that is a replacement for the existing system (based on a spreadsheet) of the Student mobility administration. The software solution should contain a client application that will run on the end user's computer, while the database would be centralized due to the need to share data between the administrators, students, teachers and partner schools. Direct interaction with other systems that are not an integral par of Erasmus StudyAbroad Platform is not foreseen.

Erasmus StudyAbroad Platform does not require the direct use of hardware or communication technologies. Any use of such resources is intended to be handled by the operating system or runtime environment.
## 2.2 Product features
Future users of the Erasmus StudyAbroad Platform software solution expect the following features from the software:
* Making a wish list of partner school
* Being able to apply for the Mobility Program
* Being able to make a new relation between international schools
* Accept student request
* Having a list of partner shcools
* Sharing ECTS Verification and Academic Records
* Getting a Mobility Program Acceptance Document
## 2.3 User characteristics
The users who will use the Erasmus StudyAbroad Platform software are students, person of the European Office of Student Mobility and International Schools that want to participate in the programme. Given that all students will use the software in the same way and have the same level of rights, we can say that there is one role - _student_. Same for person of the European Office of Student Mobility, we can say that there is on role - _eosm_. Also for Faculty Programme Administrator, we can define one role - _fpa_ . However, each students and person from the European Office of Student Mobility to log into the application before use with their own user information, so that we can distinguish what things each person has done. For International Schools there will be one role and 2 different type of rights, the role will be - _school_; and the rights will be - _integrated_ and - _notIntegrated_
## 2.4 Limitations
Given that the Erasmus StudyAbroad Platform software solution involves working with students' private choices (school choices done on the platform) it is necessary to ensure that only authorized persons (people from the European Office of Student Mobility) have access to said data. With regard to the problem domain and the characteristics of the solution, existence of additional restrictions was not observed: it is not a security-critical domain; interaction with other systems is not direct and does not significantly affect the development of the software solution itself; the hardware characteristics of today's computers are more than sufficient for working with the software. The contractor is expected to develop the Erasmus StudyAbroad Platform solution in accordance with the good practices of the profession, however, the client does not set specific restrictions regarding the methodological approach, tools, and production technology.
## 2.5 Assumptions and dependencies
The model for handling ERASMUS students work within the framework of the continuous handling of ERASMUS students is predefined and is not subject to changes in the current academic year, therefore no extraordinary changes to the reuirements are expected. Also, during the development period of the Erasmus StudyAbroad Platform software solution, no such changes are expected in the selected technology that would cause changes at the level of software requirements.
## 2.6 The rest
There is no need to elaborate additional aspects.
# 3. Functional requirements
Identifier | FR-1
|-|-|
Claim | The system will allow data access only to authenticated users.
Explanation | The Erasmus StudyAbroad Platform must restrict access to sensitive student data (whish list, phone number, home address) so that only authorized persons (person from the EOSM and FPA) can read them.
Verification Method | Entering correct user data should result in successful authentication and enable the user to continue working in the system. In case of incorrect user data, authentication should be unsuccessful and work in the system will not be possible.
Priority [1-5] | 1
Source | Teachers of the program engineering course

Identifier | FR-2
|-|-|
Claim | The system will enable the display of students wishing to go to a school.
Explanation | The FPA of the International School must be able to see the students that chose the school at all times in order to be able to decide which student will be able to come.
Verification Method | The list of students who chosed the school should be visible to the FPA of the specific school.
Priority [1-5] | 1
Source | Teachers of the program engineering course

Identifier | FR-3
|-|-|
Claim | The system will allow a FPA to enter his information and his school informations to allow the school to participate in the program.
Explanation | The Erasmus StudyAbroad Platform should be able to provide a form on which a new school can fill its informations and give informations of the Faculty programme administrator in order to participate in the programme
Verification Method | Entering correct data as an FPA
Priority [1-5] | 1
Source | Teachers of the program engineering course

Identifier | FR-4
|-|-|
Claim | The system will allow students to fill a motivation letter to request a participation in the mobility program.
Explanation | The Erasmus StudyAbroad Platform offer a possibility to students to fill a motivation letter in order to participate in the mobility program.
Verification Method | Entering correct data while being registered as a student
Priority [1-5] | 1
Source | Teachers of the program engineering course

Identifier | FR-5
|-|-|
Claim | The system will allow FPA to enter the University Verification of ECTS points and Academic Records.
Explanation | The FPA will be able to fill data in a form in aim to verify that the student is well studying in the school and how much ECTS he has achieved.
Verification Method | A user logged in as an FPA enter the correct data and then see if the student is related to what is entered.
Priority [1-5] | 1
Source | Teachers of the program engineering course

Identifier | FR-6
|-|-|
Claim | The system will allow students to access to a Catalogue of Partner Universities and Faculties.
Explanation | The student is able to have access to a Catalogue of every Partner Universites and Faculties which he will be able to choose.
Verification Method | Be logged as a Student and access to the page, and see if there is a catalogue of every Partner Universities and Faculties.
Priority [1-5] | 1
Source | Teachers of the program engineering course

Identifier | FR-7
|-|-|
Claim | The system will allow the student to access to a page where he is able to make a whish list of 3 different schools.
Explanation | The student will have access to a list of countries and will have to tick the country he wants to choose and fill the university name and the faculty name of each of his choices. Then he can fill the priority list as he want from his most wanted one to his less wanted
Verification Method | Be logged in as a student and fill it with good informations.
Priority [1-5] | 1
Source | Teachers of the program engineering course

Identifier | FR-8
|-|-|
Claim | The system will allow EOSM administrator to send an acceptance document to the student for the mobility program.
Explanation | The FPA will be able to send to the student an acceptance document on wich the student can see where he has been accepted with the signature of the FPA the date of approval and a stamp.
Verification Method | Been logged in as an FPA and filling a student acceptance document with a university he chose and sign it with the date and a stamp.
Priority [1-5] | 1
Source | Teachers of the program engineering course

Identifier | FR-9
|-|-|
Claim | The system will allow student to read the acceptance document after it is sent by the EOSM administrator.
Explanation | The student will have access to the acceptance document and will be able to sign it or not if the choice of the EOSM administrator is satisfying him. He can refuse to sign and then the entire application is ruined.
Verification Method | Go to an acceptance document received by the student logged in and sign it to approve it.
Priority [1-5] | 1
Source | Teachers of the program engineering course
## 3.1 Dynamics of request realization
In the initial version of the software, only requests with the highest priority will be implemented.
That includes:
* **FR-1** - The system will allow data access only to authenticated users.

* **FR-2** - The system will enable the display of students wishing to go to a school.

* **FR-3** - The system will allow a FPA to enter his information and his school informations to allow the school to participate in the program.

* **FR-4** - The system will allow students to fill a motivation letter to request a participation in the mobility program.

* **FR-5** - The system will allow FPA to enter the University Verification of ECTS points and Academic Records.

* **FR-6** - The system will allow students to access to a Catalogue of Partner Universities and Faculties.

* **FR-7** - The system will allow the student to access to a page where he is able to make a whish list of 3 different schools.

* **FR-8** - The system will allow EOSM administrator to send an acceptance document to the student for the mobility program.

* **FR-9** - The system will allow student to read the acceptance document after it is sent by the EOSM administrator.
# 4. Non-functional requirements
## 4.1 Software layout
NFR-1 - The system will interact with the user via a graphical interface.

NFR-2 - The system will follow a formal/corporate graphical interface style.
## 4.2 Usability of software
NFR-3 - The system will offer mechanism that will reduce the possibility of errors when a student is doing his whish list.
## 4.3 Software performance
NFR-4 - The system will always be available 24 hours a day for the whole year.

NFR-5 - The system will provide the possibility of simultaneous use by at least 5 users.
## 4.4 Software execution and environment
NFR-6 – The system should work on computers with Windows 10 or a newer operating system
installed.
## 4.5 Security and Policy
NFR-7 - The system will only allow students to access their own wish list.

NFR-8 - The system will use student data in accordance with the provisions of the GDPR.
## 4.6 The rest
No additional non-functional requirements have been identified.
# 5.1 Screenshots
