# Klasora School System: Interface Description

**Scope:** `school-system/` (the School Management app), described from the project source plus the supplied *Bright Academy* dashboard screenshot.
**Method:** every statement below comes from `school-system/index.html`, `app.js`, `style.css` and `firebase-auth.js`, or from the screenshot. Where the files cannot answer a question, the text says **"Not determinable"** instead of guessing.
**Status:** description only. No code was edited and no features were removed.

> The ZIP holds **two separate apps**. This document covers the **School System** (`school-system/index.html`), because it is the only one that has Quick Launch, School Summary and school-details strip. The **Super Admin** app (`superadmin.html/.css/.js`) is summarised in section 8 only.

---

## 0. Reading guide: how the interface is decided at runtime

The visible interface is not fixed. Four things change it:

1. **Role** (`ROLES` in `app.js`): `admin`, `teacher`, `accountant`, `librarian`, `parent`. Each role sees a different sidebar and a different dashboard.
2. **Feature switches**: the Super Admin can turn modules off per school (`FEATURE_PAGES` / `PAGE_OFF`). A switched-off module disappears from the sidebar.
3. **Hard-coded hiding**: `canView()` returns `false` for `classteachers` and `backup` for **every** role. Those two sidebar items exist in the HTML but are never shown (see section 7).
4. **Empty-school reset**: a `clearSampleData()` routine empties the built-in demo rows of every module except `settings` and `reports`. A new school therefore sees empty tables and zero counts.

Everything below describes the **administrator** view unless a role is named.

---

## 1. Overall layout, visual style, typography, spacing, responsiveness

### 1.1 Structure (from `index.html` and `style.css`)

| Region | Behaviour in source |
|---|---|
| Splash screen | `#klasoraSplash`: Klasora emblem, "KLASORA", "INTELLIGENT SCHOOL MANAGEMENT", "A WILLBROD LABS PRODUCT". Shown for about 3 seconds, then fades out. |
| Login screen | `#loginScreen`: a single centred card (section 2.1). |
| App shell | `#appShell`: fixed **left sidebar** (252 px wide, 220 px at ≤1100 px) plus a **main column** (`.main`) holding a sticky **top bar**, a scrolling **page-content** area and a **footer**. |
| Footer | "© 2026 Klasora. A Willbrod Labs product." on the left, "School Management System" on the right. |
| Overlays | `.overlay` (dims the page behind the mobile drawer), 20 `.modal-backdrop` dialogs, one `.toast`. |

### 1.2 Visual style defined in `style.css`

- **Palette is navy and blue**: `--navy #173b70`, `--blue #2867c7`, `--ink #18263d`, `--muted #8290a4`, `--line #e9edf3`, `--bg #f5f7fb`, `--green #19a879`. White cards, 1 px light-blue borders, pill badges.
- **Per-module accent colours** (`THEME`, `G`) tint the three small stat tiles on each table page (blue, teal, purple, pink, amber, indigo and others), each with an emoji icon from `MS_ICONS`.
- **Typography**: `DM Sans` for body text (13 px base) and `Manrope` for headings and numbers, both loaded from Google Fonts with an Arial fallback. Page titles are 23 px weight 800. Sidebar section labels are 9 px bold uppercase with letter-spacing.
- **Icons**: the sidebar and dashboard use plain Unicode glyphs (▦ ♙ ☰ ☎ ♧ ▤ ☑ ✓ ✎ ▣ ↗ ▥ ⌑ ▧ ✉ ◷ ⛁ ⚿ ⚙), not an icon font or SVG set. The Messages button is the only inline SVG.
- **Spacing**: page padding 24–32 px, card gap 15 px, panel radius about 11–12 px (details in 1.3).

### 1.3 Responsive behaviour (media queries in `style.css`)

| Width | What changes |
|---|---|
| ≤ 1100 px | Sidebar narrows to 220 px; page padding 22 px; KPI gap 10 px. |
| ≤ 800 px | Sidebar becomes a **slide-out drawer** (hidden by default, opened by the ☰ `menuToggle`, closed by × or by tapping the overlay). Top bar shrinks to 58–62 px. Search collapses to an icon (35 px). |
| ≤ 640 px | Detail, profile, student, support, results and date-picker dialogs become **bottom sheets** (rounded top corners, full width). |
| ≤ 560 px | The **Messages** icon button is hidden (`.icon-button{display:none}`). |
| ≤ 430 px | Welcome name and avatar are hidden; search box is hidden; KPI cards use 9 px gaps and 22 px numbers; form grids become one column; the page heading stacks vertically. |
| Windows (Electron) | `html.klasora-win` makes dialogs full-screen sheets with wider form grids. |
| Print | `@media print` styles exist (used for report-card printing). |

> **Not determinable from source:** the compact "muted gray-green surfaces, thin borders, burgundy accents" look of the screenshot. See section 7.

---

## 2. Header, top bar, school branding, search, messages, profile

### 2.1 Login screen (before the app opens)

- Card header: school logo (initials, or "K"), school name (default "Klasora School System"), "Powered by Klasora", and the small Klasora mark.
- "Welcome back" heading and a role-specific sub-line.
- **Role tabs**: Admin · Teacher · Accountant · Librarian · Parent. The last choice is remembered in the browser.
- Form fields: **School code**, **Email**, **Password** (with Show/Hide toggle). Buttons: **Sign In**, **Continue with GitHub**, link **Forgot password?** (sends a reset email after validating the email field).
- Two extra links, hidden by default and shown by role logic: **"New parent? Create your account"** and **"New class teacher? Activate your account"**.
  - *Create parent account* form: School code, registered full name (username), child's UPI number (initial password).
  - *Activate class teacher account* form: username, password given by the school, class selector, button "Open my class".
- Footer text: "Secure sign-in by Klasora. Your school administrator issues your account."
- A first-login **change-password dialog** opens for accounts created with a temporary password.

### 2.2 Top bar (`.topbar`, sticky, 68–72 px)

Left to right:

1. **☰ menu toggle** (mobile only).
2. **Breadcrumb**: small school logo (initials or uploaded image), **school name**, `/`, **current page name**.
3. **Search box**: placeholder "Search anything...", with a "⌘ K" key hint.
4. **Messages button**: speech-bubble SVG with a small unread-count badge. Opens the *Messages* dialog (see 6.4).
5. **User block**: "WELCOME" caption, the user's name in capitals, a circular avatar (initials or uploaded photo) and a ⌄ chevron. Clicking opens a dropdown with the name, a role pill, `@username`, **My Profile** and **Sign out**.

**Search behaviour (verified in code):** pressing **Enter** in the global search only jumps to the first accessible section whose *title contains the typed text*. It does **not** search students, staff or other records. If nothing matches it shows the toast "No matching section found." The "⌘ K" hint has **no keyboard handler**: no code listens for Ctrl/Cmd+K.

### 2.3 School branding

- Logo, name, type, motto, address, location, county, telephone, website and phone numbers come from **Settings → School Profile**. They appear in the sidebar header, the top-bar breadcrumb, the login card and the dashboard details strip.
- Default sidebar sub-label is the school type (code default "School"; HTML default "Primary School").

### 2.4 My Profile dialog

Avatar with **Upload Photo** / **Remove**; fields **Full Name, Job Title, Phone, Email**; buttons **Link GitHub account**, **Change password** (shown for some accounts), **Cancel**, **Save Profile**.

---

## 3. Sidebar: sections and every menu item, in order

The sidebar header shows the school logo, school name and school type, plus an × button (visible only on mobile). Items below are in **HTML order**. "Visible for admin" reflects `canView()`.

| # | Section label | Menu item (page id) | Glyph | Visible for admin? |
|---|---|---|---|---|
| 1 | MAIN MENU | Dashboard (`dashboard`) | ▦ | Yes |
| 2 | SCHOOL MANAGEMENT | Students (`students`) + live count badge | ♙ | Yes |
| 3 | | All Students (`allstudents`) | ☰ | Yes (admin only) |
| 4 | | Parents (`parents`) | ☎ | Yes |
| 5 | | Teachers & Staff (`teachers`) | ♧ | Yes |
| 6 | | **Add Class Teacher** (`classteachers`) | ＋ | **No: hidden for every role** |
| 7 | | Teachers & Subjects (`classes`) | ▤ | Yes |
| 8 | | Class Register (`register`) | ☑ | Yes (read-only for admin) |
| 9 | | Attendance (`attendance`) | ✓ | Yes |
| 10 | | Subjects (`subjects`) | ✎ | Yes |
| 11 | | Select Subjects (`selsubjects`) | ✎ | No (Grade 9 class teachers only) |
| 12 | | Examinations (`exams`) | ▣ | Yes |
| 13 | FINANCE | Fees & Payments (`fees`) | ▤ | Yes |
| 14 | | Expenses (`expenses`) | ↗ | Yes |
| 15 | SCHOOL SERVICES | Library (`library`) | ▥ | Yes |
| 16 | | Transport (`transport`) | ⌑ | Yes |
| 17 | | Inventory (`inventory`) | ▧ | Yes |
| 18 | | Communication (`communication`) | ✉ | Yes |
| 19 | ADMINISTRATION | Timetable (`timetable`) | ◷ | Yes |
| 20 | | Reports & Analytics (`reports`) | ▤ | Yes |
| 21 | | **Backup & Restore** (`backup`) | ⛁ | **No: hidden for every role** |
| 22 | | Users & Roles (`users`) | ⚿ | Yes |
| 23 | | Settings (`settings`) | ⚙ | Yes |

**Section labels hide themselves** when none of their items are visible.

**Sidebar footer (bottom):**
- **Help card**: "?" icon, "Need help?", "Chat or call our support team.", button **Get Support**. For parents the text becomes "Need the school? / Call or message the school office."
- **User mini-card**: avatar, name, job title, ✎ edit-profile dot.
- **Sign out** button and "Powered by Klasora".

**Role menus (from `ROLES.pages`):**

| Role | Menu items shown |
|---|---|
| Admin | Everything marked "Yes" above |
| Teacher | Dashboard, Students, Teachers & Subjects, Class Register, Subjects, Attendance, Examinations, Library, Communication, Timetable, and Select Subjects for a Grade 9 class |
| Accountant | Dashboard, Students, Fees & Payments, Expenses, Reports & Analytics, Communication, Parents, and Settings (fee structure) |
| Librarian | Dashboard, Library |
| Parent | Dashboard, Attendance, Examinations, Fees & Payments, Communication |

> The code also pushes `'backup'` into the accountant's page list, but `canView()` still blocks it.

**Support dialog ("Need Support?")**: two rows, **WhatsApp** (+254 718 169 936, "Chat ›") and **Call us** (+254 140 899 384, "Call ›"). For parents the sheet shows the *school's* own numbers instead (the "School contacts" dialog, section 6.3).

---

## 4. Dashboard (administrator)

### 4.1 Heading block
- **Title:** "<School name> Dashboard" (screenshot: **BRIGHT ACADEMY DASHBOARD**).
- **Date line** (eyebrow, uppercase): today's date from the device clock, e.g. **SATURDAY, 05 DECEMBER 2026**.
- **Description:** "Here's what's happening at your school today."
- **Heading actions:** **⇩ Export Report** (downloads an Excel workbook of all data). On inner pages a **‹ Back to Dashboard** button appears beside it.

### 4.2 School details strip (`#schoolDashboardInfo`)
A row of labelled cells built from the School Profile: **Address, Location, County, Telephone, Website, Motto**. Empty fields are skipped. The Website is a clickable link (http/https only, shown without the protocol, opens in a new tab). The whole strip is hidden if no field has a value.
Screenshot values: ADDRESS 4556-80100 · LOCATION JOMVU · COUNTY MOMBASA · TELEPHONE 0765433578 · WEBSITE www.brightscoolacademy.com/ (no Motto set).

### 4.3 KPI cards (`.stats-grid`, four columns, two on small screens)
Each card is **clickable** and opens a detail dialog (title, big value, sections, "Close" and an "Open …" button).

| Card | Value source | Footer text rule | Detail dialog opens |
|---|---|---|---|
| **Total Students** (♙) | live student count | "Registered students" if count > 0, else "No students yet" | Student Details, then Open Students |
| **Teaching Staff** (♧) | teaching-staff count | "Teaching staff on record" or "No staff yet" | Staff Details, then Open Staff |
| **Today's Attendance** (✓) | marked-today rate, else "—" | "marked today" or "from registers" | Attendance Details |
| **Fee Collection** (KSh) | total paid | "of fees collected" | Fee Collection Details |

The HTML also contains a decorative text **sparkline** in each card (e.g. `▁▂▃▂▄▅▆▇`). These are static characters, not data.

### 4.4 Quick Launch panel
Heading "**Quick Launch**", sub-line "Jump to core school operations", link **Manage school →** (goes to Settings). **Eight tiles**, each icon + title + sub-line + ›:

| Tile | Sub-line | Goes to |
|---|---|---|
| Students | Enrolments & records | Students |
| Attendance | Daily registers | Attendance |
| Fees | Payments & balances | Fees & Payments |
| Examinations | Results & assessments | Examinations |
| Staff | Teachers & support | Teachers & Staff |
| Library | Books & borrowing | Library |
| Reports | School analytics | Reports & Analytics |
| Messages | School communication | Communication |

### 4.5 School Summary panel
Heading "**School Summary**", sub-line "Today's operational snapshot", link **Full report →** (Reports). Table columns **AREA · TOTAL · STATUS · ACTION**, four rows, each with a **View** button:

| Area | Total | Status pill |
|---|---|---|
| Students | count | "Registered" (green) or "No records" |
| Teaching staff | count | "Active" or "No records" |
| Attendance | rate % or "—" | "Marked" or "Not marked" |
| Fee collection | amount paid | "<n>% collected" (green at ≥ 80 %, orange below, grey at 0) |

### 4.6 Dashboards for other roles
Teacher ("My Dashboard"), Accountant ("Finance Dashboard"), Librarian ("Librarian Dashboard") and Parent ("Parent Portal") get a different layout: four stat cards, then **Quick Access** (buttons for each permitted section) and **Your Access** (signed-in name, can view, can add/edit, export yes/no). Parents also get child cards and fee cards, and accountants get the fee-structure editor. Class teachers can see a **promotion banner** at term end.

---

## 5. Every other screen reachable from the sidebar

Two layout families exist:

- **Generic table page** (`#genericPage`): used by Students, Parents, Teachers & Staff, Teachers & Subjects, Attendance, Fees, Expenses, Transport, Inventory, Communication, Reports, Users & Roles, and Examinations for admin and accountant. Layout from top to bottom: toolbar (search "Search records..." · optional **🧾 Payments** · primary add button) → three coloured **mini-stat tiles** (clickable "Details ›" when a detail sheet exists) → a panel with title "<Module> Records", description, **⇩ Export** → table → footer "Showing x–y of n records" with ‹ 1 2 3 › pager (5 rows per page, 10 on Fees). Empty tables read "No records found."
- **Custom pages** with their own markup: All Students, Class Register, Subjects, Timetable, Library, Examinations (teacher and parent), Settings, plus the two unreachable pages (Add Class Teacher and Backup & Restore).

### 5.1 Students
- Title "Student Management". Tiles: Total Students · New Admissions · Active Students (live).
- Columns: **STUDENT · UPI NO. · CLASS · GENDER · STATUS · PARENT / GUARDIAN · PHONE · PORTAL**. A name opens the learner profile; PORTAL shows Linked / Not registered pills (admins also get a **Details** button on linked rows).
- Primary button **＋ Add New** opens **Register New Student**: LEARNER (Full Name*, Gender*, Class*, Date of Birth via rolling date picker, UPI No.*) and PARENT / GUARDIAN (Full Name*, Relationship Mother/Father/Guardian, Phone Number*). A live hint says when the parent is already on file and the learner will be linked as a sibling. Buttons: **Cancel**, **Register Student**. Records are saved to Firestore `schools/{id}/students`.

### 5.2 All Students (admin only)
Banner "ALL STUDENTS" with totals (students · classes · active). A class search box (datalist of classes) with **🔍 Search** and **Show all**. One section per class: class name, "Class teacher: …", student count, and a table **# · STUDENT · UPI NO. · GENDER · DATE OF BIRTH · PARENT / GUARDIAN · PHONE · PORTAL · STATUS**. Empty classes show "No students in this class yet."

### 5.3 Parents
"Parents & Guardians". Tiles: Guardians · Portal Linked · Not Registered. Columns **PARENT / GUARDIAN · PHONE · CHILDREN · CLASSES · PORTAL**. **＋ Add New** opens **Add new parent**: choose a parent from learner records, optional full name, Email*, Temporary password* (8+ characters), **＋ Create Parent**. If every parent already has an account the dialog says so and offers **Close**.

### 5.4 Teachers & Staff
Tiles: Total Staff · Teaching Staff · Support Staff. Columns **STAFF MEMBER · EMPLOYEE / ID NO. · TYPE · ROLE / WORK · AGE · PHONE · JOINED · STATUS**; rows open a staff detail sheet. **＋ Add New** first asks "Who are you adding?" (**Teaching staff** or **Support staff**), then a form with Name, Subjects taught* (ticks from the Subjects list) or Work* (Cook, Cleaner, Security, Driver, Groundskeeper, Secretary, Librarian, Nurse, or other), Age*, Telephone*, Date joined*. Buttons **Back** / **Save**.

### 5.5 Teachers & Subjects
"Teachers & Subjects". Tiles: Classes · Teachers · Class Teachers. Columns **CLASS / STREAM · CLASS TEACHER · LEARNERS · TEACHERS · STATUS**. Row opens a class detail sheet. The add button is relabelled **＋ Add Teacher** and opens **Add teacher** (Class*, Teacher name*, Subjects taught* by tick boxes, Other subject, with the note that the class teacher is always number 1). Buttons **Cancel** / **Save teacher**.

### 5.6 Class Register (admin: view only; teacher: edit)
A month banner with ‹ › month buttons (e.g. "DECEMBER 2026", class, learner count, class teacher). Chips: "✅ n present today", "❌ n absent today", "⏳ n not marked". Buttons: class selector (admin), **Today**, and for teachers **✅ All present today**, **Weekends: On/Off**, and **⬇ Excel**. Admin sees the note "👁 View only…". The grid has learner rows and one cell per day of the month (tap = ✅, again = ❌, third = clear; weekends and future days locked), plus P / A / % totals and PRESENT / ABSENT rows at the bottom.

### 5.7 Attendance
"Attendance Management". Tiles: Present Today · Absent Today · Classes Marked. Columns **DATE · CLASS · PRESENT · ABSENT · ATTENDANCE**, filled automatically from class registers. A non-zero ABSENT number is a button that opens that class's absentee list. The add button is **hidden** (`canAdd('attendance')` is false). Empty text: "No register has been marked yet. This page fills in by itself once class teachers mark their registers."

### 5.8 Subjects
Banner "SUBJECTS <GRADE>". Grade chips PP1 … Gr 12. An input "Add a subject, e.g. Music" with **+ Add**. List of subjects, each with **Remove**. Senior grades are grouped under headings (learners choose their own subjects). **Restore default subjects** button and an explanatory note.

### 5.9 Select Subjects (Grade 9 class teachers only)
Table **LEARNER · UPI NO. · CLASS · PARENT · PARENT LINKED · STATUS** (Selected / Not yet); tapping a learner opens the Grade 10 subject picker. **Not shown to admin.**

### 5.10 Examinations
- **Admin and accountant:** the generic table page titled "Examinations & Assessments", with columns **ASSESSMENT · CLASS · TERM · SUBJECT · STATUS**. No live data feeds it, so it stays empty. Its **＋ Add New** opens a placeholder form (see 6.3).
- **Teacher:** a custom page with term and exam-type selectors, a learner list ("tap a name to enter results"), a **🎓 Promote learners** action, and the **result-entry dialog** (learning-area scores such as "78 or 23/50", report-card comments: Teacher's comment, Areas of strength, Needs improvement, **Suggest comments**, **Save**, **Save and next**, **Change subjects**).
- **Parent:** "Results & Report Cards" with a Year selector, Term selector, results and report cards, and **Print / Save PDF**.

### 5.11 Fees & Payments
"Fees & Payments". Tiles: Billed <year> · Collected · Outstanding. Wide table (10 rows per page): **STUDENT · UPI NO. · CLASS · INVOICE NO. · TERM 1/2/3 FEES · TERM 1/2/3 PAID · AMOUNT · PAID · BALANCE · PARENT PHONE · PORTAL**. Balance is green at "KSh 0", red otherwise. The admin sees the table but **no add button** (only the accountant records payments). Accountant buttons: **＋ Record Payment** and **🧾 Payments**. The *Record payment* dialog has Learner (type name or UPI), Term, Amount (KSh), Method (M-Pesa / Cash / Bank), Reference (optional), **Cancel** / **Save payment**. *Recent payments* lists entries with a reverse option. Parents instead see **💳 Report a payment**.

### 5.12 Expenses
"Expenses & Accounting". Columns **DATE · DESCRIPTION · CATEGORY · AMOUNT · STATUS**. **＋ Add New** opens **Add expense**: Date* (not in future), Description*, Category* (with "Other category" box), Amount (KSh)*, Status (Approved/Pending), **Cancel** / **Save**.

### 5.13 Library
Banner "LIBRARY <n> BOOKS" with "x available · y borrowed · z overdue". Tabs: **Books · Issue & Return · Members** (non-librarian, non-admin roles see Books only).
- *Books*: add form (Book title, Author, Type, Copies, **Add Book**), search box, table **TITLE · AUTHOR · TYPE · COPIES · AVAILABLE · LOST / DAMAGED** with **Lost/Damaged** and **Remove**.
- *Issue & Return*: choose book, choose member, due date (default +14 days), **Issue Book**; table **BOOK · BORROWED BY · ISSUED · DUE · STATUS** with **Return** and **Lost**; overdue loans are flagged.
- *Members*: Full name, Admission no., Class, Learner/Teacher, **Add Member**; table **NAME · ADM NO. · CLASS · TYPE · BOOKS OUT** with **Remove**.

### 5.14 Transport
"Transport Management". Tiles: Vehicles · Active Routes · Learners Assigned. Columns **VEHICLE · REGISTRATION · ROUTE · DRIVER · STATUS**. Always empty. **＋ Add New** opens only the placeholder form (6.3). **No working transport form exists in the source.**

### 5.15 Inventory
"Inventory & Assets". Tiles: Asset Items · Low Stock · Pending Requests. Columns **ITEM · ASSET CODE · CATEGORY · QUANTITY · CONDITION**. **＋ Add New** opens a chooser ("Add inventory or asset: Choose the type you are adding"), then a form: Category*, Item name*, Quantity*, Stock level (In stock / Low stock), Condition (Good / Fair / Poor), Code (automatic), **Back** / **Save**.

### 5.16 Communication
"Communication & Calendar". Tabs **Announcements · Inbox · Sent** and a **✉ New message** button. Announcements table: **TITLE · AUDIENCE · DATE · CREATED BY · STATUS**; a row opens a detail sheet (message, audience, date, creator, "who sees it"). The add button reads **＋ Add Announcement** and opens a form: Title*, Audience* (Parents / Teachers / Whole School), Date (automatic), Created by*, Message*, **Cancel** / **Done**. Inbox has **↻ Refresh**. Sent lists messages with a retry link. **New message**: To* (parent / guardian), Subject*, Message*, **Cancel** / **Send**.

### 5.17 Timetable
Banner "TIMETABLE TERM n · year" with the class name. Admin sees class chips and **Regenerate this class** / **Regenerate all classes**. The grid has Monday–Friday rows and ten columns: Lessons 1–8 with 08:00–14:50 times, plus merged BREAK (10:00–10:30) and LUNCH (12:30–13:30) columns. Admin cells are drop-downs of the class's subjects plus "Games & Clubs", "Assembly" and "Free"; teachers see the same grid read-only. Cells are coloured by subject.

### 5.18 Reports & Analytics
Generic table **REPORT · CATEGORY · LAST GENERATED · FORMAT · ACTION**. Eleven fixed rows: Student Enrolment, Fee Collection, Attendance Summary, Staff Directory, Examination Results, Expense Summary, Transport Usage, Library Circulation, Inventory Valuation, Fee Defaulters, Term Performance Trend. The "Available Reports" tile equals the row count (11) once at least one student exists, otherwise 0. "LAST GENERATED" is overwritten with **"Not generated yet"** and "ACTION" shows a **View** pill. Tiles: Available Reports · Generated This Month · Scheduled (always 0).
**Not determinable:** what **View** actually opens. No click handler for report rows was found; the pill is rendered by the shared cell renderer only.

### 5.19 Users & Roles
"Users & Roles". Tiles: User Accounts · Parent Accounts · Signed In Now. Columns **USER · USERNAME · ROLE · PHONE · LINKED LEARNERS · STATUS**. **＋ Add New** opens only the placeholder form (6.3), because accounts are created in Settings.

### 5.20 Settings (administrator)
Two visible panels (a third, Fee Structure, is hidden for admin):
1. **School Profile**: Upload Logo / Remove; School Name, School Type, Motto (optional), Address, Location, County, Telephone, School Website; **School phone numbers** (rows plus **＋ Add another number**, shown to parents under Get Support); **Streams per class** (count selector, stream-name inputs, live preview); **Reset** and **Save Changes**.
2. **Staff & Parent Accounts**: Account type (Accountant / Teacher / Librarian), Class taught (teachers only), Full name, Email, Temporary password (8+ chars), **＋ Create Account**; below it "Accounts in this school" with status (Active / Temporary password / Deactivated) and **Activate / Deactivate** buttons.
**Accountant Settings** show only the **Fee Structure · <year>** editor: one card per class PP1–Grade 12 with Term 1/2/3 inputs, "Year: KSh …", **Use Term 1 amount for all terms**, **Reset** and **Save Fee Structure**.

### 5.21 Pages that exist in code but cannot be opened from the menu
- **Add Class Teacher** (`classteachers`): banner "CLASS TEACHERS n active · n replaced"; form Teacher username, Password (with **Generate**), Class (classes that already have a teacher are disabled); list with **⇄ Replace** and **Reset password**; "REPLACED TEACHERS" list.
- **Backup & Restore** (`backup`): cards **Back up everything** (Download Backup, Copy as text), **Restore from backup** (file or pasted text, "Check pasted text"), **Excel import and export** (Import, Export to Excel, Blank template), **Reset imported data**, and **Full School Data Reset** with a separate reset password, a school-code confirmation and **Erase all school data**.

---

## 6. Shared elements

### 6.1 Buttons
`.btn-primary` (filled), `.btn-light` (outlined), `.text-link` ("Manage school →"), `.table-action` (View), `.name-link` (clickable names), `.reg-btn` / `.bk-btn` / `.lib-btn` / `.ct-btn` (page-specific small buttons), `.pw-toggle` (Show/Hide, Generate), `.modal-close` (×), `.page-btn` (pager).

### 6.2 Tables
Thin-bordered, 12–13 px type, bold first column, colour-coded **pills**: green (Active, Approved, Available, Good, Published, Completed, Present, Selected), orange (Pending, In Progress, Scheduled, Fair, Low Stock, Draft, On Leave, Service, Issued, Not yet), red (Overdue, Rejected, Absent, Poor, Out of Stock, Suspended), blue (View, Edit), grey otherwise. Search filters rows in place; Export downloads `.xlsx`.

### 6.3 Dialogs
Bottom-sheet or centred modals with a header (title + sub-line + ×), body and a right-aligned action row. List: Register New Student, Need Support, School contacts, Date-of-birth wheel picker, Promotion, Grade-10 picker, Fee payment, Parent details, Password, Results entry, Subject picker, Report card, My Profile, Detail sheet, Messages, and the generic **Add Record** form (four text boxes: Name / Title, Reference Number, Class / Category, Additional Details).
**The generic Add Record form never saves.** Its submit handler only shows the toast **"Saving is not available for this section yet."** It is still reachable for Examinations (admin), Transport, Reports and Users & Roles.

### 6.4 Notifications and messages
- **Toast** (`#toast`): dark pill near the bottom, auto-hides after about 2.6 seconds.
- **Messages dialog** (bell button): "You are all caught up" or "n new · n in total", with action buttons for promotion, results, payment review or Grade 9 summary.
- **Session rules:** 15-minute idle time-out; account status is re-checked every 15 seconds; the code defines a limit of 5 failed sign-ins and a 30-second lock, but whether it still applies to Firebase sign-in was not verified.

### 6.5 Search
Global search (section 2.2), per-table "Search records...", All Students class search, Library search, Add-Payment learner search.

### 6.6 Navigation
Sidebar buttons, Quick Launch tiles, `data-go` buttons ("View", "Full report →", "Manage school →"), the **‹ Back to Dashboard** button, the breadcrumb (display only), and the mobile drawer.

---

## 7. Differences between the screenshot and the project files, and other inconsistencies

### A. Screenshot versus source

1. **The look in the screenshot is not defined anywhere in the ZIP.** `style.css` is entirely navy/blue, white-surfaced and has no burgundy, maroon or gray-green values. The screenshot shows a light gray page, a muted gray-green sidebar, burgundy/mauve titles and an Arial-style face. The HTML links `style.css?v=23`, and the screenshot most likely came from a newer stylesheet that is not in this archive. **Not determinable:** which file produced it.
2. **The dashboard layout classes have no CSS at all.** `school-dashboard-info`, `school-detail`, `kpi-launch-layout`, `launchpad-panel`, `launchpad-grid`, `launch-tile`, `launch-icon`, `dashboard-summary-panel` and `dashboard-summary-table` appear in the HTML or JS but **not once** in `style.css`. The screenshot's details strip, tile grid and summary table therefore cannot be reproduced from the repository.
3. **Sparklines:** every KPI card in the HTML contains a text sparkline, and `style.css` has sparkline rules; the screenshot shows **none**.
4. **Top bar contrast (visible in the screenshot):** the breadcrumb text, the search placeholder and the "⌘ K" badge are white on a pale gray bar and are close to invisible. `style.css` contains a rule `.icon-button{color:#fff}`, which suggests a dark-bar variant. The bar and its text colours are out of step in the screenshot.
5. **"4" students but "No students yet":** the Total Students card shows **4** and the sidebar badge shows **4**, yet the footer says "No students yet". In code the number is written by `showPage()` and the footer text by `refreshDashLive()`. Students load from Firestore after sign-in, so the footer is probably not refreshed once the count arrives. This is an inference from the code, not something observed running.
6. **Quick Launch panel has a large empty area** under the two rows of tiles, and School Summary sits below, cut off at the bottom of the screenshot. Because `kpi-launch-layout` has no CSS, the intended arrangement (side by side or stacked) **cannot be determined**.
7. **Matches:** title, date line, description, Export Report, details strip contents, four KPI labels, eight Quick Launch tiles and their sub-lines, the School Summary heading and link, the sidebar order and labels, the "Students 4" badge and the absence of Add Class Teacher / Backup & Restore / Select Subjects all agree with the source. The sidebar's bottom (help card, user card, Sign out) is below the fold, so it is **not visible** in the screenshot.

### B. Inconsistencies inside the project

1. **Two sidebar items are permanently hidden:** Add Class Teacher and Backup & Restore (`canView` returns false). Both have complete pages, and Backup is still pushed into the accountant's page list. Account creation moved to Settings, which duplicates the Add Class Teacher form.
2. **Placeholder "Add New" buttons that cannot save:** Examinations (admin), Transport, Reports and Users & Roles open a generic form that ends with "Saving is not available for this section yet."
3. **Transport and Reports have no working data.** Reports' View buttons have no handler; Transport has no form at all.
4. **Global search is title-only** and the "⌘ K" hint has no shortcut.
5. **Stale demo values on non-admin dashboards:** `DASH_STATS` hard-codes "Grade 4 North · Room 08", 35 learners, "KSh 1.24M", "428 invoices", "KSh 5,000" and "93%" for teacher, accountant and parent, even though the app claims every school starts empty.
6. **Hard-coded names and dates in the HTML shell:** "James Mwangi / JM", "THURSDAY, 19 NOVEMBER 2026", "GA" and "Primary School" are replaced at runtime, but they show if the script fails.
7. **Wrong role count:** Users & Roles originally says "Roles 4"; the app has five roles. (The live version replaces the tile with "Parent Accounts".)
8. **Old branding left in code:** storage keys `edutrack_*`, an "EduTrack 360" comment, and Excel exports named `EduTrack_<name>_<date>.xlsx`.
9. **Wording mismatch:** Settings says "open **Parents & Guardians**", while the sidebar item is **Parents**. The Messages icon disappears at ≤ 560 px, so small phones have no top-bar route to messages.
10. **Mixed storage, as the README files admit:** students, results, fees, attendance, announcements and users are in Firestore, while other data still lives in browser storage. The Full School Data Reset text says it clears "this browser" only.
11. **Duplicate and stale files:** `index.html` (root) differs from `school-system/index.html` only in cache-buster numbers (`style.css?v=22` against `v=23`, `app.js?v=fb18` against `fb19`). `school-system/superadmin.html` is an older, different file from the root `superadmin.html`. Nested `school-system/school-desktop/school-desktop/` and a root `firestore.rules` plus `school-system/firestore.rules` also duplicate files. The desktop wrapper's live URL (`…/klasora-main/`) differs from the Capacitor URL (`…/klasora/`).

---

## 8. Super Admin app (separate; summary only)

`superadmin.html` (root) is a different interface: charcoal sidebar with **Dashboard, My Profile, Schools, Subscriptions, Payments, Reports, Backup Data, Settings**, a greeting header ("Good Morning, Superadmin"), a Registered Schools list, an Add School form, subscription management, and a profile page. It was **not** compared line by line with the screenshot, which shows the School System. Its README describes it as the app that registers schools, creates the administrator login and sets feature switches.

---

## 9. Items that cannot be determined from the supplied files

- The stylesheet that produced the screenshot's burgundy/gray-green appearance.
- The intended arrangement of Quick Launch and School Summary.
- What **View** does on Reports rows.
- The exact rendering of the sidebar footer in the screenshot (cut off).
- Runtime behaviour with live Firebase data (the source was read, not executed).
