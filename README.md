# Reception Sign-in & Time Tracker

A web-based sign-in/sign-out app for **reception use on a tablet**: track **staff hours** for payroll and **visitor sign-in** for fire safety. Managers get a separate portal to log in and download timesheets.

## Features

- **Staff (payroll)**  
  - Who’s working now  
  - One-tap Clock in / Clock out per staff member  
  - Add/remove staff  
  - Today’s (or this week’s) time log  
  - Monthly payroll timesheet (manager only)

- **Visitors (fire safety)**  
  - Visitor sign-in: name + optional company  
  - “Currently in the building” list with Sign out  
  - Today’s visitor log  
  - Visitor log export by date range (manager only)

- **Manager portal**  
  - Log in with password  
  - Download **staff timesheet** (Excel) for a chosen month → send to payroll  
  - Download **visitor log** (Excel) for a date range → fire safety records  

## Run the app

1. Install dependencies (use `python3 -m pip` if `pip` isn’t on your PATH):

   ```bash
   cd staff-time-tracker
   python3 -m pip install -r requirements.txt
   ```

2. (Optional) Set a manager password and secret key:

   ```bash
   export MANAGER_PASSWORD="your-secure-password"
   export SECRET_KEY="your-random-secret-key"
   ```

   If you don’t set them, the default manager password is `manager` (change this in production).

3. Start the server (runs on port **5001** by default to avoid conflict with macOS AirPlay on 5000):

   ```bash
   python3 server.py
   ```

   To use a different port: `PORT=8080 python3 server.py`

4. Open in a browser:
   - **Reception (tablet):** **http://localhost:5001**
   - **Manager portal:** **http://localhost:5001/manager**

5. On a tablet (e.g. iPad): use the same URL over your Wi‑Fi (e.g. `http://YOUR_COMPUTER_IP:5001`). In Safari, use **Share → Add to Home Screen** for an app-like experience.

## Data

- Data is stored in **data.json** (staff, entries, active clock-ins, visits).
- Reception and manager portal both use this file; no separate database.

## Files

- **index.html** – Reception UI (Staff and Visitors tabs)
- **styles.css** – Layout and tablet-friendly styles
- **app.js** – Staff/visitor logic and API calls
- **server.py** – Backend: API, visit in/out, manager auth, Excel exports
- **requirements.txt** – flask, openpyxl
