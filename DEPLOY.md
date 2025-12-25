# How to Publish Your App to Firebase

Since I have already configured your project, you just need to run a few commands in your terminal.

## Step 1: Login to Firebase
This connects your computer to your Google account.
```powershell
npx firebase login
```
*   It will ask for permission → Type `Y` and press Enter.
*   A browser window will open → Login with your Google account.
*   Wait for "Success! Logged in as..." in the terminal.

## Step 2: Build the App
Create the final version of your website (I already did this, but good to know).
```powershell
npm run build
```

## Step 3: Deploy (Publish)
Upload your files to the internet.
```powershell
npx firebase deploy
```

## Success!
After it finishes, the terminal will show you a **Hosting URL** (e.g., `https://bebo-5abef.web.app`).
Click that link to see your live website!
