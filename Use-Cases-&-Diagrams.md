## Student Use Cases & Diagrams
1 - Student wants to login and view their AT dashboard.

Primary Actor: Student

Requirements: supported browser

Goal: verify username and password input and view student dashboard

Basic flow:

1. Student clicks on login from the AT portal.
2. They are prompted to enter a username and password.
3. After the student enters their credentials, they click submit.
4. The system then tries to validate the input by crosschecking it with the database.
5. If the input is a valid username and password with an account, the student will be redirected to
    their dashboard.

Alternative flow 1: The student entered an invalid username and/or password.

1. The system was not able to validate the input, so it gives the student an error and prompts them
    to enter a different username/password.
2. This will keep repeating until valid input is received by the system.
    a. If the user enters incorrect information X number of times within Y minutes, their
       account will be locked for Z minutes.

Alternative flow 2: The student wishes to create an account.

1. The student clicks “create account” at the start, or after entering an invalid username/password.
2. They are prompted to enter a username, a password (x2) with X number of
    characters/numbers/letters, their name, a school, and email address.
3. The system receives these inputs and checks to make sure the username doesn’t already exist,
    and the password meets the requirements.
       a. If the input was valid, the system will create an account with the given information and
          automatically log the student in and redirect them to their dashboard.
       b. If it was invalid, an error will appear with the problem and the student will be prompted
          to enter information again.

```
*Input needed to make an account is tentative.
```

![image](https://github.com/Bj1z2l3/Advisement_Tool/assets/104038452/711671c0-0f6f-44bd-9280-141888cafc3b)


2 – Student wants to be able to create multiple potential schedules for the upcoming semester.

Primary Actor: Student

Requirements: supported browser, student is logged in to a valid account, student is registered for the
current semester

Goal: Student is able to create a plan with potential classes to take so they can organize the times and
professors that best suit them.


Basic flow:

1. Student navigates to the Plan Ahead section on their dashboard.
2. They choose the option to create a new plan.
3. A block will appear with a blank schedule and filter options.
4. The student will be able to filter all available courses for the upcoming semester by course
    number, keyword, department, availability, time, etc.
5. They will be able to add and remove classes as they see fit.
6. Once finished, they will click save and be prompted to give the plan a title.
7. The system will then save the plan to the students list of plans.
8. The student will be able to see the plan in the Plan Ahead section until planning for the
    semester after the plan was created for starts.

*Filters are tentative.

![image](https://github.com/Bj1z2l3/Advisement_Tool/assets/104038452/a4b3c83d-3dde-4d65-8bd8-2d517867a86f)


3 – Student wants to be able to see how changing their major would affect their degree progress.

Primary Actor: Student

Requirements: supported browser, student is logged in to a valid account

Goal: Student can select a degree program and/or desired graduation date and then be able to see an
analysis of what their progress would be if they were to switch majors.

Basic flow:

1. Student navigates to the What If section on their dashboard.
2. They choose the option to generate a new What If statement.
3. A block will appear with filters.
4. The student selects their desired answers for the appropriate filters and click OK.
5. The system generates an analysis of the student's expected graduation date and degree
    progress based on the student's current progress and their input.
6. The analysis is displayed to the user.
7. The system logs the generation (date of generation, who generated it, physical report) into the
    student’s history.
8. The student exits out of the display and is taken back to the original What if section.

![image](https://github.com/Bj1z2l3/Advisement_Tool/assets/104038452/f9e2915b-8c84-4a3d-81d2-c65371b2416e)


4 – Student wants to be able to schedule a meeting with my advisor.

Primary Actor: Student

Requirements: supported browser, student is logged in to a valid account, it is within the advising time
period

Goal: Student can see available times that their advisor is able to meet during the advising period and
schedule one of those times to either have a virtual or in-person meeting.


Basic flow:

1. Student navigates to the Advising section on their dashboard.
2. They click “Schedule a meeting”.
3. A calendar block appears that has available dates and times that their advisor can meet.
4. The student selects a date and time.
5. They have the option to write a note to their advisor that will be attached to the scheduling.
6. The student then clicks OK.
7. The system will process this submission and notify the advisor.

![image](https://github.com/Bj1z2l3/Advisement_Tool/assets/104038452/7f382084-8325-443c-9e2d-c10df6066f4d)


5 – Student wants to request a course substitution or waiver.

Primary Actor: Student

Requirements: supported browser, student is logged in to a valid account

Goal: Student can submit a request for a course substitution or waiver to their advisor for consideration.

Basic flow:

1. Student navigates to the Exceptions and Substitutions section on their dashboard.
2. They click "Request a substitution/waiver."
3. A form appears for the student to fill out, including course information, a justification for the
    request, and any supporting documentation.
4. The student completes the form and clicks "Submit."
5. The system sends the request to the advisor for review.

Alternative flow 1: The advisor approves the request.

6. The advisor reviews the request and decides to approve it.
7. The system updates the student's audit to reflect the approved substitution or waiver.
8. The student receives a notification of the approval.

Alternative flow 2: The advisor denies the request.

9. The advisor reviews the request and decides to deny it.
10. The student receives a notification of the denial along with any feedback from the advisor.

![image](https://github.com/Bj1z2l3/Advisement_Tool/assets/104038452/b2a21c78-4f29-4c94-acad-5af2404808b4)



6 – Student wants to compare multiple academic programs.

Primary Actor: Student

Requirements: supported browser, student is logged in to a valid account

Goal: Student can compare different academic programs side-by-side to make an informed decision
about their major, minor, or concentration.

Basic flow:

1. Student navigates to the What If section on their dashboard.


2. Student navigates to the Program Comparison section on their dashboard.
3. They select the programs they want to compare.
4. The system generates a side-by-side comparison of the selected programs, including degree
    requirements, course offerings, and potential career paths.
5. The student can save the comparison for future reference or share it with their advisor.

![image](https://github.com/Bj1z2l3/Advisement_Tool/assets/104038452/b0b44602-a885-4f9c-bf3f-bed05f570309)


7 – Student wants to view their course history and grades.

Primary Actor: Student

Requirements: supported browser, student is logged in to a valid account

Goal: Student can access and review their past courses, including course names, course codes, grades,
and semester taken.

Basic flow:

1. Student navigates to the Course History section on their dashboard.
2. The system displays a list of all previously taken courses, including course names, course codes,
    grades, and semesters taken.
3. The student can sort or filter the list by semester, department, grade, or other criteria.

![image](https://github.com/Bj1z2l3/Advisement_Tool/assets/104038452/4c447ec1-80cd-4958-b19b-7dc592843951)


8 – Student wants to add or change a minor or concentration.

Primary Actor: Student

Requirements: supported browser, student is logged in to a valid account

Goal: Student can add or modify a minor or concentration within their degree program.

Basic flow:

1. Student navigates to the Minor Modification section on their dashboard.
2. The student selects the option to add or change a minor or concentration.
3. A list of available minors or concentrations is displayed, along with any applicable requirements.
4. The student selects the desired minor or concentration and clicks the "Submit" button.
5. The system updates the student's degree program and recalculates their progress towards the degree

![image](https://github.com/Bj1z2l3/Advisement_Tool/assets/104038452/7cd7b80c-97bf-43d8-b6f9-62260586ee79)


9 – Student wants to request a transcript.

Primary Actor: Student

Requirements: supported browser, student is logged in to a valid account

Goal: Student can request an official transcript to be sent to their desired recipient or view an unofficial
transcript.

Basic flow:

1. Student navigates to the Transcript Request section on their dashboard.
2. Student selects whether they want to request an official or unofficial transcript.


3. For an official transcript, the student provides the necessary information, such as the recipient's
    name, address, and any additional instructions.
4. For an unofficial transcript, the system generates a PDF file that the student can download and
    view.
5. Student submits the transcript request, and the system processes the request accordingly.

![image](https://github.com/Bj1z2l3/Advisement_Tool/assets/104038452/ee498349-5a20-44d7-b48f-148a9535c028)


10 – Student wants to calculate their estimated GPA for the current semester.

Primary Actor: Student

Requirements: supported browser, student is logged in to a valid account

Goal: Student can input their current courses and expected grades to estimate their GPA for the current
semester.

Basic flow:

1. Student navigates to the GPA Calculator section on their dashboard.
2. Student inputs their current courses and expected grades into the provided fields.
3. The system calculates the estimated GPA based on the input and displays the result to the
    student.

4. Student reviews the estimated GPA and can adjust the expected grades to see how different outcomes may affect their GPA.

![image](https://github.com/Bj1z2l3/Advisement_Tool/assets/104038452/a36c97b2-f274-4753-a0ea-fb088d251aa8)


11 – Student wants to view the requirements for their major/minor.

Primary Actor: Student

Requirement: supported browser, student logged in to a valid account.

Goal: Student can view the course requirements of any specified program at their university by
searching for the program using filters.

Basic flow:

1. Student Navigates to the “Programs Offered” section on their Dashboard.
2. Student selects certain filters, such as type of program (i.e., Bachelor’s), department, and
    whether they are looking for major, minor, etc.
3. The student clicks “Search.”
4. The system gets the degree program requirements for the universities website.
5. The system displays the requirements to the user.

![image](https://github.com/Bj1z2l3/Advisement_Tool/assets/104038452/67cf0692-862a-4755-a615-4e252a6919f8)


12 – Student wants to message their advisor.

Primary Actor: Student

Requirement: supported browser, student logged in to a valid account.

Goal: Student can choose to send a message to their advisor with a subject and body and send directly
to the advisor's notifications within the app.

Basic Flow:


1. Student clicks the inbox icon on their dashboard.
2. Student clicks the plus button.
3. System displays an empty message box.
4. Student fills out the subject and body of the message.
5. Student clicks “Send”
    a. If either the subject or body is empty the system will ask if the student is sure they want
       to send the message.
6. System sends the message to the student’s advisor’s inbox.
7. System will also send an email notification to the advisor via email.

![image](https://github.com/Bj1z2l3/Advisement_Tool/assets/104038452/2195466b-69ea-4ce3-bda1-a68889fd2d13)


13 – Student wants to edit their dashboard.

Primary Actor: Student

Requirements: supported browser, student logged in to a valid account.

Goal: Student wants to be able to customize their dashboard by reorganizing widgets to their
preference.

Basic Flow:

1. Student clicks the edit button on their Dashboard.
2. The system puts the student’s dashboard in edit mode.
3. The student can drag and change the size of widgets, as well as delete certain widgets until they
    are satisfied with the layout.
4. Student clicks “Done.”
5. System saves the dashboard layout as the student’s default view.

![image](https://github.com/Bj1z2l3/Advisement_Tool/assets/104038452/75e00884-6c21-4448-8a27-b9ad0b331c4b)



## Advisor Use Cases
1 - Advisor wants to login and view the dashboard.

Primary Actor: Advisor

Requirements: Supported Browser

Goal: Verify username and password, then view advisor dashboard

Basic Flow:

1. Advisor clicks the login button on the website.
2. They are asked for their username and password.
3. Enter in username and password then click the login button.
4. Information entered is checked in the database to make sure it is correct information.
5. Advisor is sent to their dashboard if the information is correct.
Alternative flow 1: Incorrect login information is given
1. Advisor clicks the login button on the website.
2. They are asked for their username and password.
3. Enter in username and password then click the login button.
4. Information entered is checked in the database to make sure it is correct information.
5. Information is incorrect so it gives an error message to the user indicated that
information entered doesn’t match the database.
6. Prompts the user to enter in new information to attempt to login again.
7. Loops until the user enters correct information or fails a certain number of times.
8. If a user fails a certain number of times then they will be locked from logging in for a set
amount of time.

2 - Advisor wants to view a student's information that they advise.

Primary Actor: Advisor

Requirements: Supported Browser

Goal: View student’s information.

Basic Flow:

1. Advisor clicks a text field named “Student ID” on their dashboard.
2. They type in the student ID of the student they want to view in the text field.
3. They click the “View” button on their dashboard.
4. The website will check the database to make sure the student exists.
5. This will display the student’s information to the advisor.
Alternative Flow 1:
1. The typed in ID is incorrect.
2. It will throw an error message for the advisor to see and prompt them to try again.
3. This will loop until a correct value is entered.
Alternative flow 2:


1. User clicks the dropdown list that is under “Name”.
2. This should display names from the database of students in this department.
3. If a user clicks one of these names they should be redirected to the page of the student.

3 - Advisor wants to write a note about the student.

Primary Actor: Advisor

Requirements: Supported Browser

Goal: Write a note about a student.

Basic Flow:

1. After pulling up a student in the view window click the “Notes” button.
2. Once the “Notes” button is clicked it should redirect to a page that has a text field you
    can add information to.
3. Once information is added click the “Save” button.
4. Website will refresh and display a “Saved” notification to the user.
5. Note should now be viewable in the “Notes” tab.

4 - Advisor wants to see the website from the student's view.

Primary Actor: Advisor

Requirements: Supported Browser

Goal: View dashboard from student view as an advisor.

Basic Flow:

1. View a students page as you normally would.
2. On the Advisor dashboard click the dropdown list that says “Advisor View”.
3. On the dropdown list click “Student View”
4. This should swap the layout of the website to match what a student would view.

5 - Advisor wants to log out.

Primary Actor: Advisor

Requirements: Supported Browser

Goal: Logging out of the website.

1. User clicks the “Logout” button.
2. This should sign the user out of the website and redirect to the home page.


6 - Advisor wants to view the course history of the student.

Primary Actor: Advisor

Requirements: Supported Browser

Goal: View the course history of the student.

Basic Flow:

1. View a student’s page as you normally would.
2. Click the “Course History” button.
3. This should display a list of classes the student has taken to the user.

7 - View list of courses needed for a student to graduate.

Primary Actor: Advisor

Requirements: Supported Browser

Goal: View courses needed to graduate for a student.

Basic Flow:

1. Go to a student’s page like normal from the dashboard.
2. Click the “Degree Progress” button.
3. This should display courses that students needs to graduate alongside their course history and the courses they are taking currently.


