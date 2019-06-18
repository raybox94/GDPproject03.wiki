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
![](https://github.com/raybox94/GDPproject03/blob/master/usecase/signup_usecase.PNG)
