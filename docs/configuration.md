# Configuration Reference

This guide details all configuration options available across `bpmn-architect-ui` and `bpmn-architect-service`.

---

## 1. UI Configuration (`app/config.json`)

The client application is configured via `config.json` in the root of `bpmn-architect-ui`:

```json
{
  "appName": "BPMN Architect",
  "appSubtitle": "Collaborative Enterprise Process Modeler",
  "appRoot": "",
  "appLogoIcon": "assets/img/bpmn-architect-logo.svg",
  "appLogoImage": "assets/img/bpmn-architect.svg",
  "companyName": "Enterprise Operations",
  "supportEmail": "support@enterprise.org",
  "documentationUrl": "docs/README.md",

  "endpoints": {
    "serviceUrl": "http://127.0.0.1:8002",
    "apiKey": "dev-master-key-12345",
    "dataStaticServeUrl": "/diagram_storage",
    "userInfoUrl": "assets/sample-data/user-info.json",
    "templatesRegistryUrl": "templates/templates.json"
  },

  "auth": {
    "masterKey": "dev-master-key-12345"
  },

  "features": {
    "enableLocking": true,
    "enableComments": true,
    "enableDirectSvgExport": true,
    "allowOfflineMode": true,
    "autoSaveDrafts": true
  },

  "sessions": {
    "heartbeatIntervalSec": 15,
    "idleTimeoutMin": 15
  }
}
```

### Endpoints
- `serviceUrl`: Base URL of the `bpmn-architect-service` microservice.
- `apiKey` / `auth.masterKey`: Authorization secret passed via `X-Master-Key` to the microservice.
- `dataStaticServeUrl`: HTTP path where `{id}.bpmn` and `{id}.svg` files are served statically for high-availability offline viewing.
- `userInfoUrl`: Endpoint providing user identity `{ "username": "...", "name": "...", "role": "..." }`.

---

## 2. Microservice Configuration (`service/.env`)

The backend microservice is configured via `.env` in `bpmn-architect-service`:

```ini
# Network & Bindings
SERVICE_HOST=0.0.0.0
SERVICE_PORT=8002
SERVICE_ROOT_PATH=
CORS_ORIGINS=*

# Storage & Size Limits
STORAGE_DIR=../diagram_storage
MAX_PAYLOAD_SIZE_MB=5

# Audit Controls for /admin Console
STORAGE_AUDIT_LIMIT=100
STORAGE_AUDIT_MAX_DAYS=0

# Frontend Integration URL
UI_BASE_URL=http://127.0.0.1:8080

# Database & Audit Logging
# Defaults to local SQLite; configure mssql+pyodbc://... for SQL Server
DATABASE_URL=sqlite:///./bpmn_architect.db
BUILD_SYS_TABLES=true
ENABLE_AUDIT_LOG=true
AUDIT_LOGS_RETENTION=30d

# Authentication Strategy: "none", "master-key", "iis-header", "ldap", "iis-ldap"
AUTH_METHOD=master-key
MASTER_KEY=dev-master-key-12345

# Windows Auth (IIS ARR) Settings
IIS_HEADER_NAME=X-Forwarded-User
IIS_ADMIN_USERS=admin,CORP\admin

# Active Directory / LDAPS Settings
LDAP_SERVER_URL=ldap://127.0.0.1:389
LDAP_BIND_DN=
LDAP_BIND_PASSWORD=
LDAP_BASE_DN=
LDAP_USER_SEARCH_FILTER=(&(objectClass=user)(sAMAccountName={username}))
LDAP_ADMIN_GROUP_DN=
LDAP_USE_SSL=false
LDAP_START_TLS=false
LDAP_TLS_VALIDATE=true
LDAP_CA_CERT_FILE=
LDAP_NESTED_GROUPS=true
LDAP_STRIP_DOMAIN=true
LDAP_CACHE_TTL_SEC=300

# Governance & Feature Toggles
ALLOW_PRIVATE_DIAGRAMS=true
DEFAULT_DIAGRAM_VISIBILITY=public
ALLOW_FINAL_LOCKING=true
FINAL_EDIT_POLICY=author_or_admin
ALLOW_USER_DELETE=false
ALLOW_PUBLIC_LIBRARY_SEARCH=true
VIRTUAL_FOLDERS=filter
ENABLE_SVG_ENDPOINT=true
ENABLE_SOFT_LOCKS=true

# Soft-Lock Timings
LOCK_HEARTBEAT_SEC=15
LOCK_EXPIRY_PAD_SEC=15
IDLE_TIMEOUT_MIN=15
```

### Complete `.env` Variable Reference

| Variable | Default | Description |
| :--- | :--- | :--- |
| `SERVICE_HOST` | `0.0.0.0` | Network interface to bind Uvicorn |
| `SERVICE_PORT` | `8002` | TCP listening port |
| `SERVICE_ROOT_PATH` | `""` | Reverse proxy mount prefix (e.g. `/bpmn-architect-api`) |
| `UI_BASE_URL` | `http://127.0.0.1:8080` | Frontend URL used by `/admin` & status links |
| `CORS_ORIGINS` | `*` | Comma-separated allowed origins |
| `STORAGE_DIR` | `../diagram_storage` | Directory for `.bpmn`, `.svg`, and `.json` files |
| `MAX_PAYLOAD_SIZE_MB` | `5` | Max upload size in MB for XML/SVG |
| `STORAGE_AUDIT_LIMIT` | `100` | Max recent disk files inspected by `/admin` storage audit |
| `STORAGE_AUDIT_MAX_DAYS` | `0` | Optional day cutoff for disk file audit (`0` = all) |
| `DATABASE_URL` | `sqlite:///./bpmn_architect.db` | SQLAlchemy connection string (SQLite or `mssql+pyodbc://...`) |
| `BUILD_SYS_TABLES` | `true` | Auto-create `diagrams` and `audit_logs` tables on startup |
| `ENABLE_AUDIT_LOG` | `true` | Record governance/edit events in `audit_logs` |
| `AUDIT_LOGS_RETENTION` | `30d` | Auto-prune window (`30d`, `90d`, `24h`, or `0`/`never`) |
| `AUTH_METHOD` | `master-key` | `none`, `master-key`, `iis-header`, `ldap`, or `iis-ldap` |
| `MASTER_KEY` | `dev-master-key-12345` | Shared secret when `AUTH_METHOD=master-key` |
| `IIS_HEADER_NAME` | `X-Forwarded-User` | Reverse-proxy Windows Auth header |
| `STRIP_USERNAME_DOMAIN` | `true` | Strip `ORG\` or `@domain` globally (e.g. `CHRISTIE\elvis.tony` &rarr; `elvis.tony`) |
| `IIS_ADMIN_USERS` | `admin,CORP\admin` | Comma-separated admin accounts for `iis-header` / fallback |
| `LDAP_SERVER_URL` | `ldap://127.0.0.1:389` | Directory URL (`ldaps://...:636` for SSL) |
| `LDAP_BIND_DN` | `""` | Service account DN for directory queries |
| `LDAP_BIND_PASSWORD` | `""` | Service account password |
| `LDAP_BASE_DN` | `""` | Search base DN (`DC=nhs,DC=local`) |
| `LDAP_USER_SEARCH_FILTER` | `(&(objectClass=user)(sAMAccountName={username}))` | Filter template (`{username}` replaced dynamically) |
| `LDAP_ADMIN_GROUP_DN` | `""` | AD group DN granting `admin` role |
| `LDAP_USE_SSL` | `false` *(auto if `ldaps://`)* | Enable SSL/TLS connection |
| `LDAP_START_TLS` | `false` | Upgrade plain LDAP connection via StartTLS |
| `LDAP_TLS_VALIDATE` | `true` | Verify LDAP server TLS certificate |
| `LDAP_CA_CERT_FILE` | `""` | Path to Trust Root/Intermediate CA `.pem`/`.crt` |
| `LDAP_NESTED_GROUPS` | `true` | Resolve nested AD groups (`LDAP_MATCHING_RULE_IN_CHAIN`) |
| `LDAP_STRIP_DOMAIN` | `true` | Strip `DOMAIN\` or `@domain` before lookup |
| `LDAP_CACHE_TTL_SEC` | `300` | In-memory AD profile/group cache duration (seconds) |
| `ALLOW_PRIVATE_DIAGRAMS` | `true` | Allow authors/admins to mark diagrams `private` |
| `DEFAULT_DIAGRAM_VISIBILITY` | `public` | Default visibility (`public` or `private`) |
| `ALLOW_FINAL_LOCKING` | `true` | Enable `Marked as Final` governance locking |
| `FINAL_EDIT_POLICY` | `author_or_admin` | Who can edit Final diagrams: `author_or_admin`, `admin_only`, `warn_all` |
| `ALLOW_USER_DELETE` | `false` | Allow non-admin authors to soft-delete (`false` = admin only) |
| `ALLOW_PUBLIC_LIBRARY_SEARCH` | `true` | Allow authenticated staff to search all public diagrams |
| `VIRTUAL_FOLDERS` | `filter` | `filter` (includes subfolders) or `scope` (exact folder only) |
| `ENABLE_SVG_ENDPOINT` | `true` | Enable `GET /api/diagram/{id}/svg` |
| `ENABLE_SOFT_LOCKS` | `true` | Enable cooperative editing locks |
| `LOCK_HEARTBEAT_SEC` | `15` | Client heartbeat interval (seconds) |
| `LOCK_EXPIRY_PAD_SEC` | `15` | Grace padding before lock expiry (seconds) |
| `IDLE_TIMEOUT_MIN` | `15` | Client inactivity timeout (minutes) |

