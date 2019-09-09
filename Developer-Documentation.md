**Project Title:** CODEWORD  
**Team:** Group 03  
**Summary:** This application allows the student to view their code word and take a survey while allowing the instructor to assign code word and survey link to students. Admin is to grant permission to become an instructor.

***

### First dashboard our team would like to try to accomplish/have worked is "Instructor Dashboard".

**Prerequisites:**  

The following tools are prerequisites to run the application. These tools must be downloaded and installed.  

- NodeJS
- MongoDB
- ReactJS
- Material UI
- Visual Studio Code
- Git
- Tortoise Git

**Tools/Services:**

The following are the tools and services to be used in the application.

- NodeJs ---> Server-side javascript.
- MongoDB ---> Is a NoSQL Database program.
- Material UI Framework ---> React components for faster and easier web development.
- ReactJS ---> React is a JavaScript library for building user interfaces.
- Git
- Tortoise Git
- HTML
- CSS
- JavaScript
- Node Mailer ---> Module for NodeJS to send emails.

****

**Database configurations**

* Create a free account on https://www.mongodb.com/
* Select the desired cloud provider and create a cluster
* Create a database and get the connection URL
* Edit the URL to replace '\<admin>\' with your password
* Paste the edited connection string  inside mongoose.connect() to the file 'DBconnection/connect-mongodb.js'

**Directions to set up a development environment**

**Steps to Clone:**

*  Clone the project using git clone and the enter the repository link https://github.com/raybox94/GDPproject03
*  Right-click on the cloned project and Select Open with Code option. The entire project will be opened in visual studio.
*  Developers can make any changes to the existing code.

**Steps to run the application:**

*  Go to the project folder, Right-click and open with command prompt as an Administrator.
*  Go to backend folder, Enter the below command to install all the dependencies used in the application.

~~~
   npm install
~~~
*  Enter the below command to connect to the database.

~~~
   node start or node ./bin/www
~~~

*  Go to frontend folder, Enter the below command to install all the dependencies used in the application.

~~~
   npm install
~~~
*  Enter the below command to run the application.

~~~
   node start or react-scripts start
~~~

*  After the above steps, the browser automatically opens the application. 
*  If application does not open automatically then open browser and enter [localhost:3001](http://localhost:3001) in the address bar.

****

**Application Structure:**

#### backend folder:
* ./model --> contains all the mongoose models.
* ./controllers --> contains all the controllers.
* ./routes --> all application routes
* ./data --> contains all json data files.

#### frontend folder:
* ./src/components --> contains all reactJS components.

### Seed Data Loading
* Go to backend folder in backend folder open util folder util folder contains a file "seeder.js" which is responsible for loading all the seed data. 
* "seeder.js" load the seed data by taking required JSON files from data folder and load data in the application.
* To seed the data uncomment the line "require('./utils/seeder.js')(app)" in the codeword.js and start the database again by using command "npm start or node ./bin/www "