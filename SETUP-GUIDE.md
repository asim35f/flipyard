# FlipYard — setup guide

About 20 minutes on a laptop. Do Part A first, then Part B, then Part C.

Files in this folder:
- `index.html` — the whole app
- `config.js` — your Firebase connection (you edit this once)
- `manifest.json`, `sw.js` — make it installable and work offline
- `icon-192.png`, `icon-512.png`, `icon-maskable.png`, `apple-touch-icon.png`, `icon.svg` — app icon
- `SETUP-GUIDE.md` — this file

---

## Part A — Firebase (about 10 minutes)

### A1. Create the project
1. Go to https://console.firebase.google.com and sign in with your Google account.
2. Click **Create a project** (or **Add project**).
3. Name it `flipyard` and click **Continue**.
4. Turn **Google Analytics off**, then click **Create project** and wait, then click **Continue**.

### A2. Create the database
1. In the left menu, open **Build → Firestore Database**.
2. Click **Create database**.
3. Location: choose **australia-southeast1 (Sydney)**. Click **Next**.
4. Choose **Start in production mode**. Click **Create**.
5. Open the **Rules** tab, delete everything there and paste this:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /cars/{carId} {
      allow read: if true;
      allow write: if request.auth != null
                   && request.auth.token.email == "owner@flipyard.app";
    }
  }
}
```

6. Click **Publish**.

What this means: anyone with the app link can **view** cars and reports, but only someone who knows the PIN can **add, edit or delete**. Firebase itself enforces this rule, so the PIN can't be bypassed by someone tampering with the app.

### A3. Turn on PIN sign-in
1. In the left menu, open **Build → Authentication** and click **Get started**.
2. Under **Sign-in method**, click **Email/Password**, switch on the first toggle (**Enable**) and click **Save**.
3. Open the **Settings** tab, then **Authorized domains**. Click **Add domain** and type `asim35f.github.io`, then click **Add**.

(You never type an email anywhere. The app uses a hidden owner account, and your 4-digit PIN works as its password.)

### A4. Copy your config
1. Click the **gear icon** next to Project Overview, then **Project settings**.
2. Scroll down to **Your apps** and click the **</>** (Web) icon.
3. Nickname: `FlipYard`. Leave Firebase Hosting **unticked**. Click **Register app**.
4. You'll see a block that starts with `const firebaseConfig = {`. Copy **only the part from `{` to `}`**, for example:

```
{
  apiKey: "AIza....",
  authDomain: "flipyard-xxxxx.firebaseapp.com",
  projectId: "flipyard-xxxxx",
  storageBucket: "flipyard-xxxxx.appspot.com",
  messagingSenderId: "1234567890",
  appId: "1:1234567890:web:abcdef"
}
```

Keep it handy for Part B, step B3. (This config isn't secret. It's normal for it to sit inside a public web page.)

---

## Part B — GitHub Pages (about 5 minutes)

### B1. Create the repository
1. Go to https://github.com and sign in as **asim35f**.
2. Click **+** (top right), then **New repository**.
3. Repository name: `flipyard`. Set it to **Public**. Click **Create repository**.

### B2. Upload the files
1. On the new empty repo page, click the link **uploading an existing file**.
2. Unzip `FlipYard.zip` on your laptop. Open the `flipyard` folder, select **all the files inside it** (not the folder itself) and drag them onto the GitHub page.
3. Scroll down and click **Commit changes**.

### B3. Put your config in config.js
1. In the repo, click `config.js`, then the **pencil icon** (Edit).
2. Find the last line: `window.FLIPYARD_CONFIG = null;`
3. Replace `null` with the `{ ... }` block you copied in A4. Keep the `;` at the end. It should look like:

```
window.FLIPYARD_CONFIG = {
  apiKey: "AIza....",
  authDomain: "flipyard-xxxxx.firebaseapp.com",
  projectId: "flipyard-xxxxx",
  storageBucket: "flipyard-xxxxx.appspot.com",
  messagingSenderId: "1234567890",
  appId: "1:1234567890:web:abcdef"
};
```

4. Click **Commit changes** (twice).

### B4. Switch on Pages
1. In the repo, open **Settings**, then **Pages** (left menu).
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Branch: **main**, folder **/ (root)**. Click **Save**.
4. Wait 1–2 minutes, then refresh. Your app is live at:

**https://asim35f.github.io/flipyard/**

---

## Part C — On your phone (2 minutes)

### C1. Install the app
- **Android (Chrome):** open the link, tap **⋮**, then **Install app** or **Add to Home screen**.
- **iPhone (Safari):** open the link, tap **Share**, then **Add to Home Screen**.

### C2. Create your PIN (first time only)
1. Open FlipYard and go to **Settings → Create PIN**.
2. Enter a 4-digit PIN twice. Editing is now unlocked on this phone.
3. Optional, for extra safety: in Firebase, go to **Authentication → Settings → User actions** and untick **Enable create (sign-up)**, then save. This stops anyone from creating new sign-in accounts.

### C3. Everyday use
- **Lock icon (top right):** tap it to lock or unlock editing. When locked, the app is view only.
- **Other people:** send them the link. They can view everything, but can't change anything without the PIN.
- **Change PIN:** go to Settings → Change PIN.
- **Offline:** the app keeps working without internet and syncs when you're back online.

---

## Updating the app later
If I send you a new `index.html`, upload it to the repo the same way (**Add file → Upload files**), commit, and you're done. Don't replace `config.js` unless you mean to. Your data stays in Firebase and is never touched by updates.

## Troubleshooting
- **"Not allowed — check Firestore rules"** when saving: redo step A2.5 and make sure you clicked **Publish**.
- **"Turn on Email/Password sign-in"**: redo step A3.2.
- **Still shows "Demo mode"**: check `config.js`. It should have no typos, the quotes should be straight `"`, and it should end with `};`. Then reopen the app.
- **Old version still showing** after an update: close the app fully and open it again (it updates on the next open).
