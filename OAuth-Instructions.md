# Google
1. Create OAuth Credentials
   1. Go to the [Google Cloud Console](https://console.developers.google.com/projectcreate) and create a new project 
   1. Go to the [Google Cloud Console Credentials](https://console.developers.google.com/apis/credentials) page
   1. Click Create Credenitals
   1. Click OAuth Client ID
   1. Select Web Application
   1. Leave the name default or change it
   1. Set the **Authorized JavaScript origins** to be the full url of your site.  It must be https. For Example, https://portal.teamXXX.org
   1. Set the **Authorized redirect URIs** to the full url of your site with "/oauth" at the end.  For Example, https://portal.teamXXX.org/oauth/google
   1. Click create
   1. Copy your Client ID and Client Secret and input on the Login Settings Page
1. Set up [OAuth Consent Screen](https://console.developers.google.com/apis/credentials/consent)
   1. Set **Application Type** to public
   1. Set the **Application Name**
   1. Upload your team logo for the **Application Logo**
   1. Select your *Support Email**
   1. Input your **Application Homepage link**, **Application Privacy Policy link**, **Application Terms of Service link**
1. **Google Plus API is deprecated and no longer needed**
1. Test Login
   1. Update the local admin account with a real email address attached to a google account OR use another user if able.
   2. Try logging in.  First time logins will present the authorization and consent screen.
# Facebook
1. Go to the [Facebook Developers Console](https://developers.facebook.com/apps) page 
1. Click Add a New App
1. Name it anything and add a contact email
1. Click Create App ID
1. Go to Basic Settings (https://developers.facebook.com/apps/**APPID**/settings/basic/)
1. Copy your App ID and App Secret and input on the Login Settings Page
1. Fill in the listed input fields
   1. Display Name
   1. Contact Email
   1. Privacy Policy URL
   1. Terms of Service URL
   1. App Icon
   1. Business Use (should select Support my own Business)
   1. Site URL (At the bottom of the page)
1. Click Save
1. Add Facebook Login
   1. Click Products +
   1. Select **Set Up Facebook Login**
   1. Select **WWW**
   1. Input your **Site URL**
   1. Click **Save** and **Continue**
   1. Click **Facebook Login Settings** (https://developers.facebook.com/apps/APPID/fb-login/settings/)
   1. Make sure the following are enabled: **Client OAuth Login**, **Web OAuth Login**, **Enforce HTTPS**, **Use Strict Mode for Redirect URIs**
   1. Set the **Valid OAuth Redirect URIs** to the full url of your site with "/oauth" at the end.  For Example, https://portal.teamXXX.org/oauth/facebook
1. Test Login
   1. Update the local admin account with a real email address attached to a Facebook account OR use another user if able.
   2. Try logging in.  First time logins will present the authorization and consent screen.
# Microsoft
1. Go to the [Microsoft Developers Console](https://apps.dev.microsoft.com/?mkt=en-us#/appList)
1. Click **Add an App**
1. Create a name and click continue.  DO NOT select guided setup.
1. Copy your Application ID and input on the Login Settings Page
1. Click **Generate New Password**
1. Copy your Application Password and input on the Login Settings Page
1. Click **Add Platform** and select **Web**
1. Set the **Redirect URLs** to the full url of your site with "/oauth" at the end.  For Example, https://portal.teamXXX.org/oauth/microsoft
1. Click **Add** nest to Delegated Permissions under Microsoft Graph Permissions
1. Select **email**, **openid**, **profile** from list
1. Input the following under Profile: **Logo**, **Home page URL**, **Terms of Service URL**, **Privacy Statement URL**
1. Click Save
1. Test Login
   1. Update the local admin account with a real email address attached to a Microsoft account OR use another user if able.
   2. Try logging in.  First time logins will present the authorization and consent screen.
# Amazon 
1. Go to the [Amazon Developers Console](https://developer.amazon.com/settings/console/securityprofile/overview.html)
1. Create a security profile
   * https://developer.amazon.com/docs/login-with-amazon/register-web.html#create-a-new-security-profile
1. Go to **Web Settings**
1. Copy your Client ID and Client Secret and input on the Login Settings Page
1. Set the **Allowed Origins** to the full url of your site
1. Set the **Allowed Return URLs** to the full url of your site with "/oauth" at the end.  For Example, https://portal.teamXXX.org/oauth/amazon
1. Click Save
1. Test Login
   1. Update the local admin account with a real email address attached to a Amazon account OR use another user if able.
   2. Try logging in.  First time logins will present the authorization and consent screen.
# Github 
1. Go to the [Github Developers Console](https://github.com/settings/developers)
1. Create a new OAuth App
1. Set the **Authorization callback URL** to the full url of your site with "/oauth" at the end.  For Example, https://portal.teamXXX.org/oauth/github
1. Copy your Client ID and Client Secret and input on the Login Settings Page
1. Click Save
1. Test Login
   1. Update the local admin account with a real email address attached to a Amazon account OR use another user if able.
   2. Try logging in.  First time logins will present the authorization and consent screen.
# Discord
1. Go to the [Discord Developers Portal](https://discordapp.com/developers/applications/)
1. Create a new Application
1. Add a name and click  Create
1. Copy your Client ID and Client Secret and input on the Login Settings Page
1. Click OAuth2 and click Add Redirect
1. Set the **Redirect URL** to the full url of your site with "/oauth" at the end.  For Example, https://portal.teamXXX.org/oauth/discord
1. Click Save
1. Test Login
   2. Try logging in.  First time logins will present the authorization and consent screen.
