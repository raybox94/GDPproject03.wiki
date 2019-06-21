# Iteration - 1

## Introduction

Looking at the data required and its usage in this application, we have decided to use MongoDB which is a NoSQL database.

## Summary of data storage

Below are the documents and the fields we are planning to use in the database:  
User Details: email_id, first_name, last_name, password, role, is_active, last_login,created_at, updated_at

## Data Security

## Sample Documents

### User document
[
    {
        email_id:'S533987@nwmissouri.edu',
        first_name:'Ankit',
        last_name:'Prakash',
        password: [encrypted, hidden],
        role:'student',
        isActive: true,
        last_login:'2019-06-21T05:00:00',
        created_at:'2019-06-20T04:00:00',
        updated_at:'2019-06-20T04:00:00'
    },
    {
        email_id:'S533943@nwmissouri.edu',
        first_name:'Raayan',
        last_name:'Ahmed',
        password: [encrypted, hidden],
        role:'admin',
        isActive: true,
        last_login:'2019-06-19T03:00:00',
        created_at:'2019-06-18T04:00:00',
        updated_at:'2019-06-18T04:00:00'
    },
    {
        email_id:'S533943@nwmissouri.edu',
        first_name:'Nathan',
        last_name:'Eloe',
        password: [encrypted, hidden],
        role:'instructor',
        isActive: false,
        last_login:'2019-06-19T03:00:00',
        created_at:'2019-06-18T04:00:00',
        updated_at:'2019-06-18T04:00:00'
    },

]