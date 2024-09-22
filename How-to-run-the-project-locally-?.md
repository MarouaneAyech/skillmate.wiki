# Introduction

The configuration of Firebase project in the web app is performed mainly in :
- `.firebaserc` : Ensures the correct Firebase project (e.g., "skillmate") is linked to the app.
- `firebaseConfig.js` : Contains the Firebase SDK initialization and configuration details (e.g., API keys, project ID) needed to connect the app to Firebase services like Firestore and Storage.

# Firebase configuration (for a new project)

Run the commandline : `firebase init` 

It creates these configuration files in their default state only. Here's what each file contains:
- .firebaserc: Links the local project to a specific Firebase project (chosen during initialization).
- firebase.json: Provides a basic configuration of enabled Firebase services (like hosting, Firestore, etc.).
- firestore.rules: Sets up default security rules (usually permissive for development).
- firestore.indexes.json: Empty or with basic indexing.
- database.rules.json: Default security rules for the real-time database (if activated).

# Firebase configuration (for an existing project)

### 1. Install Firebase SDK

Check if Firebsae is already installed :

In packages.json, look for firebase package

`"dependencies": {`
  `"firebase": "^X.X.X",  // Version number`
  `...`
`}`

Or

In `node_modules` folder look for firebase folder where the SDK is installed

Or 

Run the commandline : `npm list firebase`

### 2. Create Firebase Configuration File

In the configuration file `firebaseConfig.js`, check if there is the firebase configuration object whose syntax is :

![image](https://github.com/user-attachments/assets/bbd3872f-528c-4274-8d46-8a9ff419780f)

If not, you find it in the Firebase console under "Project Settings"

### 3. Install firebase CLI

Check using commandline : `firebsae --version`

If not installed

Run : `npm install -g firebase-tools`

### 4. Athenticate with firebsae account

Check if loggin in or not :

`firebase login:list`

Noamlly we get : `Logged in as projectscri2024@gmail.com`

Else

Login : `firebase login`

### 5. Choose the appropriate project

- View the list of projects

`firebase projects:list`

Normally, we get :

![image](https://github.com/user-attachments/assets/47ad068c-9402-42fa-b5ba-cc5215b3eaa0)

- Get the current project associated to the app :

`firebase use`

- Add the current project associated to the app :

`firebase use --add`



