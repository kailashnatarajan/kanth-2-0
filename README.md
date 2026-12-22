# KANTH 2.0

### Build better habits. Track your growth. Become your best self.

KANTH 2.0 is a personal productivity and habit-tracking platform designed to help people build consistency, manage their daily routines, and monitor their personal growth.

The goal is to create a clean, responsive, multi-user application where every user has a private account and their progress synchronizes across devices.

> **Project status:** Under development 🚧

---

## ✨ Project Vision

KANTH 2.0 aims to bring daily productivity and personal development tools together in one place.

### Planned Features

- **Authentication:** Register and log in using email/password or Google.
- **Personal Dashboard:** A personalized overview of daily activities and progress.
- **Daily Schedule:** Organize daily tasks and routines.
- **Habit Tracker:** Create habits, mark them complete, and maintain consistency.
- **Progress Analytics:** Visualize daily, weekly, and monthly progress.
- **Water Tracker:** Record daily water consumption.
- **Nutrition Tracker:** Keep track of daily nutrition-related goals.
- **Grooming Tracker:** Maintain personal care routines.
- **Cloud Synchronization:** Save progress and access it across devices.
- **Dark and Light Themes:** Switch between themes according to preference.
- **Responsive Design:** Support desktop, tablet, and mobile screens.

---

## 🛠️ Technology Stack

| Technology    | Purpose                   |
| ------------- | ------------------------- |
| HTML5         | Application structure     |
| CSS3          | Styling and responsive UI |
| JavaScript    | Application logic         |
| Supabase      | Backend and database      |
| Supabase Auth | User authentication       |
| Google OAuth  | Google sign-in            |
| GitHub Pages  | Website hosting           |

The application uses a static frontend with Supabase providing backend services.

---

## 📁 Project Structure

```text
kanth-2-0/
│
├── index.html
├── config.js
├── supabase-schema.sql
├── README.md
├── PRIVACY.md
│
└── assets/             # If required
    ├── css/
    ├── js/
    └── images/
```

Keep any additional files and folders referenced by the application in their original locations.

### File Responsibilities

- `index.html` – Main application entry point.
- `config.js` – Supabase project configuration.
- `supabase-schema.sql` – Database tables, policies, and related SQL setup.
- `README.md` – Project documentation.
- `PRIVACY.md` – Privacy information.

---

# 🚀 Getting Started

Follow these steps to set up KANTH 2.0 from scratch.

## Step 1: Clone the Repository

Make sure Git is installed on your computer.

```bash
git clone https://github.com/kailashnatarajan/kanth-2-0.git
```

Navigate into the project:

```bash
cd kanth-2-0
```

Alternatively, download the repository as a ZIP file from GitHub.

---

## Step 2: Set Up Supabase

Supabase provides authentication, database storage, and cloud synchronization.

1. Visit [Supabase](https://supabase.com/).
2. Create an account or sign in.
3. Create a new project.
4. Choose a project name and database password.
5. Select a suitable region.
6. Wait for the project to finish provisioning.

### Obtain API Configuration

Navigate to:

**Supabase Dashboard → Project Settings → API**

Copy:

- Project URL
- Publishable key (or the legacy anon key, if your project uses it)

Open `config.js` and configure the values:

```javascript
const SUPABASE_URL = "YOUR_SUPABASE_PROJECT_URL";
const SUPABASE_ANON_KEY = "YOUR_SUPABASE_PUBLISHABLE_KEY";
```

Use the variable names and configuration structure expected by your existing application.

**Security reminder:** Never put a Supabase `service_role` key or secret key in frontend code.

---

## Step 3: Configure the Database

The database schema is provided in:

`supabase-schema.sql`

To execute it:

1. Open your Supabase project.
2. Navigate to **SQL Editor**.
3. Create a new query.
4. Open `supabase-schema.sql` locally.
5. Copy its contents into the SQL Editor.
6. Click **Run**.

The database should be configured according to the SQL definitions in the file.

### Important: Row Level Security

Every user's private information must be protected using Row Level Security (RLS).

Database policies should ensure that:

- Users can access their own records.
- Users cannot read another user's private information.
- Users cannot modify another user's records.
- Authentication is required for private data operations.

Never rely only on frontend checks to protect private information.

---

## Step 4: Configure Email Authentication

In your Supabase Dashboard:

1. Open **Authentication → Sign In / Providers**.
2. Enable Email authentication.
3. Configure the password requirements.
4. Decide whether email confirmation is required.
5. Configure the email templates if necessary.

Test both registration and login.

---

## Step 5: Configure Google Authentication

Google sign-in requires Google Cloud OAuth configuration.

### A. Create a Google Cloud Project

1. Visit [Google Cloud Console](https://console.cloud.google.com/).
2. Create a project named `KANTH-2-0`.
3. Open Google Auth Platform.
4. Configure the OAuth consent screen.
5. Select External audience if appropriate.
6. Add test users while the application is in Testing mode.

### B. Create OAuth Credentials

Navigate to:

**Google Auth Platform → Clients → Create Client**

Choose:

- Application type: Web application
- Name: KANTH 2.0 Web Client

Configure the following:

**Authorized JavaScript origin**

```text
https://kailashnatarajan.github.io
```

**Authorized redirect URI**

```text
https://YOUR_PROJECT_REF.supabase.co/auth/v1/callback
```

Replace `YOUR_PROJECT_REF` with your actual Supabase project reference.

### C. Configure Supabase

Navigate to:

**Supabase → Authentication → Sign In / Providers → Google**

1. Enable Google.
2. Paste your Google OAuth Client ID.
3. Paste your Google OAuth Client Secret.
4. Save the configuration.

Keep the Google Client Secret inside Supabase. Never commit it to GitHub.

---

## Step 6: Configure Authentication Redirect URLs

In Supabase, open:

**Authentication → URL Configuration**

Set the Site URL:

```text
https://kailashnatarajan.github.io/kanth-2-0/
```

Add this redirect URL:

```text
https://kailashnatarajan.github.io/kanth-2-0/**
```

Add your local development URL too if you plan to test locally.

Make sure the redirect URLs match your actual deployment and development environments.

---

## Step 7: Run the Project Locally

You can use Visual Studio Code.

1. Open the project folder in VS Code.
2. Install the Live Server extension.
3. Right-click `index.html`.
4. Select **Open with Live Server**.

The application should open in your browser.

Check that:

- The page loads without errors.
- Supabase initializes correctly.
- Email registration works.
- Email login works.
- Google login works.
- Authentication redirects correctly.

Open the browser developer console to investigate JavaScript errors.

---

## Step 8: Deploy Using GitHub Pages

KANTH 2.0 can be hosted using GitHub Pages.

### A. Upload the Project

Push or upload all required source files and folders to the root of your repository.

```bash
git add .
git commit -m "Initial KANTH 2.0 setup"
git push origin main
```

Do not upload private credentials or secret keys.

### B. Enable GitHub Pages

1. Open your GitHub repository.
2. Navigate to **Settings → Pages**.
3. Under Build and deployment, select **Deploy from a branch**.
4. Choose `main`.
5. Choose `/ (root)`.
6. Click Save.

Your website will be available at:

[https://kailashnatarajan.github.io/kanth-2-0/](https://kailashnatarajan.github.io/kanth-2-0/)

The first deployment may take a few minutes.

---

# 🧪 Testing Checklist

Before considering the initial setup complete, verify the following.

### Authentication

- [ ] Email registration works.
- [ ] Email login works.
- [ ] Google login works.
- [ ] Logout works.
- [ ] Password reset works.
- [ ] Invalid credentials show appropriate errors.

### User Privacy

- [ ] Each user has access only to their own information.
- [ ] RLS policies are enabled and tested.
- [ ] Unauthenticated users cannot access private records.

### Application

- [ ] Dashboard loads correctly.
- [ ] Navigation works.
- [ ] Dark mode works.
- [ ] Light mode works.
- [ ] Mobile layout works.
- [ ] No major browser console errors.

### Cloud Synchronization

- [ ] Changes are saved to Supabase.
- [ ] Data remains available after refreshing.
- [ ] Data is available after logging in on another device.
- [ ] Different accounts cannot access each other's information.

---

# 🔐 Security Guidelines

Security is an important part of KANTH 2.0.

1. Never expose Google OAuth Client Secrets.
2. Never expose Supabase service-role or secret keys.
3. Use Row Level Security for every table containing private user data.
4. Validate user permissions on the backend.
5. Never store passwords directly in the database.
6. Keep authentication redirect URLs restricted to trusted destinations.
7. Avoid committing `.env` files or other files containing private credentials.

The Supabase publishable key is intended for frontend use, but it must always be paired with correctly configured database permissions and RLS.

---

# 🗺️ Development Roadmap

The following roadmap describes the intended development direction.

- [x] Create the project repository.
- [x] Set up the Supabase project.
- [x] Configure the initial database schema.
- [x] Configure Supabase authentication.
- [x] Configure Google OAuth.
- [ ] Complete and test the authentication interface.
- [ ] Build the personal dashboard.
- [ ] Implement daily scheduling.
- [ ] Implement habit tracking.
- [ ] Add progress analytics.
- [ ] Implement water tracking.
- [ ] Implement nutrition tracking.
- [ ] Implement grooming tracking.
- [ ] Add dark and light themes.
- [ ] Complete responsive design.
- [ ] Test multi-user data isolation.
- [ ] Complete production deployment.

Update this checklist as development progresses.

---

# 🤝 Contributing

Suggestions, bug reports, and improvements are welcome.

If you want to contribute:

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Test your changes.
5. Submit a pull request.

Please keep the code readable and maintain the existing project structure.

---

# 📄 License

A license has not yet been specified. Until one is added, the project should not be assumed to permit redistribution or reuse.

---

## 👨‍💻 Project

**KANTH 2.0**

Created by [Kailash Natarajan](https://github.com/kailashnatarajan)

- GitHub: [@kailashnatarajan](https://github.com/kailashnatarajan)
- Repository: [KANTH 2.0](https://github.com/kailashnatarajan/kanth-2-0)

*Build consistency. Track progress. Keep growing.* 🚀
