Date: 08/26/2019  
Start time: 12:05 PM  
End time: 12:45 PM 

## Agenda
1. Gather client acceptance for the proposed requirements.
2. Gather changes suggested by the client in the requirements.

## Participants

### Client
Dr. Charles Hoot

### Team
1. Rahul Reddy Dayam
2. Anuraag Naidu Sanakkayala

## Suggestions by the client in proposed requirements
1. Login and Sign up is Boilerplate - Reorder and make it better.  
2. Student functionalities are incomplete and need changes.
3. Add requirement on survey links in the student role.

4. The instructor shall have the ability to create a course - as a heading.  

Under sub-heading add further details.   
  4.1. An instructor can add details like add name of the course, duration of course, Course start date.   
  4.2. An instructor will specify the start and end links. 
  4.3. We need to specify fields that are editable by the 
       instructor in a course that is already created.  
  4.4. There can be fields that can be changed like add 
        single student, change the course start date, change the course end date, change the title of the course.  
   4.5 We need to specify whether the instructor can add a single student from UI, add multiple students via CSV file.

5. We need to specify when the code words assignment happens. 
6. what happens to code words once the code words are assigned. Are they editable?
7. Are code words unique to a student?
8. Can the code words be changed once they are assigned?
9. Is the student dashboard going to work on a mobile device?

10. Is the instructor dashboard going to work on a mobile device?

We need to add more details about the admin role.  
11. The client insisted the Admin dashboard should show present the grand/ deny requests on the home page.  
12. The system should also allow admin to see active/inactive users with their last login.  

We need to break codeword part and make it elaborate 
A detailed explanation of soft and hard rules must be presented.  
  
13. will there be a button ? for code words assigned to students? when will it happen? how? 

Soft and Hard rules must be presented like   
14. The system implements a hard rule when there are duplicates in the code word set and will throw an error message.  
  
15. The system implements a soft rule when there are anagrams and will show a warning to the instructor.  
  
16. 3 or 4 letter word accepted is a soft rule. Less than 3 not accepted hard rule.
  
17. 5 is a suggested but not hard but again it is a design decision. 
  
18. No spaces in a word is a hard rule and should be presented clearly.  
  
19. If a word violates a hard rule the system shall show an error message as 
“this word cannot be accepted because it violated this hard rule” etc.

20. We need to mention the fields where input is validated and how.
eg. End date should come only after the start date (but date picker can be used to avoid validation here.)

We need to add constraints present on fields if any.

21. While creating a course the system shall show what are the mandatory fields and what are optional fields.
22. We need to present the format of adding student lists and code word lists.

23. Regarding the type of files and data in it such as
1 per line no trailing space or
24. All on the same line separated by a comma and space etc.

25. We need to specify constraints while editing the course,  can an instructor change the name of course? If yes, are there any validations before the name can be changed?

26. The system shall allow the instructor to -
be able to add 1 student.
be able to delete 1 student.
be able to delete many students at a time.

27. We need to clearly mention what is included in the report generated before the code word set is accepted.
28. Warn him if the number of code words is nearing the number of students being added- A SHOULD
29. Cannot add more students than the number of code words in the code word list - A SHALL

30. The code words once published to students only student shall be able to see the code word, not the instructor nor the admin - A SHALL
31. Think about encrypting the code word at some point so that they cant be pulled and seen from the database.

32. Go to RFP and check this see if it is in RFP otherwise add it in requirements. Adding a course on mobile is not a mandatory task. Look at RFP and see if we are addressing all. If not addressing have a solid reason why

33. Would be nice - give a warning if the code word set is too close to student count.
15 or 10 percent 
Eg: “In this course, you can only add these many number of students more”. 

Note:
The client says that the acceptance document should detail every function that the system is expected to perform.  


