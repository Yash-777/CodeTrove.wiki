
```
file:///D:/Learn_Train/CodeTrove/profiles/generate-xlsx.js:1
const fs = require('fs');
           ^

ReferenceError: require is not defined in ES module scope, you can use import instead
This file is being treated as an ES module because it has a '.js' file extension and 'D:\Learn_Train\CodeTrove\package.json' contains "type": "module". To treat it as a CommonJS script, rename it to use the '.cjs' file extension.
```

----

```
PS D:\Learn_Train\CodeTrove> npm install -g firebase-tools

added 671 packages in 46s
PS D:\Learn_Train\CodeTrove> firebase login
i  The Firebase CLI’s MCP server feature can optionally make use of Gemini in Firebase. Learn more about Gemini in Firebase and how it uses your data: https://firebase.google.com/docs/gemini-in-firebase#how-gemini-in-firebase-uses-your-data
✔ Enable Gemini in Firebase features? Yes

i  Firebase optionally collects CLI and Emulator Suite usage and error reporting information to help improve our products. Data is collected in accordance with Google's privacy policy (https://policies.google.com/privacy) and is not used to identify you.
✔ Allow Firebase to collect CLI and Emulator Suite usage and error reporting 
information? Yes

i  To change your preferences at any time, run `firebase logout` and `firebase login` again.

Visit this URL on this device to log in:
https://accounts.google.com/o/oauth2/auth?client_id=***.apps.googleusercontent.com&scope=email%20openid%20https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcloudplatformprojects.readonly%20https%3A%2F%2Fwww.googleapis.com%2Fauth%2Ffirebase%20https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcloud-platform&response_type=code&state=230521109&redirect_uri=http%3A%2F%2Flocalhost%3A9005

Waiting for authentication...

+  Success! Logged in as yashwanth.merugu@gmail.com
PS D:\Learn_Train\CodeTrove> firebase --version
15.32.0
PS D:\Learn_Train\CodeTrove> firebase emulators:start --only firestore
!  Could not find config (firebase.json) so using defaults.
i  emulators: Shutting down emulators.

Error: firebase-tools no longer supports Java version before 21. Please install a JDK at version 21 or above to get a compatible runtime.

PS D:\Learn_Train\CodeTrove> java -version
openjdk version "11" 2018-09-25
OpenJDK Runtime Environment 18.9 (build 11+28)
OpenJDK 64-Bit Server VM 18.9 (build 11+28, mixed mode)
```

<img width="1267" height="824" alt="image" src="https://github.com/user-attachments/assets/4d488af4-721a-4392-b1a6-7455cf9aa35e" />

Woohoo!
Firebase CLI Login Successful
You are logged in to the Firebase Command-Line interface. You can immediately close this window and continue using the CLI.
<img width="644" height="307" alt="image" src="https://github.com/user-attachments/assets/5a848743-c4e0-46ad-84fd-f9087d4698e6" />

```
S D:\Learn_Train\CodeTrove> firebase emulators:start --only firestore
!  Could not find config (firebase.json) so using defaults.
i  emulators: Shutting down emulators.

Error: firebase-tools no longer supports Java version before 21. Please install a JDK at version 21 or above to get a compatible runtime.
PS D:\Learn_Train\CodeTrove> firebase init emulators

     ######## #### ########  ######## ########     ###     ######  ########
     ##        ##  ##     ## ##       ##     ##  ##   ##  ##       ##
     ######    ##  ########  ######   ########  #########  ######  ######
     ##        ##  ##    ##  ##       ##     ## ##     ##       ## ##
     ##       #### ##     ## ######## ########  ##     ##  ######  ########

You're about to initialize a Firebase project in this directory:

  D:\Learn_Train\CodeTrove

✔ Are you ready to proceed? Yes

=== Project Setup

First, let's associate this project directory with a Firebase project.
You can create multiple project aliases by running firebase use --add, 

✔ Please select an option: Use an existing project
✔ Select a default Firebase project for this directory: node-firestore-service 
(node-firestore-service)

=== Emulators Setup
? Which Firebase emulators do you want to set up? Press Space to select emulators, then 
? Which Firebase emulators do you want to set up? Press Space to select emulators, then 
? Which Firebase emulators do you want to set up? Press Space to select emulators, then 
? Which Firebase emulators do you want to set up? Press Space to select emulators, then 
✔ Which Firebase emulators do you want to set up? Press Space to select emulators, then 
Enter to confirm your choices. 

=== Agent Skills Setup
If you are using an AI coding agent, Firebase Agent Skills make it an expert at Firebase.
✔ Would you like to install agent skills for Firebase? Yes
i  Installing Agent skills in the background...
+  Agent skills installation started

+  Wrote configuration info to firebase.json
+  Wrote project information to .firebaserc

+  Firebase initialization complete!
(node:26200) [DEP0190] DeprecationWarning: Passing args to a child process with shell option true can lead to security vulnerabilities, as the arguments are not escaped, only concatenated.
(Use `node --trace-deprecation ...` to show where the warning was created)
DeprecationWarning: Passing args to a child process with shell option true can lead to security vulnerabilities, as the arguments are not escaped, only concatenated.
    at normalizeSpawnArguments (node:child_process:616:15)
    at spawn (node:child_process:755:13)
    at installAgentSkills (C:\Softwares\nvm-noinstall\v24.0.0\node_modules\firebase-tools\lib\agentSkills.js:39:53)
    at Object.actuate (C:\Softwares\nvm-noinstall\v24.0.0\node_modules\firebase-tools\lib\init\features\agentSkills.js:25:47)
    at init (C:\Softwares\nvm-noinstall\v24.0.0\node_modules\firebase-tools\lib\init\index.js:105:25)
    at async Command.initAction [as actionFn] (C:\Softwares\nvm-noinstall\v24.0.0\node_modules\firebase-tools\lib\commands\init.js:232:5)
    at async C:\Softwares\nvm-noinstall\v24.0.0\node_modules\firebase-tools\lib\command.js:280:28

PS D:\Learn_Train\CodeTrove> firebase emulators:start --only firestore
i  emulators: Shutting down emulators.

Error: No emulators to start, run firebase init emulators to get started.
```

I have added a Firestore emulator configuration to `firebase.json` with port 8080 and dev UI on port 4000. Now run: `firebase emulators:start --only firestore`

```json
{
  "emulators": {
    "firestore": {
      "port": 8080
    },
    "ui": {
      "enabled": true,
      "port": 4000
    },
    "singleProjectMode": true
  }
}
```
