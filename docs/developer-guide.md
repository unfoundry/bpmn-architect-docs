# Developer Guide & REST API Specification

BPMN Architect Service provides a headless, OpenAPI 3.1-compliant REST API for managing diagrams, locks, and rendered images.

---

## 1. Authentication Headers

Depending on `AUTH_METHOD` configured in `service/.env`:

### Method: `master-key`
Send the master key via `X-Master-Key` header or `Authorization: Bearer <key>`:
```http
X-Master-Key: dev-master-key-12345
X-Username: a.taylor
```

### Method: `iis-header` & `iis-ldap` (Hybrid IIS + LDAPS)
Windows Authentication reverse proxies (e.g. IIS ARR) inject the authenticated Windows identity header:
```http
X-Forwarded-User: NHSTRUST\jsmith
```
In `iis-ldap` mode, the service trusts this header and resolves `displayName`, `mail`, and Active Directory `memberOf` groups (including nested AD groups) over LDAPS with TTL caching.

### Method: `ldap`
Standard HTTP Basic Auth:
```http
Authorization: Basic <base64(username:password)>
```

---

## 2. API Endpoints

### System Endpoints

#### `GET /health`
Returns runtime status and configuration parameters.
- **Auth**: None
- **Response**:
```json
{
  "status": "healthy",
  "service": "BPMN Architect Service",
  "version": "2.0.0",
  "auth_method": "master-key",
  "max_payload_size_mb": 5,
  "storage_directory": "/var/data/bpmn-storage"
}
```

#### `GET /`
Operational Status Board (HTML).

#### `GET /admin`
Administrative Governance Console (HTML).

---

### Diagram Endpoints

#### `GET /api/identity`
Returns the authenticated user's resolved profile, role, AD groups, and active server-side governance capabilities (`virtual_folders_mode`, `allow_private_diagrams`, `allow_final_locking`, `final_edit_policy`, etc.). Point `userInfoUrl` in `config.json` to `/bpmn-architect-api/api/identity` in production.

#### `GET /api/diagrams`
Returns a SQL-indexed list of diagrams visible to the user (all `public` diagrams plus the user's own `private` diagrams, or all diagrams for admins), merged with active lock states.
- **Query Params**:
  - `include_deleted` (bool, default `false` — admin only)
  - `q` (string, optional) — searches ID, friendly name, project name, description, author, and folder path
  - `visibility` (`public` | `private`, optional)
  - `folder` (string, optional, e.g. `/Clinical/Emergency`)
  - `recursive` (bool, optional — defaults to `VIRTUAL_FOLDERS` setting: `true` for `filter`, `false` for `scope`)

#### `GET /api/folders`
Returns distinct virtual folder paths visible to the authenticated user along with diagram counts per folder (`[{ "path": "/Clinical/Emergency", "count": 4 }]`).

#### `POST /api/folders/rename`
Administrative bulk-rename of a virtual folder prefix across SQL and `.json` metadata files (`{ "old_path": "/Clinical", "new_path": "/TrustClinical" }`).
- **Auth**: Admin
- **Response**:
```json
[
  {
    "id": "A2nX5VOZAp1W",
    "friendly_name": "Invoice Approval Flow",
    "project_name": "Finance",
    "project_description": "Multi-tier invoice procedure",
    "author": "a.taylor",
    "last_edited_by": "j.doe",
    "created_at": "2026-11-06T13:07:57.903461+00:00",
    "updated_at": "2026-11-06T14:31:20.245605+00:00",
    "is_deleted": false,
    "has_svg": true,
    "locked_by": null,
    "lock_expires_in_sec": 0
  }
]
```

#### `POST /api/diagram/new`
Creates and registers a new BPMN diagram on disk.
- **Request Body**:
```json
{
  "friendly_name": "New Onboarding Flow",
  "project_name": "HR Operations",
  "project_description": "Employee onboarding lifecycle",
  "initial_xml": "<?xml version=\"1.0\" encoding=\"UTF-8\"?>..."
}
```

#### `GET /api/diagram/{id}`
Retrieves metadata and current lock state for a single diagram.

#### `GET /api/diagram/{id}/xml`
Returns raw BPMN 2.0 XML with `application/xml` content type. Open for static reading.

#### `GET /api/diagram/{id}/svg`
Direct Kroki-like image rendering endpoint returning vector SVG with `image/svg+xml`.

#### `POST /api/diagram/{id}/save`
Dual-save endpoint: atomically saves XML definitions and vector SVG image.
- **Request Body**:
```json
{
  "bpmn_xml": "<?xml version=\"1.0\" encoding=\"UTF-8\"?>...",
  "svg_content": "<svg xmlns=\"http://www.w3.org/2000/svg\"...",
  "friendly_name": "Updated Flow Name",
  "project_name": "Finance",
  "project_description": "Updated description"
}
```

#### `POST /api/diagram/{id}/lock`
Cooperative lock actions (`acquire`, `heartbeat`, `release`, `request_handoff`).
- **Request Body**:
```json
{ "action": "acquire" }
```

#### `POST /api/diagram/{id}/delete`
Marks diagram as soft-deleted and releases active locks.
- **Auth**: Diagram Author or Admin

#### `POST /api/diagram/{id}/restore`
Restores a soft-deleted diagram back to active status.
- **Auth**: Admin

#### `POST /api/diagram/{id}/unlock`
Administrative force unlock: forcibly releases an active session lock.
- **Auth**: Admin

#### `GET /api/admin/audit-logs`
Returns paginated audit log records (`limit`, `offset`, `action`, `diagram_id`, `actor`).
- **Auth**: Admin

#### `POST /api/admin/reindex`
Synchronizes existing `{id}.json` metadata files from `STORAGE_DIR` into the SQL `diagrams` table.
- **Auth**: Admin

---

## 3. Adding New Templates & Reusable Layouts (`bpmn-architect-ui`)

Both the **Create New Process Flow** modal (`/`) and the **Edit &rarr; Add Layout** modal (`/edit/`) dynamically read from `templates/templates.json` in `bpmn-architect-ui`.

### Step 1: Add Your BPMN 2.0 File
Save a valid `.bpmn` XML file inside `templates/samples/`, for example:
`templates/samples/clinical-triage.bpmn`

*(Tip: You can design the layout in BPMN Architect Editor and click **File &rarr; Download BPMN** to generate a clean `.bpmn` file.)*

### Step 2: Register It in `templates/templates.json`
Add a new entry to the JSON array in `templates/templates.json`:

```json
{
  "id": "clinical-triage",
  "name": "Clinical Triage & Escalation",
  "category": "Clinical",
  "description": "Initial patient assessment with risk-tiered escalation gateway.",
  "icon": "bi-heart-pulse",
  "file": "templates/samples/clinical-triage.bpmn"
}
```

### Field Reference
| Field | Description |
| :--- | :--- |
| `id` | Unique template identifier string |
| `name` | Display title shown in both Start and Add Layout modals |
| `category` | Grouping label used by the dynamic category dropdown filter |
| `description` | Short summary shown on the template card and matched by search |
| `icon` | Any [Bootstrap Icons](https://icons.getbootstrap.com/) class (e.g. `bi-diagram-3`, `bi-cpu`, `bi-heart-pulse`) |
| `file` | Relative path to the `.bpmn` file inside `bpmn-architect-ui` |

Once saved, the template is immediately searchable in the **Create Process** modal and insertable non-destructively via **Edit &rarr; Add Layout** (which places the layout to the right of existing canvas elements).

---

## 4. Interactive API Documentation

When running `bpmn-architect-service`, visit:
- **Swagger UI**: `http://localhost:8002/docs`
- **ReDoc UI**: `http://localhost:8002/redoc`

