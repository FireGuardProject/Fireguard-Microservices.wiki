# Firestore Firebase Database Setup Guide for Python Projects Using Poetry and GitHub Actions

This guide covers the setup of Firestore for a Python project managed with Poetry, with additional steps to integrate into GitHub Actions securely.

## Step 1: Create a Google Account

1. **Sign Up for Google**
   - If you don't have a Google account, create one at [Google Accounts](https://accounts.google.com/SignUp).
   - Follow the setup instructions.

## Step 2: Create a Firebase Project

1. **Navigate to Firebase Console**
   - Go to the [Firebase Console](https://console.firebase.google.com/).
   - Log in with your Google account.

2. **Create a New Project**
   - Click "Add project".
   - Provide a project name and agree to the Firebase terms.

## Step 3: Register Your Project as a Web App

1. **Add a Web App**
   - Choose the web icon to add a web app (used for connection settings).
   - Name your web app for identification.

2. **Download Firebase Config**
   - Note the Firebase config details provided after registration.

## Step 4: Configure GitHub Actions

1. **Encode Your Firebase Service Account Key**
   - Obtain your Firebase service account key file (`serviceAccountKey.json`).
   - Encode this file in base64 format using a tool or command line:
     ```bash
     base64 serviceAccountKey.json
     ```
   - Copy the encoded string.

2. **Store Encoded Key as a Secret in GitHub**
   - Go to your repository settings in GitHub.
   - Navigate to "Secrets" and click "New repository secret".
   - Name your secret (e.g., `FIREBASE_SERVICE_ACCOUNT`) and paste the encoded string as the value.

## Step 5: Set Up Firebase in Your Python Project with Poetry

1. **Add Firebase SDK**
   - Add `firebase-admin` to your project using Poetry:
     ```bash
     poetry add firebase-admin
     ```

2. **Initialize Firebase in Python**
   - Modify your Python code to initialize Firebase using the encoded secret from GitHub Actions:
     ```python
     import firebase_admin
     from firebase_admin import credentials, firestore
     import base64
     import os

     # Decode the Firebase service account key
     key_json = base64.b64decode(os.environ['FIREBASE_SERVICE_ACCOUNT'])
     cred = credentials.Certificate(key_json)

     firebase_admin.initialize_app(cred)

     db = firestore.client()
     ```

## Step 6: Configure Firestore and GitHub Actions

1. **Enable Firestore**
   - In the Firebase console, under "Firestore Database", click "Create database" and follow the setup instructions.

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
   - Update your GitHub Actions workflow to include environment variables:
     ```yaml
     jobs:
       build:
         runs-on: ubuntu-latest
         steps:
         - uses: actions/checkout@v2
         - name: Set up Python
           uses: actions/setup-python@v2
           with:
             python-version: '3.x'
         - name: Install Dependencies
           run: poetry install
         - name: Run Scripts
           env:
             FIREBASE_SERVICE_ACCOUNT: ${{ secrets.FIREBASE_SERVICE_ACCOUNT }}
           run: poetry run python your_script.py
     ```

## Helpful Links

- [Firestore Documentation](https://firebase.google.com/docs/firestore)
- [Firebase Console](https://console.firebase.google.com/)
- [Poetry Documentation](https://python-poetry.org/docs/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)

This guide facilitat
