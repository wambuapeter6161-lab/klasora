KLASORA School System V4

## GitHub sign-in

GitHub sign-in is for existing school accounts. Users must first sign in with their usual account, open **My Profile**, and choose **Link GitHub account**. They can then select **Continue with GitHub** on the login screen and enter their school code and account type. A GitHub identity without a linked school profile cannot access school data.

Before deploying, enable **GitHub** under Firebase Console → Authentication → Sign-in method. Create a GitHub OAuth App, use the callback URL shown by Firebase as its Authorization callback URL, then enter the GitHub OAuth client ID and secret in Firebase. Add the deployed app's domain to Firebase Authentication's authorized domains. Keep the OAuth secret in Firebase configuration only; never put it in this repository or browser code.

