# Rollcall walkthrough

Screens show fictional records at 1440 and 390 CSS pixels. Switch roles in the same browser profile to follow a single record.

| Step | Laptop | Phone |
| --- | --- | --- |
| Choose a class and date | [Desktop](screens/agenda-1440.png) | [Mobile](screens/agenda-390.png) |
| Mark an absence and save the register | [Desktop](screens/register-1440.png) | [Mobile](screens/register-390.png) |
| Find students below the threshold | [Desktop](screens/students-1440.png) | [Mobile](screens/students-390.png) |
| Review a subject breakdown | [Desktop](screens/record-1440.png) | [Mobile](screens/record-390.png) |
| Review alerts and outstanding contact checks | [Desktop](screens/notices-1440.png) | [Mobile](screens/notices-390.png) |
| Acknowledge a guardian notice | [Desktop](screens/guardian-1440.png) | [Mobile](screens/guardian-390.png) |
| Inspect attendance as a student | [Desktop](screens/student-1440.png) | [Mobile](screens/student-390.png) |
| Check the change history | [Desktop](screens/log-1440.png) | [Mobile](screens/log-390.png) |

## Problems found and fixed

| Workflow | What went wrong | What to check |
| --- | --- | --- |
| Rollcall register | Escape could discard unsaved attendance. | Change one mark, press Escape and choose **Keep editing**. The mark remains selected. The same protection applies to follow-up notes. |
| Guardian inbox | Recent notices could appear below older ones. Faculty saw a technical ID in the activity log. | Open the newest pending notice, acknowledge it, then switch to faculty and open **Activity**. The student, section and report are visible. |
| Student attendance | A percentage alone left students to work out how to reach the attendance target. | Open **Attendance** after marking Aarav absent. With 47 of 71 classes attended, attending the next 25 would bring him to 72 of 96, or 75%. This assumes enough classes remain. Choose a subject to filter the history. |

See the [build and test instructions](../README.md#production-build-and-local-checks).
