# 📊 Phonesuite Devices Report Automation

A Python automation tool to log into the Phonesuite web interface, extract SIP device data (including paginated entries), generate an Excel report, and email it automatically.

---

## 🧩 Features

- 🔐 Secure login with Selenium
- 📋 Scrapes all pages of the Devices table
- ⚠️ Prioritizes unregistered devices in output
- 📊 Exports data to Excel (`.xlsx`)
- 📧 Sends the report as an email attachment using Gmail SMTP
- 🔒 Uses `.env` for sensitive configuration

---

## 📁 Project Structure

```
phonesuite_reporting/
│
├── main.py              # Main automation script
├── emailer.py           # Optional: separates email functionality
├── .env                 # Environment variables (not committed)
├── .gitignore           # Excludes secrets and reports
├── requirements.txt     # Python dependencies
├── README.md            # This file
└── status_report.xlsx   # Output file (ignored from git)
```

---

## ⚙️ Requirements

- Python 3.8+
- Google Chrome + ChromeDriver
- Gmail account with an [App Password](https://support.google.com/accounts/answer/185833)
- Python packages:
  - `selenium`
  - `openpyxl`
  - `python-dotenv`

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## 🔧 Setup

1. **Create a `.env` file** in the root folder:

```
user_email_send=you@gmail.com
user_email_recv=recipient1@gmail.com,recipient2@gmail.com
app_pass=your_gmail_app_password
url=https://your.phonesuite.url
usern=your_phonesuite_username
pword=your_phonesuite_password
```

2. **Make sure your `.gitignore` contains:**

```
.env
status_report.xlsx

```


## 🚀 Usage

```bash
python main.py
```

This will:
1. Log in to the Phonesuite web interface
2. Scrape the Devices table (all pages)
3. Prioritize any "Unregistered" entries at the top
4. Save as `status_report.xlsx`
5. Email the report

---

## 🛡️ Security Note

- All credentials are stored in `.env` and ignored by Git.
- Do **not** commit sensitive info.
- Use a Gmail [App Password](https://support.google.com/accounts/answer/185833) instead of your actual Gmail login.

---

## 📄 License

MIT — free to use, modify, and share.