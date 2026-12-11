# UCMS
UMUSEKE CHOIR MANAGEMENT SYSTEM
# Student Registration and Log Information System

This starter project uses:
- Kivy for the desktop user interface
- Flask for the API/backend
- MySQL for permanent record storage

## Fields
- Name
- RegNumber
- Gender: OM / OF
- Preference: AI / Mobile / Jewelry

The log table displays Name, RegNumber, Gender, Preference and Date.

## 1. Create the MySQL database
1. Open MySQL Workbench or phpMyAdmin.
2. Open `database/schema.sql`.
3. Execute the SQL script.
4. If your MySQL root account has a password, set it in the environment before starting Flask.

Windows Command Prompt example:
```bat
set DB_HOST=localhost
set DB_USER=root
set DB_PASSWORD=YOUR_MYSQL_PASSWORD
set DB_NAME=student_registration
```

## 2. Install backend packages
Open a terminal in the project folder:
```bash
cd backend
python -m venv venv
```
Activate the environment:
- Windows: `venv\\Scripts\\activate`
- macOS/Linux: `source venv/bin/activate`

Then run:
```bash
pip install -r requirements.txt
python app.py
```
Keep this terminal open. Flask runs at `http://127.0.0.1:5000`.

## 3. Install and run Kivy frontend
Open a second terminal:
```bash
cd frontend
python -m venv venv
```
Activate it, then run:
```bash
pip install -r requirements.txt
python main.py
```

## 4. How it works
1. Enter Name and RegNumber.
2. Select Gender (OM or OF).
3. Select Preference (AI, Mobile or Jewelry).
4. Press SAVE INFORMATION.
5. The Kivy app sends the data to Flask.
6. Flask inserts the record into MySQL.
7. The log table reloads and displays saved records.

## Important
- Start MySQL first.
- Start Flask before opening the Kivy app.
- `127.0.0.1` works when Kivy and Flask run on the same computer.
- For a phone or another computer, change `API_URL` in `frontend/main.py` to the computer's LAN IP and configure the firewall.
- This is a learning/demo starter. Add authentication, HTTPS, access controls and production deployment settings before real-world use.
