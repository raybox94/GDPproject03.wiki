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

|**S.no**|**Test cases**                                   |**Role/Roles associated** |
|--------|-------------------------------------------------|--------------------------|
|   1    |Creating account in the app                      |Student, Instructor, Admin|
|   2    |Loging into the app                              |Student, Instructor, Admin|
|   3    |Logout of the app                                |Student, Instructor, Admin|
|   4    |Registering into a course                        |Student                   |
|   5    |Able to view codeword                            |Student                   |
|   6    |Taking the survey                                |Student                   |
|   7    |Creating the course                              |Instructor                |
|   8    |Uploading a codeset                              |Instructor                |
|   9    |Able to provide duration for course              |Instructor                |
|   10   |Add a student into a course                      |Instructor                |
|   11   |Remove a student from the course                 |Instructor                |
|   12   |Able to see all uploaded code set                |Instructor                |
|   13   |Provide a link for the survey in each course     |Instructor                |
|   14   |Add an instructor                                |Admin                     |
|   15   |Remove an instructor                             |Admin                     |
|   16   |Change student account to Instructor             |Admin                     |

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