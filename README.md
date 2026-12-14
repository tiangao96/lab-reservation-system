# LabSeatReservation

**Seat allocation and space-charge accounting for shared university laboratories.**

LabSeatReservation is a web application that runs the day-to-day operation of shared laboratories:
who sits at which workstation, in which month, and how much floor area that allocation consumes.
It replaces spreadsheet tracking with a single floor-plan view and turns occupancy history into
monthly space-charge totals per mentor group.

> The repository and the system share the name **LabSeatReservation**.

---

## What it does

- **Floor-plan seat model.** Laboratories are modelled on a 2D canvas with seat, door and window
  primitives, so the plan the administrator draws *is* the inventory the system allocates.
- **Month-granular allocation.** A request covers `startMonth`…`endMonth` and one or more seats;
  a seat is allocated to a mentor group for whole calendar months, not for hourly slots.
- **Five-state seat machine.** `IDLE → PRE_RESERVED → OCCUPIED`, plus `MAINTENANCE` and `DISABLED`;
  transitions are guarded in `WorkstationStatus.canManageTo`.
- **Occupancy history.** Every occupancy is recorded as an interval (`workstation_occupancy_history`),
  so a seat can change hands many times and each interval is billed exactly once.
- **Space-charge accounting.** A seat-month is priced at `lab.area / lab.capacity`, the equal share
  of the laboratory, and totals are reported in workstation-months and area-months per mentor group.
- **The seat-month invariant.** A `(workstation, month)` pair may belong to at most one group.
  It is enforced in the database by a primary-key guard maintained by triggers
  (`sql/seat_month_guard.sql`); the application-level check alone does **not** serialise competing
  approvals — see [Concurrency](#concurrency-and-the-seat-month-guard).
- **RBAC and auditing.** Roles, menus and 42 API-level permissions, plus an append-only audit log of
  every operation (actor, IP, URI, result, duration).
- **Student self-service.** An unauthenticated page (`frontend/apply.html`) where a student picks a
  free seat on the floor plan; the seat is released automatically at the end of the requested period.

## Repository layout

```
frontend/            built frontend (Vue 3 + Vben Admin 5.7.0 static assets, served by nginx)
  index.html         SPA entry; three runtime patches are injected into <head> in a fixed order
  _compat.js         compatibility shim
  _i18n_patch.js     runtime Chinese/English switch (DOM dictionary + MutationObserver)
  _mentor_patch.js   mentor-query page patch (/lab/mentor route + seat highlighting)
  mentor.html        standalone mentor-query page (vanilla HTML/JS/CSS, embedded in an iframe)
  apply.html         standalone student self-service page
  js/ css/ png/      build output (including the patched floor-plan and usage chunks)

backend/lab_src/
  decompiled/        complete server sources (com.lab.*) matching the deployed build
  patched/           patch sources kept for reference (student application, mentor fields, layout save)
  server_clean/      cleaned, readable versions of the core classes
  server_src/        supplementary server sources
  application.yml

sql/
  schema.sql           DDL exported from the live database (17 tables; MySQL 8 / MariaDB 10.5 compatible)
  data.sql             seed data (RBAC roles, menus, accounts; run after schema.sql)
  seat_month_guard.sql optional database guard for the seat-month invariant (primary key + triggers)
  mentor_menu.sql      registers the mentor-query menu, idempotently

deploy/
  lab-deploy.sh        backend control script (start / stop / restart / status / logs)
  setup_backend.sh     server bootstrap (Redis, config/app.env, RSA key pair, start)
  app.env.example      backend configuration template
  lab-dev.sh           compile script for the developer tool (/dev-tool)
  patch_index.py       idempotently fixes the _mentor_patch.js tag and its version in index.html
  lab-reservation.conf nginx site (listens on 8082, SPA fallback, API reverse proxy)

docs/
  USER_GUIDE.md        operator and administrator manual (English), with screenshots
  images/              the 21 screenshots referenced by the guide
```

## Requirements

| Component | Version used in production |
|---|---|
| JDK | 17 |
| Spring Boot | 3.5.0 |
| Database | MySQL 8.x or MariaDB 10.5+ (`utf8mb4`) |
| Redis | any recent release (session whitelist, optional) |
| nginx | serves the static frontend on port 8082 |
| Browser | current Chrome / Edge (no plug-in required) |

## Quick start

### 1. Database

```bash
mysql -u<user> -p -e "CREATE DATABASE lab_reservation CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
mysql -u<user> -p lab_reservation < sql/schema.sql
mysql -u<user> -p lab_reservation < sql/data.sql
mysql -u<user> -p lab_reservation < sql/mentor_menu.sql
# optional, recommended: make the seat-month invariant impossible to violate
mysql -u<user> -p lab_reservation < sql/seat_month_guard.sql
```

### 2. Backend

```bash
cp deploy/app.env.example deploy/config/app.env   # set DB_HOST / DB_USER / DB_PASS / JWT_SECRET / SERVER_PORT
chmod +x deploy/lab-deploy.sh
./deploy/lab-deploy.sh start                      # or restart / status / logs
```

`lab-deploy.sh` looks for `app.env` and `rsa.env` in the `config/` directory next to itself.
Spring Boot reads the environment variable `SERVER_PORT` (the script derives its health-check and
log ports from the same value, so there is nothing else to configure); `PORT` is only used by the
script itself.

### 3. Frontend

```bash
scp -r frontend/* <host>:/usr/share/nginx/lab-reservation/
cp deploy/lab-reservation.conf /etc/nginx/conf.d/lab-reservation.conf && nginx -s reload
```

### 4. Runtime patches

A few features are not compiled into the frontend bundle. Instead, scripts are injected into the
`<head>` of the SPA entry and take effect in the browser. **The order matters** and must be kept
when `index.html` is edited:

```html
<script src="/_compat.js?_v=20260911d"></script>
<script src="/_i18n_patch.js?_v=20260911d"></script>
<script src="/_mentor_patch.js?v=20260913c"></script>
<script src="/_app-config-5.7.0-7362080d.js"></script>
```

Each patch carries a `?v=` query string for cache busting; bump it when the patch changes, otherwise
the browser or an iframe keeps serving the previous copy. `deploy/patch_index.py` performs both steps
(insert the tag, correct the version) idempotently and needs only `python3` on the server.

## Concurrency and the seat-month guard

Allocation correctness depends on one invariant: **a seat-month belongs to at most one mentor group**.
The application checks for conflicts twice, when a request is created and again when it is approved.
That is not sufficient. Two approvals of the same `(workstation, month)` running concurrently can both
pass the check and both commit, because the check reads a state that the other transaction has not yet
written. In a controlled experiment on the released build without the guard, **14 of 20** pairs of
concurrent approvals of the same workstation-month both succeeded (70 %), and the auto-approve path,
used when an administrator files a request on a student's behalf, leaked in **4 of 5** trials (80 %).

`sql/seat_month_guard.sql` closes the window in the only place where uniqueness can actually be
checked — the database. It creates `seat_month_lock(workstation_id, month)` as a primary key and
maintains it with triggers on `workstation_rental_request_item` and `workstation_occupancy_history`,
so a second allocation of the same seat-month fails at commit time with a duplicate-key error. With
the guard, both experiments report **0 of 20** and **0 of 8** violations.

The guard is optional because it adds a table and four triggers to the schema, which some deployments
will not want. The article reports both configurations; the comparison is reproducible with the
evaluation archive described below.

## User guide

`docs/USER_GUIDE.md` is the administrator and operator manual (English, with screenshots):
sign-in, dashboard, laboratory and seat management, the two application forms, the occupancy grid,
usage statistics, manual records, the mentor query page, the student self-service page, system
administration, and a FAQ. A PDF rendering is in `docs/USER_GUIDE.pdf`.

The interface itself is Chinese at run time; `frontend/_i18n_patch.js` translates the DOM to English
on the fly, so the screenshots in the guide show the Chinese labels with the English manual text.

## Evaluation

The conformance cases, race harness, latency and scale probes, and the raw result files are shipped as
a separate archive so that the code repository stays clean; see the *Code availability* and
*Data availability* statements of the article. `REPRODUCING.md` in that archive walks through each
table and figure of the article, names the script that regenerates it and the JSON file it produces.

## Known limitations

- **No Maven project in this repository.** The server side is compiled and packaged with `javac`
  by `deploy/lab-dev.sh`, which is how the deployed build was produced. There is therefore no
  `mvn package` step, and no `Dockerfile` is claimed here.
- **Frontend build output only.** The Vue sources of the upstream admin template are not vendored;
  the patched chunks in `frontend/js` are what ships.
- **Chinese-first UI.** English is provided at run time by the translation patch, not by a second
  build of the interface.

## Version history

- **2026-09-13** — mentor-query page (`frontend/mentor.html`, `_mentor_patch.js`, `sql/mentor_menu.sql`),
  embedded in the application through an iframe; clicking a laboratory card jumps to that laboratory's
  seat view and highlights the mentor's seats; `deploy/patch_index.py` keeps the injection in sync.
- **2026-09-12** — sources and frontend synchronised with the live instance (month-union usage
  statistics, room-area basis, laboratory selector in the seat view, completed language switch);
  added `sql/`, `deploy/app.env.example`.
- **2026-08-31** — initial archive (dashboard statistics fix, student application, drawer improvements).

## License and citation

Released under the MIT License; see `LICENSE`. If you use this software, please cite the article —
`CITATION.cff` contains the machine-readable entry and the preferred citation.
