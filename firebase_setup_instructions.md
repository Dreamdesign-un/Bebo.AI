# How to fix "Authentication Failed"

The most likely reason for the authentication failure is that the sign-in methods are **disabled** in your Firebase Console.

## Steps to Enable
1. Go to the [Firebase Console](https://console.firebase.google.com/).
2. Select your project **bebo-5abef**.
3. In the left sidebar, click **Build** > **Authentication**.
4. Click **Get started** if you haven't already.
5. Click on the **Sign-in method** tab.
6. Click on **Email/Password**.
   - Toggle **Enable** switch to ON.
   - Click **Save**.
7. (Optional) click on **Google**.
   - Toggle **Enable** switch to ON.
   - Provide the support email.
   - Click **Save**.

## Troubleshooting
Reload the app and try signing up again. If it still fails, the error message in the app will now tell you exactly why (e.g., "Email/Password sign-in is not enabled...").
