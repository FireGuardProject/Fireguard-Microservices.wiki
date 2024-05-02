# Firestore Firebase Database Setup Guide for Python Projects Using Poetry and GitHub Actions 🚀

This comprehensive guide details the setup of Firestore for a Python project managed with Poetry, including the secure handling of credentials for both local development and GitHub Actions integration, and creating a service account with specific roles.

## Step 1: Create a Google Account 🌐

1. **Sign Up for Google**
   - If you don't have a Google account, create one at [Google Accounts](https://accounts.google.com/SignUp).
   - Follow the setup instructions 📋.

## Step 2: Create a Firebase Project 🔥

1. **Navigate to Firebase Console**
   - Go to the [Firebase Console](https://console.firebase.google.com/).
   - Log in with your Google account.

2. **Create a New Project**
   - Click "Add project".
   - Provide a project name and agree to the Firebase terms 📄.

## Step 3: Create and Download Firebase Service Account Key 🔑

1. **Add a Web App**
   - Choose the web icon to add a web app (used for connection settings).
   - Name your web app for identification.

2. **Create a Service Account with Specific Roles**
   - In the Firebase console, navigate to "Project Settings" → "Service accounts".
   - Click "Create Service Account".
   - Enter a name for your service account and description.
   - Click "Create".
   - In the "Grant this service account access to project" section, assign the roles:
     - **Cloud Datastore User** - Provides access to perform administrative tasks on Cloud Datastore and Firestore databases.
     - **Firestore Service Agent** - Allows the service account to act on behalf of Firebase.
   - Click "Continue" and then "Done".
   - Click "Generate new private key", then confirm by clicking "Generate Key".
   - This downloads a JSON file, your service account key 🗂️.

## Step 4: Encode and Store Your Service Account Key 🛡️

1. **Encode Your Firebase Service Account Key**
   - Windows:
     ```cmd
     certutil -encode serviceAccountKey.json encoded_key.txt
     ```
   - Unix/Linux/Mac:
     ```bash
     base64 serviceAccountKey.json > encoded_key.txt
     ```
   - Open `encoded_key.txt` and copy the encoded string.

2. **Create a `.env` File for Local Development**
   - In your project root, create a `.env` file.
   - Add the encoded Firebase service account key:
     ```
     FIREBASE_SERVICE_ACCOUNT_BASE64=<paste-your-encoded-key-here>
     ```

3. **Set Up `python-decouple` to Manage Environment Variables**
   - Add `python-decouple` to your Poetry managed environment:
     ```bash
     poetry add python-decouple
     ```
   - Modify your Python script to use `config` from `decouple`:
     ```python
     from decouple import config
     import firebase_admin
     from firebase_admin import credentials, firestore
     import base64

     # Decode the Firebase service account key
     key_json = base64.b64decode(config('FIREBASE_SERVICE_ACCOUNT_BASE64'))
     cred = credentials.Certificate(key_json)

     firebase_admin.initialize_app(cred)

     db = firestore.client()
     ```

## Step 5: Configure Firestore and GitHub Actions 📚

1. **Enable Firestore**
   - In the Firebase console, under "Firestore Database", click "Create database" and follow the setup instructions 🖱️.

2. **Configure Security Rules**
   - Set up initial Firestore security rules:
     ```plaintext
     service cloud.firestore {
       match /databases/{database}/documents {
         match /{document=**} {
           allow read, write: if false; // Adjust as necessary.
         }
       }
     }
     ```

3. **Modify GitHub Actions Workflow**
   - Update your GitHub Actions workflow to include environment variables
     where `x` is appropriate versions, replace accordingly (example pipeline):
     ```yaml
     jobs:
       build:
         runs-on: ubuntu-latest
         steps:
         - uses: actions/checkout@v`x`
         - name: Set up Python
           uses: actions/setup-python@v`x`
           with:
             python-version: '3.`x`'
         - name: Install Dependencies
           run: poetry install
         - name: Run Scripts
           env:
             FIREBASE_SERVICE_ACCOUNT: ${{ secrets.FIREBASE_SERVICE_ACCOUNT }}
           run: poetry run python your_script.py
     ```

## Helpful Links 🌍

- [Firestore Documentation](https://firebase.google.com/docs/firestore)
- [Firebase Console](https://console.firebase.google.com/)
- [Poetry Documentation](https://python-poetry.org/docs/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)

This guide ensures that your Firestore integration is secure for both local and CI/CD environments, using best practices for managing sensitive credentials.
