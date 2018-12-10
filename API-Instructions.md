# Authorizations
## Google API Key
1. Go to the [Google Cloud Console Credentials](https://console.developers.google.com/apis/credentials) page.
1. Select **Create Credential** and **API Key**
1. Click **Edit** next to the API key
1. Under **Application Restrictions**, select **IP Addresses** and input the IP Addresses of your web server.  For shared hosting, there may be more than 1 IP and there may be a mix of IPv4 and IPv6.
1. Under **API Restrictions**, select the **Google Calendar API**
1. Input into **Google API Key** field under Other Settings in portal
## Google Service Account
1. Go to the [Google Cloud Console Credentials](https://console.developers.google.com/apis/credentials) page.
1. Click **Manage service accounts**
1. Click **Create Service Account**
1. Create a Name, ID, and Description
1. DO NOT A A ROLE, click **continue**
1. Add admins if you need to, not required.
1. Click **Create Key**
1. Select **JSON** and click **Create**
1. Download JSON file and save to a secure location
1. Upload to portal via upload button under Other Settings
## Slack API Key
1. Go to the [Slack API Portal](https://api.slack.com/apps)
1. Click **Create New App**
1. Create a name and select your workspace.
1. Select **OAuth & Permissions** and scroll down to Scopes.
1. Add the following Permission Scopes
   * chat:write:bot
   * commands
   * users:read
   * users:read.email
   * users.profile:read
1. Click **Save Changes**
1. If you can, add the IP address(es) of your server under Restrict API Token Usage
1. Scroll back to the top and you should be able to click **Install App to Workspace**
1. Copy the OAuth Access Token to the Slack API Input in your site
* For additional Slack App integrations see [Full Slack Integration](https://github.com/legoguy1000/FRC-Portal/wiki/Full-Slack-Integration)
# APIs
## Google Calendar
1. Go to [Google Calendar API](https://console.developers.google.com/apis/api/calendar-json.googleapis.com/overview) page
1. Click **Enable API**
## Google Drive
1. Go to [Google Drive API](https://console.developers.google.com/apis/api/drive.googleapis.com/overview) page
1. Click **Enable API**
## Google Sheets
1. Go to [Google Sheets API](https://console.developers.google.com/apis/api/sheets.googleapis.com/overview) page
1. Click **Enable API**
