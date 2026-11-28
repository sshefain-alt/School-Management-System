# DevLoop SMS — School Management System

A bilingual (Bangla + English), mobile-first school management platform for small and rural private schools in Bangladesh. It replaces paper attendance registers, hand-calculated GPAs and fee ledgers with one secure system, and ships with the Software Engineering project package (feasibility, budget, ROI, roadmap and charter) in the **Project Docs** module.

**Pricing:** BDT 12 per student / month • **Goal:** SDG 4 — Quality Education for All.

---

## 1. Authentication & role-based access (RBAC)

There is no shared dashboard. Each person signs in with their own Gmail account, and the app automatically opens **their** dashboard. The active role comes from the authenticated account — the old demo role switcher has been removed.

| Role | Gmail (login ID) | Password | Landing view |
|---|---|---|---|
| Head Teacher / Principal | `shamsul.huda.sms@gmail.com` | `Principal@2026` | Executive dashboard |
| Teacher | `rehana.parveen.sms@gmail.com` | `Teacher@2026` | Teacher dashboard |
| Office Staff (**Admin**) | `afroza.begum.sms@gmail.com` | `Staff@2026` | Admin dashboard |
| Student | `tanvir.ahmed.sms@gmail.com` | `Student@2026` | Student portal |
| Parent | `rafiqul.islam.sms@gmail.com` | `Parent@2026` | Parent portal |

The sign-in screen lists all five demo accounts; clicking one fills the credentials. Passwords are **not** stored in plain text in the user directory — they are SHA-256 hashes verified through the Web Crypto API. The session stores only the user ID in `localStorage`.

### New account sign-up → email verification → admin approval

1. On the sign-in screen, click **Create an account**.
2. Enter your English name, optional Bangla name, **Gmail address**, desired role and a password (8+ characters). The account is created with status `unverified` and stays inactive.
3. A 6-digit verification code is generated and "sent" to that Gmail. In this prototype the message appears in the **Demo inbox** on the verification screen; production sends real mail via SMTP.
4. Enter the code to verify the Gmail. On success the account becomes an **account-opening request** (`pendingApproval`) and a notification is added to the admin email log.
5. The **Office Staff / Admin** signs in, opens **Admin Control Center → Review Requests**, optionally adjusts the requested role, name and linked student IDs, then clicks **Approve** or **Decline** (with a reason). Only after approval does the new user's status become `active` and can they sign in.
6. From **Manage Users** the admin can edit any user's name, role, status, linked students and password, activate/deactivate accounts, and delete registered accounts (built-in demo accounts can only be deactivated).

### Office Staff = full administrator

The Office Staff account is the system **Admin** (`role: 'admin'`). It has the same full access as the Head Teacher plus the **Admin Control Center**: user approvals, user management, the complete email outbox, demo-data reset and quick links to every module. No feature is withheld from the admin.

### Module permissions

| Module | Head Teacher | Teacher | Office Staff (Admin) | Student | Parent |
|---|:---:|:---:|:---:|:---:|:---:|
| Own role dashboard | ✅ | ✅ | ✅ | ✅ | ✅ |
| Attendance & SMS | ✅ | ✅ | ✅ | ✅ (read) | ✅ (read) |
| Exams, GPA & merit list | ✅ | ✅ | ✅ | ✅ (own) | ✅ (child) |
| Fees, bKash & accounts | ✅ | — | ✅ | ✅ (own) | ✅ (child) |
| Student registry & admission | ✅ | ✅ | ✅ | — | — |
| Class routine | ✅ | ✅ | ✅ | ✅ | ✅ |
| Project portfolio / SE docs | ✅ | ✅ | ✅ | ✅ | ✅ |
| Admin Control Center | ✅ | — | ✅ | — | — |

Students and parents are additionally scoped to their own record: a student can only open their own marks, fees and attendance, and a parent can only open their linked child's records. Denied modules render an explicit *Access Restricted* screen.

> **Prototype note:** this frontend demo verifies credentials locally so it can be evaluated without a server; the "email" is an on-screen outbox. A production deployment must move credential verification, session management, email delivery and data authorization to the planned **Node.js API + MySQL** backend (bcrypt/argon2 password hashing, HTTP-only cookies, SMTP, one-time verification tokens with expiry, per-school tenant isolation, rate limiting and daily backups). Never rely on client-side checks alone.

---

## 2. Modules

1. **Student & admission** — registration, profiles, class/section assignment, merit-based yearly promotion.
2. **Daily attendance & SMS** — whole-class marking in about a minute; absent students' guardians get a same-day bulk SMS (Teletalk/BTCL gateway simulation).
3. **Exams & results** — NCTB Bangladesh GPA grading, subject grades, merit lists and printable mark sheets.
4. **Fees & accounts** — tuition, exam fees, dues, bKash/bank logging, instant printable receipts and due-reminder SMS.
5. **Teacher, routine & parent portal** — timetable builder, teacher assignment and a lightweight 2G/3G-friendly parent/student view.
6. **Head Teacher dashboard** — live attendance percentages, result trends and collection-vs-dues analytics.
7. **Project portfolio** — feasibility, budget, ROI, competitor matrix, roadmap and charter.
8. **Accessibility** — Bangla/English toggle, mobile bottom navigation and a low-bandwidth "2G/3G" mode.

Out of scope for v1.0: online classes, library/transport modules and fingerprint hardware.

---

## 3. Run locally

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # production bundle in dist/
npm run preview  # serve the built bundle
npm run lint     # oxlint (requires the native binding to be permitted)
```

Open the app, pick a demo account on the sign-in screen, and sign in. Use **Log Out** (navbar or sidebar) to switch users. Head Teacher only: the reset button in the navbar restores the original demo data; it never signs the user out.

---

## 4. Technology & delivery plan

**Frontend:** React 19 + Vite 8, Tailwind CSS 4, lucide-react.
**Planned backend:** Node.js REST API, MySQL, cloud hosting with domain + SSL.
**Delivery:** 8 months to go-live — planning/design (M1–2), three development sprints (M3–5), testing (M6), two-school pilot + Bangla training (M7–8), then maintenance.

Initial budget BDT 9,35,000 • 3-year net profit BDT 30.42 lakh • ROI 225% • payback ~20 months.

### Team DevLoop

| Member | Responsibility |
|---|---|
| Md. Minhajul Islam Rifat | Project Manager |
| Rafiul Islam Ridoy | Backend Developer |
| A.B.M Nurul Huda | Frontend / UI-UX |
| Md. Ashikur Rahman Risad | Database Designer |
| Most. Nusrat Jahan Lisa | Documentation |
| Sadatun Nabi | QA / Testing |
