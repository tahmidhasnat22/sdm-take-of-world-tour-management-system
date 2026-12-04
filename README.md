# Take of World: Tour Management System (Systems Development Methods)

A systems development methods project that plans, analyses, designs and prototypes a web-based **Tour Management System (TMS)** for a fictional Malaysian travel company, using Agile principles, six information systems methodologies, UML and data flow modelling, a 25-screen clickable prototype, testing methods and a phased deployment plan.

> **Project type:** Group assignment (team of six, Group 74), module **CT046-3-2-SDM Systems Development Methods**, Asia Pacific University of Technology & Innovation (APU), Malaysia, BSc (Hons) Computer Science (Cyber Security). I was the **group leader** and **Member 1 (Project Manager and Planning Lead, Scrum)**.
> **Scenario note:** "Take of World" is a case study set by the assignment. The budget (RM 100,000), timeline and screen data (names, prices, bookings) are scenario or sample values, not a real client.

![Scrum cycle](scrum-cycle.png)

---

## 1. My contribution

| Area | What I did |
|---|---|
| **Project planning (lead)** | Introduction and stakeholders, problem statements, suggested system, scope and objectives, and the **Level 0 Context Diagram** |
| **Agile principles and methodology** | Two Agile principles applied to the project, plus the **Scrum** framework |
| **System design** | **Use Case Diagram** of the functional requirements, linked to Scrum user stories |
| **Group leadership** | Coordinated the six members, the workload split and the overall report |

The rest of the report (Gantt chart, Kanban, RAD, Waterfall, V-Model and Spiral write-ups, analysis, activity, class, sequence, ERD and state diagrams, prototype, testing and deployment) was done by the other five members. It is summarised below so this page describes the whole project.

---

## 2. The case: Take of World

Take of World is a Kuala Lumpur travel and tour company offering personalised tours to individual and corporate customers. After five years of growth its spreadsheets, phone calls, emails and Word invoices no longer cope. A team of six consultants is asked to design a **Tour Management System** within **RM 100,000** and **5 months**.

**Stakeholders:** business owner, tour manager and administrators, travel consultants and tour guides, customer service officers, finance staff, customers (individual and corporate) and vendors (transport, hotels, catering, activities).

### Problems found

| Problem | Effect |
|---|---|
| Manual bookings by phone and email | Overbookings, missed reservations, slow confirmations |
| Customer data scattered in inboxes and spreadsheets | No single view of customer history |
| Vendor onboarding and assignment by phone | Delays and coordination failures on tour days |
| Invoices typed in Word, payments tracked in Excel | Errors, missed payment deadlines, lost revenue |
| Tasks passed on through chat apps | Missed preparations, complaints |
| No customer self-service | More load on customer service officers |
| No business reporting | Decisions made without data |

### Proposed system

A role-based web platform for customers, travel consultants, tour guides, administrators, the tour manager, finance staff and vendors, with five modules: **Customer Portal**, **Booking Management** (provisional invoice and a 24-hour payment countdown), **Vendor Management**, **Staff Task Management** and **Billing and Finance** (Stripe, vendor fee deduction, monthly vendor payments), plus an **Admin Dashboard and Reporting** module.

**Scope:** web platform for all roles. **Out of scope:** third-party booking platforms, native mobile app and multi-currency (MYR only).
**Objectives:** cut operational errors by at least 80%, give customers self-service, structure vendor approval, automate billing, link staff tasks to confirmed bookings, give management live dashboards, and deliver within 5 months and RM 100,000.

---

# My part in detail

## 3. Level 0 Context Diagram

The whole TMS is shown as one process, with five external entities: **Customer, Staff, Vendor, Management and Payment Gateway**, and the data that crosses the system boundary (for example booking requests and payment details in, booking confirmation, invoice and itinerary out; task assignments out and task status in; vendor registration in and approval status and monthly payment out).

![Context diagram](context-diagram.jpg)

## 4. Use Case Diagram (functional requirements)

Use case modelling describes what the system does from the user's point of view. The diagram has five actors (Customer, Vendor, Administrator, Tour Manager and Travel Consultant) and the main use cases:

| Actor | Use cases |
|---|---|
| Customer | Register / login, browse tour packages, make booking (includes make payment, extended by apply add-ons / special requests), view booking and itinerary, submit review and rating |
| Vendor | Register as vendor, update service availability |
| Administrator | Manage bookings, assign resources (staff / vendor), approve or reject vendor, manage staff schedule |
| Tour Manager | Generate business reports, process vendor monthly payments, view business dashboard |

![Use case diagram](use-case-diagram.jpg)

**Why it fits Scrum:** each use case becomes one or more user stories in the Product Backlog (for example, "As a customer, I want to make a booking so that I can plan my trip"), which the Product Owner prioritises for sprint planning.

## 5. Agile principles and Scrum

| Principle | How it is applied |
|---|---|
| **Deliver working software frequently** | A tested increment at the end of every 2-week sprint, shown to the business owner and tour manager in a Sprint Review; feedback goes straight into the next sprint backlog |
| **Welcome changing requirements** | A prioritised Product Backlog and change requests in Jira, re-estimated in story points at every Sprint Planning; nothing is rejected automatically |

**Scrum roles and events:** Product Owner (business owner), Scrum Master (Member 1) and development team (Members 2 to 6); artefacts are the Product Backlog, Sprint Backlog and Sprint Increment; events are sprint planning, a 15-minute daily stand-up, sprint review and retrospective. It suits a 5-month, RM 100,000 project because progress is checked often and changes are cheap to absorb.

---

# The whole project

## 6. Schedule

Twenty weeks: planning and requirements (weeks 1 to 2), analysis (3 to 4), design (5 to 6), four 2-week sprints (7 to 14), testing and QA (11 to 18), phased deployment (15 to 20) and documentation throughout.

![Gantt chart](gantt-chart.png)

| Sprint | Weeks | Delivers |
|---|---|---|
| 1 | 7 to 8 | Customer registration, login, tour package browsing |
| 2 | 9 to 10 | Booking workflow, provisional invoice, payment |
| 3 | 11 to 12 | Vendor registration and approval, staff task assignment |
| 4 | 13 to 14 | Admin dashboard, reporting, UI refinement |

## 7. Six methodologies, one per member

| Member | Methodology | Where it is applied in the project |
|---|---|---|
| 1 | **Scrum** | Overall delivery in 2-week sprints with reviews and retrospectives |
| 2 | **Kanban** | Trello board with a work-in-progress limit of 3 per developer, used for admin workflow tasks |
| 3 | **RAD** | User-centred prototype: workshops, Figma wireframes, quick builds and immediate user testing |
| 4 | **Waterfall** | Signed-off upfront specification for the billing rules (invoice, vendor fees, SST) |
| 5 | **V-Model** | Every billing requirement paired with an acceptance, integration or unit test |
| 6 | **Spiral** | Three risk-driven spirals to protect the RM 100,000 budget |

## 8. System analysis

- **Data flow analysis (DFA):** Level 0 context diagram, Level 1 with five processes (customer management, tour booking, vendor management, billing and payment, reporting) and Level 2 for tour booking.
- **Object-oriented analysis (OOA):** objects such as Customer, TourPackage, Booking, Invoice, Vendor, Staff and Review, with UML class, use case and sequence diagrams.

## 9. Design models

| Diagram | Author | Purpose |
|---|---|---|
| Use case | Member 1 (me) | Functional requirements and user stories |
| Activity (swim lanes: customer, system, staff) | Member 2 | Tour booking workflow and bottlenecks |
| Class (7 classes with multiplicities) | Member 3 | Object structure for ORM scaffolding |
| Sequence (7 lifelines, 18 messages) | Member 4 | Booking confirmation and payment interaction |
| ERD (8 entities and a booking-vendor junction table) | Member 5 | Relational database blueprint |
| State machine | Member 6 | Booking lifecycle |

The booking lifecycle: a booking is **Submitted**, then **Awaiting Payment**; payment within 24 hours confirms it, otherwise it is cancelled automatically. A confirmed booking moves to In Progress, Completed and Closed, with branches for amendment requests and company cancellations that lead to a refund.

![Booking lifecycle](booking-lifecycle.png)

## 10. Technology stack

| Layer | Choice |
|---|---|
| Prototype | HTML5, CSS3, vanilla JavaScript (single file, no backend) |
| Production frontend | React.js 18 |
| Backend | Node.js with Express.js REST API, JWT role-based authentication |
| Database | MySQL 8.0 with Sequelize ORM |
| Payments | Stripe API (cards and FPX) |
| Design and process | Figma, Jira, Git and GitHub, Postman, Jest |
| Cloud | AWS: EC2, RDS, S3 with CloudFront (about RM 400 to 600 a month at launch) |

## 11. Throw-away prototype: 25 screens

The prototype covers a Customer Portal (15 screens: home, login, registration, dashboard, packages, package detail, a 3-step booking, invoice, payment, confirmation, my bookings, itinerary and review) and an Admin and Staff Portal (10 screens: admin login, dashboard, manage bookings, vendors, vendor application review, staff tasks, tour packages, reports, vendor monthly payments and staff schedule). A selection:

| | |
|---|---|
| ![Home](screen-home.jpg) | ![Browse packages](screen-browse-packages.jpg) |
| ![Provisional invoice](screen-provisional-invoice.jpg) | ![Payment](screen-payment.jpg) |
| ![Admin dashboard](screen-admin-dashboard.jpg) | ![Vendor application review](screen-vendor-review.jpg) |
| ![Reports](screen-reports.jpg) | ![Staff schedule](screen-staff-schedule.jpg) |

All names, prices and bookings on the screens are made-up sample data.

## 12. Testing and deployment

| | Unit testing | User acceptance testing |
|---|---|---|
| Who | Group members test each other's code | Business owner, tour manager, travel consultant, customer, vendor |
| When | During sprints 1 to 4 | Weeks 17 to 18 |
| Tools | Jest, run on every commit with GitHub Actions | Step-by-step scripts, defects logged in Jira with severity |
| Example | `calculateInvoice()` with 12 scenarios including an invalid package | A customer completes registration, booking, payment, itinerary and review |

**Changeover:** parallel and phased changeover were compared. **Phased** was chosen: five phases (customer portal, booking and payment, vendor portal, staff tasks, then dashboard and reporting) over weeks 15 to 20, each with a short parallel check and targeted staff training.

## 13. Skills practised

`Agile and Scrum` · `Project planning and scheduling (Gantt)` · `UML modelling (use case, activity, class, sequence, state)` · `Data flow diagrams` · `ERD and database design` · `Prototyping (HTML/CSS/JavaScript)` · `Testing strategy (unit and UAT)` · `Deployment and changeover planning` · `Technology selection` · `Team leadership and technical writing`

## 14. References

Anderson (2010) *Kanban*; Beck et al. (2001) *Manifesto for Agile Software Development*; Boehm (1988) *A Spiral Model of Software Development and Enhancement*; Booch (1994) *Object-Oriented Analysis and Design*; Chen (1976) *The Entity-Relationship Model*; Forsberg and Mooz (1991) *The Relationship of System Engineering to the Project Cycle*; Harel (1987) *Statecharts*; Martin (1991) *Rapid Application Development*; Myers, Sandler and Badgett (2011) *The Art of Software Testing*; Pressman (2014) *Software Engineering: A Practitioner's Approach*; Royce (1970) *Managing the Development of Large Software Systems*; Rumbaugh, Jacobson and Booch (2004) *The Unified Modeling Language Reference Manual*; Schwaber and Sutherland (2020) *The Scrum Guide*; Yourdon (1989) *Modern Structured Analysis*.

---

*Educational group project from a university module. The company, client and figures are a scenario created for the assignment.*
