# Care4 Project

A simple healthcare web app with login/registration, admin panel, and doctor dashboard.

## Project Structure
- `login.html` — role-based login/registration
- `home.html` — patient/home landing
- `admin.html` — admin dashboard
- `doctordashboard.html` — doctor dashboard
- `style.css` — shared styles

## Local Setup
Open the folder in VS Code and use Live Server or any static server.

## GitHub
This repo is initialized locally. To connect to GitHub:
1. Create a new repository on GitHub (e.g., `Care4`).
2. Copy its HTTPS URL, e.g. `https://github.com/<username>/Care4.git`.
3. Add remote and push:

```powershell
git remote add origin https://github.com/<username>/Care4.git
git push -u origin main
```

If you see an error about user.name/user.email, set them globally:
```powershell
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```