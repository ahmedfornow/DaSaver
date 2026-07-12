# DaSaver — Firebase Setup

You have one file: **dasaver.html**. It won't work until you connect it to a free Firebase project. This takes about 10 minutes, once. Follow in order.

---

## 1. Create the Firebase project

1. Go to **https://console.firebase.google.com** and sign in with your Google account.
2. Click **Add project** (or **Create a project**).
3. Name it `dasaver` (or anything). Click **Continue**.
4. On the Google Analytics step, toggle it **off** — you don't need it. Click **Create project**.
5. Wait for it to finish, then click **Continue**.

---

## 2. Register the web app + copy your config

1. On the project home, click the **web icon** `</>` ("Add app").
2. App nickname: `DaSaver`. **Do not** check "Firebase Hosting" for now. Click **Register app**.
3. You'll see a code block with a `firebaseConfig = { ... }` object. **Copy that whole object.**
4. Open **dasaver.html** in any text editor. Near the top of the `<script>`, find:

   ```js
   const firebaseConfig = {
     apiKey: "PASTE_API_KEY",
     ...
   };
   ```

5. Replace the entire placeholder object with the one you copied. Save the file.
6. Back in Firebase, click **Continue to console**.

---

## 3. Turn on the login methods

1. Left sidebar → **Build → Authentication** → **Get started**.
2. On the **Sign-in method** tab, enable two providers:
   - **Email/Password** → click it → toggle **Enable** (leave the passwordless option off) → **Save**.
   - **Google** → click it → toggle **Enable** → pick a support email → **Save**.

---

## 4. Create the database

1. Left sidebar → **Build → Firestore Database** → **Create database**.
2. Choose a location near you (e.g. `eur3` or one in the Middle East). Click **Next**.
3. Select **Start in production mode**. Click **Create**. (We set the rules in the next step.)

---

## 5. Lock the data to each user (important)

This makes it so every person can only ever read/write their own entries.

1. In **Firestore Database**, open the **Rules** tab.
2. Delete what's there and paste this exactly:

   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /entries/{id} {
         allow read, delete: if request.auth != null && resource.data.uid == request.auth.uid;
         allow create: if request.auth != null && request.resource.data.uid == request.auth.uid;
       }
       match /users/{uid} {
         allow read, write: if request.auth != null && request.auth.uid == uid;
       }
     }
   }
   ```

3. Click **Publish**.

---

## 6. Authorize where you'll open the app

Firebase only allows sign-in from domains you list.

1. **Authentication → Settings → Authorized domains.**
2. `localhost` is already there (works if you run a local server).
3. When you host the file somewhere (Netlify, GitHub Pages, your own domain, etc.), come back and click **Add domain** with that address — otherwise Google sign-in will error with "unauthorized-domain".

---

## 7. Run it

- **Simplest:** double-click `dasaver.html` to open in your browser. Email/password sign-up works immediately. *(Google sign-in may not work from a raw `file://` page — if so, use a quick local server below, or host it.)*
- **Local server (recommended):** in the file's folder run one of:
  - `python3 -m http.server 5173` → open `http://localhost:5173/dasaver.html`
  - or `npx serve`
- **Share with friends:** drag the file onto **https://app.netlify.com/drop** for a free public URL, then add that URL to Authorized domains (step 6). Send them the link — each person signs up with their own account and sees only their own data.

---

## Cost

Firebase's free **Spark** plan is far more than enough for you and a handful of friends. No card required. You'd have to be doing tens of thousands of operations a day to approach the limits.

---

## If something breaks

- **"unauthorized-domain"** on Google sign-in → add the domain in step 6.
- **"Missing or insufficient permissions"** → re-check the rules in step 5 are published.
- **"The query requires an index"** (may appear on the Today or Reports screen the first time) → the error text includes a link. Click it, then click **Create index** in the Firebase console, wait ~1 minute for it to build, and reload the app. This is a normal one-time step for the day filter.
- **Blank screen / "Almost there" card** → your config in step 2 wasn't pasted correctly.
- Anything else → tell me the exact error text and I'll sort it.
