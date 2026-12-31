# Teambook (PWA)

A progressive web application for tracking petty cash, photographing/scanning receipts, generating client-side PDF documents, managing expense claims, and syncing with Google Sheets.

---

## 🚀 How to Host on GitHub Pages

### Option A: Automatic via GitHub Actions (Recommended)
1. In your GitHub repository, go to **Settings** > **Pages**.
2. Under **Build and deployment** > **Source**, choose **GitHub Actions**.
3. Push to `main` (or run **Actions** > **Deploy to GitHub Pages**).
4. The live site will be published at:  
   `https://<your-username>.github.io/<repo-name>/`

### Option B: Deploy from Branch
1. In your GitHub repository, go to **Settings** > **Pages**.
2. Under **Build and deployment** > **Source**, select **Deploy from a branch**.
3. Set the branch to **`main`** (or `master`) and folder to **`/ (root)`**, then click **Save**.

---

## 📊 Google Sheets Apps Script Setup

The app connects to a Google Sheet via Google Apps Script for persistent transaction records, and receipts delivered by email.

### 1. Create the Sheet & Apps Script
1. Open [Google Sheets](https://sheets.new) and name it **Teambook**.
2. Go to **Extensions** > **Apps Script**.
3. Paste your Apps Script code in the editor and click **Save**.

### 2. Run Setup
1. In the function dropdown, select **`setup`** and click **Run**.
2. Review and grant Google permissions.

### 3. Deploy Web App
1. Click **Deploy** > **New deployment**.
2. Select type: **Web app** (gear icon).
3. Set:
   - **Execute as**: `Me`
   - **Who has access**: `Anyone`
4. Click **Deploy** and copy the **Web app URL** (`.../exec`).

### Light and dark mode

The app follows the device. The sun/moon button in the header switches it; switching back to what the device uses makes it follow the device again.

### Usernames

To set the name for the manager key or the expense user key, type it in the Setup tab beside the key (**C6** manager, **C7** expense user). The app shows that name and stops the person changing it. Leave the cell empty to let them type their own.

### Staff logins

In the Setup tab, add one row per person from row 13: **name**, **login key** (8 or more characters) and **Yes/No** for recording expenses. Running `setup` fills in missing keys. Each person enters the script address and their own key in the app's Settings. Names must be different from each other.

Staff see a **Team** screen: check in and out, overtime, extra tasks and leave requests. The manager approves or declines leave there.

### Receipts by email

Receipts are not stored in Drive. The script emails each PDF to the address in the Setup tab (B5) with the subject `[Teambook <Company>] ...`.

In Outlook on the web, add one folder per company and a rule for each: **subject includes** `[Teambook <Company>]` → **move to** that folder. A new company needs its own rule.

### 4. Connect the App
1. Open your hosted Teambook app.
2. Tap **Settings** (top right).
3. Enter your **Script address** (`.../exec`) and your **Access key** (Manager key or User key from the Setup sheet).
4. Tap **Test connection**, then **Save settings**.
