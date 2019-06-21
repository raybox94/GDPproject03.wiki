## Initial Question and Answer session:  
Date: 06/20/2019   
Start time: 10:30 AM  
End time: 12:00 PM  
  
## Participants  
### Client
Dr. Charles Hoot
### Mentor  
Dr. Nathan Eloe 
### Team  
Rahul Reddy Dayam  
Abhinay Reddy Kaitha  
Ankith Prakash  
Rayaan Ahmed  
Anuraag Naidu Sanakkayala     

## Questions Asked:
1. Can Admin add classes?
2. Are non-default code words visible to Instructors?
3. Code word is editable by instructors but when to lock?
4. In what format should the list of students be uploaded?
5. Should there be a Super Admin to delete other admins?
6. Can code words be copied to the clipboard by a student?
7. Should there be a duplicate check of emails entered by users while registering?
8. Should students click on a button to reveal the code word for a course every time they log in?
9. Do code words have an expiration date?
10. When an instructor is deleted what all are included in the cascade delete?
11. Is there a restriction on the database to be used?
12. Can a user register as both student and instructor?

## Answers Provided:
1. Admin cannot add classes but can add code word sets.
2. They can be sharable by instructors but it is a design decision on how they can be shared.
3. Code words should be locked but when to lock should be a thoughtful design decision.
4. Excel and CSV files should be accepted. Also, it should provide a suggestion on the format of entering student names.
5. Admin should only be one. Earlier we thought admin can grant admin privileges to other users but now client clearly said admin is only one role.
6. Students should be given an option to copy code words to clip board by clicking on a button.
7. There should be an error message "email already exits" in case a users tries to register with a same email twice.
8. Reveal code word button should be active only while revealing the code word for the first time. It's sole purpose is to send acknowledment to instructor. A code word should directly populate for subsequents logins by student. 
9. Code words do not have an expiration date.
10. When an instructor is deleted, the instructor and his code word sets should be deleted but student list should be retained.
11. There is specific database restriction but the one selected should be easy to use, fast and scalable.
12. A user can register as a student and instructor but should use different emails.

## Minutes of Client Meeting with Group 03.
Date: 06/20/2019  
Start Time: 12:15 PM  
End Time: 12:35 PM

## Participants:  
### Client  
Dr.Charles Hoot  
### Team   
Rahul Reddy Dayam  
Abhinay Reddy Kaitha  
Ankith Prakash  
Rayaan Ahmed  
Anuraag Naidu Sanakkayala     
  
## Agenda:  
Clearing out more ambiguities on requirements and acquiring client response to preliminary UI sketches.
  
## Client Response:
### Login Page:
1. Add Register Button to the Login Page that redirects to Sign Up page.  
2. Change color combination in the Login Page.  

### Student Home page:
1. Add links to the Initial and Final surveys for a course.
2. Only Course name and reveal code word should be populated in Mobile view. Student details should be avoided.  
3. Reveal the code word button is only for sending an acknowledgment to the instructor and should disappear once it is clicked.
4. There should not be any drop downs in mobile view unless the client is convinced that they are necessary.

### Instructor Home page:
1. The number of students who revealed the code word should be displayed in the xx/yy format where xx and yy are positive integers.
2. The instructor should not have access to see the students who revealed the code words. Instructors can only see the number of students who have actually revealed their code words.
3. Instructors can edit the names of students but they cannot edit the email addresses of students.
4. Once a code word set is uploaded, instructors will be able to edit the uploaded code words only till they are published. In case more students join the course later, instructors will
have to drop the course and recreate it with a new student set and the code word set. This is done for the purpose of maintaining anonymity.
5. Default code word sets cannot be deleted by the instructor but they can be edited by an instructor.

### Admin home page:
1. Admin home page should show the pending instructor requests.   
2. Admin does not have privileges to edit the default code words.




   