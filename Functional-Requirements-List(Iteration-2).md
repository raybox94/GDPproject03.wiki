# Functional Requirements List(Iteration 2)

Functional requirements define the functions of the system or its components where a function is described as a specification of behavior between outputs and inputs.

|**S.no**|**Requirements**|**Usecase**|**Priority**|**Verification from client**|
|--------|----------------|-----------|------------|----------------------------|
|**1.**      |**Sign up functional requirements**| | | |
|1.1     |The system SHALL allow the user to register to the web site using a username, password and role(if instructor)|1  | | |
|1.2     |The system SHALL validate the user's credentials|2 | | |
|1.3     |The system SHALL encrypt the user's password before storing it to the database|2 | | |
|1.4     |The system SHALL send a request to the Admin if they want to register as instructor|17 | | |
|1.5     |The system SHALL send a verification link to the email address provided by the user while registering| 1| | |
|**2.**      |**Login functional requirements**| | | |
|2.1     |The system SHALL allow the user(Student/Instructor/Admin) to login with credentials(Username,Password) | 2 | | |
|2.2     |The system SHALL hide the password  while the user is entering password|2 | | |
|2.3     |The system SHALL validate the credentials entered by the user against those present in the database|2 | |  |
|2.4     |The system SHALL redirect the user to home page based on the respective role|2 | |  |
|2.5     |The system SHALL display an error message "Invalid Username"/"Invalid Password" if incorrect data entered|2 | | |
|2.6     |The system SHALL provide a "forgot password" link in case the users forget their password|2 | | |
|**3.**      |**Forgot password functional requirements**| | | |
|3.1     |The system SHALL redirect the user to forgot password page when forgot password link is clicked on login page| 3| | |
|3.2     |The system SHALL ask the users to enter the email that they registered with during sign-up| 3| |  |
|3.3     |The system SHALL send an email to the user with a link to change the password |3 | | |
|3.4     |The system SHALL provide an error message if the email entered by the user is not in the database|3 | | |
|3.5     |The system SHALL allow the user to login with the username and new password|2 | | |
|**4.**      |**Student functional requirements** | | | |
|4.1     |The system SHALL display the courses registered. |5  | | |
|4.2     |The system SHALL allow the students to reveal the codeword.|5 | | |
|4.3     |The system SHOULD allow the students to filter the courses based on active/inactive.|5 | | |
|4.4     |The system SHALL disable reveal the codeword button for the codewords already revealed. |5 | | |
|4.5     |The system SHOULD allow students to copy the word by providing a button beside the code word. |5 | | |
|4.6     |The system SHALL allow the student to request for instructor privileges |5 | |  |
|**5.**      |**Admin functional requirements**| | | |
|5.1     |The system SHALL allow admin to add/update/delete the users(instructors and students)|6,7,8,17,18  | |  | 
|5.2     |System SHALL allow admin to give instructor privileges to other users |19 | | |
|5.3     |The system SHALL allow admin to add/delete/update default codeword set|11,12,13 | | |
|5.4     |The system SHALL allow admin to view instructor codeword sets|11,12,13 | | |
|**6.**|**Instructor functional requirement**|  |  | |
|6.1     |The system SHALL allow the instructor to create a course|  6|  | |
|6.2     |The system SHALL default the course duration to 4 months from the current date| 8 |  | |
|6.3     |The system SHALL allow the instructor to provide course name while creating the course| 6 |  | |
|6.4     |The system SHALL allow the instructor to change the course duration while creating the course|8   |   | |
|6.5     |The system SHALL allow the instructor to provide a list of students through a file preferably CSV |9    |      | |
|6.6     |The system SHALL allow the instructor to select a code word set| 6    |                 | |
|6.7     |The system SHALL allow the instructor to view all the courses created|  6         |        | |
|6.8     |The system SHALL allow the instructor to delete a particular course|7 |   | |
|6.9     |The system SHALL allow the instructor to modify the course duration|  8  |   | |
|6.10    |The system SHALL allow the instructor to update the start and end survey|6 |  | |
|6.11    |The system SHALL display the number of students who have already revealed the codeword in a particular course| 5| | |
|6.12    |The system SHALL allow the instructor to view the students in a particular course|9 | | |
|6.13    |The system SHALL allow the instructor to add/delete/update the student in a particular course|9,10,20 | | |
|6.14    |The system SHALL NOT allow the instructor to edit student email id| 20  |   | |
|6.15    |The system SHALL allow the instructor to upload a codeword set through a file preferably CSV  |11 | | |
|6.16    |The system SHALL allow the instructor to view a particular codeword set |16 | | |
|6.17    |The system SHALL allow the instructor to add/delete/update a particular codeword in the codeword set until the code words are assigned to students|13,14,15 | | |
|6.18    |The system SHALL allow the instructor to assign the codewords randomly and anonymously to the students in the course|21 | | |
|6.19|The system SHALL check whether the codewords match by more than three letters|21 |  | |
|6.20|The system SHOULD check whether the  codeword is a minimum of five letters|21 |  | |
|**7.**|**Additional functional requirements**|            |                              | |
|7.1|The system MAY encrypt the code word while storing in database|   |    | |
|7.2|The system MAY automatically generate codeword set for an instructor using API|     |    | |
|7.3|The system MAY display password strength in real time while the user is registering|    |          | |
|7.4|The system MAY send an email of the codeword to students once they reveal the codeword| |  | |
|7.5|The system MAY allow the instructor to share the codewords set with another instructor |         |      |   |   

