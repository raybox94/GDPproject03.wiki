# Non-Functional Requirements(Iteration 1)

## Security:

1. The system shall prompt the user in case of a weak password.
2. The system shall prompt the user in case of the wrong password.
3. The system shall encrypt the password while storing in database.
4. The only valid user should able to view their personal information.
5. Admin and Instructor won't be able to see the codeword of the student.

## Availability:

1. The application should work functions every time without fail.
2. The application should allow only authorized person to access sensitive data.
3. The application needs to display codeword always once it has revealed by the student.


## Capacity and scalability:

1. All data need to be stored effectively.
2. The system should be able to allow multiple users to register at the same time.
3. Storage capacity in the system should increase as users increases.

## Backup and Recovery:  
1. The system should maintain a backup of entire data all the time.
2. In case of failure, the system should restore to the most recent backup.
3. Backups should be taken daily.
4. Backups should be taken at the time of the day when the system is least active.
5. In case of data corruption or failure, recovery should be done quickly ranging from seconds to a few minutes.

## Privacy:  
1. Users will be able to see and edit only the data that their role requires them to.
2. The users shall not modify email ids.

## Performance:

1. The application shall be easy to use by all users.
2. The application shall handle multiple requests without affecting performance.

## Code Re-Usability:

1. The application makes use of the different modules and components which can be used in multiple pages.
2. The application makes use of common functions which can be used in the multiple controllers in the backend.

## Stability:

1. The application should perform consistently without unpredicted failures.
2. In case of a failure, the application should generate error log files. 
3. All the predicted error should be handled properly with helpful error messages.
4. The application display should not crash in any screen resolution.

## Accuracy:

1. All the data must be stored, retrieved or modified accurately
2. Emails entered are checked as per the format in the system.
3. All mandatory fields are checked before they are submitted.


## Mobility:

1. The application should work on all the device(desktop and mobile)
2. The application should work properly on all the operating conditions such as various screen sizes of mobile/desktop or on various platforms like Windows/Linux.
3. The application should be accessible from any location


## Integrity:
1. The system shouldn't allow illegal access to information.   
2. The system shall work as expected when individual modules are combined.  
3. The system should validate the users before giving access to them.  
4. The system shouldn't allow illegal modification of information.   
5. The data should be available at every time to the user. 
