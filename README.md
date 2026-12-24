# Al Nadhafa Aldhahabia Cleaning Services - Website (Python / Flask)

Same website, now powered by Python. Bilingual (English / Arabic), responsive, secure quote form.

## Run it on your computer (VS Code)
1. Install Python 3.10 or newer from python.org (tick "Add python.exe to PATH").
2. In VS Code: File > Open Folder > `alnadhafa-flask`. Open the terminal with Ctrl + `
3. Create a private Python environment (one time):
       python -m venv venv
       venv\Scripts\activate          (Windows)
       source venv/bin/activate       (Mac / Linux)
4. Install the parts (one time):
       pip install -r requirements.txt
5. Start the site:
       python app.py
6. Open http://localhost:5000 in your browser. Stop with Ctrl + C.

Run the safety tests any time:  `python tests/test_site.py`

## Put it online
1. Copy `.env.example` to `.env`; set APP_ENV=production, SITE_URL, CSRF_SECRET, SMTP details, TRUST_PROXY=1.
   (add the line `APP_ENV=production` - the example file uses NODE_ENV, which also works)
2. On your server run:  `gunicorn -w 2 -b 127.0.0.1:8000 app:app`  (keep it alive with systemd or supervisor)
3. Put Nginx (or Cloudflare) in front for HTTPS (free Let's Encrypt certificate) and gzip compression.
4. Enquiries are saved in `data/enquiries.jsonl` and emailed if SMTP is set.

## Files
    app.py               the server: security headers, CSRF, rate limits, form handling (fully commented)
    requirements.txt     Python packages
    public/              the website itself (HTML, CSS, JS, images) - unchanged
    tests/test_site.py   automatic security checks
    data/                saved enquiries (private, never served)

## Security included
CSP + HSTS + nosniff + frame protection + Permissions-Policy, signed CSRF tokens (HttpOnly, SameSite=Strict),
Origin check, rate limits (240/min general, 5/hour on the form), 8 KB request cap, server-side validation and
cleaning, honeypot + timing bot trap, hidden/private files blocked, no technical errors shown to visitors.

## Before launch - please confirm (edit public/index.html)
- Domain: www.alnadhafallc.com vs alnadhafa.com (your two cards differ)
- Office: 805-14 (cards) vs A-58 (door sign)
- Services: remove "Disinfection" / "Tanks & containers" if not on your licence
