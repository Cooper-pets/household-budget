# Household budget

A shared budget web app for two phones. It runs on GitHub Pages, keeps its data in Firebase (free plan), and installs to the home screen like an app.

- **Joint:** shared caps (Swiggy, Zepto, Groceries, Shopping, Other) with pace against the month, daily allowance left and a projected run-out date. Bars turn amber at 80% and red at 100%.
- **Personal:** each person's salary, mandates and savings target, and what's left.
- **+ Add:** amount, category, note, date and who added it.
- **Months:** each month starts fresh; past months stay viewable with the arrows.

## One-time setup (about 10 minutes)

### 0. Turn on the website
1. This repository's **Settings > General > Danger Zone > Change visibility > Public**. GitHub Pages is free only for public repositories. The code holds no budget data or passwords.
2. **Settings > Pages**: under Build and deployment, Source **Deploy from a branch**, Branch **main** and **/ (root)**, then **Save**. After a minute the site is at https://cooper-pets.github.io/household-budget/.

### 1. Create the Firebase project
1. Go to https://console.firebase.google.com and click **Create a project**. Any name works, such as `household-budget`. Google Analytics is not needed.
2. **Build > Firestore Database > Create database.** Pick the `asia-south1 (Mumbai)` location and start in **production mode**.
3. **Build > Authentication > Get started > Email/Password**, switch it on and save.
4. **Authentication > Users > Add user**: add one for you and one for your wife, each with an email and a password. These are what you type to sign in on each phone.

### 2. Lock the data to the two of you
**Firestore Database > Rules**: paste the contents of [`firestore.rules`](firestore.rules), replace the two example emails with the two you just added, and click **Publish**.

### 3. Connect the app to Firebase
1. **Project settings (gear icon) > General > Your apps > Web (`</>`)**. Register an app; no Firebase Hosting needed.
2. Copy the `firebaseConfig` object it shows.
3. In this GitHub repository, open [`config.js`](config.js), click the pencil to edit, replace `null` with the copied object, and commit.
4. Back in Firebase, **Authentication > Settings > Authorized domains > Add domain**: `cooper-pets.github.io`.

### 4. Install on both phones
Open https://cooper-pets.github.io/household-budget/ and sign in.
- **iPhone (Safari):** Share > **Add to Home Screen**.
- **Android (Chrome):** menu > **Install app** (or Add to Home screen).

The first time it opens, tap **Load starting setup** to create the caps and mandates, then set every amount in the app.

## Notes
- Firebase config values are not secret. The data is protected by sign-in and the rules in step 2.
- Works offline: expenses added without a connection sync when the phone is back online.
- Free Firebase limits (50,000 reads and 20,000 writes a day) are far beyond what two people use.
