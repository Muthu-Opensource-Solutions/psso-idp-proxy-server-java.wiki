# Setup Guidelines PSSO‐IdP‐Proxy Tool ( OpenID Connect ‐ OIDC Workflow )

This guide covers the server-side configuration, deployment, and health verification for **Workflow 2: OpenID Connect (OIDC) Web-Based Authentication (Token Exchange)** using **psso-idp-proxy-server-java**.

---

## 1. Prerequisites & Requirements

1. **Network Accessibility**:
   - The server must be accessible over HTTPS on port `443`.
   - It must be reachable via a public or intranet domain name (`<DOMAIN_FQDN>`, e.g., `psso.example.com`) by client macOS devices.

2. **TLS / SSL Certificate Trust (Apple System Root CA)**:
   - The server **must have TLS enabled** on port `443`.
   - **Crucial Apple Platform SSO Requirement**: The Certificate Authority (CA) that signs your server's certificate **must be trusted in the macOS System Root Keychain** (such as Let's Encrypt, DigiCert, Sectigo, Cloudflare, etc.).
   - ⚠️ **Important**: Apple's Platform SSO framework **rejects** self-signed certificates and certificates whose CAs were installed via MDM configuration profiles.

3. **Identity Provider (IdP) Support**:
   - Any standard OIDC Identity Provider (e.g., **Google Workspace**, **Microsoft Entra ID**, **Okta**, **Ping Identity**).
   - Standard Web Application support with Authorization Code flow.
   - **No Resource Owner Password Credentials (ROPG) required** (the `PSSO_ROPG_*` environment variables can be completely omitted for this workflow).

---

## 2. Obtaining and Loading the Docker Image

Pre-built multi-architecture Docker images are published in the **[Releases](https://github.com/Muthu-Opensource-Solutions/psso-idp-proxy-server-java/releases)** section of this repository.

1. **Download the archive matching your server host architecture**:
   - For Intel / AMD 64-bit servers (`x86_64`): `psso-idp-proxy-server-java-<TAG>-amd64.tar.gz`
   - For Apple Silicon Macs / ARM 64-bit servers (`arm64`): `psso-idp-proxy-server-java-<TAG>-arm64.tar.gz`

2. **Decompress the downloaded archive**:
   ```bash
   tar -xvf psso-idp-proxy-server-java-<TAG>-<ARCH>.tar.gz
   ```

3. **Load the Docker image into your host Docker daemon**:
   ```bash
   docker load -i psso-idp-proxy-server-java-<TAG>-<ARCH>.tar
   ```

4. **Verify the loaded image**:
   ```bash
   docker images psso-idp-proxy-server-java
   ```

---

## 3. Environment Variables & Configuration Guide

### A. Host Domain & TLS Keystore

| Variable | Description |
| :--- | :--- |
| `SSL_KEYSTORE_PASSWORD` | Password used to secure the PKCS#12 (`.p12`) certificate keystore. |

#### Preparing `certs.p12`:
The Tomcat container expects a PKCS#12 keystore file named `certs.p12` mounted at `/usr/local/tomcat/ssl/certs.p12`.

If you have standard PEM certificate files (`fullchain.pem` and `privkey.pem`):
```bash
openssl pkcs12 -export \
  -in fullchain.pem \
  -inkey privkey.pem \
  -out certs.p12 \
  -password pass:<YOUR_SSL_KEYSTORE_PASSWORD>
```

---

### B. Upstream OIDC Web Application Setup

In your Identity Provider (Google Cloud Console, Microsoft Entra admin center, Okta, etc.), configure an OIDC Web Application:

- **Application Type**: Web Application
- **Allowed Scopes**: `openid`, `email`, `profile`
- **Redirect URIs**:
  - `https://<DOMAIN_FQDN>/oidc/webAuth/callback` *(Required for macOS login WebAuth)*
  - `https://<DOMAIN_FQDN>/oidc/authCode/userRegistrationCallback` *(for User Registration)*
- **Interactive Security**: MFA, Passkeys, and Conditional Access policies are fully supported and enforced by your IdP.

Collect the following variables from your IdP:

| Variable | Description | Example |
| :--- | :--- | :--- |
| `PSSO_AUTH_CODE_GRANT_OIDC_PROVIDER_URL` | Full OIDC Issuer URL for the IdP | `https://accounts.google.com` or `https://login.microsoftonline.com/<TENANT>/v2.0` |
| `PSSO_AUTH_CODE_GRANT_OIDC_CLIENT_ID` | Client ID of the OIDC Web application | `google_or_entra_client_id` |
| `PSSO_AUTH_CODE_GRANT_OIDC_CLIENT_SECRET` | Client Secret of the OIDC Web application | `google_or_entra_client_secret` |

---

### C. Server Storage & Internal Security Keys

| Variable | Description | Example |
| :--- | :--- | :--- |
| `SERVER_FILES_STORAGE_DIRECTORY` | Path inside the container where server keys and device registrations are stored. Must be set to `/data`. | `/data` |
| `PSSO_SERVER_KEY_PROTECTION_PASSWORD` | Strong password used to encrypt the server's private EC signing key (`serverSigningKey.jwe`). | Random secret string |
| `PSSO_HMAC_SECRET_KEY` | Shared secret between this server and the [psso-client-swiftui](https://github.com/Muthu-Opensource-Solutions/psso-client-swiftui) app. | Shared secret string |
| `PSSO_OIDC_CUSTOM_SCOPES` *(Optional)* | Any additional custom scopes required by your IdP (separated by space). | `""` |

> [!NOTE]
> `PSSO_ROPG_*` environment variables are **not required** for the OpenID Workflow and can be completely omitted.

#### Tips:
- Generate a secure random string for `PSSO_SERVER_KEY_PROTECTION_PASSWORD`:
  ```bash
  openssl rand -base64 32
  ```
- Generate a shared secret for `PSSO_HMAC_SECRET_KEY`:
  ```bash
  openssl rand -hex 32
  ```

---

### D. Host Mount Directories

Create the required directories on your host machine to store persistent data, logs, and your certificate:

```bash
mkdir -p /opt/psso/data
mkdir -p /opt/psso/logs
cp certs.p12 /opt/psso/certs.p12
```

| Host Path | Container Mount Path | Purpose |
| :--- | :--- | :--- |
| `/opt/psso/data` | `/data` | Stores `serverSigningKey.jwe` and enrolled device registration keys. Persists across restarts. |
| `/opt/psso/logs` | `/logs` | Stores Tomcat catalina and HTTP access logs. |
| `/opt/psso/certs.p12` | `/usr/local/tomcat/ssl/certs.p12` | Mounted PKCS#12 SSL certificate keystore. |

---

## 4. Running the Server with Docker

Run the container using `docker run`, substituting the placeholder values with your actual configuration (note that `PSSO_ROPG_*` is omitted):

```bash
docker run -d \
  --name psso-proxy-idp-server-java \
  --restart unless-stopped \
  -p 443:443 \
  -e SSL_KEYSTORE_PASSWORD="<YOUR_SSL_KEYSTORE_PASSWORD>" \
  -e SERVER_FILES_STORAGE_DIRECTORY="/data" \
  -e PSSO_AUTH_CODE_GRANT_OIDC_PROVIDER_URL="https://<YOUR_IDP_ISSUER_URL>" \
  -e PSSO_AUTH_CODE_GRANT_OIDC_CLIENT_ID="<YOUR_CLIENT_ID>" \
  -e PSSO_AUTH_CODE_GRANT_OIDC_CLIENT_SECRET="<YOUR_CLIENT_SECRET>" \
  -e PSSO_SERVER_KEY_PROTECTION_PASSWORD="<GENERATED_SERVER_KEY_PROTECTION_PASSWORD>" \
  -e PSSO_HMAC_SECRET_KEY="<SHARED_HMAC_SECRET_KEY>" \
  -v /opt/psso/data:/data \
  -v /opt/psso/logs:/logs \
  -v /opt/psso/certs.p12:/usr/local/tomcat/ssl/certs.p12 \
  psso-idp-proxy-server-java:<TAG>
```

---

## 5. Verification & Health Check

1. **Check Container Logs**:
   ```bash
   docker logs -f psso-proxy-idp-server-java
   ```
   Or inspect access logs on your host:
   ```bash
   tail -f /opt/psso/logs/localhost_access_log.*.txt
   ```

2. **Verify Apple App Site Association**:
   Test that the server is serving requests over HTTPS from your client machine:
   ```bash
   curl -i https://<DOMAIN_FQDN>/.well-known/apple-app-site-association
   ```
   Expected response:
   ```json
   {"authsrv":{"apps":["84V944P795.com.muthuopensource.psso-client-swiftui"]}}
   ```

3. **Verify WebAuth Authorize Endpoint**:
   ```bash
   curl -i "https://<DOMAIN_FQDN>/oidc/webAuth/authorize?state=test_state&login_hint=user@example.com"
   ```
   Expected response:
   - `HTTP/1.1 302 Found` redirecting to the upstream IdP authorization URL.
   - `Set-Cookie` header containing `X-State-Cookie`.
