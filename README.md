# Portfolio

Static portfolio hosted on GitHub Pages.

- `index.html`  public site
- `admin.html`  admin page (footer "Admin" link): edit all content, see visitors + approximate location
- `config.js`   the only place for Firebase config + ownerUid (read by both pages)
- `firestore.rules`  Firestore rules (admin.html shows a ready version with your UID)

Setup: open `/admin.html`, paste your `firebaseConfig`, sign in, then copy the config.js text and rules it shows.
