<h1 align="center">🏛️ SocietyHub — Campus Societies Management Desktop App 🎓</h1>

<p align="center">
  <em>A <strong>C# / .NET 8 WinForms</strong> desktop app to manage university <strong>societies, members, events, announcements & feedback</strong> —
  with three role-based dashboards (<strong>Admin · President · Student</strong>) and a <strong>SQL Server</strong> backend. ✨</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white" alt="C#">
  <img src="https://img.shields.io/badge/.NET%208-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET 8">
  <img src="https://img.shields.io/badge/Windows%20Forms-WinForms-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="WinForms">
  <img src="https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="SQL Server">
  <img src="https://img.shields.io/badge/ADO.NET-System.Data.SqlClient-FF6F00?style=for-the-badge&logo=microsoft&logoColor=white" alt="ADO.NET">
  <img src="https://img.shields.io/badge/Visual%20Studio-5C2D91?style=for-the-badge&logo=visualstudio&logoColor=white" alt="Visual Studio">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows-0078D6?style=flat-square" alt="platform">
  <img src="https://img.shields.io/badge/UI-WinForms-blueviolet?style=flat-square" alt="ui">
  <img src="https://img.shields.io/badge/db-SQL%20Server-CC2927?style=flat-square" alt="db">
  <img src="https://img.shields.io/badge/roles-3%20(Admin%2FPresident%2FStudent)-orange?style=flat-square" alt="roles">
  <img src="https://img.shields.io/badge/forms-30%2B-yellow?style=flat-square" alt="forms">
  <img src="https://img.shields.io/badge/status-active-brightgreen?style=flat-square" alt="status">
  <img src="https://img.shields.io/badge/PRs-welcome-ff69b4?style=flat-square" alt="PRs">
  <img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="license">
  <img src="https://img.shields.io/badge/made%20with-%E2%9D%A4-red?style=flat-square" alt="made with love">
</p>

---

## 🌟 Overview

**SocietyHub** is a Windows-desktop app built for universities to run their **student societies / clubs** end-to-end. It is written in **C#** on **.NET 8 (Windows)** with **Windows Forms** and talks to a **Microsoft SQL Server** instance through `System.Data.SqlClient`.

The app has a **single login screen** that asks for **username, password, and role** (Admin / President / Student) and then routes the user to the correct dashboard:

- 👑 **Admin** → register/update/delete societies, manage all users, view all members & feedback.
- 🎩 **President** → run their own society — add members, post announcements, manage events (CRUD), update society profile, view feedback.
- 🎓 **Student** → register a society, browse societies, view members, view events & announcements, submit feedback, update own profile.

It also supports **profile photos** stored as binary (`varbinary`) inside the `users` table, with regex-validated sign-up (11-digit phone, allowed e-mail domains `gmail.com / yahoo.com / nu.edu.pk`, lowercase username, 8–15 char password).

---

## 📑 Table of Contents

- [✨ Features](#-features)
- [👥 User Roles](#-user-roles)
- [🧭 App Flow](#-app-flow)
- [🗄️ Database](#%EF%B8%8F-database)
- [📁 Project Structure](#-project-structure)
- [🛠️ Tech Stack](#%EF%B8%8F-tech-stack)
- [📋 Requirements](#-requirements)
- [⚙️ Setup & Run](#%EF%B8%8F-setup--run)
- [📲 Using the App](#-using-the-app)
- [🧰 Troubleshooting](#-troubleshooting)
- [🌱 Future Improvements](#-future-improvements)
- [📜 License](#-license)
- [👤 Author](#-author)

---

## ✨ Features

- 🔐 **Role-based login** (`login.cs`) — single screen with a *Username + Password + Category* combo box; routes Admin / President / Student to the right dashboard.
- 📝 **Sign-up with validation** (`SignUp.cs`, `President_SignUp.cs`) — regex checks for phone (`^\d{11}$`), email (`gmail/yahoo/nu.edu.pk`), username (lowercase + no spaces), password (8–15 chars), with **photo upload** stored as `byte[]` in the database.
- 🏛️ **Society registration** (`RegisterSociety.cs`) — duplicate-name check, then `INSERT INTO societies (name, presidentName, Department, Batch, Date, Description)`.
- 🛠️ **Admin tools**:
  - 🗑️ `DeleteSociety.cs` — pick a row in the grid → delete from `societies`.
  - ✏️ `Update_Societies_Admin.cs` — update any society’s details.
  - 👥 `Update_Users.cs` — full CRUD over the `users` table.
  - 📋 `View_Members.cs`, `ViewfeedBack.cs` — global views.
- 🎩 **President tools**:
  - ➕ `Add_Members.cs` — add society members (with photo upload + society dropdown).
  - 📣 `Add_Announcement.cs` — post announcements tied to the logged-in president.
  - 🎉 `EventManagementP.cs` → `add_event.cs`, `update_events.cs`, `delete_event.cs` — full **event CRUD** with search.
  - ✏️ `Update_Society_president.cs` — update the society they own.
  - 👤 `President_update.cs` — update own profile + photo.
- 🎓 **Student tools**:
  - 🏛️ `ViewSocieties.cs` — browse all societies (Name / President / Description).
  - 👥 `ViewMember_Student.cs` — see society members.
  - 📅 `View_Events_by_Students.cs`, 📣 `View_Announcements.cs` — read-only feeds.
  - ⭐ `FeedBack.cs` — submit feedback bound to the logged-in student.
  - 👤 `Update_student.cs` — update own profile + photo.
- 🖼️ **Photo support** — open-file dialog, file → byte array → `varbinary` column → loaded back into `PictureBox` via `MemoryStream`.
- 🔍 **Live search** in `update_events` (`SELECT … WHERE event_name LIKE @name`).
- 🧱 Centralized **DB helper** (`DB.cs`) with `openConnection / closeConnection / getConnection`.
- 🌐 **Global session state** (`Global.cs`) — keeps `UserID` / `Gusername` after login.
- 🛡️ **Parameterized queries** used in most data-access paths (`SqlCommand.Parameters.AddWithValue`).

---

## 👥 User Roles

| Role | Home Screen | Can Do |
|---|---|---|
| 👑 **Admin** | `Admin_MainScreen` | Register / update / delete societies, manage all users, view all members & feedback |
| 🎩 **President** | `President_MainScreen` | Add members, post announcements, full event CRUD, update society & own profile, view feedback for own society |
| 🎓 **Student** | `Student_MainScreen` | Browse societies, view members, view events & announcements, submit feedback, update own profile |

The router lives in `login.cs` — it `SELECT`s from `users WHERE username = @usn`, compares the **password** and the chosen **category**, and `Show()`s the matching role form (passing `loggedInUsername` along).

---

## 🧭 App Flow

```
       ┌─────────────────────────┐
       │ 🚀 Program.cs           │
       │  Application.Run        │
       │    (new login())        │
       └────────────┬────────────┘
                    ▼
       ┌──────────────────────────┐
       │ 🔐 login.cs              │ ◀── 📝 SignUp (Student) / President_SignUp
       │  Username + Password     │
       │  + Role (combo box)      │
       └────────────┬─────────────┘
                    │ matches users.category
   ┌────────────────┼─────────────────┐
   ▼                ▼                 ▼
👑 Admin         🎩 President      🎓 Student
   │                │                 │
   ├─ RegisterSoc.  ├─ Add_Members    ├─ RegisterSociety
   ├─ DeleteSociety ├─ Add_Announce.  ├─ ViewSocieties
   ├─ Update_Soc..  ├─ EventMgmtP ─┐  ├─ ViewMember_Student
   ├─ Update_Users  ├─ View_Members │  ├─ View_Events_by_Students
   ├─ View_Members  ├─ ViewfeedBack │  ├─ View_Announcements
   ├─ ViewfeedBack  ├─ Update_Soc.. │  ├─ FeedBack
   └─ View_Announce └─ President_upd│  └─ Update_student
                                    │
                                    ├─ add_event
                                    ├─ update_events (search)
                                    └─ delete_event
```

---

## 🗄️ Database

The app uses a **SQL Server** database called **`SE_Project`**. The default connection string (hard-coded in every form) is:

```csharp
"Data Source=ANONYMOUS\\SQLEXPRESS;Initial Catalog=SE_Project;Integrated Security=True"
```

Tables inferred from the queries used by the code:

### 👤 `users`
| Column | Type |
|---|---|
| `id` | `INT IDENTITY` PK |
| `category` | `VARCHAR` (`admin` / `president` / `student`) |
| `fullname` | `VARCHAR` |
| `Phonenumber` | `VARCHAR(11)` |
| `emailaddress` | `VARCHAR` |
| `username` | `VARCHAR UNIQUE` |
| `password` | `VARCHAR` (plain text — see future improvements) |
| `photo` | `VARBINARY(MAX)` |

### 🏛️ `societies`
| Column | Type |
|---|---|
| `ID` | `INT IDENTITY` PK |
| `name` | `VARCHAR` |
| `presidentName` | `VARCHAR` |
| `Department` | `VARCHAR` |
| `Batch` | `VARCHAR` |
| `Date` | `DATE` |
| `Description` | `VARCHAR` |

### 👥 `Society_Members`
| Column | Type |
|---|---|
| `ID` | `INT IDENTITY` PK |
| `SocietyName` | `VARCHAR` |
| `Fullname` | `VARCHAR` |
| `Phonenumber` | `VARCHAR` |
| `Email` | `VARCHAR` |
| `Batch` | `VARCHAR` |
| `Discipline` | `VARCHAR` |

### 🎉 `eventss`
| Column | Type |
|---|---|
| `event_id` | `INT IDENTITY` PK |
| `event_name` | `VARCHAR` |
| (date / description / society columns used by `add_event` / `update_events`) |

### 📣 `announcements`
| Column | Type |
|---|---|
| `id` | `INT IDENTITY` PK |
| announcement text + posted-by columns used by `Add_Announcement` / `View_Announcements` |

### ⭐ `Feedback`
| Column | Type |
|---|---|
| `id` | `INT IDENTITY` PK |
| society + customer-name + feedback-text columns used by `FeedBack` / `ViewfeedBack` |

> 📝 The repo doesn’t ship a `.sql` file — create the database in SSMS first and the columns above match what the C# queries expect.

---

## 📁 Project Structure

```
SocietyHub-Campus-Management/
├── Program.cs                                # 🚀 Entry point → Application.Run(new login())
├── Global.cs                                 # 🌐 Static session state (UserID, Gusername)
├── DB.cs                                     # 🧱 SqlConnection helper (open/close/get)
│
├── login.cs / .Designer.cs / .resx           # 🔐 Role-based login + router
├── SignUp.cs                                 # 📝 Student/general sign-up (regex validation + photo)
├── President_SignUp.cs                       # 📝 President sign-up
├── SignUP_Member.cs                          # 📝 Stub member sign-up form
│
├── Admin_MainScreen.cs                       # 👑 Admin dashboard
├── President_MainScreen.cs                   # 🎩 President dashboard (uses loggedInUsername)
├── Student_MainScreen.cs                     # 🎓 Student dashboard (uses loggedInUsername)
│
├── RegisterSociety.cs                        # 🏛️ Insert into `societies` (with dup-name check)
├── DeleteSociety.cs                          # 🗑️ Delete society from grid
├── Update_Societies_Admin.cs                 # ✏️ Admin: update any society
├── Update_Society_president.cs               # ✏️ President: update own society
├── ViewSocieties.cs                          # 👀 Student: browse societies
│
├── Add_Members.cs                            # ➕ President: add society members (+ photo)
├── View_Members.cs                           # 👥 President: view own society members
├── ViewMember_Student.cs                     # 👥 Student: view members
│
├── Add_Announcement.cs                       # 📣 President: post announcement
├── View_Announcements.cs                     # 👀 Student: view announcements
│
├── EventManagementP.cs                       # 🎉 President: events landing
├── add_event.cs                              # ➕ Insert into `eventss`
├── update_events.cs                          # ✏️ Update + LIKE search
├── delete_event.cs                           # 🗑️ Delete from grid
├── View_Events_by_Students.cs                # 👀 Student: view events
│
├── FeedBack.cs                               # ⭐ Student: submit feedback
├── ViewfeedBack.cs                           # 👀 Admin/President: view feedback grid
│
├── Update_Users.cs                           # 👑 Admin: full CRUD on `users`
├── Update_student.cs                         # 👤 Student: update own profile (+ photo)
├── President_update.cs                       # 👤 President: update own profile (+ photo)
│
├── Resources/                                # 🎨 backgroundimage.jpg, backgroundimage1.jpg
├── Properties/                               # ⚙️ Resources.resx + Designer
│
├── SE-Project.csproj                         # 📦 .NET 8 Windows + WinForms
└── (auto-generated obj/, bin/, .vs/)         # 🚫 build outputs (in .gitignore-able paths)
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| 💻 **Language** | C# |
| 🎯 **Runtime** | .NET **8.0** (`net8.0-windows`, `WinExe`) |
| 🪟 **UI** | Windows Forms (Designer + `.resx`) with `ApplicationConfiguration.Initialize()` |
| 🗄️ **Database** | Microsoft **SQL Server** (`SQLEXPRESS`, DB `SE_Project`) |
| 🔌 **Data layer** | `System.Data.SqlClient` 4.8.6 (parameterized `SqlCommand` + `SqlDataAdapter`) |
| 📦 **NuGet** | `MySql.Data` 8.3.0 (legacy / unused), `System.Data.SqlClient` 4.8.6 |
| 🧪 **IDE** | Visual Studio 2022 |

---

## 📋 Requirements

- 🪟 **Windows 10 / 11**
- 🧩 **Visual Studio 2022** with the **".NET desktop development"** workload
- 🎯 **.NET 8 SDK**
- 🗄️ **Microsoft SQL Server** — **LocalDB** or **SQL Server Express** (the connection string targets `ANONYMOUS\SQLEXPRESS`)
- 🛠️ **SQL Server Management Studio (SSMS)** to create the `SE_Project` database

---

## ⚙️ Setup & Run

### 1️⃣ Clone

```bash
git clone https://github.com/ahmadimran-15/SocietyHub-Campus-Management.git
cd SocietyHub-Campus-Management
```

### 2️⃣ Create the database

In SSMS:

```sql
CREATE DATABASE SE_Project;
GO
USE SE_Project;
GO

CREATE TABLE users (
    id INT IDENTITY(1,1) PRIMARY KEY,
    category     VARCHAR(20),
    fullname     VARCHAR(100),
    Phonenumber  VARCHAR(15),
    emailaddress VARCHAR(120),
    username     VARCHAR(50) UNIQUE,
    password     VARCHAR(50),
    photo        VARBINARY(MAX)
);

CREATE TABLE societies (
    ID INT IDENTITY(1,1) PRIMARY KEY,
    name          VARCHAR(120),
    presidentName VARCHAR(100),
    Department    VARCHAR(100),
    Batch         VARCHAR(20),
    Date          DATE,
    Description   VARCHAR(500)
);

CREATE TABLE Society_Members (
    ID INT IDENTITY(1,1) PRIMARY KEY,
    SocietyName VARCHAR(120),
    Fullname    VARCHAR(100),
    Phonenumber VARCHAR(15),
    Email       VARCHAR(120),
    Batch       VARCHAR(20),
    Discipline  VARCHAR(60)
);

CREATE TABLE eventss (
    event_id INT IDENTITY(1,1) PRIMARY KEY,
    event_name VARCHAR(120),
    event_date DATE,
    description VARCHAR(500),
    society_name VARCHAR(120)
);

CREATE TABLE announcements (
    id INT IDENTITY(1,1) PRIMARY KEY,
    announcement VARCHAR(500),
    posted_by    VARCHAR(50),
    posted_on    DATETIME DEFAULT GETDATE()
);

CREATE TABLE Feedback (
    id INT IDENTITY(1,1) PRIMARY KEY,
    society_name  VARCHAR(120),
    customer_name VARCHAR(100),
    feedback_text VARCHAR(500)
);
```

> Tweak event / announcement / feedback columns to match your `.Designer.cs` field names if you customize the forms.

### 3️⃣ Update the connection string

The connection string is hard-coded in **most forms** as:

```csharp
"Data Source=ANONYMOUS\\SQLEXPRESS;Initial Catalog=SE_Project;Integrated Security=True"
```

If your SQL Server instance is different (e.g. `.\SQLEXPRESS` or `(localdb)\MSSQLLocalDB`), do a **global find & replace** across the project — `DB.cs`, `login.cs`, `SignUp.cs`, `President_SignUp.cs`, `RegisterSociety.cs`, `Add_Members.cs`, `Add_Announcement.cs`, `add_event.cs`, `update_events.cs`, `delete_event.cs`, `DeleteSociety.cs`, `Update_*` and `View*` forms.

### 4️⃣ Open & run

```bash
dotnet restore
dotnet build
dotnet run --project SE-Project.csproj
```

…or just open `SE-Project.csproj` in **Visual Studio 2022** and hit **▶ Start** (F5).

### 5️⃣ Create your first admin

The app doesn’t ship seed data — insert your first admin manually:

```sql
INSERT INTO users (category, fullname, Phonenumber, emailaddress, username, password)
VALUES ('admin', 'Site Admin', '03001234567', 'admin@nu.edu.pk', 'admin', 'admin1234');
```

Then log in with **Admin / admin / admin1234**.

---

## 📲 Using the App

1. 🚀 Launch — the **Login** window opens. Pick your role from the combo box, enter username & password.
2. 👑 As **Admin** → register/update/delete societies, edit any user in the `Update_Users` grid, view feedback & members.
3. 🎩 As **President** →
   - Add members to your society (`Add_Members`).
   - Post announcements (`Add_Announcement`).
   - Open **EventManagementP** to **add / update (with live search) / delete** events.
   - Update your society profile (`Update_Society_president`) or your own profile + photo (`President_update`).
4. 🎓 As **Student** →
   - Browse societies, members, events and announcements.
   - Submit **feedback** to a society.
   - Update your own profile + photo (`Update_student`).
5. 🆕 New users hit **Sign Up** from the login screen — fill in the validated form, choose a profile picture, and the form will `INSERT INTO users` with `category = student` (or `president` from `President_SignUp`).

---

## 🧰 Troubleshooting

| 🚧 Problem | 💡 Fix |
|---|---|
| `A network-related or instance-specific error … server was not found` | Update the connection string — your SQL Server instance is probably not `ANONYMOUS\SQLEXPRESS`. |
| `Cannot open database "SE_Project" requested by the login` | You haven’t created the DB yet — run the `CREATE DATABASE SE_Project` SQL above. |
| `Invalid object name 'users' / 'societies' / 'eventss'` | Run the table-creation script in SSMS — column names are case-sensitive in some queries. |
| `Login failed for user` | Use **Windows Authentication** (`Integrated Security=True`) and make sure your Windows account has access to `SE_Project`. |
| Sign-up rejects valid emails | Email regex only allows `gmail.com`, `yahoo.com`, `nu.edu.pk` — relax `Regex.IsMatch(email, @"^[a-z0-9._%+-]+@(gmail\.com\|yahoo\.com\|nu\.edu\.pk)$")` in `SignUp.cs` / `President_SignUp.cs` for other domains. |
| `Parameter is not valid` when loading photo | The user has no photo bytes saved — `Update_*` forms now skip the picture if `result == DBNull.Value`. |
| `MySql.Data` referenced but unused | It’s a leftover NuGet — safe to remove from `SE-Project.csproj`. |
| Couldn’t restore packages | `dotnet restore` requires .NET 8 SDK — install it from the .NET download page. |

---

## 🌱 Future Improvements

- 🔒 **Hash passwords** (BCrypt / PBKDF2) instead of storing plain text in the `users` table.
- 🧱 Move the connection string into **`appsettings.json`** + `IConfiguration` instead of hard-coding it in 20+ files.
- 🧹 Replace `MySql.Data` with the official `Microsoft.Data.SqlClient` package; drop unused NuGet refs.
- 🛡️ Audit all queries — a couple of paths still inline values; convert them to parameters everywhere.
- 🧪 Add **unit tests** around regex validation and the role-routing in `login.cs`.
- 📨 Email notifications when an announcement / event is created (SMTP).
- 🗓️ Calendar view of upcoming events (e.g. with `MaterialSkin` or a calendar control).
- 📊 **Admin analytics**: societies per department, members over time, top-rated societies.
- 🌗 **Dark theme** + HiDPI-friendly layouts.
- 🧰 Generate a real `schema.sql` file in a `Database-setup/` folder so first-time setup is one click.
- 🌍 Migrate to **.NET 8 + WinUI / WPF** with **EF Core** and a full **MVVM** structure.

---

## 📜 License

Released under the **MIT License** — free to use, modify, and share. ❤️

---

## 👤 Author

<p>
  <strong>Ahmad Imran</strong><br>
  🐙 GitHub: <a href="https://github.com/ahmadimran-15">@ahmadimran-15</a>
</p>

<p align="center">
  ⭐ <em>If SocietyHub helped you organise your campus societies, please leave a star on the repo!</em> ⭐
</p>
