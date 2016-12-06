##Iteration 1

####What did you accomplish
1. We created a sample page and configured Django and python in our local system.
2. When we were sure how it works, we created an AWS EC2 server and deployed our code in it.
3. We created our home page where the customer can go to different pages according to their roles.
4. We created a sample login page.
5. We created a sample student project submission page.

####What new features does the prototype have.
1. After this iteration, you will be able to go to the home page.
2. Customer will be able to Login according to your role.
3. Customer will be able to see a sample student project submission.

####What bugs did you fix.
 No bug fix.


##Iteration 2

####What did you accomplish
1. Every user logging in should be authenticated as a valid user.
2. Other than the home page, all pages should be accessible only if the user is authorized.
3. Faculty project submission form is created and the data is stored in a database.
4. Faculty should be able to see the list of his added projects.

####What new features does the prototype have.
1. User authentication and authorization functionality were added.
2. Faculty pages are completed and are functional.

####What bugs did you fix.
1. Authentication was fixed.

##Iteration 3

####What did you accomplish
1. Faculty form and project list is fully functional.
2. Student project submission page is fully functional.
3. Projects can be viewed using different sorting and can be filtered on a department.

####What new features does the prototype have.
1. Faculty and student can now view all the projects details.
2. A student can apply for five projects and give priority to each one.
3. Project table is sortable or all the fields.
4. Projects can be filtered based on the department.

####What bugs did you fix.
1. Direct URLs were still rendering the page without authenticating the user. This was fixed.
2. Faculty project list page was not rendering all the project details. This was fixed.
3. The database was cleaned to have separate tables for project and student's applied projects.

##Iteration 4

####What did you accomplish
1. Faculty form is complete with list of requirements for a project.
2. Student has 2 ways to view list of projects, by faculty and by department.
3. Faculty can see the students that are matched for his project.

####What new features does the prototype have.
1. Projects can be viewed using different sorting and can be filtered on a department.
2. Faculty can give multiple departments for apprentice to choose from.
3. Faculty can give up to 3 requirements per project that will be displayed to a student.
4. Students can select from the 3 requirements the ones he can fulfill per his project choice.
5. Faculty can see list of students who have applied for his projects.

####What bugs did you fix.
1. Django was not able to resolve URLs with the creation of dynamically updating URL. We fixed the way Django handles URLs.
2. We can not match student's skills to project's requirements, as it will become text processing problem. So, we had to modify faculty and student forms.
3. We added some fields missing from student's form which were required to match selection criteria.   
4. Filtering and viewing the projects by the Department Name was working perfectly. When filtering by Faculty Name was also added, it was creating errors with dynamic display of ``` <div>``` when both the filters were selected simultaneously. This was resolved.

##Iteration 5

####What did you accomplish
1. Students are getting matched automatically to projects.
2. Faculty can override student selection.

####What new features does the prototype have.
1. The project requirements are loaded dynamically in the form.
2. Students can be matched based on their project preference, GPA, year in school and other criteria.
3. Students can get priorities based on ethnicity/race etc. \
4. Faculty can override students which have applied for the project and are not already selected for any other project manually.

####What bugs did you fix.
1. We needed to modify databases for handling the manual selection of the students.
2. We needed AJAX calls to to make requests to the server without reloading the page.