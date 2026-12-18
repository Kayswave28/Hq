# Phase 1: Dashboard preservation record

## Scope and baseline

This record describes the `Index.html` dashboard before the Babylon.js phase.
The application is a single HTML file: its page markup, CSS, application logic,
and current Three.js simulation are inline. `README.md` contains only `# Hq`.
There is no package manifest, build pipeline, backend, authentication, or
automated test suite in the repository.

The original file is preserved byte-for-byte at
[`../backups/Index.html.phase1.bak`](../backups/Index.html.phase1.bak).
Its SHA-256 matches the untouched `Index.html` baseline:

`c03e7e3eb36b14ee1d5527006d1664f057540c09dbdafcabd04bf4e0362e0bb1`

## Dashboard features and workflows

- **CEO dashboard:** shows department count, open task count, reports awaiting
  review, CEO decisions, recent activity, and the GREEN/YELLOW/RED approval
  rules. Links lead to the department directory, tasks, review center, memory,
  and office simulation.
- **Department directory:** ten fixed departments, each with an emoji, name,
  bot title, responsibilities, task instruction, and its assigned tasks.
  Selecting a department offers a shortcut to create a task for it.
- **Tasks:** create and delete tasks; change task status and approval gate; and
  prepare/copy a structured task brief for manual execution in ChatGPT. The
  seven starter tasks cover niche research, operating rules, suppliers,
  selection, listing preparation, and launch content.
- **Review center:** submit department reports, mark them accepted, request
  revisions, or flag CEO decisions. Accepted reports are also added to shared
  memory. The center separates the report inbox, CEO approval queue, and
  accepted reports.
- **Business memory:** add and delete typed records, including facts,
  decisions, operating rules, assumptions, and lessons/risks. Accepted reports
  become memory records of type `Accepted report`. Memory can be exported
  separately as JSON.
- **Activity and backup:** business actions add dated entries to the dashboard
  activity feed. The dashboard can export the complete saved state as JSON and
  now has a “Restore HQ backup” control to select a JSON backup for import.
- **Office simulation:** a Three.js scene contains an executive suite,
  conference room, marketing, operations, and technology rooms; furniture;
  ceiling lights; ten department avatars; and toggleable floor labels. Avatar
  body colors, in department order, are `#497da6`, `#8b6caa`, `#b96e87`,
  `#4f9a83`, `#c28d4c`, `#4e80b5`, `#8c9c56`, `#9b6c54`, `#528d9c`, and
  `#8b729c`. Clicking an avatar fills the employee detail panel with its bot
  name and department responsibilities. There are no floating employee
  labels. It is currently a visual simulation, not an implemented playable
  character game.

The ten fixed department records are Research & Market Intelligence, Product &
Supplier Intelligence, Brand & Creative Design, Store Development &
Operations, Marketing & Growth, Faceless Content Production, Customer
Support, Finance & Analytics, Compliance & Quality, and Executive Manager.

## Navigation

`showPage(page)` toggles the `hidden` class across the six page sections:
`dashboard`, `departments`, `tasks`, `reviews`, `memory`, and `simulation`.
The header buttons call this function. Opening `simulation` schedules
`initThree()` and `resizeThree()`. Dashboard and simulation have explicit
active-button IDs; the other navigation buttons do not have mapped IDs.
Dashboard cards and action buttons also navigate directly to these pages.

## JavaScript functions

### State, safety, and navigation

- `save()` serializes `state` to local storage and warns if saving fails.
- `load()` parses the stored value and merges its top-level fields over defaults.
- `log(message)` prepends a dated activity entry, keeps at most 40, saves, and
  rerenders.
- `escapeHTML(value)` escapes HTML-significant characters before display.
- `showPage(page)` changes page visibility and initializes the simulation.

### Departments and tasks

- `renderDepartments()` builds the department cards and task/report selectors.
- `selectDepartment(i)` displays a department's instructions and task list.
- `addTask()` validates and creates a task.
- `updateTask(id, field, value)` updates a task field and logs the change.
- `prepareBrief(id)` formats the department/task brief and displays it.
- `copyBrief()` copies the prepared brief when clipboard access is available.
- `renderTasks()` draws task cards and status/gate controls.
- `deleteTask(id)` confirms and removes a task.

### Reports, memory, dashboard, and files

- `submitReport()` validates and adds a report to the review inbox.
- `reviewReport(id, action)` accepts, requests revision, or flags a report for
  CEO decision; accepting also creates a memory record.
- `renderReports()` draws pending, accepted, and decision-queue reports.
- `addMemory()` validates and adds a business-memory record.
- `deleteMemory(id)` confirms and removes a memory record.
- `renderMemory()` draws saved memory records.
- `exportMemory()` downloads memory as `HQ-business-memory.json`.
- `downloadFile(name, content, type)` creates a Blob download through an anchor.
- `exportBackup()` downloads the full state as
  `AI-Ecommerce-HQ-backup.json`.
- `validateBackup(data)` verifies the required top-level fields, their types,
  department indexes, and the expected task/report/memory/activity record
  fields and values.
- `importBackup(file)` rejects empty or unreadable files, parses JSON, validates
  its dashboard structure before replacing state, then saves and rerenders.
  Invalid input produces an explanatory alert without changing current state.
- `renderDashboard()` updates KPI counts and recent activity.
- `renderAll()` rerenders the dashboard, departments, tasks, reports, and
  memory, then saves.

### Current Three.js simulation

- `initThree()` creates the renderer, scene, camera, office geometry,
  employees, employee picking, and resize listener.
- `resizeThree()` adjusts the camera and renderer to the simulation container.
- `resetCamera()` is assigned once inside `initThree()` and again at top level.
  Initialization replaces the top-level handler with the inner version, which
  returns because `player` is never created.
- `toggleLabels()` toggles the room-label meshes.
- Nested scene builders in `initThree()`: `box()`, `floorLabel()`, `room()`,
  `desk()`, and `avatar()`.

## Local storage and state shape

The key is exactly `AI_ECOM_HQ_MAIN_V1`. `save()` stores `JSON.stringify(state)`
under this key. The default top-level shape is:

```js
{
  tasks: [
    {
      id: string,
      title: string,
      dept: number, // index 0–9 into the fixed department list
      gate: "GREEN" | "YELLOW" | "RED",
      desc: string,
      status: "Queued" | "Working" | "Blocked" | "Done"
    }
  ],
  reports: [
    {
      id: string,
      dept: number,
      title: string,
      body: string,
      task: string,
      gate: "GREEN" | "YELLOW" | "RED",
      status: "Pending review" | "Accepted" |
        "Revision requested" | "CEO decision required",
      date: string
    }
  ],
  memory: [
    { id: string, type: string, title: string, body: string, date: string }
  ],
  activity: [{ message: string, date: string }], // newest first, max 40
  selectedDept: number
}
```

The seven starter task objects are assigned IDs `task-0` through `task-6`.
Report, memory, and later task IDs are generated from `Date.now()`. Dates are
formatted with the browser's locale. Department definitions and employee
appearance are currently code constants, not persisted in this state object.
`load()` preserves defaults for missing top-level fields by merging stored
fields. `importBackup()` validates the full required structure before replacing
state with the imported object.

## Backup and import verification

Before adding the restore control, a second backup was created at
[`../backups/Index.html.phase1-before-restore-control.bak`](../backups/Index.html.phase1-before-restore-control.bak).
Its SHA-256 matches the then-current `Index.html`. It was copied to a
temporary restore-check file and compared byte-for-byte, confirming it can be
restored without altering the working source.

The existing backup JavaScript was exercised using Node with browser APIs
stubbed: export created `AI-Ecommerce-HQ-backup.json` containing the complete
serialized state and invoked the download path. A valid backup restored state,
called save and rerender, and reported success. Malformed JSON, an empty file,
missing required fields, and a field with the wrong type were rejected; each
case preserved existing state and did not save or rerender.

The visible “Restore HQ backup” button opens the hidden file input, which
accepts JSON files and asks for confirmation before calling the existing
`importBackup(file)` handler. Cancelling leaves current data untouched;
confirming imports the selected file. The input is cleared after selection so
the same file can be selected again. Import validation requires `tasks`,
`reports`, `memory`, and `activity` arrays plus a valid `selectedDept` index.
Records are checked for their expected fields and types before state changes.

The local browser check confirmed the button opens the file chooser, and a
selected file reached a temporary handler spy through the input's change
handler. The chooser test used the `.bak` source backup; a valid `.json`
file-picker test was not completed because the browser upload was declined.
The browser also could not load the existing Three.js CDN imports in this
environment, so the module did not initialize there. The final confirmation
gate was checked separately to verify canceling does not call the importer and
confirming does. The real import handler was exercised by the Node test above.

## Three.js replacement boundary for a later phase

The existing engine references are the import-map entries for `three` and
`three/addons/`, plus the ES-module imports of `THREE` and `OrbitControls`.
The simulation-specific replacement area is `initThree()`, `resizeThree()`,
the two current `resetCamera()` assignments, `toggleLabels()`, and the nested
scene builders and raycasting handler in `initThree()`. The scene uses Three.js
for geometry, meshes/materials, lighting, camera, renderer, labels, avatars,
and employee picking.

The page also contains `THREE.Clock`, unused player/body/limb variables, and
movement flags. The HTML has simulation controls styling but no corresponding
keyboard or on-screen movement controls. No player is created and there are no
movement handlers. `initThree()` calls `animate()`, but no `animate` function
is defined in the file. These simulation gaps are documented for the later
Babylon.js phase; they were not altered here.

## Preservation check

The only `Index.html` change is the dashboard restore button and its JSON file
input, connected to the existing import handler. Dashboard styling, workflows,
and export behavior remain unchanged. The separate pre-change backup is
byte-for-byte restorable. No Babylon.js, Phaser, or Supabase code was added.
