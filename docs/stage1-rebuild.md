# Stage 1: controls and baseline

The rebuild starts from `57abe816dd8e382f25486564221805b67b2b32b3`.
The original office, ten employees, dashboard data, and locally vendored
Babylon.js are unchanged in this stage. Bella, Nova, employee greetings,
and the two-story office are not implemented yet.

## Controls

- **Move CEO**, lower left, moves the collision-enabled CEO relative to the
  current view. **Camera orbit / look camera**, lower right, changes only the
  camera. Separate pointers can hold the two pads at the same time.
- In third-person, the up/down arrows and I/K raise/lower the camera around
  the CEO, matching the original camera direction. Because the camera points
  at the CEO, raising it tilts the view down. In first-person, up/down look up
  and down instead.
- The view button switches between third-person and first-person. Zoom changes
  camera distance in third-person and field of view in first-person.
- WASD and arrow keys move; I/J/K/L or right-drag look; plus/minus zoom; R
  resets the view; E interacts; Escape exits. Buttons remain keyboard accessible.
- Held input is cleared on pointer release or cancellation, loss of capture,
  window blur, page hiding, game exit, and camera-mode changes.

## Baseline measurements

Five-second requestAnimationFrame samples were collected at the initial game
position in headless Chrome 159 on Linux, at a 1280 x 800 CSS viewport and a
1024 x 640 render buffer. The renderer reported ANGLE SwiftShader. These are
software-renderer observations, not real-GPU performance results.

| Version | Frames | Mean FPS | Median frame | 95th-percentile frame |
| --- | ---: | ---: | ---: | ---: |
| `57abe81` | 32 | 6.38 | 166.6 ms | 183.3 ms |
| Stage 1 controls | 32 | 6.24 | 166.7 ms | 183.3 ms |
| After camera-direction correction | 32 | 6.36 | 166.6 ms | 183.2 ms |

All samples reported 249 meshes, 31 active meshes, 46 materials, and 11
lights. This short software-rendered comparison does not establish a hardware
performance improvement or regression. No office-quality reduction or
scene-performance optimization was made in this stage.

## Verification and limits

Browser checks covered each pad independently and simultaneous simulated
pointer input in both views; pointer release, cancellation, blur and mode
switching; keyboard movement and look; zoom; a wall collision; employee and
computer interactions; Escape and dashboard return. Backup export, restore,
and invalid-backup rejection were checked with temporary data in an isolated
test origin. The test data was removed afterward.

Native desktop mouse clicks and keyboard activation were exercised. Real
multi-touch hardware and a hardware-accelerated GPU were not available in this
environment; those checks remain necessary before Stage 1 can be considered
fully verified.

### Dashboard and interaction regression checklist

- **Passed:** navigation through the dashboard, departments, tasks, reviews,
  memory and office; all ten department records displayed; department selection
  and task-assignment shortcut.
- **Passed:** temporary task creation, validation, status/gate changes and
  deletion; report submission, acceptance, revision and CEO-decision flag;
  memory creation, export and deletion; dashboard counts and activity.
- **Failed in the original baseline as well:** preparing or copying a task brief
  throws `ReferenceError: currentBrief is not defined`. Dashboard code was not
  changed to fix this unrelated pre-existing issue.
- **Passed:** backup export, valid restore and malformed-JSON rejection using
  temporary data and simulated files. Real file-picker/download behavior,
  cancellation, empty files, structurally invalid backups and persistence across
  a reload were not retested.
- **Passed using simulated selection and E input:** all ten employees, one desk,
  all five department entrances and all 18 computer monitors. The tests
  positioned the CEO directly at each target; walking routes and actual
  touchscreen selection were not verified.
- **Passed using simulated pointers:** each control can be released while the
  other remains held, and switching views or exiting clears held inputs.
- **Passed using native desktop mouse input:** releasing either pad outside
  its bounds stops that input. Actual multi-touch capture and release still
  require a physical device.
