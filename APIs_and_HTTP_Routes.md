# Application HTTP routes

The project uses Flask routes for faculty pages, forms and file downloads. Its interface uses browser sessions and HTML forms. The repository contains no standalone public JSON API or external prediction service.

| Method and path | Purpose | Response |
|---|---|---|
| GET /login | Open the teacher sign-in form | HTML |
| POST /login | Submit sign-in details | Redirect or form feedback |
| GET /students | View and filter student records | HTML |
| GET /subjects | Browse semester subjects | HTML |
| GET /marks | Select and load a cohort and subject | HTML |
| POST /marks | Validate and save bulk component marks | Redirect on save or error response |
| GET /marks/history | Browse changes and previous scores | HTML |
| GET, POST /attendance | Review or save daily attendance | HTML or redirect |
| GET /performance/<student_id> | Review individual results | HTML |
| GET /overall | Review class analysis | HTML |
| GET /compare | Compare selected students | HTML |
| GET /readiness/<student_id> | Review outlook and improvement suggestions | HTML |
| GET /reports/student/<student_id>.pdf | Download an individual report | PDF |
| GET /reports/class.pdf | Download the class summary | PDF |
| GET /reports/class.csv | Export the class results | CSV |

Cohort filters use academic year, semester, section and assessment period. Protected routes require an approved teacher session. Submitted forms use CSRF tokens. Chart.js renders chart data within faculty pages.
