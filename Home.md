Welcome to the course-project-group006 wiki!

## Introduction
Our website is an educational website dedicated to creating an online study space for students. This platform is suitable for any kind of interactive learning! Teachers can form study groups, create questions and form tests that can be assigned to study groups. Once a question/test is designed, it becomes the property of the teacher. In the future, there will be ways for teachers to profit from these creations. Students may use the website to join study groups and learn with other students with the benefit of having a teacher to provide personalized tests. They will receive marks/feedback from the teacher once their answers are graded.

## How to run our code
1. Clone the repo to local
2. Add a new local tomcat configuration\
  2.1. Download tomcat 8 and add it to the application server\
  2.2. Change URL to http://localhost:8080/unnamed/LogInPage.html
3. Fix the artifact by choosing unnamed\
  3.1. If artifact lib doesn't have MySQL connector, download MySQL connector and add it to the external library.\
	3.2. Import MySQL connector into artifact lib.
5. Click the run button :D

### Common errors
* If the error message is related to JDBC, make sure you have an MYSQL connector in both libraries.
* If the web page shows 404 after login/register, use tomcat version 8. Do not use tomcat 10.
* If tomcat access is denied and you are using a mac, check if you downloaded .zip instead of the .tar for the MYSQL connector.
* If related to the java version, set JDK to amazon corretto version 11.

## Functions
* Student Page:\
![Screen Shot 2021-12-08 at 12 26 42 PM](https://user-images.githubusercontent.com/90296783/145254954-4a75462b-6dfa-45d0-ac49-ee7c141a80e9.png)\
&nbsp;&nbsp;&nbsp;&nbsp;The website creates a webpage for each registered student. Student users can see all the groups they have joined and are able to join new groups on the page. They can access their study groups by entering the group detail page.

* Teacher Page:\
![image](https://user-images.githubusercontent.com/90296783/145256012-2cb198f1-c28b-4510-b943-17f9e7169989.png)\
&nbsp;&nbsp;&nbsp;&nbsp;The website creates a webpage for every teacher user. They can create tests as well as access all their study groups through the group detail page.

* Tests:\
![image](https://user-images.githubusercontent.com/90296783/145257365-04bce42d-55df-4d4e-b773-e9419f907bcd.png)\
![image](https://user-images.githubusercontent.com/90296783/145255926-d03fb062-69a7-4069-b041-50da1fce0a4f.png)\
&nbsp;&nbsp;&nbsp;&nbsp;Students can access tests posted by teachers. Teachers can create tests and add questions, answers, and marks to each test. Teachers are only able to see their own tests.

* Group Study:\
![image](https://user-images.githubusercontent.com/90296783/145255692-f409a92e-a1fe-4972-afa7-d86863c39267.png)\
![image](https://user-images.githubusercontent.com/90296783/145256506-db138777-c11f-4185-ba57-3cb0b087ee36.png)\
&nbsp;&nbsp;&nbsp;&nbsp;Users identified as students can choose to study in any group where they can access the materials such as student lists, announcements and tests. They are also able to see their mark once the teacher finishes grading. Users identified as teachers can see all students' answers and grade the test.

* User Files:\
![image](https://user-images.githubusercontent.com/90296783/145258014-229e7258-cc1f-4ca8-b77d-051c152ecfe2.png)\
&nbsp;&nbsp;&nbsp;&nbsp;The website will store all the information online using the MySQL database without using any local storage.