# Iteration - 1

## Introduction

Looking at the data required and its usage in this application, we have decided to use MongoDB which is a NoSQL database.

## Summary of data storage

Below are the documents and the fields we are planning to use in the database:  
**User Details:** email_id, first_name, last_name, password, role, is_active, last_login,created_at, updated_at  
**Course Details:** course_name, start_date, end_date, codewordset_name, pre_survey_url, post_survey_url, created_at, updated_at   
**StudentCourse Details:** email_id, course_name, codeword_name, is_revealed    
**Codeword Details:**  codewordset, codeword, is_active: boolean  
**Codewordset Details:** codewordset_name, created_by, is_admin, is_locked, created_at, updated_at

## Data Security

1. The password of every user will be encrypted before storing it to the database. For encryption, we are planning to use Bcrypt which is a password hashing function. Bcrypt is based on blowfish cipher.
2. Email verification will be done while creating an account, before storing details in the database.
3. User and codeword information will be stored in a database securely.
4. Admin and Instructor won't be able to see the codeword of the student.

## Sample Documents

### User document
[  
    &nbsp;{  
     &nbsp;&nbsp;   email_id: 'S533987@nwmissouri.edu',  
     &nbsp;&nbsp;   first_name: 'Ankit',  
     &nbsp;&nbsp;   last_name: 'Prakash',  
     &nbsp;&nbsp;   password: [encrypted, hidden],  
     &nbsp;&nbsp;   role: 'student',  
     &nbsp;&nbsp;   isActive: true,  
     &nbsp;&nbsp;   last_login: '2019-06-21T05:00:00',  
     &nbsp;&nbsp;   created_at: '2019-06-20T04:00:00',  
     &nbsp;&nbsp;   updated_at: '2019-06-20T04:00:00'  
    &nbsp;},  
    &nbsp;{    
    &nbsp;&nbsp;    email_id: 'S533943@nwmissouri.edu',  
    &nbsp;&nbsp;    first_name: 'Rayaan',  
    &nbsp;&nbsp;    last_name: 'Ahmed',  
    &nbsp;&nbsp;    password: [encrypted, hidden],  
    &nbsp;&nbsp;    role: 'admin',  
    &nbsp;&nbsp;    isActive: true,  
    &nbsp;&nbsp;    last_login: '2019-06-19T03:00:00',  
    &nbsp;&nbsp;    created_at: '2019-06-18T04:00:00',  
    &nbsp;&nbsp;    updated_at: '2019-06-18T04:00:00'  
    &nbsp;},  
    &nbsp;{  
    &nbsp;&nbsp;    email_id: 'S533943@nwmissouri.edu',  
    &nbsp;&nbsp;    first_name: 'Nathan',  
    &nbsp;&nbsp;    last_name: 'Eloe',  
    &nbsp;&nbsp;    password: [encrypted, hidden],  
    &nbsp;&nbsp;    role: 'instructor',  
    &nbsp;&nbsp;    isActive: false,  
    &nbsp;&nbsp;    last_login: '2019-06-19T03:00:00',  
    &nbsp;&nbsp;    created_at: '2019-06-18T04:00:00',  
    &nbsp;&nbsp;    updated_at: '2019-06-18T04:00:00'  
    &nbsp;}

]  

### Course
[  
    &nbsp;{  
    &nbsp;&nbsp;    course_name: 'GDP I',  
    &nbsp;&nbsp;    start_date: '2019-06-19T00:00:00',  
    &nbsp;&nbsp;    end_date: '2019-07-19T00:00:00',  
    &nbsp;&nbsp;    codewordsetKey: 'Large Set',  
    &nbsp;&nbsp;    preSurveyURL: http://survey.com/1234,  
    &nbsp;&nbsp;    postSurveyURL: http://survey.com/1235,  
    &nbsp;&nbsp;    created_at: '2019-06-15T02:00:00',  
    &nbsp;&nbsp;    updated_at: '2019-06-15T02:00:00'       
    &nbsp;},  
    &nbsp;{  
    &nbsp;&nbsp;    course_name: 'Data Visualization',  
    &nbsp;&nbsp;    start_date: '2019-06-19T00:00:00',  
    &nbsp;&nbsp;    end_date: '2019-07-19T00:00:00',  
    &nbsp;&nbsp;    codewordsetKey: 'Small Set',  
    &nbsp;&nbsp;    preSurveyURL: http://survey.com/1222,  
    &nbsp;&nbsp;    postSurveyURL: http://survey.com/1223,  
    &nbsp;&nbsp;    created_at: '2019-06-15T02:00:00',  
    &nbsp;&nbsp;    updated_at: '2019-06-15T02:00:00'  
    &nbsp;},  
    &nbsp;{  
    &nbsp;&nbsp;    course_name: 'Advance Database',  
    &nbsp;&nbsp;    start_date: '2019-06-19T00:00:00',  
    &nbsp;&nbsp;    end_date: '2019-07-19T00:00:00',  
    &nbsp;&nbsp;    codewordsetKey: 'Adb Set',  
    &nbsp;&nbsp;    preSurveyURL: http://survey.com/1222,  
    &nbsp;&nbsp;    postSurveyURL: http://survey.com/1223,  
    &nbsp;&nbsp;    created_at: '2019-06-15T02:00:00',  
    &nbsp;&nbsp;    updated_at: '2019-06-15T02:00:00'  
    &nbsp;}  
]    

### StudentCourse
[   
  &nbsp;  {   
        &nbsp;&nbsp; email_id: 'S533987@nwmissouri.edu',  
        &nbsp;&nbsp; course_name: 'GDP I',  
        &nbsp;&nbsp; codeword: 'Bearcat',  
        &nbsp;&nbsp; isRevealed: true   
   &nbsp; },    
    &nbsp;{  
       &nbsp;&nbsp; email_id: 'S533987@nwmissouri.edu',  
       &nbsp;&nbsp; course_name: 'Data Visualization',  
       &nbsp;&nbsp; codeword: 'Elephant',  
       &nbsp;&nbsp; isRevealed: false   
   &nbsp; }    
]  
### codeword  
[  
   &nbsp; {  
        &nbsp;&nbsp; codewordset:'Large set',  
       &nbsp;&nbsp; codeword:   'Apple',  
       &nbsp;&nbsp; is_assigned: true  
   &nbsp; },  
    &nbsp; {  
       &nbsp;&nbsp; codewordset:'Large set',  
       &nbsp;&nbsp; codeword: 'Bearcat',  
       &nbsp;&nbsp; is_assigned: true  
   &nbsp; },  
   &nbsp; {  
      &nbsp;&nbsp;  codewordset:'Large set',  
       &nbsp;&nbsp; codeword: 'Cow',  
       &nbsp;&nbsp; is_assigned: false  
   &nbsp; },  
   &nbsp; {  
       &nbsp;&nbsp; codewordset:'Small set',  
       &nbsp;&nbsp; codeword: 'Donkey',  
       &nbsp;&nbsp; is_assigned: true  
   &nbsp; },  
   &nbsp; {  
       &nbsp;&nbsp; codewordset:'Small set',  
       &nbsp;&nbsp; codeword: 'Elephant',  
       &nbsp;&nbsp; is_assigned: true  
   &nbsp; },  
    &nbsp; {  
       &nbsp;&nbsp; codewordset:'Small set',  
       &nbsp;&nbsp; codeword:  'Fish',  
       &nbsp;&nbsp; is_assigned: false  
   &nbsp; },  
   &nbsp; {  
       &nbsp;&nbsp; codewordset:'Adb set',  
       &nbsp;&nbsp; codeword: 'Giraffe',  
       &nbsp;&nbsp; is_assigned: false  
   &nbsp; },  
   &nbsp; {  
       &nbsp;&nbsp; codewordset:'Adb set',  
       &nbsp;&nbsp; codeword: 'Horse',  
       &nbsp;&nbsp; is_assigned: false  
   &nbsp; },  
   &nbsp; {  
       &nbsp;&nbsp; codewordset:'Adb set',  
       &nbsp;&nbsp; codeword: 'Ibis',  
       &nbsp;&nbsp; is_assigned: false  
   &nbsp; }  
]  

### Codewordset

[  
    &nbsp;{  
    &nbsp;&nbsp;    codewordset:'Large set',  
    &nbsp;&nbsp;    createdBy:'S533943@nwmissouri.edu',  
    &nbsp;&nbsp;    is_admin: true,  
    &nbsp;&nbsp;    is_locked: true,  
    &nbsp;&nbsp;    created_at:'2019-06-15T02:00:00',  
    &nbsp;&nbsp;    updated_at:'2019-06-15T02:00:00'  
    &nbsp;},  
    &nbsp;{  
    &nbsp;&nbsp;    codewordset:'Small set',  
    &nbsp;&nbsp;    createdBy:'S533943@nwmissouri.edu',  
    &nbsp;&nbsp;    is_admin: true,  
    &nbsp;&nbsp;    is_locked: true,  
    &nbsp;&nbsp;   created_at:'2019-06-15T02:00:00',  
    &nbsp;&nbsp;    updated_at:'2019-06-15T02:00:00'  
    &nbsp;},  
    &nbsp;{  
    &nbsp;&nbsp;    codewordset:'Adb set',    
    &nbsp;&nbsp;    createdBy:'admin',  
    &nbsp;&nbsp;    is_admin: false,  
    &nbsp;&nbsp;    is_locked: false,  
    &nbsp;&nbsp;    created_at:'2019-06-15T02:00:00',  
    &nbsp;&nbsp;    updated_at:'2019-06-15T02:00:00'  
    &nbsp;}  
]  
  
  
## Data Scheme

We are using a NoSQL database below is sample data schema.

**var user** = new Schema({  
&nbsp;&nbsp;&nbsp;&nbsp; email_id: { type: String, required: true, unique: true },  
&nbsp;&nbsp;&nbsp;&nbsp; first_name: { type: String },  
&nbsp;&nbsp;&nbsp;&nbsp; last_name: { type: String },  
&nbsp;&nbsp;&nbsp;&nbsp; password: { type: String, required: true },  
&nbsp;&nbsp;&nbsp;&nbsp; role: { type: String, reruired: true },  
&nbsp;&nbsp;&nbsp;&nbsp; isActive: { type: Boolean, default: true },  
&nbsp;&nbsp;&nbsp;&nbsp; last_login: { type: Date },
&nbsp;&nbsp;&nbsp;&nbsp; created_at: { type: Date, default: Date.now },  
&nbsp;&nbsp;&nbsp;&nbsp; updated_at: { type: Date }  
});  

**var course** = new Schema({  
    &nbsp;&nbsp;&nbsp;&nbsp; course_name: { type: String, required: true },  
    &nbsp;&nbsp;&nbsp;&nbsp; start_date: { type: Date },  
    &nbsp;&nbsp;&nbsp;&nbsp; end_date: { type: Date },  
    &nbsp;&nbsp;&nbsp;&nbsp; codewordsetkey: { type: String },  
    &nbsp;&nbsp;&nbsp;&nbsp; preSurveyURL: { type: String },  
    &nbsp;&nbsp;&nbsp;&nbsp; postSurveyURL: { type: String },  
    &nbsp;&nbsp;&nbsp;&nbsp; created_at: { type: Date, default: Date.now },  
    &nbsp;&nbsp;&nbsp;&nbsp; updated_at: { type: Date }  
});    
**var studentcourse** = new Schema({    
    &nbsp;&nbsp;&nbsp;&nbsp; email_id: { type: String, required: true, unique: true },    
    &nbsp;&nbsp;&nbsp;&nbsp; course_name: { type: String, required: true },    
    &nbsp;&nbsp;&nbsp;&nbsp; codeword: { type: String },    
    &nbsp;&nbsp;&nbsp;&nbsp; isRevealed: { type: Boolean, default: false }    
});     
**var codeword** = new Schema({    
    &nbsp;&nbsp;&nbsp;&nbsp; codewordset: { type: String, required: true },    
    &nbsp;&nbsp;&nbsp;&nbsp; codeword: { type: String, required: true },    
    &nbsp;&nbsp;&nbsp;&nbsp; is_assigned: { type: Boolean, default: false }    
});    

**var codewordset** = new Schema({    
    &nbsp;&nbsp;&nbsp;&nbsp; codewordset: { type: String, required: true },  
    &nbsp;&nbsp;&nbsp;&nbsp; createdBy: { type: String },    
    &nbsp;&nbsp;&nbsp;&nbsp; is_admin: { type: Boolean, default: false },  
    &nbsp;&nbsp;&nbsp;&nbsp; is_locked: { type: Boolean, default: false },   
    &nbsp;&nbsp;&nbsp;&nbsp; created_at: { type: Date, default: Date.now },  
    &nbsp;&nbsp;&nbsp;&nbsp; updated_at: { type: Date }  
});  



