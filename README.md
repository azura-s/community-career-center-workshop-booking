# Workshop Booking for a Community Career Center

**Business analysis portfolio case study | Azura May Soe**

An interview practice workshop had one seat left. An email request and a phone request arrived close together. Two staff members each saw a seat available and confirmed both applicants before either had secured it. Both applicants arrived expecting the last seat.

This fictional case study proposes a booking process for one venue that supports online and staff-assisted registration, cancellations, waitlists, and facilitator rosters.

## What I analyzed

- Mapped the current and proposed booking workflows and identified where the final seat could be confirmed twice.
- Documented what applicants, registration staff, the on-site coordinator, facilitators, and the project manager need from the process.
- Linked stakeholder needs and process gaps to booking rules, requirements, user stories, and acceptance criteria.

## Proposed booking controls

**Reserve before confirming.** Online and staff-assisted bookings use the same seat inventory. Under **R3**, the system checks capacity and reserves the seat in one operation. **AC1.2** tests concurrent requests for the last seat. Exactly one booking is confirmed, available capacity drops to zero, and the other applicant is invited to join the waitlist under **R5**.

**Assign late-offer ownership.** The on-site coordinator manages offers for vacancies that open two hours or less before the workshop starts. The project manager owns **D3**, including approval of the response window and final offer cutoff. Both timings remain open.

## Pilot measures

| Measure | Proposed target |
| --- | --- |
| Overbooked sessions | Zero during the pilot |
| Weekly staff reconciliation time | Reduce from baseline |
| Eligible cancelled seats refilled | Set after collecting baseline data |

The scenario, stakeholder needs, and root cause are fictional assumptions. The pilot measures describe proposed evaluation criteria. No results were collected.

## Project files

| File | Contents |
| --- | --- |
| [Full case study](01.%20Workshop_Booking_Case_Study.pdf) | Scope, stakeholder analysis, process maps, requirements, acceptance criteria, and pilot measures |
| [Business analysis workbook](02.%20Workshop_Booking_Business_Analysis_Workbook.xlsx) | Stakeholder register, gaps, decisions, requirements, and acceptance criteria |
| [Five-slide summary](03.%20Workshop_Booking_Five_Slide_Summary.pdf) | Summary of the problem, investigation, findings, recommendation, and pilot measures |
| [AS-IS and TO-BE process maps](04.%20Workshop_Booking_Process_Maps_v02.pdf) | Detailed swimlane diagrams for the current and proposed booking workflows |

## About this case study

I developed this portfolio case study using a fictional community career center scenario. I mapped the current and proposed workshop booking workflows and developed the business requirements, acceptance criteria, and pilot success measures.

Please credit Azura May Soe and link to the original project when referencing this work. For permission to reproduce or adapt the materials, please contact me.
