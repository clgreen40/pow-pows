# Pow Pows — setup guide

A team tally board. Anyone with the link can see the board and send a request without an account. Only admins, who sign in, can approve requests, give pow pows, or change the team list.

It takes about 45 minutes the first time. Everything is free.

---

## Part 1: Make the database (Firebase)

1. Go to **console.firebase.google.com** and sign in with a Google account. A personal one is best.
2. Tap **Create a project**. Name it `pow-pows`. You can turn Google Analytics off. Tap **Create**.
3. **Turn on the database**
   - In the left menu, open **Build → Firestore Database** and tap **Create database**.
   - Choose a location near you, such as `nam5 (United States)`.
   - Choose **Start in production mode**, then tap **Create**.
4. **Add the security rules**
   - In Firestore, open the **Rules** tab.
   - Delete everything there and paste in the rules from the bottom of this guide.
   - Tap **Publish**.
5. **Turn on admin sign-in**
   - Open **Build → Authentication** and tap **Get started**.
   - Under **Sign-in method**, pick **Email/Password**, switch it on, and save.
6. **Create your admin login**
   - Open the **Users** tab and tap **Add user**.
   - Enter your email and choose a password.
   - Copy the **User UID** it shows. It's a long string of letters and numbers.
7. **Make yourself an admin**
   - Go back to **Firestore Database → Data**.
   - Tap **Start collection** and name it `admins`.
   - For **Document ID**, paste your User UID.
   - Add one field: name `name`, type `string`, value your first name. Then save.
   - Repeat steps 6 and 7 for each co-manager you want as an admin.
8. **Get your settings**
   - Tap the gear icon next to **Project Overview**, then **Project settings**.
   - Scroll to **Your apps** and tap the **</>** (Web) icon.
   - Name it `pow-pows`, leave Hosting unchecked, and tap **Register app**.
   - You'll see a block that starts with `const firebaseConfig = {`. Keep this page open.

## Part 2: Paste your settings into the page

Open `index.html` in any text editor. Near the bottom, find the block marked:

```
// ============ PASTE YOUR FIREBASE SETTINGS HERE ============
```

Replace each `PASTE_HERE` with the matching value from step 8, keeping the quotes. These values are safe to put on a public page: the security rules protect the data, not the settings.

If editing on a phone is a pain, you can upload the file first and edit it on GitHub (Part 3, step 4).

## Part 3: Put it online (GitHub Pages)

1. Go to **github.com** and create a free account if you don't have one.
2. Tap **+ → New repository**. Name it `pow-pows`, set it to **Public**, and tap **Create repository**.
3. Tap **uploading an existing file** (or **Add file → Upload files**). Add `index.html` and this README, then tap **Commit changes**.
4. If you didn't paste your settings yet, open `index.html` on GitHub and tap the pencil icon. Paste them in and commit.
5. Go to **Settings → Pages**. Under **Branch**, pick `main` and `/ (root)`, then tap **Save**.
6. Wait a minute or two and refresh. Your link appears at the top, something like: `https://YOUR-NAME.github.io/pow-pows/`

## Part 4: Use it

1. Open your link and tap **Admin sign in** at the bottom. Use the email and password from Part 1.
2. In the **Team roster**, add everyone's name.
3. The QR code at the bottom of the page points to your link. Tap **Download QR code** to print it.
4. On a phone, open the link and choose **Add to Home Screen** so it opens like an app.

**Adding another admin later:** repeat Part 1, steps 6 and 7.

**Removing an admin:** delete their document from the `admins` collection.

---

## Security rules (paste into Firestore → Rules)

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    function isAdmin() {
      return request.auth != null
        && exists(/databases/$(database)/documents/admins/$(request.auth.uid));
    }

    match /people/{id} {
      allow read: if true;
      allow write: if isAdmin();
    }
    match /tallies/{id} {
      allow read: if true;
      allow write: if isAdmin();
    }

    match /requests/{id} {
      allow read, update, delete: if isAdmin();
      allow create: if request.resource.data.keys().hasOnly(['personId', 'reason', 'from', 'at'])
        && request.resource.data.personId is string
        && request.resource.data.personId.size() < 40
        && request.resource.data.reason is string
        && request.resource.data.reason.size() > 0
        && request.resource.data.reason.size() <= 280
        && (!('from' in request.resource.data)
            || (request.resource.data.from is string && request.resource.data.from.size() <= 40))
        && request.resource.data.at == request.time;
    }

    match /admins/{uid} {
      allow read: if request.auth != null && request.auth.uid == uid;
      allow write: if false;
    }
  }
}
```

---

**Good to know**

- Anyone with the link can see names and reasons, so keep them friendly and use first names.
- Requests are anonymous unless someone types their name. Since anyone can send one, an occasional junk request is possible; just tap **Deny**.
- Firebase's free plan is far more than a team board needs.
