# Usability Testing

### 1) What are the identified roles in the system? 
1. **Instructor**  
- Able to create courses and codeword set.
- Able to add or remove student one by one.
2. **Student** 
- Able to view the codeword for a particular course.
- Able to view all the courses registered.
3. **Admin** 
- Can remove the instructor.
- Able to add instructor or change a student account to the instructor. 

### 2) What are the tasks that need to be tested?  What is the role (or roles) that are associated with each task?
1. Is Random code being generated uniquely for students of a course?
2. Is there an acknowledgment for an instructor when a student uses a code?
3. While creating the course are all the students added to the course from the excel file?
4. Does different student get different codeword? 
##### Security
1. Security is often determined by the framework we are using.
2. Password being a dictionary word will be a bad example.
3. To provide more security password and codeword should be encrypted and stored.
4. Admin won't be able to see the codeword of the student.
5. Email verification could be good while creating an account.

### 3) What would you define as a success or a failure for each task?
1. Properly assigning codeword for each student without any ambiguity would be a possible success for the task.
2. Failure could be more than a student receiving the same codeword.
3. Success could be getting an acknowledgment when an individual student gets a codeword.
4. The good framework would define the success of the project.
5. Proper seeding of data.
6. It should be a good responsive design and should work on any mobile.
7. Allowing the user to enter bad data could be a possible failure.
