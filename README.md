# Tours & Travellers Booking System

**Download the complete project:** [Tours-And-Travellers-Booking-Source.zip](Tours-And-Travellers-Booking-Source.zip). Extract the archive before following the setup commands.

An academic team project for browsing tour packages, submitting bookings, and viewing or managing booking records. Built with Python, Flask, MySQL, HTML, CSS, and JavaScript.

## Run locally

1. Extract the source archive if you downloaded the packaged copy. Open the source folder in your terminal.
2. Create and activate a Python virtual environment, then run `python -m pip install -r requirements.txt`.
3. Import `database/database.sql` into a fresh, disposable local MySQL database. The script drops and recreates its tables.
4. Set `MYSQL_HOST`, `MYSQL_USER`, and `MYSQL_PASSWORD` to your local MySQL settings. Set a random `FLASK_SECRET_KEY` for a stable local session. On Windows PowerShell, the syntax is `$env:MYSQL_PASSWORD = "your-local-password"`. See `.env.example` for all setting names.
5. Run `python fix_current_app.py` and open `http://127.0.0.1:5000`. Register a local account through the app.

The payment screens require your own Razorpay test credentials. Use this project as a local classroom demo. The legacy authentication stores passwords in plaintext and needs password hashing and CSRF protection before deployment. Do not use real customer credentials or payment data with the demo.
