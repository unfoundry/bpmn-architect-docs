# Administrative Governance Console

The **Administrative Console** at `/admin` provides enterprise governance over diagrams, stuck collaborator sessions, SQL index synchronization, audit logs, and physical disk storage.

---

## 1. Accessing & Authenticating with `/admin`

Navigate to `https://<service-host>/admin` (or `http://127.0.0.1:8002/admin` locally). Authentication behavior depends on `AUTH_METHOD` in `.env`:

- **`none`**: Open development access with full admin controls.
- **`master-key`**: Displays a Master Key login card. Entering `MASTER_KEY` sets a session cookie (`bpmn_master_key`) for 24 hours.
- **`iis-header`**: Automatically reads `X-Forwarded-User` (injected by IIS ARR) and verifies membership in `IIS_ADMIN_USERS`.
- **`ldap`**: Triggers HTTP Basic Auth and checks `LDAP_ADMIN_GROUP_DN` membership.
- **`iis-ldap` (Hybrid NHS Mode)**: Reads `X-Forwarded-User` from IIS Windows Auth and verifies direct or nested membership in `LDAP_ADMIN_GROUP_DN` over LDAPS.

Non-admin users receive an authorization error and cannot access `/admin`.

---

## 2. Diagram Inventory & Governance

The primary inventory table lists all SQL-indexed diagrams (including **Private**, **Final**, and **Soft-Deleted** diagrams):

- **Filter Tabs**: `All`, `Active`, `Deleted`, and `Locked`.
- **Real-Time Search & Pagination**: Filter by diagram ID, flow name, category, or author with configurable page sizes (`5`, `10`, `25`, `50`).
- **Administrative Actions**:
  - **Force Unlock** (`POST /api/diagram/{id}/unlock`): Releases stuck edit locks held by inactive or disconnected users.
  - **Soft-Delete** (`POST /api/diagram/{id}/delete`): Hides diagrams from the user library with SweetAlert2 confirmation without removing physical files.
  - **Restore** (`POST /api/diagram/{id}/restore`): Restores soft-deleted diagrams back to active status.
  - **Direct Links**: Preview SVG (`/api/diagram/{id}/svg`), inspect raw BPMN XML, or open in the Viewer (`UI_BASE_URL`).

---

## 3. Physical Storage Activity Audit (Grouped by ID)

To audit disk usage without flooding the page with individual files, the Storage Audit table groups files in `STORAGE_DIR` by **Diagram ID**:
- **Bundle Badges**: Shows `.bpmn`, `.svg`, and `.json` presence and individual sizes in KB, plus any extra files.
- **Total Bundle Size & Latest Activity**: Combined bundle size and most recent file modification timestamp.
- **Search, Pagination & Limits**: Searchable by Diagram ID and bounded by `STORAGE_AUDIT_LIMIT` and `STORAGE_AUDIT_MAX_DAYS` in `.env`.

---

## 4. Governance & Activity Audit Logs Panel

Below the Storage Audit, `/admin` includes a searchable, paginated **Governance & Activity Audit Logs** table backed by the SQL `audit_logs` table:
- **Retention Badge**: Displays the active `AUDIT_LOGS_RETENTION` policy (e.g. `30d`). Expired rows are pruned automatically on startup and every 6 hours.
- **Action Filter & Search**: Filter by action (`CREATE_DIAGRAM`, `SAVE_DIAGRAM`, `SAVE_FINAL_OVERRIDE`, `UPDATE_METADATA`, `DELETE_DIAGRAM`, `RESTORE_DIAGRAM`, `FORCE_UNLOCK`, `RENAME_FOLDER`, `REINDEX_STORAGE`) or search across actor, diagram ID, and details.
- **Re-index SQL Button**: Triggers `POST /api/admin/reindex` directly from the UI to sync `{id}.json` files on disk into the SQL `diagrams` table.
- **API Endpoints**:
  - `GET /api/admin/audit-logs`: Paginated audit query (`limit`, `offset`, `action`, `diagram_id`, `actor`).
  - `POST /api/folders/rename`: Bulk-renames a virtual folder prefix across SQL and `.json` metadata.
