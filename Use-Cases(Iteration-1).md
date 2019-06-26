# Use Cases(Iteration 1)

Use case diagrams usually referred to as behavioral diagrams used to describe a specific set of actions. 

### Use Case 1
***
**Title:** SignUp Use Case  
**Story:** This use case outlines how a user(Student/Instructor) register in an app  
**Primary Actor:** Instructor/Student  
**Level:** User goal  
**Scope:** System  
**Normal Sequence:**
1. User should enter username, password and confirm password if the user is instructor then the user needs to check the instructor checkbox(FR 1.1)
2. After creating the username and password a validation must be sent to email for student and to admin for the instructor(FR 1.2)
3. If email is validated user account will be created(FR 1.3, 1.4, 1.5)
4. If email is not validated the user should signup again(FR 1.1)

##### Use Case SignUp Diagram
![](https://github.com/raybox94/GDPproject03/blob/master/usecase/signup-1.PNG)
![](https://github.com/raybox94/GDPproject03/blob/master/usecase/signup-1-1.PNG)

### ********Use case 2********
*** 
**Title:** Login Use Case  
**Story:** This use case outlines how a user(Student/Instructor/Admin) login to app  
**Primary Actor:** Instructor/Student/Admin  
**Level:** User goal  
**Scope:** System  
**Normal Sequence:**  
1. User should enter username/email and password(FR 2.1, 2.2)
2. Validations are done to username/email and password on the data stored in the database(FR 2.3)
3. If validation is successful particular Home Page is displayed(FR 2.4)
4. If validation is not success system will ask for login again(FR 2.5)
5. If user forgot the password there is a forgot password link for creating a new password(FR 2.6)

##### Use Case Login Diagram
![](https://github.com/raybox94/GDPproject03/blob/master/usecase/login-2.PNG)

### ********Use Case 3********
***  
**Title:** Forgot Password Use Case  
**Story:** This use case presents how a user(Student/Instructor/Admin) can get back a lost when the user forgets the password.  
**Primary Actor:** Instructor/Student/Admin    
**Level:** User goal  
**Scope:** System  
**Normal Sequence:**  

1. User clicks the forgot password link in the Login page. (FR 3.1)
2. The system asks the user to enter the registered email. (FR 3.2)
3. The system verifies if the email entered is present in the database and sends a password resetting link. (FR 3.3)
4. The system prompts the user to enter email again if the email entered is incorrect. (FR 3.4)
5. The system allows the user to create a new password using the emailed link. (FR 3.5)
6. The system allows the user to login with the email and new password. (FR 3.5)

##### Forgot Password Use Case Diagram
![](https://github.com/raybox94/GDPproject03/blob/master/usecase/update%20forgot%20password%20-%203.PNG)

### Use Case 4
***
**Title:** logOut Use Case  
**Story:** Student/Instructor/Admin can signout once the task is done   
**Primary Actor:** Instructor/Student/Admin  
**Level:** User goal  
**Scope:** System  
**Normal Sequence:**
1.Once a user(Admin/Instructor/Student) clicks on the logout button, the system returns the user to the login page, and their session is deleted.

##### Logout Use Case Diagram
![](https://github.com/raybox94/GDPproject03/blob/master/usecase/logout_usecase.PNG)

### ********Use Case 5********
***  
**Title:** Reveal codeword use case  
**Story:** This use case presents how a student can reveal a codeword for a particular course.  
**Primary Actor:** Student  
**Level:** User goal  
**Scope:** System  
**Normal Sequence:**  

1. The student clicks on the reveal button for a particular course to view the codeword. (FR 4.2)
2. After clicking the reveal button the codeword will appear and reveal the codeword button is disabled. (FR 4.4)

##### Reveal codeword use case diagram
![](https://github.com/raybox94/GDPproject03/blob/master/usecase/revealcodeword-student.PNG)

### ********Use Case 6********
***
**Title**: Add course use case  
**Story**: This use case outlines how a user adds a course  
**Primary Actor**: Instructor  
**Level**: User goal  
**Scope**: System  
**Normal Sequence**:  
1. The user login to the homepage. (FR 2.1)    
2. The user clicks the add course button on the home page. (FR 6.1)    
3. The system asks the instructor to fills the course name, course duration, select codeword set from the dropdown, select 
   the excel file with student list, the start survey URL(optional) and the end survey URL(optional). (FR 6.3,6.4,6.5,6.10)   
5. The user clicks the create button and system will validate if codeword set name has been entered, any codeword set 
   has been selected and the excel contains the student list in a correct format. (FR 6.15)   
	a. If validation fails, the system will display the error message.  
	b. If validation is successful, the system will insert the course data into the database and redirects the 
           instructor to the home page.  
6. The user clicks the cancel button to exit the ADD course form and get back to the home page. (FR 6.17)  

##### Add course use case diagram
![](https://github.com/raybox94/GDPproject03/blob/master/usecase/update%20add%20course%20-%206.PNG)

### ********Use Case 7********
*** 
**Title:** Removing Course Use Case   
**Story:** This use case outlines how an instructor removes a course    
**Primary Actor:** Instructor  
**Level:** User goal    
**Scope:** System    
**Normal Sequence:**    
1. Login to instructor home page(FR 2)
2. The instructor should select a particular course(FR 6.1)
2. The instructor should click on delete course button(FR 6.8)
3. The instructor needs to reconfirm while deleting(FR 6.8)
4. If confirmation is success particular course is removed and the Home page is displayed(FR 2.4)
5. If confirmation is not success Home Page is displayed(FR 

##### Use Case Login Diagram
![](https://github.com/raybox94/GDPproject03/blob/master/usecase/removing-course-7.PNG)

### Use Case 8  
***  
**Title:** Updating Course duration use case  
**Story:** This use case presents how an Instructor can update a particular course details   
**Primary Actor:** Instructor   
**Level:** User goal   
**Scope:** System   
**Normal Sequence:**   
1. The instructor clicks on the course he wants to update. (FR 6.7)
2. The instructor selects the start or end date that he wants to modify. (FR 6.10)
3. The instructor updates the selected date (FR 6.10)
4. The instructor clicks the confirm button which reflects the new changes (FR 6.10)
##### Update Course Duration Diagram
![](https://github.com/raybox94/GDPproject03/blob/master/usecase/update%20Edit%20course%20date%20-%208.PNG)

### Use Case 9
***
**Title:** Add a student to a particular course Case  
**Story:** This use case outlines how an instructor can add student a particular course   
**Primary Actor:** Instructor  
**Level:** User goal  
**Scope:** System  
**Normal Sequence:**
1. The instructor selects a course to which he wants to add the student and click on the add button (FR 6.13)  
2. The system asks the Instructor to enter student name and E-mail Id(FR 6.13)   
3. When the Instructor clicks on the save button the system will validate if the E-mail Id is in the correct format,  any name has been entered(FR 6.13)   
	If the validations fail,  the system will display an error message
	If the validations are successful, the system will insert the student to a particular course database and redirects to the courses page 
4. Instructor clicks the cancel button if he wants to exit the ADD student form and get back to the home page. (FR 6.13)   
##### Add a student to a particular course use case Diagram
![](https://github.com/raybox94/GDPproject03/blob/master/usecase/Add_student_to_particular_course_usecase.PNG)

### ********Use Case 10********
***  
**Title:** Remove student in a particular course   
**Story:** This use case shows how a student can be deleted from a particular course.  
**Primary Actor:** Instructor  
**Level:** User goal   
**Scope:** System   
**Normal Sequence:**   

1. The instructor logins into his homepage. (FR 2.4)  
2. He selects a particular course. (FR 6.7)  
3. Search for a particular student. (FR 6.12)  
4. Click on remove student button. (FR 6.13)  
5. Confirming to remove the student button. (FR 6.13) 
If the Instructor confirms the student is successfully removed. 
If Instructor cancels it redirects to the home page.
7.  Redirecting to the homepage. (FR 2.4)

##### Remove student Use Case Diagram
![](https://github.com/raybox94/GDPproject03/blob/master/usecase/update_remove_student_usecase.PNG)

### ********Use Case 11********
***
**Title**: Add codeword set use case  
**Story**: This use case outlines how a user(Instructor/Admin) add a codeword set  
**Primary Actor**: Instructor/Admin  
**Level**: User goal  
**Scope**: System  
**Normal Sequence**:
1. The user login to the homepage. (FR 2.1)   
2. The user navigates to the codeword page. (FR 6.6)   
3. The user clicks the Add Codeword Set button on the Codeword page. (FR 6.17)   
4. The system asks the user to enter the codeword set name and upload a  file containing the codeword set. (FR 6.15)  
5. User clicks the create button and system will validate if the user has entered the codeword set name and the excel file 
   contains unique code words in a correct format. (FR 6.17)   
	a. If the validation is successful, the system will insert the codeword set in the database and redirect the user 
           to the Codeword set page.  
	b. If the validation fails, the system will display the error message.
4. User clicks the cancel button to exit the ADD codeword set form and get back to the codeword page. (FR 6.17)   

##### Add codeword set Use Case Diagram
![](https://github.com/raybox94/GDPproject03/blob/master/usecase/update%20create%20code%20word%20set%20-%2011.PNG)

### ********Use Case 12********
*** 
**Title:** Removing Codeword Set Use Case    
**Story:** This use case outlines how an instructor removes a code word set  
**Primary Actor:** Instructor  
**Level:** User goal  
**Scope:** System  
**Normal Sequence:**  
1. Login to instructor homepage(FR 2)
2. The instructor should select a particular codeword set(FR 6.6)
3. The instructor needs to click delete codeword set(FR 6.16) 
4. The instructor needs to reconfirm while deleting(FR 6.16)
6. If confirmation is successful codeword is removed and the Home Page is displayed(FR 2.4)
7. If confirmation is not successfully Home Page is displayed(FR 2.4)

##### Use Case Login Diagram
![](https://github.com/raybox94/GDPproject03/blob/master/usecase/update%20delete%20code%20word%20set%20%20-%2012.PNG)

### Use Case 13  
***  
**Title:** Add particular code word to code word set Use Case  
**Story:** This use case shows how an Instructor can update a code word from a particular code word set  
**Primary Actor:** Instructor   
**Level:** User goal    
**Scope:** System    
**Normal Sequence:**  

1. The instructor clicks on the course button he wants to update (FR 6.7)  
2. The instructor shall click on a button that displays the code word set for the course selected (FR 6.16)  
3. The instructor shall click add code word button (FR 6.16)  
4. The instructor enters the code word he chooses to add (FR 6.16)  
5. The instructor clicks the confirm button which reflects the new changes (FR 6.16)  
  
##### Add code word to a code word set Use Case Diagram  
![](https://github.com/raybox94/GDPproject03/blob/master/usecase/update%20%20Code%20word%20add%20-%2013.PNG)  

 ### Use Case 14
***  
**Title:** Remove particular codeword from codeword set   
**Story:** This use case outlines how an instructor can remove codeword from a particular codeword set     
**Primary Actor:** Instructor/Admin  
**Level:** User goal    
**Scope:** System    
**Normal Sequence:**  
1. User(Instructor/Admin) login to his home page(FR 2.1)   
2. The user selects a particular codeword set(FR 6.16 5.4)    
3. click on delete codeword button for a particular codeword set(FR 6.13 5.4)   
4. User needs to confirm to delete the codeword(FR 6.13 5.4)     
5. The codeword successfully deleted and redirects to the homepage(FR 2.4)    
##### Remove codeword from a particular codeword set use case Diagram  
![](https://github.com/raybox94/GDPproject03/blob/master/usecase/remove_codeword_from_codewordset_usecase.PNG)  

### ********Use Case 15********
***  
**Title:** Update particular codeword to codeword set  
**Story:** This use case shows how a instructor can update a codeword from a particular codeword set.   
**Primary Actor:** Instructor  
**Level:** User goal   
**Scope:** System   
**Normal Sequence:**   

1. The instructor logins into his homepage. (FR 2.4)
2. He selects a particular codeword set. (FR 6.15)
3. Search for a particular codeword. (FR 6.16)
4. Click on the preferred update option. (FR 6.16)
5. Modifying the codeword. (FR 6.16)
5. Confirming to update the codeword. (FR 6.16)    
If confirmed the code word is updated.
If canceled redirect to the same page.
6. Codeword successfully updated. 
7. Redirecting to the same page. (FR 2.4)

##### Update code word Use Case Diagram
![](https://github.com/raybox94/GDPproject03/blob/master/usecase/update_codeword_usecase2.PNG)
 
### ********Use Case 16********
***
**Title**: View codeword in a codeword set  
**Story**: This use case outlines how a user(Instructor/Admin) view all the codewords in a codeword set  
**Primary Actor**: Instructor/Admin  
**Level**: User goal  
**Scope**: System  
**Normal Sequence**:  
1. The user logins to the home page. (FR 2.1)    
2. The user navigates to the codeword page.(FR 6.16 5.4)    
3. The user selects a particular codeword set on the codeword page.(FR 6.16 5.4)    
4. The system redirects the user to the selected codeword set page.(FR 6.16 5.4)   

##### View code word set use case diagram
![](https://github.com/raybox94/GDPproject03/blob/master/usecase/update%20view%20code%20word%20set%20-%2016.PNG)
 

### Use Case 17
***
**Title:** Adding an instructor account  
**Story:** This use case outlines how an admin can add instructor account     
**Primary Actor:** Admin  
**Level:** User goal  
**Scope:** System  
**Normal Sequence:**  
1.Admin login to his home page (FR 2.1)    
2.Admin clicks on add Instructor button (FR 5.2)     
3. The system asks for the name and the E-mail Id of the instructor (FR 1.1)    
4. The system validates if the Email Id is entered in the correct format and if the name is entered  (FR 1.2)    
a. If the validation fails, an error message will be displayed and will be asked to enter the name and the Email Id  
b. If the validations are successful, the system will add the instructor and redirects to the homepage   
5. Admin clicks the cancel button if he wants to exit the add instructor and return to the homepage (FR 5.2)       

##### Add instructor Use Case Diagram
![](https://github.com/raybox94/GDPproject03/blob/master/usecase/Add_Instructor_usecase.PNG)


### ********Use Case 18********
***  
**Title:** Removing Instructor   
**Story:** This use case shows how a instructor can be removed by an admin    
**Primary Actor:** Admin  
**Level:** User goal    
**Scope:** System    
**Normal Sequence:**    

1. Admin logins into the homepage. (FR 2.1)     
2. He searches for a particular instructor. (FR 5.1)   
3. He selects an instructor to remove. (FR 5.1)    
4. Click on remove instructor. (FR 5.1)   
5. He confirms to remove an instructor. (FR 5.1)   
If confirmed the instructor is removed 
If canceled it is redirected to the same page
6. Instructor successfully removed. (FR 5.1)    
7. Redirect to the same page. (FR 2.4)

##### Update code word Use Case Diagram
![](https://github.com/raybox94/GDPproject03/blob/master/usecase/update_codeword_usecase1.PNG)


### ********Use Case 19********
***
**Title**: Give permission to the instructor account request  
**Story**: This use case outlines how an admin can give permission to a user who wants to register as an instructor.  
**Primary Actor**: Admin  
**Level**: User goal  
**Scope**: System  
**Normal Sequence**:  
1. The user logins to the home page. (FR 2.1)    
2. The user navigates to the request page. (FR 2.4)        
3. The user selects a particular request from the list. (FR 5.3)        
4. The user clicks the accept button or decline button. (FR 5.3)             
a. If the user clicks on the accept button, the system will update the user role as an instructor in the database and 
   redirects the user to the request page. (FR 5.3)      
b. If the user clicks on the decline button, the system will redirects the user to the request page and send the 
   notification to the requestor. (FR 5.3)    

##### Approve/Reject instructors Use Case Diagram
![](https://github.com/raybox94/GDPproject03/blob/master/usecase/update%20%20modify%20student%20-20.PNG)



### Use Case 20
***  
**Title:** Updating Students in a Course use case  
**Story:** This use case presents how an Instructor can update students in a particular course  
**Primary Actor:** Instructor  
**Level:** User goal   
**Scope:** System   
**Normal Sequence:**  
  
1. The instructor clicks on the course button he wants to update (FR 6.7)  
2. The instructor shall click on a student from the list of student populated (FR 6.13)  
3. The instructor shall select the field he chooses to modify(6.13)  
4. The instructor clicks the confirm button which reflects the new changes (FR 6.13)  

##### Update student in a course Use Case Diagram
![](https://github.com/raybox94/GDPproject03/blob/master/usecase/update%20%20modify%20student%20-20.PNG)

### Use Case 21
***  
**Title:** Assign codewords to the students in a particular course use case  
**Story:** This use case presents how an Instructor can assign codewords to the students in a particular course  
**Primary Actor:** Instructor  
**Level:** User goal   
**Scope:** System   
**Normal Sequence:**  
  
1. The user logins to the home page.
2. The user navigates to a particular course.
3. The user clicks the assign button.
4. The system will disable the assign button and ramdonly assign the codewords to the student in the course.
5. The system will update the student codeword database and restrict the user to further edit the codeword set.  

##### Update student in a course Use Case Diagram
![]()