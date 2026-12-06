<div align="center">

<img src="assets/banner.svg" alt="Android Resume Creator" width="100%"/>

<br/>

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Language](https://img.shields.io/badge/Java-8-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Realtime_DB_+_Storage-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![minSdk](https://img.shields.io/badge/minSdk-27-0089D7?style=for-the-badge)
![targetSdk](https://img.shields.io/badge/targetSdk-33-0089D7?style=for-the-badge)

**A three-sided résumé platform where job seekers build profiles, companies verify their work history, and an admin keeps the network honest.**

</div>

<img src="assets/divider.svg" width="100%" alt=""/>

## ✨ What is this app?

**Android Resume Creator** is a native Android app that does more than generate a résumé. It builds a small *trust network* around it.

Most résumé builders let anyone write anything. Here, every claim of past employment can be **confirmed by the company itself**, and every company must be **approved by an admin** before it can confirm anything.

| | Who | What they get |
|---|---|---|
| 🧑‍💼 | **Job Seeker** | Create a rich profile (photo, education, skills, certifications, experience), get experience verified, search people & companies |
| 🏢 | **Company** | Verify who really worked there, manage employees, interns, departments and products/services |
| 🛡️ | **Admin** | Approve or reject company sign-ups; approved companies are notified by email |

<img src="assets/ecosystem.svg" width="100%" alt="How job seekers, companies and the admin interact"/>

<img src="assets/divider.svg" width="100%" alt=""/>

## 🧭 App flow

```mermaid
flowchart LR
    A([🚀 Launch]) --> B[Welcome screen]
    B --> C{Login}
    C -->|Job seeker| D[👤 User Dashboard]
    C -->|Company| E[🏢 Company Dashboard]
    C -->|Admin| F[🛡️ Admin Dashboard]
    C -.->|New here| R[Register]
    R -->|Seeker| D
    R -->|Company| P[[⏳ Pending admin approval]]
    P --> F
    F -->|Approve + email| E
    C -.->|Forgot password| O[✉️ Email OTP] --> N[Reset password]
```

<img src="assets/divider.svg" width="100%" alt=""/>

## 🔍 Features in detail

<details open>
<summary><b>🧑‍💼 Job Seeker</b></summary>

<br/>

- **Register & log in** with email and password; **password reset** through a one-time code sent by email
- **Profile photo** upload from the gallery (stored in Firebase Storage)
- **Résumé builder** with designation, contact, address, description, CNIC and date of birth
- **Education, Skills and Certifications** sections, each with add / edit / delete
- **Experience** entries linked to a *real company* in the system, with smart date handling:
  - current job → end date shows *Continue*
  - internship → date fields collapse
  - past job → from / to dates
- **Update profile** and **delete résumé**
- **Search** other people and companies, and open full profile previews

</details>

<details>
<summary><b>🏢 Company</b></summary>

<br/>

- **Register as a company** (HR name required) and wait for admin approval
- **Approve Experience**: review claims from job seekers and mark them as **Working**, **Former** or **Intern**, or reject them
- Dedicated lists: **Working Employees · Former Employees · Interns · Illiterate Employees**
- **Add / edit employees** manually, with photo, CNIC, DOB and contact (useful for staff who don't use the app)
- **Departments** and **Product / Service** catalogues with images
- A public **company preview** page that seekers can browse through search

</details>

<details>
<summary><b>🛡️ Admin</b></summary>

<br/>

- Dedicated **admin login and dashboard**
- Review the queue of pending companies
- **Approve** → the company record is created and a **styled HTML welcome email** is sent automatically
- **Reject** → the request is removed

</details>

<img src="assets/divider.svg" width="100%" alt=""/>

## ✅ The experience-verification engine

This is the heart of the app. A seeker's claim travels to the company, the company decides, and the result flows back to the résumé automatically.

<img src="assets/verification.svg" width="100%" alt="Experience verification lifecycle"/>

<img src="assets/divider.svg" width="100%" alt=""/>

## 🏗️ Architecture

The app talks to Firebase directly. There is no custom backend, and **realtime listeners** keep every list and dashboard in sync.

<img src="assets/architecture.svg" width="100%" alt="Architecture diagram"/>

### 🗄️ Database layout (Realtime Database)

```text
/
├── users/
│   └── {emailPrefix}/
│       ├── name · email · password
│       └── resume/
│           ├── info/            designation, contact, address, description, cnic, dob, image
│           ├── education/{id}
│           ├── skills/{id}
│           ├── certifications/{id}
│           └── experience/{id}  organization, from, to, approve
│
├── company/
│   └── {companyName}/
│       ├── name · email · hrName
│       ├── experience approval/   ← incoming claims from job seekers
│       ├── working/ · former/ · interns/ · illiterate/
│       ├── departments/
│       └── products/
│
└── admin/
    ├── approval/{id}              ← companies waiting for approval
    └── adminsAccounts/
```

**Storage buckets:** `profiles/{user}` for seeker photos and `{company}/{employee}` for employee photos.

<img src="assets/divider.svg" width="100%" alt=""/>

## 🧰 Tech stack

<img src="assets/tech-stack.svg" width="100%" alt="Java, Firebase, Material, Picasso, JavaMail"/>

| Area | Library |
|---|---|
| Language / build | Java 8, Gradle (Kotlin DSL), ViewBinding |
| UI | Material Components, ConstraintLayout, CardView, SDP / SSP (responsive sizing) |
| Data | Firebase Realtime Database, Firebase Storage, FirebaseUI Database (RecyclerView adapters) |
| Images | Picasso |
| Email | JavaMail for Android (Gmail SMTP) |

<img src="assets/divider.svg" width="100%" alt=""/>

## 📁 Project structure

```text
app/src/main/
├── java/com/example/testing/
│   ├── View_noLogin.java          # launcher / welcome screen
│   ├── MainActivity.java          # login
│   ├── register.java              # seeker & company sign-up
│   ├── forget.java · resetPassword.java   # OTP password recovery
│   ├── UserDashboard.java         # seeker home + résumé sections
│   ├── createResume.java · updateProfile.java · upload.java
│   ├── search.java · profileView.java
│   ├── adminDashboard.java · accountApproval.java
│   ├── sendEmail.java             # SMTP helper
│   ├── companyActivities/         # company dashboard, employees, departments, products…
│   ├── adapters/                  # RecyclerView / FirebaseUI adapters
│   ├── models/                    # data classes
│   └── interfaces/                # click callbacks
└── res/
    ├── layout/                    # 40 screens & dialogs
    └── drawable/                  # vector icons & logo
```

<img src="assets/divider.svg" width="100%" alt=""/>

## 🚀 Getting started

### Prerequisites
- Android Studio (Giraffe or newer) with JDK 8+
- A Google account for Firebase

### 1. Clone
```bash
git clone https://github.com/<your-username>/android_resume_creator.git
cd android_resume_creator
```

### 2. Create your own Firebase project
1. Open the [Firebase console](https://console.firebase.google.com/) and create a project.
2. Add an **Android app** with package name `com.example.testing`.
3. Download **`google-services.json`** and place it in `app/`.
4. Enable **Realtime Database** and **Storage**.

### 3. Configure email (OTP and approval mails)
The app sends mail through Gmail SMTP using [`sendEmail.java`](app/src/main/java/com/example/testing/sendEmail.java). Use a **Gmail App Password** (never your real password) and keep it out of version control, for example in `local.properties` exposed through `BuildConfig`.

### 4. Run
Open the project in Android Studio, let Gradle sync, then press **Run ▶** on an emulator or device (Android 8.1 / API 27+).

<img src="assets/divider.svg" width="100%" alt=""/>

## 🔐 Known limitations & roadmap

This project started as a learning build, so a few things are worth hardening before any real-world use:

- [ ] Move login to **Firebase Authentication**. Credentials are currently checked against the Realtime Database, and passwords are stored as plain text.
- [ ] Replace the **hard-coded admin login** with a role claim or an admin record in the database.
- [ ] Move **SMTP credentials** out of the source code, and send mail from a backend or Cloud Function.
- [ ] Add **Firebase Security Rules** so users can only read and write their own data.
- [ ] Generate OTPs with `SecureRandom`, with an expiry time.
- [ ] Migrate to **Android 13+ media permissions** and the Photo Picker.
- [ ] Export the résumé as **PDF**.
- [ ] Add unit and UI tests.

<img src="assets/divider.svg" width="100%" alt=""/>

<div align="center">

**If this project helped or inspired you, drop a ⭐**

</div>
