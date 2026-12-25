# WindowSmith Architecture

Reflects WindowSmith 1.5.3 (build 33), plus the changes made since for the next release, marked "after 1.5.3".

```mermaid
graph TD
    %% Define Styles
    classDef ui fill:#0f4c75,stroke:#3282b8,stroke-width:2px,color:#fff,rx:5px,ry:5px;
    classDef core fill:#1b262c,stroke:#bbe1fa,stroke-width:2px,color:#fff,rx:5px,ry:5px;
    classDef sys fill:#3282b8,stroke:#0f4c75,stroke-width:2px,color:#fff,rx:5px,ry:5px;
    classDef net fill:#16213e,stroke:#9d8cff,stroke-width:2px,color:#fff,rx:5px,ry:5px;
    classDef target fill:#1a1a2e,stroke:#e94560,stroke-width:3px,color:#fff,rx:10px,ry:10px;

    subgraph UI ["User Interface (SwiftUI)"]
        App["WindowSmithApp<br/>@main · MenuBarExtra(.window)"]
        MenuBarView["MenuBarView"]
        Overlay["PermissionOverlay"]
        SWM["SettingsWindowManager<br/>NSWindow + NSHostingController"]
        SettingsView["SettingsView<br/>General · Shortcuts · Mouse · My Layouts tabs, a file each · LayoutDraft"]
        Snap["SnapLayoutView"]
        Cell["PresetCell"]
        Grid["GridBuilderView<br/>cell selection · grouping"]
        Preview["SnapPreviewOverlay<br/>zone preview"]
        Guides["EdgeGuideOverlay<br/>full screen · lit zone"]
        CTO["ClickThroughOverlay<br/>borderless · click-through NSWindow · rebuilt after sleep"]
        Preview -->|draws in| CTO
        Guides -->|draws in| CTO
        Palette["ZoomPalettePanel<br/>non-activating NSPanel · Liquid Glass · rebuilt per open"]

        App -->|hosts| MenuBarView
        MenuBarView -->|when untrusted| Overlay
        MenuBarView -->|renders| Snap
        MenuBarView -->|renders| Cell
        MenuBarView -->|opens| SWM
        SWM -->|hosts| SettingsView
        SettingsView -->|renders| Grid
        Palette -->|renders| Snap
    Palette -->|Saved grids · first 8| LM
    end

    subgraph Core ["Core Engine (Swift)"]
        WC["WindowController<br/>singleton · ObservableObject"]
        HK["HotKeys<br/>Carbon RegisterEventHotKey · exclusive"]
        UPD["UpdaterController<br/>wraps SPUStandardUpdaterController · automatic-check switch · relaunch watcher"]
        RM["RestoreMemory<br/>each window's frame before WindowSmith moved it"]
        DP["DockPresence<br/>in the Dock only while Settings or an update check is up"]

        subgraph WC_Logic ["WindowController Internals"]
            Geo["Keyboard Moves<br/>KeyboardMove · target worked out on the move queue · WindowMove.perform"]
            Perm["Permission Watch<br/>WindowController+Permissions · trust notification + 1s poll"]
            Cycle["Cycle State<br/>WindowController+Cycling · 5s arrow-key timeout · last layout snap"]
        end

        DSM["DragSnapMonitor<br/>global mouse monitors · drag detection"]
        DSS["DragSnapSettings<br/>mode · layout · trigger · enabled · first-launch defaults"]
        ES["EdgeSnap<br/>edge and corner zones · guide shapes"]
        AT["AppleTiling<br/>reads macOS's own tiling settings"]
        WL["WindowLookup<br/>window at point · coordinate flips · snap rects · CGWindowInfo"]
        AXH["AX<br/>typed attribute reads and writes"]
        LM["Layout Model<br/>Preset.layout · GridMerges.blocks"]
        MATH["SnapMath<br/>placement arithmetic · plain rects in, rects out"]
        ZPM["ZoomPaletteMonitor<br/>pointer resting on a green button · saved button corners"]
        ZPS["ZoomPaletteSettings<br/>one switch · palette + Apple's menu · restored on quit"]

        SH["Shared Helpers<br/>DefaultsKey · StoredChoice · DiagnosticTrace · Timer.inCommonModes"]
        UD[("UserDefaults<br/>presets · hotkeys · drag-snap · green button · block visibility · settings tab · prompt flag")]
    end

    subgraph MacOS ["macOS System APIs"]
        AX["Accessibility API (AXUIElement)<br/>answered by the owning app"]
        CGW["CGWindowList<br/>answered by the WindowServer"]
        WS["NSWorkspace<br/>frontmost app · wake"]
        CG["NSScreen / CoreGraphics<br/>display bounds"]
        GCD["Grand Central Dispatch<br/>serial window-move queue"]
        SM["SMAppService<br/>Launch at Login"]
        DNC["DistributedNotificationCenter<br/>com.apple.accessibility.api"]
        OSL["OSLog"]
        GP["Global preferences<br/>NSZoomButtonShowMenu"]
        WMP["com.apple.WindowManager<br/>EnableTilingByEdgeDrag · EnableTopTilingByEdgeDrag"]
        CEV["Carbon Event Manager<br/>hot keys · input source changes"]
    end

    subgraph Updates ["Update Channel"]
        SPK["Sparkle 2.10<br/>embedded framework"]
        Feed["appcast.xml<br/>EdDSA-signed feed"]
    end

    subgraph Target ["Target Environment"]
        TA["Third-Party OS Window<br/>(Safari, Xcode, etc.)"]
    end

    %% UI to Core
    MenuBarView -->|Triggers Snap / Layout| WC
    SettingsView -->|Saves Presets & Hotkeys| WC
    Overlay -->|Grant Access| Perm
    MenuBarView -->|Check for Updates| UPD
    SettingsView -->|Automatic checks on / off| UPD
    WC <-->|Combine @Published Updates| MenuBarView
    WC <-->|Persists / Loads| UD
    WC -->|Toggles| SM
    SWM -->|Settings open / closed| DP
    UPD -->|Update check started / finished| DP

    %% Core internals
    CEV == "Chosen modifiers, Ctrl+Opt by default · 1-4 · arrows · C · Delete" ==> HK
    HK == "Layout · cycle / throw · center · restore" ==> WC
    WC -->|Frame before and after each move| RM
    WC --> Geo
    WC --> Cycle
    WC --> Perm
    WC --> OSL
    DNC -.->|AX trust changed| Perm
    Perm -.->|Starts mouse watchers on grant| DSM

    %% Core to OS
    WC -->|Queries Frontmost PID| WS
    WC -->|Queries visibleFrame| CG
    Geo == "Dispatches Async Resize/Move" ==> GCD
    GCD == "Injects Coordinates (checked and retried)" ==> AX
    AX == "Translates & Modifies Frame" ==> TA

    %% Drag to snap
    SettingsView -->|Configures| DSS
    DSS -.->|Arms / disarms| DSM
    DSM -->|Which window is moving| WL
    WL -->|Live frame during a drag · window under the pointer| CGW
    WL -->|Element to move · green button · fallback frame| AXH
    AXH -->|One copy-and-check per attribute| AX
    DSM -->|Previews the target zone| Preview
    DSM -->|Screen edges mode: zone under the pointer| ES
    DSM -->|Shows and lights the edges| Guides
    DSM -->|Dragging a snapped window away: original size| RM
    MenuBarView -->|Warns when on| AT
    SettingsView -->|Warns when on| AT
    AT -->|Reads, never writes| WMP
    DSM == "Applies the drop to that exact window" ==> WC
    WS -.->|Wake · display change: rebuild| Preview

    %% One zone decomposition for every consumer
    WC -->|resolveLayout| LM
    Cell -->|preset.layout| LM
    SettingsView -->|preset.layout| LM
    Grid -->|Draws the same blocks| LM

    %% One placement calculation for every consumer
    Geo -->|Zone rects · size presets · arrow-key wrap · display order| MATH
    DSM -->|Zone under the cursor · near-edge test| MATH

    %% Green-button palette
    SettingsView -->|Asks, then configures| ZPS
    ZPS -.->|Arms / disarms| ZPM
    ZPS -->|Hides / restores Apple's menu| GP
    ZPM -->|Every window's button corner, at most once a second| WL
    ZPM -->|Window and button under the pointer| WL
    ZPM -->|Opens beside the button| Palette
    ZPM == "Places that exact window" ==> WC

    %% Shared helpers
    SH -->|One name per saved setting| UD
    DSM -->|Verbose tracing| SH
    ZPM -->|Verbose tracing · common-mode timers| SH

    %% Updates
    UPD --> SPK
    UPD -.->|Update relaunch: keep Apple's menu hidden| ZPS
    SPK -.->|Polls & verifies signature| Feed

    %% Assign Classes
    class App,MenuBarView,Overlay,SWM,SettingsView,Snap,Cell,Grid,Preview,Guides,CTO,Palette ui;
    class WC,HK,UPD,RM,DP,Geo,Perm,Cycle,UD,SH,WC_Logic,DSM,DSS,ES,AT,WL,AXH,LM,MATH,ZPM,ZPS core;
    class AX,WS,CG,GCD,SM,DNC,OSL,CGW,GP,WMP,CEV sys;
    class SPK,Feed net;
    class TA target;
```

## Where the code lives

Each file holds one job. `WindowController` is split by job into extensions in files of their own, while its stored state stays on the class, so nothing that reads it changed:

| File | Job |
|---|---|
| `WindowController.swift` | The app's state, its observers, and the moves a shortcut or menu click makes on the front window |
| `WindowController+Cycling.swift` | Shortcut presses: a layout and its zone cycle, Center, Restore, moving to another display |
| `WindowController+Presets.swift` | Saved layouts: storing, naming, deleting, finding by name |
| `WindowController+Permissions.swift` | Noticing and asking for Accessibility |
| `AccessibilityAccess.swift` | Whether macOS allows control of no apps, some or all |
| `KeyboardMove.swift` | What a keyboard move is, and where it puts a window (`placement`, pure) |
| `WindowMove.swift` | The window-move queue and `WindowMove`, where every move ends |
| `Helper/MenuBarIcon.swift` | The menu bar icon |

Settings is one file per tab (`SettingsGeneralTab`, `SettingsShortcutsTab`, `SettingsMouseTab`, `SettingsLayoutsTab`), built from `SettingsCard` and `SettingsCaption` in `SettingsComponents.swift`; `SettingsView` holds only the tab bar and the permission banner. A grid or size half-made on My Layouts lives in `LayoutDraft`, which the window keeps rather than the tab, so switching tabs leaves it as it was. `ShortcutText`, which writes the shortcuts out, sits beside `ShortcutModifiers` in `HotKeys.swift`.

Each file imports only what it uses, and the narrowest module that has it. The pure geometry and settings files (`SnapMath`, `EdgeSnap`, `ZoomPaletteGeometry`, `Models`, `DragSnapSettings`) import Foundation or CoreGraphics and nothing from the UI, so they test without AppKit or SwiftUI. Files that touch windows import AppKit, which already brings in CoreGraphics and the Accessibility API; ApplicationServices appears on its own only where the Accessibility API is all a file needs. SwiftUI is imported only by views and by the overlays that host them. The project builds with member import visibility on, so a missing import is a compile error rather than something picked up from another file. Turning a zone into a rect on a display is `WindowLookup.snapRect(for:on:)`, beside the other screen conversions.

## Notable Mechanisms

**Primary-display coordinate anchoring.** AppKit measures from the bottom-left of the primary display; the Accessibility API measures from the top-left. Every conversion is anchored to the display whose origin is `(0,0)` rather than `NSScreen.main`, which follows the key window and therefore reports a different — and differently sized — screen whenever the target window sits on a secondary monitor. The flip itself is one function, `SnapMath.flipped(_:height:)`, which is its own inverse; `WindowLookup.flipped` supplies the primary display's height, and every rect and point conversion goes through it.

**Permission detection without polling the user.** A menu bar app never receives `didBecomeActive` when the user flips the Accessibility switch in System Settings, so trust changes arrive two ways: an observer on the `com.apple.accessibility.api` distributed notification, plus a 1-second timer that runs only while untrusted and invalidates itself on grant. The timer is scheduled in `.common` run loop mode so it keeps firing while the menu bar popover is open.

**Access to some apps is not access.** Since macOS 27.3 a person can let an app control chosen apps instead of the whole Mac. `AXIsProcessTrusted` then answers yes as soon as one app is allowed, so WindowSmith looked fully set up while most windows refused to move. After 1.5.3 `AccessibilityAccess` tells three states apart: none, some apps, all apps. On 27.3 and later it also asks `AXIsProcessTrustedWithOptions` about `kAXTrustedCheckTargetAllApplications`; before that, trusted means all apps. With only some apps allowed everything stays on, since it works in those, and the menu and Settings show an orange note with a Fix button. That state is not polled, because someone may have chosen it on purpose; it is checked again on the distributed notification, when the menu opens and when WindowSmith becomes active.

**Asking for access.** Grant Access in the menu and Fix in Settings call `promptForPermissions`. The first time ever (no `hasPromptedForAccessibility` yet) it asks macOS through `AXIsProcessTrustedWithOptions` with the prompt option (for all apps on macOS 27.3 and later, after 1.5.3), which also puts WindowSmith in the Accessibility list. Every later time it opens that list in System Settings and nothing else. Recent macOS shows its "would like to control this Mac" prompt each time an untrusted app asks, not once per app, so before 1.4.3 a re-grant brought the prompt up on top of System Settings. Re-grants are routine during development: macOS treats a build from Xcode as a different app from the release, so switching between them needs Accessibility granted again. The menu's separate Open System Settings link did the same as Grant Access and was removed.

**Shortcuts that belong to WindowSmith.** Since 1.4.0 the shortcuts are Carbon hot keys (`RegisterEventHotKey` with `kEventHotKeyExclusive`), not a global `NSEvent` monitor. A global monitor only listens: the key press still reached the app in front, so ⌃⌥1 could also type into it. A hot key is consumed, and it needs no Accessibility permission to be heard, so the grant no longer has to re-arm anything. Each action is registered by key code with the chosen modifier mask - 1-4 on both the number row and the keypad, the arrows, C and Delete - so the modifier and caps-lock clean-up the old monitor needed is gone. C is looked up through `UCKeyTranslate` in the keyboard layout in use, so Center follows the key marked C on any layout, and every key is registered again when the input source changes. If another app already holds a combination, registration fails for that key alone; an action counts as unavailable only if none of its keys could be had, and Settings marks it.

**One set of modifier keys.** Since 1.5.0 Settings › Shortcuts offers four modifier sets for every shortcut at once - ⌃⌥, ⌃⌥⌘, ⌃⌥⇧ and ⌃⌘ (`ShortcutModifiers`) - rather than a recorder per action, so the keys stay one set that's easy to remember and only what is held changes. ⌃⌥ is the default and what every earlier version used; the choice is written to `shortcutModifiers` only when someone picks another, and a missing or unrecognised value reads as ⌃⌥, so upgrading changes nobody's shortcuts. Which layout sits on each of 1-4 is stored by slot in `hotkeyAssignments` and is independent of the modifiers. ⌥⌘ is left out because ⌥⌘← and ⌥⌘→ switch tabs in Safari, Chrome and Xcode, and an exclusive hot key would take that from them. Changing the choice registers every shortcut again at once, so the "In use by another app" marks are worked out for the new combination straight away; every label in Settings is written from the same choice (`ShortcutText`).

**Pressing a layout again.** A layout's shortcut sends the front window to the layout's first zone, or, if the window already fills one of its zones, to the next one, wrapping round - so ⌃⌥1 twice with Split puts a window left, then right. It goes by where the window is, not by a timer: snap one window, click another and press the same shortcut, and the second still starts at the first zone. A window fills a zone when every edge is within 10pt of it (`SnapMath.zoneIndex(filledBy:)`), which leaves out a maximised window that merely shares the first zone's corner and allows for Terminal rounding to whole lines. An app that keeps a window bigger than its zone, at a minimum size, would fill no zone by that test, so `moveFrontWindow` also keeps a `LayoutSnap`, touched only on the window-move queue: the last window a layout move placed, the layout's zones, the zone, and the frame it landed at. The move counts the window as in that zone only if it is the same window (`CFEqual`), for the same layout, still where it landed. ⌃⌥← and ⌃⌥→ during the 5-second cycle step from the zone the window is in by the same rules, and fall back to the count kept on the main thread only for a window in no zone. Both are worked out on the window-move queue (`KeyboardMove.layoutPress` and `.layoutStep`), so a quick press and arrow always step on from where the previous move actually left the window. Up to 1.5.3 the `LayoutSnap` was read on the main thread at the key press, before the move ahead of it had finished, so a second quick press sent a window too big for its zones back to the first one; after 1.5.3 `WindowController.place` reads and updates it on the queue.

**Two disagreeing answers to "where is this window".** A title-bar drag is carried out by the WindowServer, not by the application — which is why a hung app's window can still be dragged. The Accessibility API asks the *owning application* for its position, so during a drag it returns a stale value and then jumps, measured at roughly 105ms behind the cursor across repeated drags. `CGWindowList` asks the WindowServer instead and tracks the cursor essentially 1:1. Drag detection therefore reads the WindowServer, which also cannot be stalled by an unresponsive app the way synchronous Accessibility IPC into that app's run loop can. The two sources are checked for agreement at mouse-down, and detection falls back to Accessibility if they disagree, so a mismatch can never move the wrong window.

**Distinguishing a window drag from a drag inside a window.** Nothing announces that a window drag has begun, so a candidate window is captured when a press starts to drag and promoted only once its frame actually moves while its size holds steady — a changed size means a resize handle, not a title bar. Cursor distance cannot make this call: the reported position lags far behind the pointer before catching up, so "the cursor moved but the window has not" describes an ordinary drag just as well as a text selection. Only elapsed time separates them, and nothing is drawn before the gesture is confirmed, so waiting costs a few extra probes and no visible latency.

**Desktop widgets are not windows to snap.** Widgets on the desktop belong to Notification Center and sit far below the normal window layer (around -2147483601, against 0 for app windows). The WindowServer lookup at mouse-down only accepts layer-0 windows, so it skips a widget, but the Accessibility fallback answers with the widget's window like any other, and dragging a widget really does move that window. Before 1.3.10 that made a widget pass as a window drag and get snapped on release. Mouse-down now asks the WindowServer which window is topmost under the pointer, and if it sits below the normal layer (a widget, a desktop icon, the wallpaper) the press is ignored outright. Floating windows above layer 0 are unaffected.

**One WindowServer question per click.** Mouse-down runs on every left click in the system, and almost none becomes a window drag, so it asks as little as it can. Since 1.5.2 the window on top of the press is fetched once (`WindowLookup.pressTarget(at:)`), and the answer serves twice: its layer is the widget check above, and when it is another app's ordinary window containing the point, its id and bounds are the WindowServer candidate the drag is tracked by. Only when something else is on top - the menu bar, the Dock, a floating panel - is the full window list copied (`cgWindow(at:)`) to find the app window underneath. Before, every click asked about the top window for the layer and then copied the whole list as well. Measured with 20 scripted clicks, WindowSmith's share went from about 2.6ms to 2.2ms a click. The two answers can differ only under another app's click-through window on the normal layer: the list names that window, while the window on top is the one the press reached, which is the one a drag moves.

**No Accessibility call until a press drags.** Mouse-down keeps only the press point and the WindowServer's answer above. Finding the pressed window through Accessibility - the element under the point, its enclosing window, its frame: two or three round trips into the app clicked, each allowed 0.25s - waits for the first `leftMouseDragged`, so a click that never drags makes none, and clicking a hung app can no longer hold WindowSmith's main thread. The lookup still asks about the point the press began at, not where the pointer has got to. Pairing the AX window with the WindowServer one (`DragSnapMonitor.tracking`) still needs them to agree within a point, and the drag is still measured from the frame at mouse-down, now the WindowServer bounds read then, which is the frame the AX read used to give. The pairing is unaffected by doing it late because the app's own position trails a title-bar drag by about 105ms (above), so on the first drag event it still reads where the press began. An app that keeps up faster reads the moved frame instead, so the pairing also accepts agreement with the window's bounds as the WindowServer gives them right then, asked only if the first comparison fails. Without that, such an app would drop to the AX path and its preview would come late. With the trace on, a title-bar drag now logs DOWN (WindowServer only), then LOOKUP on the first drag event, then CONFIRMED on the probe that follows at once. A text selection logs LOOKUP and is abandoned after 1.5s as before. 20 scripted clicks went from about 2.2ms to 1.85ms of WindowSmith's time each (54ms → 37ms for the 20 since 1.5.1). Of what is left, about 0.9ms is the green-button palette fetching the window list again after the click, which is what keeps its hover accurate.

**A preview that cannot swallow its own gesture.** The zone preview is a borderless, transparent `NSWindow` above the normal window level. It sits directly under the cursor for the entire drag, so it sets `ignoresMouseEvents` — without that it would consume the very drag it exists to illustrate.

**A preview that survives a long sleep.** The snap preview and the edge guides are both drawn in a `ClickThroughOverlay`, one class that holds the window, its fades and the recovery below, so the two cannot handle a lost Space differently. The window is created once and reused, and it joins every Space. After a long lid-closed sleep the Mac wakes from Deep Idle, treats the display as new hardware and rebuilds its Spaces, and a hidden window can come out of that belonging to none: ordering it front then reports success and shows nothing, indefinitely. So a hidden overlay window is discarded on wake and on any display change, and every time it is shown it is asked whether it actually landed on the active Space; if not, it is replaced on the spot.

**One zone decomposition.** A saved grid is rows, columns and an optional list of grouped blocks. `Preset.layout` is the only place that turns that into zones, and it does so through `GridMerges.blocks` - the same function the Custom Grid Builder draws from. The hotkey, the arrow-key cycle, drag-to-snap, both miniatures, the green-button palette and the builder therefore cannot disagree about a layout's shape: there is one answer, not a copy of the arithmetic for each. Zones come out in row-major order with each group at its top-left cell, and that order is what the arrow keys walk.

**One setting for how the blocks look.** Every miniature is the same `SnapLayoutView`, so how strongly its blocks stand out is decided in one place. Block visibility in Settings offers Less, Normal and More: Less is the system separator color every version before 1.3.8 used, while Normal (the default) and More fill with the text color at 22% and 32% in dark mode, 13% and 16% in light. The choice is saved in UserDefaults and each miniature reads it through `@AppStorage`, so changing it redraws the menu bar, the green-button palette and Settings at once, with nothing to pass between them. A saved value it does not recognise reads as Normal.

**A highlight that keeps up with the pointer.** Each zone's highlight used to come from its own SwiftUI `.onHover`, which fires only on that zone's tracking-area enter and exit. Those coalesce and drop on a fast swipe across the small zones, and worst of all in the green-button palette - a non-key floating panel, with another app frontmost - where a box flown over could highlight late or not at all. Since 1.5.3 `SnapLayoutView` instead carries one `PointerTracker` (an `NSViewRepresentable` behind the zone buttons) whose `.mouseMoved` tracking area, set to `.activeAlways`, reports every pointer position; the view hit-tests that against the zone rects and highlights whichever contains it. So the highlight tracks the pointer exactly however fast it moves and whichever app is frontmost, while the zone buttons above it still take the clicks.

**Groups stay on the grid.** A group is stored as integer grid coordinates, never as a fraction of the screen, so every edge it has is a k/rows or k/cols line - the same lines the ungrouped cells sit on. Built-in layouts follow the same rule: Bias is exactly two thirds rather than 0.66, which had left a 23px strip between a Bias window and a Thirds window on an ultrawide. Stored groups are clamped to the grid before use, since shrinking the builder under a group would otherwise leave a hole in the layout - and a hole shows up only as drag-to-snap declining to preview over it.

**Placing a window freely.** Holding ⌘ during a drag suspends snapping. It is checked on every drag event and, after 1.5.3, again at the release, since ⌘ pressed with the pointer already still brings no drag event. Layout mode's layout is looked up once, when the drag is confirmed. The mouse watchers stop when Accessibility is taken away and start again when it is granted.

**Screen edges.** Drag to Snap has two modes: Layout, where a Quick Snap layout's zones are the targets, and Screen edges, where `EdgeSnap` maps the pointer against the visible frame - a corner gives a quarter, a side a half, the top the whole screen and the bottom the third under the pointer; on a portrait display the sides give stacked thirds and the bottom the lower half. Edges are 16pt strips measured from the visible frame, not the full screen, so the bottom zones sit above the Dock rather than behind it, and a corner reaches 10% of the shorter side, clamped to 60-160pt. There is no two-thirds slide: it turned fast window moves into accidental snaps. While a drag is under way `EdgeGuideOverlay`, a click-through full-screen window like the preview, draws one rounded bar per zone along the edges and lights the one under the pointer; a corner's two bars are one shape, so it reads as a single L. Holding ⌘ hides the guides with the snapping. A new install starts with drag to snap on in this mode, since it leaves ordinary window moves alone; anyone upgrading keeps what they had. A first launch is recognised by none of the settings earlier versions write being present, and the choice is written down at once so the next launch does not mistake it for an upgrade.

**Drawing the guides.** A window cannot see or invert what is behind it - macOS composites each app's windows separately - so the guides carry their own contrast instead: since 1.4.2 each bar is a dark edge around a white line around the accent colour, the way the pointer is drawn, and reads on light, dark and coloured backgrounds alike. A corner's two pieces overlap, so each band is filled as one path, every piece inset by the same amount (edge at 0, white at 1pt, accent past the line), inside a layer that is faded as a whole; one fill of overlapping subpaths paints once, so the L has a single outline and no seam. Stroking the pieces instead outlined each one and crossed inside the L. Unlit bars are drawn at 75% and the lit one solid. `EdgeGuideStyle` switches to a solid look when any of Increase contrast, Reduce transparency or Differentiate without color is on in Accessibility > Display: every bar opaque with a fully dark edge, and the lit one marked by a white line twice as thick rather than by shading. The switches are read each time the guides appear, so a change applies on the next drag.

**Leaving Apple's tiling alone.** macOS 15 tiles windows dragged to an edge itself, which fights both drag modes. WindowSmith only reads `EnableTilingByEdgeDrag` and `EnableTopTilingByEdgeDrag` in `com.apple.WindowManager` (missing means on) and, when drag to snap is on, warns in the menu and in Settings with a button that opens Desktop & Dock. It never writes them: they are Apple's settings, and the switch is one click away.

**Restore.** `RestoreMemory` keeps, for each window WindowSmith moves, the frame it had before WindowSmith first touched it, matched by `CFEqual` on the `AXUIElement` and capped at 64 windows. Moving an already-moved window again keeps that first frame, provided the window is still where WindowSmith put it; if the user has moved it since, the new starting point replaces it. Restore Window (⌃⌥⌫ or the menu) puts the front window back and forgets it. With drag to snap on, dragging a snapped window away does the same for its size: once the drag is confirmed the window takes its original size back, keeping the grab point under the pointer, in proportion across the width and at the same distance from the top. After 1.5.3 that size is sent once and not checked (`midDrag`): the drag carries the window on at once, so a check found it elsewhere and sent it back to where the pointer had been, up to five times in a fast drag. A drag snap counts its move from the frame the window had at mouse-down, since by the drop the window has already moved. The original is kept through the drag: dropped into another snap, the move continues from where WindowSmith last put the window, so Restore still goes back to before the first snap; set down anywhere else, the window is forgotten at the drop. Before 1.4.1 the original was forgotten as soon as the drag pulled the window loose, and the drop counted from where it was let go, so Restore after two drag snaps went to the drop point. The record lives only in memory, since a window's identity does not outlast the app that owns it.

**Center.** Center Window (⌃⌥C or the menu) is a keyboard move like a snap, and moves the front window to the middle of its screen's visible frame without resizing it, through `SnapMath.centredOrigin`, rounded to whole points; a window larger than the visible frame starts at its top-left corner instead. It is recorded like any other move, so Restore undoes it.

**One placement calculation.** Hotkey snaps, arrow-key cycling, size presets, moving to another display and drag-to-snap all take their arithmetic from `SnapMath`: a zone's relative rect placed in a screen's visible frame, the zone under a dragged cursor, the next zone in a cycle, a size preset centred and held between 100 and 10,000 points (and, after 1.5.3, never above the usable screen, so a size taller than the display keeps its title bar in reach), the display a window is on and the one beside it. Hotkey snaps and drag-to-snap used to carry separate copies of the placement math, kept in step by hand; one copy means a dropped window and a hotkey-snapped window cannot land a pixel apart. Each edge is rounded to a whole point on its own, so two zones that share a divider share its pixel. The functions take plain rects rather than an `NSScreen` or a window, which is what lets the unit tests check every layout on real display sizes - uneven widths, a display at negative coordinates, a portrait display - for gaps, overlaps and dead spots without moving a window or touching the presets saved in UserDefaults.

**Finding the green button without watching every window.** The palette opens when the pointer rests on another app's green button, so it watches mouse movement - the one feature that does - and nearly all of that work is avoided outright. Every on-screen window's button corner, the top-left 100×70pt where traffic lights can sit under a tall unified toolbar, is fetched from the WindowServer and kept. Those corners cover around a percent of the screen, so almost every movement falls outside all of them and is dismissed with a few comparisons, without asking anyone anything. They are refetched at most once a second while the pointer moves, and marked stale after a click, an app switch, a Space change, or any move WindowSmith makes - the palette, a hotkey, a layout, Restore - since that is when windows usually move; `WindowMove.perform` does that last for every move. The price is that a window moved some other way - Apple's own tiling shortcuts, an app resizing itself, a new window opened from the keyboard - can be missed for up to that second. A longer lifetime was weighed for 1.5.2 and turned down: it would save a window-list copy every few seconds of mousing, but a ⌘N window could ignore a hover for several seconds. Measured, this took the cost while the pointer moves from about 0.56% of a core to about 0.05%.

Inside a saved corner the checks run from cheap to costly. The WindowServer names the single window under the pointer, which measured about three times faster than copying the full window list and does not grow with the number of windows open; only if the pointer is in that window's own corner is the app asked through Accessibility what is there. A green button reports the subrole `AXFullScreenButton`, or `AXZoomButton` in a window that can only zoom. That query is capped at a 0.1s timeout and at most one every 60ms. Throttling must not drop the moment of arrival, though: a resting pointer sends no more events, so a movement that lands inside the 60ms window schedules one look at wherever the pointer ends up, and a corner with no answer is retried every 0.1s for up to a second. Nothing runs while the pointer is still, and nothing at all while the feature is off. Escape, which closes the palette, is watched by a global key monitor added when the palette opens and removed when it closes; until 1.5.2 it was installed with the others and woke WindowSmith on every keystroke typed in any app. Once a green button is found, the palette opens 0.3s after the pointer came to rest, not 0.3s after the app answered: the wait for a turn to ask and the answer itself come out of the dwell instead of adding to it, which had stretched it to nearly 0.4s. An app slow enough that the button is only found on a retry, after the pointer has already rested longer than that, gets its palette at once.

**Saved grids beside the built-ins.** Below the eight built-in layouts the palette offers up to eight of the user's saved grids, in the order of the Presets list, each named because custom grids look alike at that size. They come from `Preset.layout` like every other consumer, so a click moves the hovered window through the same path as a built-in. Size presets are left out: a size is not a place and has no zones. Eight is two rows, which takes the palette from 165pt to 361pt tall; any more and it would stop being glanceable, and a palette that tall still fits above or below a window on a 13-inch display. Presets are read each time the palette opens, so a newly saved grid is offered on the next hover.

**A palette that does not take focus.** The palette is a non-activating `NSPanel`, so choosing a zone leaves the app being arranged in front with its keyboard focus, and its hosting view accepts the first click, since a panel that never becomes key would otherwise spend that click on focusing itself. The chosen zone is applied to the window whose button was hovered, not to whatever is frontmost, which is what lets it arrange a background window. And for the same reason the drag preview needs rebuilding after a long sleep, the panel is not reused at all: it is built on every open and discarded on close. On macOS 26 and later it sits on `NSGlassEffectView`, the Liquid Glass Apple uses for its own green-button menu, with the same 18pt corners. That class does not exist on earlier systems, so it is weak-linked and checked with `#available`: macOS 13 through 15 launch normally and draw the frosted popover material instead.

**Replacing Apple's menu.** Apple's green-button menu is controlled by one system-wide preference, `NSZoomButtonShowMenu` in the global domain. The palette's switch owns it: on writes `false`, off removes it, so the palette and Apple's menu are never both switched on or both off. Because that reaches every app on the Mac, turning the switch on asks first. Since 1.4.0 Apple's menu is hidden only while WindowSmith is running to replace it: quitting removes the preference, and the next launch writes `false` again if the switch is on and it is not already `false`, so a launch where nothing changed writes nothing. Two quits leave it hidden because WindowSmith is about to return: a log-out, restart or shut-down (`NSWorkspace.willPowerOffNotification`) with Launch at Login on, and Sparkle's install-and-relaunch, which its updater delegate reports. macOS doesn't say when a log-out is cancelled, so after 1.5.3 the announcement counts for five minutes (`powerOffLifetime`); before, any later quit still counted as the log-out and left Apple's menu hidden. A crash or force quit runs no code; the next launch puts things right. Apps read the preference only when they start, so windows already open keep whichever menu they started with until their app is reopened. The tests run inside the app and quit it, so the app recognises a test run and never touches the preference during one.

**Release integrity.** Automatic updates are protected by Sparkle, which refuses any build whose EdDSA signature does not verify against the key baked into the app. The manual download is protected by Apple: the DMG and the app inside it are signed with a Developer ID and notarized, with the ticket stapled, so Gatekeeper will not open one that was altered after it was built. No checksum is published on top of that. A workflow on the site checks every push that each appcast enclosure is HTTPS, signed, present in the repo and the length it claims, so a release that does not line up fails there instead of reaching users. On the build side, `release.sh` signs the appcast with the command-line tools from the same Sparkle package the app was built against, found by asking Xcode where this project's DerivedData is, and stops if their version differs from the one `Package.resolved` pins. WindowSmith is on Sparkle 2.10.1 from version 1.3.7.

**Update checks the user controls.** WindowSmith's only network traffic is Sparkle asking the appcast whether a newer version exists, once a day (`SUScheduledCheckInterval`, pinned in Info.plist so the Settings caption stays true). Sparkle asks permission before the first scheduled check, and Settings has a switch for it afterwards. The switch reads and writes Sparkle's own `automaticallyChecksForUpdates`, which Sparkle persists and reschedules on, so there is no second copy of the setting to drift; it follows the answer to the permission prompt, and flipping it counts as that answer. With it off, the network is contacted only when the user chooses Check for Updates.

**Installing updates promptly.** With automatic updates on, Sparkle downloads an update in the background and normally holds it until the app quits. While it waits, every check, Check for Updates included, offers that same update again without reading the feed, and the scheduled checks stop too. A menu bar app that launches at login can go weeks without quitting, so a 1.3.8 copy holding 1.3.9 kept offering 1.3.9 after 1.4.0 was out. Since 1.4.1 the updater delegate takes the install over (`updater(_:willInstallUpdateOnQuit:immediateInstallationBlock:)` returns `true`) and runs Sparkle's install-and-relaunch at the first quiet moment: no mouse button held, which may be a drag being snapped, and none of WindowSmith's titled windows open, such as Settings or an update panel. Otherwise it looks again every 30 seconds. The relaunch goes through the same delegate call as any other, so Apple's green-button menu stays hidden across it.

**Asynchronous injection.** Every move - keyboard snaps, size presets, Center, moving to another display, the green-button palette, drag to snap and Restore - goes through `WindowMove` on one serial background queue, one move at a time. The keyboard path (`moveFrontWindow`) reads the displays on the main thread and hands them over as plain rects (`ScreenGeometry`); everything that talks to the app happens on the queue: finding the front window, reading its frame, working out the target (`WindowController.target(for:)`, pure and unit-tested), moving it, and reading it back for Restore. A hung app therefore costs the queue a second or two, never the main thread, and two quick presses run strictly in turn, the second starting from where the first left the window. Before 1.4.4 the keyboard path looked the window up on the main thread and moved it on a concurrent queue, so two presses of ⌃⌥→ on an app that slides its windows could move one window at once, toggle `AXEnhancedUserInterface` against each other, and hand Restore a half-finished frame as the original. The palette or drag preview leaves the screen the moment a zone is chosen instead of waiting on the app, and the app is given up to a second to answer each question. After 1.5.3 the first write or read-back it doesn't answer ends the move; before, a frozen app was asked up to six more times, holding up every other window's moves. Every path ends in the same call, `WindowMove.perform`, which gives the app its time limit, moves the window, reads it back and notes the move for Restore - from a frame the caller already knows (where a drag began), from where the window is just before, or not at all, for Restore putting a window back.

**One app-wide time limit.** `AXUIElementSetMessagingTimeout` on the system-wide element sets the limit for every Accessibility call in the process that has no limit of its own, and finding the element under the pointer can only be limited that way. Drag to snap sets it to 0.25s on every click and the green-button check to 0.1s on every hover, so it changes all the time. Anything that moves a window therefore carries its own: `WindowLookup.focusedWindow` gives the app and the window it answers with 1s (`moveTimeout`), and the palette and drag paths set 1s on the element they already hold. Before 1.4.4 the keyboard path had none, so after a hover a shortcut aimed at a busy Xcode or Electron app could run out of time and leave the window where it was.

**Moving to another display.** ⌃⌥← and ⌃⌥→, outside a zone cycle, send the front window to the display beside it, keeping its place and size as fractions of the usable screen. Displays are taken left to right by their left edges, top to bottom where two share one, and the ends wrap round (`SnapMath.neighbourScreenIndex`). `NSScreen.screens` promises nothing about order beyond the primary display coming first, so before 1.4.4 following it could skip past the display beside the window once three were connected.

**In the Dock only when needed.** WindowSmith is an agent app (`LSUIElement`), but its own windows - Settings and Sparkle's update panels - cannot come forward unless it is a regular app while they are up. `DockPresence` keeps two flags, Settings open and an update check under way, and is a regular app while either is set; setting either flag applies the policy at once. Settings sets its flag on open and clears it on close; Check for Updates sets the other, and Sparkle's `standardUserDriverWillFinishUpdateSession` clears it when the check ends. Before 1.4.4 only closing Settings went back to the agent policy, so Check for Updates from the menu left a Dock icon behind, and closing Settings mid-check sent Sparkle's panel behind other apps. After 1.5.3 `SettingsWindowManager` watches its own window close; `WindowController` used to compare every closing window with it, which built Settings in the background just to compare.

**One copy of each small rule.** Several rules used to be written out wherever they were needed, so they could drift apart. Each now lives once: whether two frames count as the same window (`CGRect.isNear`, with the 10pt allowance for apps that round sizes in `SnapMath.appRoundingTolerance`, shared by `WindowMove`, `RestoreLog` and the layout shortcuts); the 100-10,000pt hold on size presets (`SnapMath.clampedPresetSize`, used by placement and by the Settings fields); the display under a point (`WindowLookup.screen(containing:)`); and WindowSmith's own process (`WindowLookup.ownPid`). Every UserDefaults key is named in `DefaultsKey`, so the first-launch check builds its list of earlier settings from the same names the code writes, and a key cannot be misspelt in one place. Every pick-one-of setting - shortcut modifiers, block visibility, drag mode and trigger, the Settings tab - conforms to `StoredChoice`, which reads a missing or unrecognised saved value back as that setting's fallback. The drag and green-button watchers share `DiagnosticTrace` for their optional verbose logging and `GlobalEventMonitors` for adding and removing their event monitors, which also holds the rule that a watcher runs only when it is switched on and Accessibility is granted. Launch at Login is read and set through `LaunchAtLogin`, by Settings and by the green-button setting deciding whether Apple's menu should come back on quit, and the timers that must keep running while a menu is open come from `Timer.inCommonModes`, which also gives each a tolerance of a tenth of its interval so macOS can fire it alongside other work rather than waking for it alone - at most 30ms on the palette's dwell.

The two system interfaces are read in one place each, too. Every entry of the WindowServer's window list is read by `CGWindowInfo`, in place rather than through Swift dictionaries after 1.5.3 (about 0.20ms to 0.16ms per list), whose `isOtherAppWindow` is the single test - normal layer, another app's process - that drag to snap, the green-button corners and the window under the pointer all apply; the desktop-widget check reads the same entry's layer, and on mouse-down both come from the one entry `pressTarget(top:at:)` is given. Every Accessibility attribute goes through `AX`, which copies the value and checks its type before handing back an element, string, bool, point or size, so nothing elsewhere casts an untyped reference. Finding another app's element under the pointer, with its own time limit, is one function (`otherAppElement(at:timeout:)`) shared by the click path and the hover path.

The views follow the same rule. Section headings in the menu, the green-button palette and Settings are one `SectionTitle`, every Settings card is `cardStyle()` (with a custom heading where it needs one, as the green button's glyph does), and the menu's small buttons are `smallBorderedButtons()`. A `SnapLayoutView` snaps the front window unless it is given something else to do, which only the palette does. The questions the menu and Settings used to answer separately - how a size preset reads (`Preset.sizeLabel`), which shortcuts hold a layout (`slots(for:)`), and which saved presets a picker offers (`pickablePresets(includingSizes:)`, grids only for drag to snap) - each have one answer.

**Moves that arrive.** `WindowMove` writes size, then position, then size again, so an app that shrinks a window to fit the screen it is leaving gets the full size once the window is on the new one. It then reads the frame back and sends it again until the window is within 10pt of the target, the window stops moving between tries (a minimum size or a frame the app insists on), or five tries have gone by: the first is checked after 10ms and the rest after 100ms, so a window that never arrives is let go within about half a second. That loop is `WindowMove.untilArrived`, with the parts that talk to the app passed in, so the tests run it against a pretend window. Apps with `AXEnhancedUserInterface` on, which they switch on for assistive tools such as VoiceOver or Grammarly, slide a window to its new frame, and a write sent mid-slide lands partway. Before 1.4.1 a layout could take ten clicks to arrive that way, a step at a time. `WindowMove` switches the setting off on the app for the move and puts it back afterwards, as Rectangle and Magnet do.
