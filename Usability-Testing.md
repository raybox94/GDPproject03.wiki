# Usability Testing

### 1) What are the identified roles in the system? 
1. **Instructor**  
- Able to create courses and codeword set.
- Able to add or remove student one by one.
- Able to add students at a later point of time.
- Has a sufficient number of code words if more students are expected later.
2. **Student** 
- Able to view the codeword for a particular course.
- Able to view all the courses registered.
- When logging for the second time, Student should be able to see the codeword directly without clicking the button. 
3. **Admin** 
- Can remove the instructor.
- Able to add instructor or change a student account to the instructor. 
- Able to add other admin.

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
|   17   |Add other admin accounts                         |Admin                     |

##### Security
1. Security is often determined by the framework we are using.
2. Password being a dictionary word will be a bad example.
3. To provide more security password and codeword should be encrypted and stored.
4. Admin won't be able to see the codeword of the student.
5. Email verification could be good while creating an account.

### 3) What would you define as a success or a failure for each task?
##### Success
1. Properly assigning codeword for each student without any ambiguity would be a possible success for the task.
2. Success could be getting an acknowledgment when an individual student view codeword.
3. The good framework would define the success of the project.
4. Proper seeding of data.
5. It should be a good responsive design and should work on any mobile.
6. A student is able to register in courses with just a click of a button.
7. Instructor providing duration for courses if not provided it should have defaulted to 4 months.
8. The instructor is able to add his own codeword set into a course with a click of a button.

##### Failure
1. Failure could be more than a student receiving the same codeword.
2. Allowing the user to enter bad data could be a possible failure.
3. Failure could be instructor and admin will be able to see students codeword.
4. The instructor is not able to add or remove a student from a particular course.
5. Admin is not able to add or remove an instructor.
6. A student is not able to see the codeword for a particular course.