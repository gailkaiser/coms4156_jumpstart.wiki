## Authorizing your application to use Google's API for account management

This guide details how to retrieve a client_secrets.json file which will inform Google to authorize sign-in through your account. This guide should be followed with the devops account. The client_secrets.json file must be accessible in your application's repository, but it should be kept private.

### The Guide
1. Navigate to [https://console.developers.google.com/](https://console.developers.google.com/). Sign-in with your devops Google account.
2. In the 'Credentials' tab, select 'create' to create a project.
3. Fill in the respective fields and then click on 'create'.
4. After your project has been created, navigate to the 'Oauth consent screen'. Fill in the following fields:
  - [email address]: (your account's email address)
  - [product name shown to users]: (whatever you want to call your ImHere implementation)
  - [homepage URL]: (optional)
  - [product logo URL]: (optional)
  - [privacy policy URL]: http://localhost:4156/oauth/callback
  - [terms of service URL]: (optional)
10. In the Library tab, select 'Drive API' under Google Apps APIs.
11. 