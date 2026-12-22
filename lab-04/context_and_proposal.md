# Lab 4: System Context, Scope, and Project Launch

## Context Diagram
Embedded SVG: `_assets/context.svg` (8 external entities, 14 labelled directional flows aligned with STK-01 through STK-08).

## Scope
- **In scope (6):** Seat booking and cancellation; fee status display; trip start and end reporting; bus location and delay notices; gate passenger list; route, allotment, and demand reports.
- **Out of scope (4):** Route planning and optimisation; vehicle maintenance management; driver payroll; building a payment gateway.
- **Assumptions (3):** Buses report location; accounts can supply a daily fee file; most students can use a basic phone or kiosk.
- **Constraints (2):** Mobile data is intermittent and power cuts occur; hosting is limited to one server within the IT budget.

## One-Page Semester Project Proposal
- **System and why:** Campus Study Room and Lab Booking Portal; students currently waste time searching for open study spaces and coordinating schedules manually.
- **Three actor types:** Students, lab/room coordinators, and IT administrators.
- **Two reachable stakeholders:** Student representative (agreed to interview) and department lab coordinator (external/operational contact, agreed to interview).
- **Expected conflicts:** Open student access versus strict lab equipment/maintenance windows; peak exam-week priority versus fair booking limits.
- **Scope:** In scope: room/seat availability, booking, cancellation, occupancy logs, and conflict alerts. Out of scope: automated hardware door locks, billing/invoicing, and third-party calendar sync.

## Verification Notes
- Context diagram rendered to `lab-04\_assets\context.svg` with single system boundary and directional data flows.
- Scope includes 6 in-scope, 4 out-of-scope, 3 assumptions, and 2 constraints.
