# User & Modeler Guide

This guide covers everyday interactions within the **BPMN Architect UI**, from browsing virtual folders and marking diagrams as Final to collaborative modeling and live presentation/annotation mode.

---

## 1. Process Library (`/`)

The Process Library serves as the home dashboard:

- **Global & Offline Search**: Searches across diagram names, categories, authors, and folder paths via the SQL-backed API (`GET /api/diagrams?q=...`), gracefully falling back to your locally cached recent diagrams if the API service is offline.
- **Virtual Folders & Bookmarkable URLs (`/#/folder`)**:
  - Browse nested organizational folders using the top **breadcrumb trail** (`All / Clinical / Emergency`) and the responsive **subfolder grid**.
  - Clicking any folder updates the browser URL hash (e.g. `https://intranet.org/#/Clinical/Emergency`) so teams can bookmark and share direct folder links.
  - **Hidden Folders (`!`)**: Any folder segment starting with `!` (e.g. `/!sandbox` or `/Clinical/!drafts`) is unlisted — it will not appear in folder lists, autocomplete, or general searches, and can only be opened directly via its `#/!folder` URL.
  - Depending on server configuration (`VIRTUAL_FOLDERS`), folders either narrow down recursively (`Filter: Includes subfolders`) or list only diagrams at the exact folder reached (`Scope: Exact folder`).
- **Process Cards & Governance Badges**:
  - High-resolution SVG preview, friendly title, category, folder pill, author, and relative timestamp (`5m ago`, `2h ago`) with exact date/time hover tooltips.
  - Status badges for **Private** (visible only to author & admins), **Final** (protected from casual edits), and **Locked by [User]**.
- **Searchable Create Process Modal**:
  - Filterable template gallery (`Search templates...` + category dropdown) backed by `templates/templates.json`.
  - Set **Visibility** (`Public` or `Private`), **Folder Path** (with autocomplete), or upload an existing `.bpmn` XML file.
- **Offline Local Draft (No API Required)**:
  - If the API service is unavailable, users can still create and edit **1 Local Browser Draft** (`New Local Draft` in the offline banner or via `+ New Process`), cached in browser `localStorage`.
  - Once the API service is reachable again, a **Publish** button appears on the Local Draft card so the user can choose a **Folder Path** and **Visibility** (`Public`/`Private`) and save it to the server.

---

## 2. Dedicated Process Viewer (`/view/`)

Clicking any diagram opens `/view/?id=[id]` in **safe read-only mode** so staff can inspect, zoom, and export without acquiring an edit lock.

### Viewer Capabilities
- **Navigation & Inspector**:
  - Mouse-wheel zoom, click-drag panning, **Auto-Fit**, and **Grid** toggle.
  - **Collapsible Sidebar** (auto-collapsed on smaller screens `< 992px`): shows metadata, folder path, scrollable description, lock status, and **Selected Block Details** (click any block on the canvas to read its `<bpmn:documentation>` description).
  - **Hover Flow Animation & Overlap Line Jumps**: Hovering over a node or sequence flow animates dashed pulses along connected paths; crossing lines render electrical-style bridge arcs.
- **Marking a Diagram as Final**:
  - The diagram **Author** or an **Admin** sees a **Mark as Final** / **Re-open (Unmark Final)** button in the Viewer sidebar (and in the Editor's Governance section).
  - When a diagram is **Marked as Final**:
    1. Clicking **Edit Process** first prompts `"Edit this project?"`.
    2. A second confirmation warns `"This file has been marked as final, proceed?"` (and depending on `FINAL_EDIT_POLICY`, non-author/non-admin users are blocked from editing until an author or admin re-opens it).
    3. Direct bookmarks to `/edit/?id=...` enforce the same Final confirmation and authorization check.

---

## 3. Interactive Process Modeler (`/edit/`)

Clicking **Edit Process** opens the collaborative modeler at `/edit/?id=[id]`.

### Compact Menu Bar & Collapsible Sidebars
- **File**: `Save`, `Save & Close`, `Export to SVG`, `Download BPMN`.
- **Edit**: `Undo`, `Redo`, `Reroute` (auto-routes all connections cleanly), `Add Layout` (searchable layout insertion).
- **View**: `Autofit`, `Grid`, `Metadata` (left sidebar toggle), `Properties` (right sidebar toggle), `Presentation Mode` (opens `/embed/?id=...&annotate=true`).
- **Lock & Yield Lock**: Displayed inline on the right of the top bar so you can yield your edit token anytime.

### Native Palette, Searchable Blocks & Layouts
- **Native `.djs-palette`**: Includes standard BPMN elements plus **User Task**, **Service Task**, **Parallel Gateway**, **Collapsed Sub-Process**, **Comment / Text Annotation**, **Search Blocks (`Ctrl+K`)**, **Add Layout**, **Auto-Route Connections**, and **Toggle Line Jumps**.
- **Add Layout (Non-Destructive)**: Opens a searchable modal of templates from `templates/templates.json`. Selecting a layout inserts its blocks and flows **to the right side of your existing diagram** without overwriting anything.
- **Custom Right-Click Menu**: Right-click any element or canvas area for **Rename**, **Copy**, **Cut**, **Paste**, **Bring to front**, **Send to back**, and **Delete**.
- **Coloured Swimlanes & Elements**: Use the Context Pad palette icon (or the Properties sidebar) to apply accessible colour swatches to Pools, Lanes, Tasks, and Gateways.

### Resizable Properties Sidebar & Branching Conditions
- Drag the left edge of the **Properties** panel to resize (`240px–520px`), or hide it via **View &rarr; Properties**.
- Edit **Name**, **ID**, **Description** (stored natively in BPMN `<bpmn:documentation>`), and **Background & Border Colour**.
- **Gateway Conditions**: Selecting an outgoing sequence flow from an Exclusive, Inclusive, or Complex Gateway reveals the **Conditions** section:
  - **Make default path**: Marks the flow as the gateway's default branch.
  - **Condition**: Stores formal expressions (e.g. `=safe==True`) inside `<bpmn:conditionExpression>`.

### Real-Time Validation Issues
- The bottom-left **Validation issues (N)** dock checks for missing Start/End events, disconnected nodes, missing incoming/outgoing flows, and unnamed tasks. Clicking any issue selects and centers the canvas on that block.

### Keyboard Shortcuts
| Shortcut | Action |
| :--- | :--- |
| `Ctrl + K` / `Cmd + K` | Open Searchable Blocks picker |
| `Ctrl + Z` / `Cmd + Z` | Undo last canvas operation |
| `Ctrl + Y` / `Cmd + Shift + Z` | Redo canvas operation |
| `Delete` / `Backspace` | Delete selected element |
| `Space + Click-Drag` | Canvas pan mode |
| `Ctrl + Scroll` | Zoom in / out |

---

## 4. Presentation & Embed Mode (`/embed/`)

The `/embed/?id=[id]` route provides a distraction-free fullscreen canvas ideal for live walkthroughs, screen sharing, and `<iframe>` embedding in SharePoint, Confluence, or intranet portals.

```html
<iframe
  src="https://domain.intranet.nhs.uk/bpmn-architect/embed/?id=A2nX5VOZAp1W"
  width="100%"
  height="600"
  frameborder="0"
  allowfullscreen>
</iframe>
```

### Embed & Presentation Controls
- **Top-Right Floating Bar**: Keeps the bottom-right `bpmn.io` attribution clear while providing **Auto-Fit**, **Zoom In/Out**, **Gridlines Toggle** (`?grid=false` to start without grid), **Annotate**, **Direct SVG**, and **Open in Viewer**.
- **Bottom-Left Watermark**: Subtle BPMN Architect logo linking to the documentation portal.

### How to Use Annotation & Pointer Mode
Open `/embed/?id=[id]&annotate=true` (or click **View &rarr; Presentation Mode** in the Editor, or click **Annotate** in the top-right Embed toolbar):
1. **Pointer**: Activates a glowing red laser pointer that tracks your cursor during live presentations without modifying the diagram.
2. **Draw**: Activates freehand SVG drawing directly on the diagram layer.
   - Drawings **pan and zoom in sync** with the BPMN diagram.
   - Click-drag panning is automatically disabled while **Draw** is active so you can sketch freely; **wheel scroll/zoom** and **middle-click / modifier-click pan** continue to work normally.
   - Choose pen colours (**Red**, **NHS Blue**, **Amber**), **Undo** individual strokes, or **Clear** all annotations.
3. Annotations are temporary presentation overlays and are never saved into the underlying `.bpmn` file.
