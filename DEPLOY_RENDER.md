# Render pe deploy (step by step)

1. Is folder ko GitHub repo me push karo (ya zip upload karo).
2. Render dashboard → New → Web Service → repo select karo.
3. Settings:
   - Runtime: Python 3
   - Build Command: pip install -r requirements.txt
   - Start Command: python ui_server.py --host 0.0.0.0 --no-browser
4. Environment Variables add karo (zaroori):
   - CRAFTLAND_USER = tumhara_username
   - CRAFTLAND_PASS = strong_password
   - PYTHON_VERSION = 3.12.3
5. Deploy karo. Health check path: /
6. Login page pe CRAFTLAND_USER / CRAFTLAND_PASS se login karo.

Notes:
- Render PORT khud set karta hai, code usi pe bind karta hai.
- Free plan me filesystem temporary hai: accounts.json, banned_uids.json, likes_stats.json restart pe reset ho sakte hain. Persistent data chahiye to paid plan + Persistent Disk lo, aur uska mount path BASE_DIR ke equivalent pe rakho.
- proxies.txt aur accounts.json ko git me mat daalo (credentials hote hain). Inhe UI se upload karo ya Render ke secret files me rakho.
- Local chalane ke liye: pip install -r requirements.txt, phir python ui_server.py (Windows: run_ui.bat).
