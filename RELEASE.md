### Stream Deck plugin for X-Plane 12

Native plugin for **macOS** and **Windows**. Controls X-Plane 12 through its Web API: any DataRef or command on a button, live values and state-based images.

### What's New in v1.7.5

  - **EC135 profile for the Stream Deck XL, greatly extended** — now covers most of the cockpit:
    - **Autopilot** (new page): AP, A.TRIM, FORCE TRIM REL, HDG, NAV, APP, GS, VS, IAS, ALT, ALT.A and TEST, with live values for heading, vertical speed, airspeed and altitude, plus buttons to adjust them and heading sync.
    - **ICP**: EXT, NAV, PFD, ND, map range, DH, baro/QNH, attitude reference and course source on one page.
    - **Ground**: SAS controls (SAS decouple, yaw SAS, P/R SAS, pitch damper) and HI NR added; the main switch, FADEC, generator and battery layout was reworked.
    - **GTN 750** (new page): HOME, Direct-To and the FMS knobs. Requires the TDS GTNXi.
    - **Transponder** now has its own page and shows the current code.
    - **Tools** (new page): searchlight control, hoist, sling load, helmet visor, weight & fuel, HEMS tablet.
    - **Start page**: GPU, strobe, nav, beacon and landing lights, and direct links to Tools, ICP and View.
  - **New icons**: push buttons in yellow, orange, gray, purple and brown, and arrow keys in neutral gray.
  - Updated to the Stream Deck SDK 3.x. General improvements to stability.

### What's New in v1.7.4

  - General improvements of stability, security and maintainability.
  - Link to the plugin website

### What's New in v1.7.3

  - **Optional condition for DataRef Toggle and DataRef Switch** — a press is only executed if another DataRef meets a comparison, for example a switch that can only be turned on while the main switch is in position 2. This allows cockpit interlocks. The condition can apply to both directions or just one. If it is not met, the button shows the alert, or ignores the press silently with **Hide Blocked Alert**. Existing profiles are not affected.
  - **New EC135 profile** — added to the included helicopter profiles. Requires v1.7.3 or later.
