# UnsubscribeEmail

A web application that connects to your Microsoft email account to automatically find and organize unsubscribe links from all your emails, making it easy to clean up your inbox subscriptions.

## Features

- 🔐 **Secure Microsoft Authentication** - Uses OAuth 2.0 to securely access your emails
- 📧 **Automatic Email Scanning** - Fetches emails from a configurable date range and processes them in real-time
- 🤖 **Smart Link Extraction** - Uses regex patterns first, with AI (Phi-3) model fallback for complex cases
- ⚡ **Real-time Progress Updates** - SignalR-powered live updates as emails are processed
- 🎯 **Sender Grouping** - Organizes results by sender email address
- 📊 **Summary Statistics** - Shows how many senders have unsubscribe links
- ✉️ **Email Management** - Mark all emails from a sender as read or delete them
- 📈 **Unread Count Tracking** - See how many unread emails you have from each sender
- 🗑️ **Bulk Actions** - Read or delete all emails from specific senders with one click

## Prerequisites

- **.NET 10.0 SDK** or later
- **Microsoft Azure Account** (for Azure AD app registration)
- **Git** (for cloning the Phi-3 model)
- **Git LFS** (Large File Storage) for downloading the Phi-3 model files

## Setup Instructions

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd UnsubscribeEmail
```

### 2. Set Up Azure AD Application

1. Go to [Azure Portal](https://portal.azure.com)
2. Navigate to **Azure Active Directory** > **App registrations**
3. Click **New registration**
4. Configure:
   - **Name**: UnsubscribeEmail (or your preferred name)
   - **Supported account types**: Choose appropriate option (e.g., "Accounts in any organizational directory and personal Microsoft accounts")
   - **Redirect URI**: 
     - Platform: Web
     - URI: `https://localhost:7074/signin-oidc` (adjust port if needed)
5. Click **Register**
6. Note the **Application (client) ID** and **Directory (tenant) ID**

### 3. Configure API Permissions

1. In your app registration, go to **API permissions**
2. Click **Add a permission**
3. Select **Microsoft Graph** > **Delegated permissions**
4. Add the following permissions:
   - `User.Read`
   - `Mail.Read`
   - `Mail.ReadWrite` (required for marking emails as read and deleting emails)
5. Click **Add permissions**
6. (Optional) Click **Grant admin consent** if required by your organization

### 4. Create Client Secret

1. Go to **Certificates & secrets**
2. Click **New client secret**
3. Add a description and set expiration
4. Click **Add**
5. **Copy the secret value immediately** (it won't be shown again)

### 5. Configure Application Settings

Create or update `appsettings.json` in the `UnsubscribeEmail` project folder:

```json
{
  "AzureAd": {
    "Instance": "https://login.microsoftonline.com/",
    "Domain": "your-domain.onmicrosoft.com",
    "TenantId": "common",
    "ClientId": "YOUR_APPLICATION_CLIENT_ID",
    "ClientSecret": "YOUR_CLIENT_SECRET",
    "CallbackPath": "/signin-oidc",
    "SignedOutCallbackPath": "/signout-callback-oidc"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

**For Personal Microsoft Accounts (outlook.com, hotmail.com, live.com):**
- Set `"TenantId": "common"`
- Or use `"TenantId": "consumers"` to restrict to personal accounts only

**For Work/School Accounts:**
- Set `"TenantId": "organizations"` or use your specific tenant ID

### 6. Download the Phi-3 Model (Optional but Recommended)

The application uses the Phi-3 AI model as a fallback for complex unsubscribe link extraction. While the app works without it using regex patterns, having the model improves accuracy.

#### Install Git LFS

**Windows:**
```bash
# Download and install from https://git-lfs.github.com/
# Or use Chocolatey:
choco install git-lfs

# Initialize Git LFS
git lfs install
```

**macOS:**
```bash
brew install git-lfs
git lfs install
```

**Linux:**
```bash
sudo apt-get install git-lfs  # Debian/Ubuntu
# Or
sudo yum install git-lfs      # RedHat/CentOS

git lfs install
```

#### Clone the Phi-3 Model

```bash
# Navigate to a directory where you want to store the model
# (outside of your project directory is recommended)
cd C:\Users\YourUsername\source\repos  # Windows
# or
cd ~/models  # macOS/Linux

# Clone the model repository (this will download ~2.4GB)
git clone https://huggingface.co/microsoft/Phi-3-mini-4k-instruct-onnx

# The model files will be in:
# Phi-3-mini-4k-instruct-onnx/cpu_and_mobile/cpu-int4-rtn-block-32-acc-level-4/
```

#### Configure Model Path

Update `appsettings.json` to point to the model location:

```json
{
  "Phi3ModelPath": "C:\\Users\\YourUsername\\source\\repos\\Phi-3-mini-4k-instruct-onnx\\cpu_and_mobile\\cpu-int4-rtn-block-32-acc-level-4",
  "AzureAd": {
    // ... rest of config
  }
}
```

**Note:** 
- Use double backslashes (`\\`) in Windows paths in JSON
- Or use forward slashes: `C:/Users/YourUsername/source/repos/...`
- For macOS/Linux: `/Users/YourUsername/models/Phi-3-mini-4k-instruct-onnx/cpu_and_mobile/cpu-int4-rtn-block-32-acc-level-4`

### 7. Run the Application

```bash
cd UnsubscribeEmail
dotnet restore
dotnet build
dotnet run
```

The application will start at `https://localhost:7074` (or the configured port).

## Usage

### Shallow Health API

Anonymous `GET /healthz` on the Mail HTTPS URL returns HTTP `200`, `text/plain`,
and the exact body `OK`. It confirms only that the application can serve a request,
not mail access, authentication, or dependency readiness. See
[the health contract and focused test command](UnsubscribeEmail/README.md#shallow-health-api).
Release probes must use a deployed revision containing this endpoint and reject
HTML responses or login redirects.

### Unsubscribe Links Page

1. **Navigate to the app** in your browser
2. **Sign in** with your Microsoft account
3. **Go to Unsubscribe Links** page
4. **Select date range** - Choose how many days back to scan (7, 30, 90, or 365 days)
5. **Click "Start Processing Emails"**
6. **Watch real-time progress** as emails are fetched and processed
7. **Review results** - each sender is listed with their unsubscribe link (if found)
8. **Click "Unsubscribe"** button to visit the unsubscribe page for any sender

### Read or Delete Emails Page

1. **Navigate to "Read or Delete Emails"** page
2. **Select date range** - Choose how many days back to scan
3. **Click "Load Senders"** to fetch and group all emails by sender
4. **Review the list** showing:
   - Sender email address
   - Recipient email (your email)
   - Total email count from that sender
   - Unread email count from that sender
5. **Filter by unread** - Toggle "Show only senders with unread emails" to focus on unread messages
6. **Bulk actions:**
   - **Read Emails** - Mark all emails from a sender as read
   - **Delete Emails** - Permanently delete all emails from a sender
7. **Watch real-time notifications** as actions complete

## How It Works

### Two-Tier Extraction Strategy

1. **Regex First (Fast)** 
   - Searches for common unsubscribe patterns in email body
   - Finds anchor tags with "unsubscribe", "opt-out", "preferences" text
   - Matches URLs containing unsubscribe-related keywords
   - Returns immediately if found (~90% of cases)

2. **Phi-3 Model Fallback (AI-Powered)**
   - Activates only if regex fails to find a link
   - Extracts 200 characters of context around unsubscribe keywords
   - Uses Microsoft's Phi-3 mini language model for intelligent extraction
   - Handles complex HTML structures and obfuscated links

### Real-Time Updates

- **SignalR** provides live progress updates
- Shows email fetching progress (page by page from Graph API)
- Updates as each sender is processed
- Displays final summary with statistics
- Real-time notifications for read/delete operations
- Progress indicators for bulk actions

## Architecture

- **ASP.NET Core 10** - Web framework
- **Razor Pages** - UI rendering
- **SignalR** - Real-time communication for progress updates and notifications
- **Microsoft Graph API** - Email access via REST API for reading, updating, and deleting emails
- **Microsoft Identity Platform** - OAuth 2.0 authentication
- **Phi-3 ONNX Model** - AI-powered link extraction
- **Regex Patterns** - Fast pattern matching
- **Background Services** - Email processing and management tasks
- **Toast Notifications** - User-friendly action feedback

## Testing

Run the test suite:

```bash
cd UnsubscribeEmail.Tests
dotnet test
```

The test suite includes:
- 27 unit tests for regex extraction and service logic
- 9 integration tests for Phi-3 model (when available)

## Windows VM deployment

Publish `UnsubscribeEmail\UnsubscribeEmail.csproj` for `win-x64` with
`--self-contained false`. The production VM uses the existing Mail scheduled
task and port 5006. Install the latest stable .NET 10 runtime on the host before
restarting the app.

The web project uses the CPU ONNX Runtime/GenAI packages. Do not add the CUDA
GenAI package alongside them: it supplies conflicting native DLLs and causes
duplicate publish outputs. Keep the external model's provider configuration
compatible with the CPU runtime.

Before deploying, back up the full application and export the exact scheduled
task. Preserve production `appsettings*.json`, `web.config`, `FailedEmails`, all
generated data, the external Phi-3 model, and the task account's Data Protection
keys. Exclude sample FailedEmails and publish-time configuration from the
overlay. Keep the task identity, action, arguments, and working directory.
Restarting clears in-memory job/token state; wait for active work to finish.

Verify HTTP, a single Mail process/listener, and its loaded .NET runtime after
restart. On startup failure, restore the previous application files without
discarding production state.

## Linux candidate artifact

On each push to `main`, `.github/workflows/mail-release.yml` tests the projects
and publishes the web app as a framework-dependent `linux-x64` release.
Its tag is `mail-<full commit SHA>` and its assets are `mail-linux-x64.tar.gz`
(publish output at the archive root) and `mail-linux-x64.tar.gz.sha256` (one
standard `sha256sum` line). The workflow summary records the source commit and
artifact checksum for the downstream build.

The archive retains the tracked `appsettings.json` defaults, including Graph
scopes, but excludes environment-specific settings and `FailedEmails`.
The workflow rejects nonempty Azure AD credentials and common secret fields in
the default settings; secrets must be provided at runtime, never in the release.
The optional Phi-3 model is not included.

Enable **immutable releases** in this repository before running the workflow.
The workflow creates a new tag and draft, uploads both assets, publishes, and
verifies that GitHub reports the release as immutable. The settings API requires
repository admin access, so the workflow's limited token cannot check the
setting before publication. If immutability is disabled, a mutable release
may be published and the job will fail: do not use that release for a build.
It never overwrites an existing tag or asset. If a failure leaves a tag or
draft behind, investigate and recover manually; do not replace assets of a
published release. Repository settings are not changed by the workflow.

Queue the Azure DevOps candidate build with the release's full source commit as
`mailSourceCommit` and the archive's SHA-256 as `mailArtifactSha256`. That
build downloads the exact public release and verifies its checksum. Configure
Azure AD values and other environment-specific settings at runtime through the
downstream deployment environment; do not bake credentials into the image.
Building the candidate does not promote or deploy it to production.

## Security Notes

- ✅ OAuth 2.0 authentication - no password storage
- ✅ Tokens stored in memory only (cleared on logout)
- ✅ HTTPS enforced in production
- ✅ CSRF protection on all forms
- ✅ Access tokens passed securely to background tasks
- ⚠️ Never commit `appsettings.json` with secrets to source control

## Troubleshooting

### "No account or login hint was passed"
- Ensure you've configured the correct tenant ID for your account type
- For personal accounts, use `"TenantId": "common"` or `"consumers"`
- Clear browser cookies and sign in again

### "MailboxNotEnabledForRESTAPI"
- This account type doesn't support Microsoft Graph
- Ensure you're using a Microsoft 365, Outlook.com, or Office 365 account
- On-premises Exchange mailboxes are not supported

### Model Not Loading
- Verify the `Phi3ModelPath` in `appsettings.json` is correct
- Ensure all model files were downloaded via Git LFS
- Check file permissions on the model directory
- The app will still work using regex-only mode

### Emails not being deleted/marked as read
- Ensure you've granted the `Mail.ReadWrite` permission
- Check that you've granted admin consent if required
- Verify the access token includes the required scopes
- Emails in Deleted Items and Junk folders are automatically excluded from processing

## License

[Your License Here]

## Contributing

Contributions are welcome! Please open an issue or submit a pull request.
