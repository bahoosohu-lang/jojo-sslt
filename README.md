# Jojo Secondary School License Test (installable app)
1. Upload ALL files in this zip to one folder on an HTTPS host (GitHub Pages, Netlify or Firebase Hosting).
2. Open the link in Chrome on Android, menu, "Install app". iPhone: Safari, Share, "Add to Home Screen".
Admin login: same as your pattern app. Change it before giving the app to students.

Firebase rules to add (same style as your existing ones):
match /sl_candidates/{id} { allow read, write: if true; }
match /sl_messages/{id} { allow read, write: if true; }
match /sl_settings/{id} { allow read, write: if true; }
These rules are open to anyone on the internet; tighten them before storing real student data.
