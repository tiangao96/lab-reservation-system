# LabWorkstation — Operator and Administrator Guide

**Shared-laboratory seat allocation and space-charge accounting**

Version 1.0 · 26 October 2026 · administrator's perspective

This guide walks through the system in the order *sign in → dashboard → laboratory management →
student entry point → system administration*, using screenshots from the running instance. All
screenshots were taken from the live deployment and show real operational data.

Two conventions apply throughout. The interface itself ships in Chinese and is translated to English
at run time by `frontend/_i18n_patch.js`, so **the labels in the screenshots are Chinese**; this text
names each control in English and, where it helps, quotes the Chinese label. Second, the dashboard
counts *seats* (155 in the deployment described by the article), whereas the database holds 182
workstation records — the other 27 are 5 doors and 22 windows that belong to the floor-plan model and
are never allocated. Both numbers are correct; see [Data conventions](#9-data-conventions).

---

## 0. First run

| Item | Value |
|---|---|
| Application address | `http://<host>:8082` |
| Demonstration account | `demo` / `Demo@2026` |
| Role of the demonstration account | System administrator (42 permissions, all menus) |
| Student self-service page | `http://<host>:8082/apply.html` (no sign-in required) |
| Backend port | `8090` (`SERVER_PORT`), reverse-proxied by nginx |

To bring up your own instance, follow the *Quick start* section of the repository `README.md`:
load `sql/schema.sql`, `sql/data.sql`, `sql/mentor_menu.sql` and optionally
`sql/seat_month_guard.sql`, fill in `deploy/config/app.env`, start the backend with
`deploy/lab-deploy.sh start`, and copy `frontend/` to the nginx static directory.

---

## 1. System overview

LabWorkstation manages online reservation, occupancy registration and area/usage accounting for
workstations in shared university laboratories. The floor plan is the entry point: the four questions
*who*, *which workstation*, *which months* and *how much floor area* are answered on one canvas, and
the system aggregates workstation counts, occupied area and area per person per mentor group. Those
totals are what laboratory resource accounting and space charges are based on.

The deployment used for the article manages **4 laboratories, 155 seats and 24 mentors**; the four
laboratories S404B, S724B, S819B and S726 all have a floor-plan layout.

### 1.1 Modules

- **Dashboard** — laboratory overview, seat status per laboratory, distribution of seat states, and
  the latest application activity.
- **Laboratory management** — laboratory list; seat management (card list and floor plan); seat
  applications (form and visual grid); usage statistics; manual records; mentor query.
- **System administration** — users, roles, menus, departments, permissions, audit log, mentor groups.
- **Student self-service** — an unauthenticated application page (`apply.html`): a student enters
  name, student number and mentor, then picks a seat on the floor plan.

### 1.2 Environment

- **Client** — any current browser (Chrome or Edge recommended); no plug-in or client install.
- **Network** — campus network, or anything that can reach the host on port 8082.
- **Accounts** — created by an administrator under *System administration → Users*; the role
  (system administrator or ordinary user) decides which menus are visible.

---

## 2. Signing in

1. Open a browser and go to `http://<host>:8082`. The sign-in page appears (Figure 1).
2. Enter the user name and password (`demo` / `Demo@2026`), matching case exactly.
3. Tick *Remember account* only on a private machine; leave it clear on shared computers.
4. Press **Sign in**. On success the dashboard opens.
5. To switch accounts, use the account menu at the top right and sign out first, so that cached state
   from the previous session cannot leak into the next one.

![Figure 1](images/fig01.png)

*Figure 1 — Sign-in page. Account/password, mobile number and QR code sign-in are all available.*

> The sign-in page also offers *Create account* for student self-registration. Forgotten passwords are
> reset by an administrator under *Users*.

---

## 3. Dashboard

1. After signing in the dashboard opens (Figure 2). Overview cards sit at the top, seat status per
   laboratory and the distribution of seat states in the middle, and the latest applications at the
   bottom.
2. The overview cards count: 4 laboratories, 155 seats, 113 occupied, 31 pre-reserved, 11 idle,
   0 under maintenance or disabled.
3. *Seat status by laboratory* shows the occupancy ratio and the breakdown per laboratory, for
   example S726 with 56 of 65 seats occupied plus 6 pre-reserved. The length of the bar is the
   occupancy ratio.
4. *Application activity* lists the most recent requests newest first (mentor group, number of seats,
   first and last month); clicking an entry opens the application list page.
5. **Go to seat applications →** jumps straight to the list. The search box at the top (Ctrl-K)
   searches menus globally.

![Figure 2](images/fig02.png)

*Figure 2 — Dashboard: seat totals, occupancy structure and application activity on one screen.*

---

## 4. Laboratory management

### 4.1 Laboratory list

1. Choose *Laboratory management → Laboratories* in the left menu (Figure 3).
2. The tabs at the top filter by owner: all, Shenzhen University, the College of Mechatronic and
   Control Engineering, and the operations department.
3. Each card shows the laboratory name, code, occupancy ratio and the counts of occupied,
   pre-reserved, idle and in-maintenance seats.
4. Clicking a card opens seat management for that laboratory; **New laboratory** at the top right
   creates one (administrator permission required).

![Figure 3](images/fig03.png)

*Figure 3 — Laboratory list: the seat structure of each laboratory as a card.*

### 4.2 Seat management (card list)

1. Choose *Laboratory management → Seats* (Figure 4).
2. Pick a laboratory in the selector (for example S726) and a status filter (all, occupied, idle, …).
3. **Search** refreshes the list; **Reset** clears the filters.
4. Seats are listed by code. Row actions are **Release** (end the occupancy), **History** (occupancy
   intervals), **Occupy** (register an occupant) and **Set idle** (force the state to idle).
5. **+ New seat** creates a seat; **Open floor plan** switches to the floor-plan view of the same
   laboratory.

![Figure 4](images/fig04.png)

*Figure 4 — Seat management: filter by laboratory; release, register or change state from the row.*

### 4.3 Floor plan and seat details

1. In seat management press **Open floor plan**. The plan opens at
   `/lab/workstations/<laboratory id>` (Figure 5).
2. The plan draws seats as blocks in their real positions. Colours distinguish occupied, pre-reserved,
   idle and in-maintenance, and match the actual state of the laboratory.
3. The top bar switches laboratory, filters by mentor (highlighting the seats of that mentor),
   **Edit** enters layout-editing mode, and **Back to list** returns to the card list.
4. Clicking a seat opens its details (Figure 6): code, state, current occupant, mentor, expected
   release date, remarks.
5. **Edit seat** changes code, state, occupant, mentor and expected release date; the plan refreshes
   immediately.

![Figure 5](images/fig05.png)

*Figure 5 — Floor plan: the real layout of the laboratory, with colour-coded seat states.*

![Figure 6](images/fig06.png)

*Figure 6 — Seat details: code, state, occupant, mentor and expected release date.*

### 4.4 Seat applications

Applications have two tabs, *Records* and *New application*, and a new application can be filed either
as a **form** (precise input) or on the **visual grid** (drag a range on the month axis).

1. **A. Records** (Figure 7). Choose *Laboratory management → Seat applications*; the page opens on
   *Records*.
2. The filters are: status, laboratory, mentor group and *this department only*. **Search** and
   **Reset** apply them.
3. The list shows student information (name, student number, cohort, mentor), the requesting mentor
   group, laboratory, first and last month, number of seats, number of months, area per seat, status,
   approver, application time, rejection reason and the actions.
4. Rows in state *pending approval* can be approved or rejected from the action column; approved rows
   show the approver and the approval time.

![Figure 7](images/fig07.png)

*Figure 7 — Application records, filtered by status, laboratory and mentor group.*

5. **B. Form application** (Figure 8). Press **+ New application** and switch to the *Form* tab.
6. Fill in laboratory, first month, last month, seats, mentor group and reason. The seat selector
   queries the seats that are rentable for the chosen month range: a seat that is occupied now but
   free in the requested months can still be selected.
7. The *Application preview* on the right updates live with the number of seats, months and the area
   total. **Submit** sends the request; **Reset** clears the form.

![Figure 8](images/fig08.png)

*Figure 8 — Form application: seats filtered by month, with a live preview of seats, months and area.*

> When an administrator files a request on a student's behalf, the system approves it automatically
> and pre-reserves the selected seats, so no approval step is needed.

8. **C. Visual grid** (Figure 9). In *New application* switch to *Visual selection*.
9. Choose the laboratory, then page through the 12-month window with **◀ Earlier** and **Later ▶**
   (for example 2026-10 to 2027-09); **Back to current month** resets the window.
10. Press and drag horizontally across the empty cells of a seat row to select the month range, then
    complete the mentor group and submit.
11. Legend: effective occupancy, pending approval (hatched, not selectable), maintenance or disabled
    (grey row, not selectable).

![Figure 9](images/fig09.png)

*Figure 9 — Visual selection: drag a month range on the seat × month grid to see gaps and conflicts at a glance.*

### 4.5 Usage statistics

1. Choose *Laboratory management → Usage statistics* (Figure 10).
2. Filters: laboratory (all, S726, S404B, S724B, S819B), mentor, and year (2020–2026).
3. The table aggregates per mentor group: mentor group, number of seats (click to expand the individual
   seats, for example *18 (S819B)*), occupied area, name, room number, quantity, occupancy period,
   area per person and remarks.
4. Clicking the *Seats* column header drills down to the seat detail; **+ Manual entry**, **Edit** and
   **Delete** add or correct accounting records.

![Figure 10](images/fig10.png)

*Figure 10 — Usage statistics: workstation counts, occupied area and area per person per mentor group.*

### 4.6 Manual records

1. Choose *Laboratory management → Manual records* (Figure 11). This records seat usage that happened
   offline and never went through an online application.
2. The filters and the accounting basis are the same as in usage statistics. **+ Manual entry** takes
   a mentor group, a seat, an occupancy period and remarks.
3. Manually recorded data counts towards usage statistics and the area calculation, and is deducted
   again when deleted.

![Figure 11](images/fig11.png)

*Figure 11 — Manual records: entry point for offline usage, on the same basis as the statistics.*

### 4.7 Mentor query

1. Choose *Laboratory management → Mentor query*. The header shows the totals: 4 laboratories,
   155 seats, 113 occupied, 24 mentors (Figure 12).
2. Type a mentor's name and press **Query** to see the seats held by that mentor and how they are
   distributed over laboratories.
3. *Mentors with the most seats* ranks mentors by seat count (for example 18, 16 and 13 seats);
   clicking a name runs the query for that mentor.
4. **Refresh data** reloads the current occupancy — useful on a wall display or during a demonstration.

![Figure 12](images/fig12.png)

*Figure 12 — Mentor query: seats and laboratory distribution for one mentor, plus a seat-count ranking.*

---

## 5. Student self-service

1. Students open `http://<host>:8082/apply.html`; no account is needed (Figure 13).
2. Step 1 asks for name, student number (the cohort year is derived from it), mentor name and
   laboratory.
3. Choose the month the seat is needed until; the seat is released automatically when that month ends,
   with no manual step.
4. Press **Next: choose a seat**, pick an idle seat on the floor plan and submit. *Check application
   status* at the bottom of the page queries the approval state by student number.

![Figure 13](images/fig13.png)

*Figure 13 — Student self-service: no sign-in, pick a seat, submit, automatic release at the end of the period.*

> For a demonstration, show the administrator view first, then open `apply.html` for the student view,
> then return to the back office to approve — that closes the loop.

---

## 6. System administration

### 6.1 Users

1. Choose *System administration → Users* (Figure 14). The list shows index, user name, full name,
   e-mail, mobile, department, mentor group, role, type, status and creation time.
2. The *keyword* filter searches user name and full name; **Search** and **Reset** control the query.
3. **New user** (Figure 15) takes user name, password and full name, optionally e-mail and mobile, and
   requires department, mentor group, role, student type and status.
4. Row actions: **Edit**, **Reset password**, **Delete**. **Bulk import** and **Bulk delete** are above
   the list.

![Figure 14](images/fig14.png)

*Figure 14 — Users: the whole account population in one table, with search, password reset and bulk import.*

![Figure 15](images/fig15.png)

*Figure 15 — New user: user name, password and full name, plus department, mentor group, role, student type and status.*

> Bulk import is the standard way to create a whole class at the start of a term; its template has the
> same fields as *New user*.

### 6.2 Roles

1. Choose *System administration → Roles* (Figure 16).
2. Roles are listed on the left; the menu and permission tree that the role can access is on the right.
3. Tick the entries and press **Save**; **Select all** and **Clear** set a whole branch at once.
4. After a role changes, the affected users see the new menus at their next sign-in; the service does
   not need to be restarted.

![Figure 16](images/fig16.png)

*Figure 16 — Roles: role on the left, menu and permission tree on the right, applied on save.*

### 6.3 Menus

1. Choose *System administration → Menus* (Figure 17). The menu tree is on the left, the details of the
   selected menu on the right.
2. Details are: type (catalogue or menu), parent, route name, displayed title, route path, component
   path, icon, sort order, and the switches *built in*, *hidden* and *cached page*.
3. Press **Save** to apply, **New** to add a menu; leave the parent empty for a root entry.

![Figure 17](images/fig17.png)

*Figure 17 — Menus: tree plus detail form for route, icon, order and visibility switches.*

### 6.4 Departments

1. Choose *System administration → Departments* (Figure 18). The tree is on the left (Shenzhen
   University → College of Mechatronic and Control Engineering → operations department).
2. **New** creates a department; once a department is selected, **Add member** assigns users to it.
3. The department defines the *this department only* data scope used by the application list and by
   other queries.

![Figure 18](images/fig18.png)

*Figure 18 — Departments: a tree, with new departments and member assignment.*

### 6.5 Permissions

1. Choose *System administration → Permissions* (Figure 19); the deployment defines 42 fine-grained
   permissions.
2. Columns: permission name, permission code (for example `system:user:list`,
   `workstation:manage`), type (API or menu), guarded path (for example `GET /api/users`), method,
   status and sort order.
3. **New permission**, **Edit** and **Delete** maintain the permission points; binding them to roles
   happens under *Roles*.

![Figure 19](images/fig19.png)

*Figure 19 — Permissions: 42 API-level permissions, each mapped to one backend endpoint.*

### 6.6 Audit log

1. Choose *System administration → Audit* (Figure 20). Every operation is recorded with actor, module,
   action, description, method, URI, IP, result, duration and time.
2. Entries are newest first; **Details** shows the full record of that request.
3. The log answers *who changed which seat when*, which is the most direct evidence of traceability
   during a review.

![Figure 20](images/fig20.png)

*Figure 20 — Audit log: every sign-in and change is recorded, including IP, duration and result.*

### 6.7 Mentor groups

1. Choose *System administration → Mentor groups* (Figure 21). The tree of colleges and mentor groups
   is on the left.
2. **New** creates a mentor group; **Add member** assigns students or mentors to it.
3. The mentor group is the grouping key for applications, usage statistics and area accounting: the
   *requesting mentor group* field of an application comes from this tree.

![Figure 21](images/fig21.png)

*Figure 21 — Mentor groups: groups and members per college, the grouping basis for statistics and approval.*

---

## 7. Frequently asked questions

**Q1. Sign-in says the user name or password is wrong.**
Check that the account is `demo` and the password `Demo@2026`, including case and the input method's
full-width/half-width setting. After repeated failures wait a moment, or have an administrator reset
the password under *Users*.

**Q2. The page looks broken or the data does not refresh.**
Force a reload with Ctrl-F5. If that does not help, clear the browser cache and sign in again.

**Q3. A seat is shown as occupied but the person has left.**
Open *Seats*, find the seat and press **Release**; or click the seat on the floor plan and set it to
idle in the details panel.

**Q4. A student cannot see the status of their application.**
Point them at `apply.html` and use *Check application status* with the student number; in the back
office the application list can be filtered by mentor group.

**Q5. What may the demonstration account do?**
`demo` is a system administrator and can reach and change everything, deletion included. In a public
demonstration, restrict yourself to viewing and to illustrative additions, so that real data is not
altered.

**Q6. How do I create the accounts of a whole class?**
*System administration → Users → Bulk import*, using the template with user name, full name, mentor
group and role.

---

## 8. Appendix: accounts and roles

The system defines two roles. The demonstration account belongs to the system administrator role, and
therefore sees every menu.

| Account | Role | Visible scope |
|---|---|---|
| `admin` | System administrator | All menus: dashboard, system administration (7 pages), laboratory management (6 pages); 42 permissions in total |
| `demo` | System administrator | Same as `admin`; intended for demonstrations, can be renamed or disabled under *Users* at any time |
| `user` / student accounts | Ordinary user | Dashboard, laboratory list, seat management (read), seat applications, usage statistics; no system administration menus |

### Screenshot index

| No. | Page | No. | Page |
|---|---|---|---|
| 1 | Sign-in | 12 | Mentor query |
| 2 | Dashboard | 13 | Student self-service |
| 3 | Laboratory list | 14 | Users |
| 4 | Seat management | 15 | New user |
| 5 | Floor plan | 16 | Roles |
| 6 | Seat details | 17 | Menus |
| 7 | Application records | 18 | Departments |
| 8 | Form application | 19 | Permissions |
| 9 | Visual selection | 20 | Audit log |
| 10 | Usage statistics | 21 | Mentor groups |
| 11 | Manual records | | |

---

## 9. Data conventions

Three counting conventions recur in the interface, the article and the database. They are consistent;
they simply count different things.

**Seats versus workstation records.** The dashboard reports 155 seats. The `workstation` table holds
182 rows for the same deployment: 155 of type `SEAT`, 5 of type `DOOR` and 22 of type `WINDOW`. Doors
and windows belong to the floor-plan model, so the plan stays legible, but they are never allocated and
never billed. The article reports both numbers.

**States.** A seat is in exactly one of `IDLE`, `PRE_RESERVED`, `OCCUPIED`, `MAINTENANCE` or
`DISABLED`. `PRE_RESERVED` means the seat is committed to a mentor group but no student has been
assigned yet; `OCCUPIED` means a student holds it. Only `IDLE` seats can be applied for by a student
who does not belong to the group.

**Months and area.** A month is a calendar month, written `YYYY-MM`; ranges are inclusive of the first
and the last month, and any part of a month counts as a whole month. The area of one seat is the equal
share of its laboratory, `lab.area / lab.capacity`, aisles included, and it is snapshotted into the
application when the application is filed so that later changes to the laboratory do not rewrite
history. Totals are therefore expressed as *workstation-months* and *area-months* per mentor group, and
one seat-month can only ever be billed once, because the occupancy history stores disjoint intervals.

**Mentors versus mentor groups.** The dashboard counts 24 mentors, meaning accounts that currently hold
at least one seat. The database holds 30 mentor groups, because a group may be represented by more than
one account. The article reports the 30 groups.
