# Keycloak User Identity: NexaBank AI Assistant

A small Flask app that uses Keycloak to log users in (OIDC Authorization Code flow), verifies the signed access token, and allows or denies features based on the user's roles.

> This is a local demo, not a production setup. It uses Keycloak development mode, plain HTTP, a simple admin password and an in-memory token store.

| File | What it is |
|---|---|
| `app.py` | The application |
| `requirements.txt` | Python libraries |
| `DEMO.md` | Full classroom walkthrough (groups, roles, mappers, sessions, audit events) |

## Prerequisites

- Docker Desktop
- Python 3.10 or newer
- Git

## 1. Get the code

```bash
git clone https://github.com/MaheshBabuKamineni/AI-Governance.git
cd AI-Governance/Keycloak-User-Identity
```

## 2. Start Keycloak

```bash
docker run -d --name keycloak -p 8180:8180 -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin quay.io/keycloak/keycloak:26.4 start-dev --http-port=8180
```

Open http://localhost:8180 and log in with `admin` / `admin`.

Next time, run `docker start keycloak`. Data is kept until you remove the container.

## 3. Create the realm

**Manage realms → Create realm**, set **Realm name** to `nexabank`, then **Create**.

The name must be exactly `nexabank`: lowercase, no spaces. Check that `nexabank` is the selected realm for all the steps below.

Check: http://localhost:8180/realms/nexabank should show JSON.

## 4. Create the client

**Clients → Create client**

| Setting | Value |
|---|---|
| Client type | OpenID Connect |
| Client ID | `nexabank-ai-assistant` |
| Client authentication | On |
| Standard flow | Checked |
| Direct access grants | Unchecked |
| Root URL | `http://localhost:5000` |
| Valid redirect URIs | `http://localhost:5000/callback` |
| Valid post logout redirect URIs | `http://localhost:5000/*` |
| Web origins | `http://localhost:5000` |

Save, then copy the **Client secret** from the **Credentials** tab. Never commit it to Git.

## 5. Create roles

- **Realm roles → Create role:** `employee`, `ai_user`, `admin`, `manager`
- **Clients → nexabank-ai-assistant → Roles → Create role:** `manage_assistant`, `review_ai_output`

| Feature in the app | Role needed | Type |
|---|---|---|
| Ask the AI Assistant | `ai_user` | Realm |
| Review AI answers | `review_ai_output` | Client |
| View team AI-usage report | `manager` | Realm |
| Configure model and system prompts | `manage_assistant` | Client |

## 6. Create a user

1. **Users → Create new user**. Fill in username, email, first name and last name, and turn **Email verified** on.
2. **Credentials → Set password**. Leave **Temporary** on so the user chooses their own at first login.
3. **Role mapping → Assign role**: give the user `ai_user`.

For groups, attributes and multi-factor login (OTP), follow [DEMO.md](DEMO.md).

## 7. Install the libraries

```bash
pip install -r requirements.txt
```

## 8. Run the app

Command Prompt:

```cmd
set CLIENT_SECRET=<paste your client secret>
python app.py
```

PowerShell:

```powershell
$env:CLIENT_SECRET = "<paste your client secret>"
python app.py
```

macOS or Linux:

```bash
CLIENT_SECRET="<paste your client secret>" python app.py
```

## 9. Log in

Open http://localhost:5000 in a private window, click **Login with Keycloak** and sign in as your user. The "Hello" page shows the identity, roles and access decisions.

http://localhost:5000/no-keycloak shows the same kind of app without identity checks, for comparison.

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| "We are sorry... Page not found" | No realm named exactly `nexabank` | Create or rename the realm (step 3) |
| "Invalid parameter: redirect_uri" | Redirect URI does not match | Check the client's URIs (step 4) |
| "Token exchange failed" | Client secret missing or wrong | Set `CLIENT_SECRET` and restart the app |
| "Unable to find a algorithm for key" | Old PyJWT version | `pip install -r requirements.txt`, then restart the app |
| Cannot sign in with a new user | No password set | Set one under **Users → Credentials** |
| A feature shows DENIED | User lacks the role | Assign it, then log in again |
| A fix has no effect | Old app process still running | Stop it with Ctrl+C and start it again |

If your Keycloak runs on another address, set the `KC_URL` environment variable (default `http://localhost:8180`).
