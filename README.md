# MacRazer MX: Razer mouse control for macOS

> **MacRazer MX is a fork of [MacRazer](https://github.com/SorcRR/MacRazer) by
> [SorcRR](https://github.com/SorcRR)** (GPL-2.0-or-later), maintained by
> [cortinadev](https://github.com/cortinadev) at
> [cortinadev/MacRazer-MX](https://github.com/cortinadev/MacRazer-MX). Everything below that
> isn't listed here is upstream's work, and the credit for it is theirs.
>
> **What it adds**
> - **Gesture mode** for the mouse's extra buttons: hold a button and move the mouse up, down,
>   left or right to run a different action for each direction (Mission Control, Launchpad,
>   and the next or previous Space by default). Mission Control and the Spaces follow the
>   pointer like a trackpad swipe: the desktop slides with your hand and Mission Control opens
>   as you move, and it finishes or snaps back when you let go. See [Gesture mode](#gesture-mode).
> - **DPI button remap** on the Razer Cobra HyperSpeed over Bluetooth, as well as the Basilisk
>   V3 X HyperSpeed, where upstream only has it. The button can take any action, a gesture
>   included. On the Cobra a gesture is hold and swipe, done by switching the mouse to Razer's
>   driver mode while MacRazer MX runs. See [The DPI button](#the-dpi-button).
>
> **What is different from upstream**
> - **No update checks.** The fork has no release feed of its own, and must never offer
>   upstream's releases, which would replace it with an app that lacks these features. To update,
>   pull and build again.
> - **No reporting.** It never contacts upstream's report server, so it sends no usage counts,
>   crash reports, issue reports or device reports. Where upstream offers an email address, the
>   app points to this fork's [GitHub issues](https://github.com/cortinadev/MacRazer-MX/issues).
> - **Its own identity**: the app is "MacRazer MX", bundle ID `com.cortinadev.macrazer-mx`, with
>   its own preferences and its own Application Support folder. It can be installed next to
>   upstream's MacRazer, but **don't run both at once**: both would talk to the mouse and install
>   event taps. macOS also treats it as a different app, so Accessibility and Input Monitoring
>   have to be granted to it again.
> - **No published releases.** You build it from source (see [Build and run](#build-and-run)).
>
> The gesture and DPI button features were first exercised by unit tests only. On a real Cobra
> HyperSpeed over Bluetooth, the DPI button's remap has been tried, and so have the mouse's
> driver mode and the two keys it reports the button as, first with the trace and then through
> the finished feature (details [below](#the-dpi-button), including what is still untried).
> Gestures that follow the pointer have been tried on a real mouse on macOS 26.3 and, with a
> Cobra HyperSpeed over Bluetooth, on macOS 27.2.1, which takes them another way (see
> [Gesture mode](#gesture-mode)); the rest of gesture mode has not.

A native menu bar app to control Razer mice on macOS. Razer does ship a Synapse for Mac now,
but its [supported-device list](https://mysupport.razer.com/app/answers/detail/a_id/14809/~/razer-synapse-for-mac-supported-and-compatible-devices)
is short and doesn't include the Cobra HyperSpeed or Atheris — this fills that gap. It talks
to the mouse directly over USB HID (no kernel extension, no driver install), using a protocol
ported from [OpenRazer](https://github.com/openrazer/openrazer).

Upstream's website, whose download and setup help are for upstream's app, not this fork:
[macrazer.com](https://macrazer.com/?utm_source=github&utm_campaign=readme)

Works best with the **Razer Cobra HyperSpeed** and the **Razer Atheris**, the two devices this
has actually been tested on. It detects any Razer mouse by name and should work with other
Razer mice that use the same HID protocol family, but those are untested, so treat support as
"likely to work, not verified" until someone confirms it on real hardware.

> Unofficial. Not affiliated with, authorized by, or endorsed by Razer Inc. See [NOTICE.md](NOTICE.md).

<p>
  <img width="380" alt="MacRazer popover: battery, DPI stages, polling rate, lighting, buttons and profiles" src=".github/screenshots/popover.png" />
  <img width="372" alt="Battery Usage: discharge curve, rate, time left and past charges" src=".github/screenshots/battery-usage.png" />
</p>


## Features

- **Battery** percentage in the menu bar, charging status, and a learned time-until-empty
  estimate. History and the estimate are kept per physical device (by serial number).
- **Battery usage graph**: a chart button beside the battery percentage opens the current
  discharge curve, the discharge rate, time since the last full charge, and a trend chart of
  past charge cycles with their average length.
- **DPI** with a slider (capped at each model's real maximum), the mouse's own preset stages
  read from the device, and a recallable custom value (per device).
- **Polling rate**: 125 / 500 / 1000 Hz.
- **RGB lighting**: static colour via an inline hue/saturation wheel, plus breathing,
  spectrum, wave (with a speed slider), off, and a brightness slider.
- **Sliders follow the scroll wheel**: scroll over any slider in the popover to move it.
- **Low battery alert**: a notification when the battery drops below 15%, once per charge.
- **Profiles**: save DPI, polling rate, lighting and button remaps under a name, and switch
  between them from the popover. Saved per device.
- **Themes**: System, Dark, Light or Razer Green, with an optional glass effect, in
  Settings › Appearance. A two-column popover is there too. It's always used while a keyboard
  or mousepad is connected.
- **Connection sounds** when the mouse connects or disconnects (can be turned off).
- **Button remapping** for the extra buttons (software, via a CGEvent tap): keyboard
  shortcuts (presets or a custom recorder), mouse clicks, media keys, or a **gesture** (hold
  the button and swipe; see [Gesture mode](#gesture-mode)). Saved per device. If another mouse
  app (Mac Mouse Fix, SteerMouse, BetterMouse) takes the side buttons' clicks first, the page
  names it so you know which one to quit.
- **DPI button remap** over Bluetooth on the Basilisk V3 X HyperSpeed and the Cobra HyperSpeed:
  any action, a gesture included, or back to DPI Cycle. On the Cobra a gesture is hold and
  swipe (driver mode, partly tried on a real Cobra). See [The DPI button](#the-dpi-button).
- **Reverse scrolling on Razer mice**, under Settings › General. Reverses wheel and tilt
  scrolling on Razer mice while trackpads and other mice keep their directions. Off by
  default and saved once for the app. Requires Accessibility and MacRazer running; it does
  not change macOS's Natural scrolling setting.
- **Any Razer mouse is detected and named.** Controls a model lacks are hidden automatically
  (no lighting on the Atheris, no battery UI on wired-only mice). A Razer keyboard or other
  product that is never a mouse is not taken for one.
- **Keyboard and mousepad lighting.** Each Razer keyboard or mousepad next to the mouse gets
  its own card in the popover, with its own colour, effect and brightness. Each can also
  follow the mouse's lighting. Tested on the Cynosa Chroma, Cynosa Lite, Joro, Ornata V3 and Ornata V3 X
  keyboards and the Firefly V2, Firefly V2 Pro, Goliathus Chroma and Goliathus Chroma Extended
  mousepads. The Cynosa Chroma Pro, the Ornata V3's other versions and the
  Goliathus Chroma 3XL use the same commands but are untested. An untested one's card has a
  Test it button.
- **Asks for help with a new mouse.** When a mouse MacRazer doesn't fully support connects, a
  small window offers the device test (see below). It can be turned off in Settings.
- Settings are written to the mouse's **onboard memory** where supported, so they persist when
  the app is not running.
- **Starts at login** (on by default, switchable in the popover and in System Settings ›
  General › Login Items), so the menu bar item is there after a reboot.
- **No update checks in MacRazer MX.** Upstream's app updates itself from its GitHub
  releases. The fork has switched that off (`AppInfo.updatesEnabled`), so there is no Check for
  Updates item and no Updates page in Settings. You update by building a newer checkout.

Settings persist across app restarts and reconnects, and the menu bar updates on its own when
the mouse connects, disconnects, or sleeps.

## Screens

**Keyboard and mousepad lighting.** With a Razer keyboard or mousepad connected, the popover
goes to two columns. Each device gets a card, and a keyboard can follow the mouse's lighting.

<img width="760" alt="Two-column popover: the mouse's controls, and under Other Razer devices a Cynosa Chroma following the mouse, a Firefly V2 and an Ornata V3 on Wave" src=".github/screenshots/popover-accessories.png" />

**Button remapping.** Point each extra button at a shortcut, a click, a media key or a gesture.

<img width="440" alt="Configure Buttons: Back mapped to Copy and Forward to Paste" src=".github/screenshots/buttons.png" />

**DPI stages.** Click Edit on the DPI card, then a stage, to change its DPI on the mouse itself.

<img width="380" alt="The DPI card in Edit mode: five stage chips with dashed outlines and a hint to click one" src=".github/screenshots/dpi-stages.png" />

**Themes.** Light, Dark or Razer Green, in Settings › Appearance. System follows macOS.

<p>
  <img width="250" alt="The popover in the Light theme" src=".github/screenshots/theme-light.png" />
  <img width="250" alt="The popover in the Dark theme" src=".github/screenshots/popover.png" />
  <img width="250" alt="The popover in the Razer Green theme" src=".github/screenshots/theme-green.png" />
</p>

**Settings.** Reverse scrolling on Razer mice, login, menu bar and sounds.

<img width="780" alt="Settings › General: Start at login, Reverse scrolling on Razer mice, battery percentage in the menu bar, connection sounds, and the device test prompt" src=".github/screenshots/settings-general.png" />

**The device test.** Each step changes one thing, reads it back, then puts yours back.

<img width="440" alt="Device test, DPI step: sets a value 50 away, reads it back, puts the original back, and lists the stages" src=".github/screenshots/device-test.png" />

## Supported mice

The table is upstream's, built from reports sent to upstream. "Maintainer" means SorcRR, and
nothing here has been re-verified for MacRazer MX. Its two additions, gestures and the DPI
button remap, are not in this table. The DPI button remap, and the driver mode its gestures
use, have been tried in part on one real Cobra HyperSpeed over Bluetooth (see
[The DPI button](#the-dpi-button)). Gestures that follow the
pointer have been tried on a real mouse on macOS 26.3 and on macOS 27.2.1 (Cobra HyperSpeed over
Bluetooth), and are otherwise covered by unit tests.

"Verified" below means someone ran the CLI probes or the in-app test against the mouse and
posted the output, not that the protocol tables say it should work. Where nobody has, the row
says so.

| Mouse | Verified on hardware | By |
|---|---|---|
| Razer Cobra HyperSpeed (wired + wireless) | Everything, continuously — the development mouse | maintainer |
| Razer Atheris | Battery, DPI, polling | maintainer |
| Razer Basilisk V3 X HyperSpeed | Battery, DPI, DPI stages, polling, lighting, brightness | [@joelday](https://github.com/joelday) |
| Razer Basilisk Mobile (Wireless) | Battery, DPI, DPI stages, polling, static color, brightness | [@oss3](https://github.com/oss3) |
| Razer Viper Ultimate (Wireless) | Battery, DPI, polling, brightness | [@raphaelchenouard](https://github.com/raphaelchenouard) |
| Razer Naga Pro (Wireless) | Battery, DPI, DPI stages, polling, lighting, brightness | [@sidneylopes](https://github.com/sidneylopes) |
| Razer Naga Pro (Wired) | Battery, DPI, DPI stages, polling, lighting, brightness | anonymous report |
| Razer Naga V3 Pro (Wireless) | Battery, DPI, DPI stages, polling, lighting, brightness | [@chris-agnew](https://github.com/chris-agnew) |
| Razer Naga V3 Pro (Wired) | Battery, DPI, DPI stages, polling, lighting, brightness | [@chris-agnew](https://github.com/chris-agnew) |
| Razer Naga Trinity | DPI, DPI stages, polling, lighting, brightness | anonymous report |
| Razer Naga Left Handed Edition | DPI, DPI stages, polling, lighting, brightness | anonymous report |
| Razer Naga Classic Edition | DPI, DPI stages, polling, lighting, brightness | spellbook |
| Razer Lancehead Tournament Edition | DPI, polling, lighting (side strips too), brightness | fortinmike and an anonymous report |
| Razer Viper V3 HyperSpeed | Battery, DPI, DPI stages, polling | anonymous report |
| Razer Basilisk V3 | DPI, DPI stages, polling, lighting, brightness | SuperSpacer54376 |
| Razer Basilisk V3 35K | DPI, DPI stages, polling, lighting, brightness | anonymous report |
| Razer Basilisk V3 Pro (wired + wireless) | Battery, DPI, DPI stages, polling, lighting, brightness | anonymous reports |
| Razer Viper V3 Pro (Wireless) | Battery, DPI, DPI stages, polling (it has no lighting) | anonymous report |
| Razer DeathAdder V2 | DPI, DPI stages, polling, lighting, brightness (wired only) | anonymous reports |
| Razer DeathAdder V2 X HyperSpeed | Battery, DPI, DPI stages, polling (it has no lighting) | anonymous report |
| Razer Basilisk V2 | DPI, DPI stages, polling, lighting, brightness | anonymous report |
| Razer DeathAdder Essential | DPI, DPI stages, polling, brightness (its one light is green only) | anonymous report |
| Razer DeathAdder Elite | DPI, polling, lighting, brightness | anonymous reports |
| Razer DeathAdder V3 | DPI, DPI stages, polling (1000 Hz and 500 Hz tested; it has no battery or lighting) | anonymous reports |
| Razer Naga V2 Pro (Wired) | Battery, DPI, DPI stages, polling, lighting, brightness | anonymous report |
| Razer Pro Click V2 (wired + wireless) | Battery, DPI, DPI stages, polling | anonymous reports |
| Razer Pro Click (wired + wireless) | Battery, DPI, DPI stages, polling (it has no lighting) | anonymous reports |
| Razer Viper | DPI, DPI stages, polling, lighting, brightness (wired only) | anonymous report |
| Razer Viper Mini | DPI, polling, lighting, brightness (wired only) | anonymous report |
| Razer Pro Click Mini (wireless) | Battery, DPI, DPI stages, polling (it has no lighting) | anonymous report |
| Razer DeathAdder V4 Pro (wired + wireless) | Battery, DPI, DPI stages, polling (it has no lighting) | anonymous reports |
| Razer Viper Mini Signature Edition (Wired) | Battery, DPI, polling (it has no lighting) | anonymous report |
| Razer Orochi 2013 | DPI, polling | [@raphaelchenouard](https://github.com/raphaelchenouard) and an anonymous report |
| Razer DeathAdder V3 Pro (Wireless, both dongles, and the first one's cable) | Battery, DPI, DPI stages, polling (it has no lighting) | anonymous reports |
| Razer Viper V3 Pro SE (Wireless) | Battery, DPI, DPI stages, polling (it has no lighting) | anonymous report |
| Razer Naga V2 HyperSpeed | Battery, DPI, DPI stages, polling (it has no lighting) | anonymous reports |
| Razer Basilisk X HyperSpeed | Battery, DPI, DPI stages, polling (it has no lighting) | MagnetTileMan |
| Razer Orochi V2 (Wireless) | Battery, DPI, DPI stages, polling (it has no lighting) | anonymous report |
| Razer DeathAdder V3 HyperSpeed (wired + wireless) | Battery, DPI, DPI stages, polling (it has no lighting) | fxaxg and anonymous reports |
| Razer DeathAdder V2 Pro (Wireless) | Battery, DPI, polling, lighting | anonymous reports |
| Razer DeathAdder V2 Pro (Wired) | Battery, DPI, DPI stages, polling, lighting, brightness | anonymous reports |
| Razer Viper Ultimate (Wired) | Battery, DPI, polling, lighting | anonymous report |
| Razer Taipan | DPI, polling; lighting not working yet | anonymous report |
| Razer Basilisk V4 HyperSpeed (wired + wireless) | Battery, DPI, DPI stages; polling confirmed on the cable, not yet over the dongle | anonymous reports |
| Razer Viper V4 Pro (wired + wireless) | Battery, DPI, DPI stages; polling up to 8000 Hz on the cable; over the dongle the rate doesn't change yet, so the picker is hidden there | Robotxm, Kartas and an anonymous report |
| Razer Viper 8KHz | DPI, DPI stages, polling up to 8000 Hz, lighting, brightness (wired only) | anonymous reports |
| Razer Basilisk V4 Pro (wired + wireless) | Battery, DPI, DPI stages, polling up to 8000 Hz, lighting, brightness | by_hlz, Maude and anonymous reports |
| Razer Mouse Dock Pro (with a Naga V3 Pro or Basilisk V4 HyperSpeed) | Battery, DPI, polling up to 8000 Hz; lighting and brightness with a Naga V3 Pro (the dock lights only what the mouse has) | maesta2, Kartas and an anonymous report |
| Razer Mouse Dock V2 Pro (with a Basilisk V4 Pro) | Battery, DPI, DPI stages, polling up to 8000 Hz, lighting, brightness | cparedes and an anonymous report |
| Razer HyperFlux V2 (with the mouse on it) | Battery, DPI, DPI stages, polling; lighting not confirmed yet | anonymous report |
| Razer Naga Chroma | DPI, polling; lighting not working yet | anonymous report |
| Razer Naga Hex V2 | DPI, polling; lighting not working yet | foivos92 |
| Razer Mamba Tournament Edition | DPI, polling; lighting not working yet | anonymous report |
| Razer Naga X | DPI, DPI stages, polling; lighting not working yet | anonymous report |
| Razer Basilisk Ultimate (wired + wireless) | Battery, DPI, DPI stages, polling; lighting hidden for now (it dims over the dongle, but colours didn't show) | anonymous reports |
| Razer Basilisk | DPI, DPI stages, polling, lighting, brightness | anonymous reports |
| Razer DeathAdder V2 Mini | DPI, DPI stages, polling; lighting not confirmed yet | anonymous reports |
| Razer Basilisk V3 Pro 35K (Wireless) | Battery, DPI, DPI stages, polling, lighting, brightness | anonymous reports |
| Razer Basilisk V3 Pro 35K (Wired) | Battery, DPI, DPI stages, polling; lighting not confirmed yet | anonymous reports |
| Razer Basilisk V3 Pro 35K Phantom Green Edition (Wired) | Battery, DPI, DPI stages, polling; lighting not tried yet | anonymous report |
| Razer Mamba Elite | DPI, DPI stages, polling; lighting not confirmed yet | mikey-vivedia and anonymous reports |
| Razer Basilisk Essential | DPI, polling, lighting, brightness; its DPI button keeps its own stages | anonymous reports |
| Razer Basilisk V3 Pro 35K (Bluetooth) | Battery; DPI and lighting not tried yet | anonymous reports |
| Razer Basilisk V4 HyperSpeed (Bluetooth) | Battery; DPI and lighting not tried yet | anonymous report |
| Razer Pro Click V2 Vertical Edition (wired + wireless) | Battery, DPI, DPI stages, polling, a static color, effects (it has no brightness) | [@k6n7frbrtc-hub](https://github.com/k6n7frbrtc-hub), tekumara and an anonymous report |
| Razer DeathAdder Essential (2018) | DPI, polling, brightness (its one light is green only) | anonymous report |
| Razer DeathAdder Essential (White Edition) | DPI, polling, brightness (its one light is white only) | anonymous report |
| Razer Cobra, Cobra Pro (wired + wireless) | Nothing; same protocol family, values from OpenRazer | — |
| Any other Razer mouse | Nothing; detected and named, controls attempted | — |

An unverified mouse is not a broken one. Detection and naming work for any Razer mouse, and
the controls are attempted with values taken from OpenRazer's tables — they usually work. The
column is about who has actually seen it happen.

**Have a mouse that isn't verified?** The quickest way to help is in the app. Right-click the
menu bar icon and choose **Help Support This Mouse…**. It runs the same probes as the
commands below, puts every setting back, and builds the report for you. MacRazer MX has no
**Send** button: you copy the report or open a GitHub issue with it, on this fork's tracker. If part of your mouse is
already verified, the test lists what works and offers to check only what's missing. It also
says which of the mouse's other connections (cable, dongle, Bluetooth) still need a report. On
a verified mouse the item reads **Test This Mouse…**. The window says no test is needed, but you
can still run one to confirm it works on your firmware. The full
test needs the dongle or a cable. A mouse on Bluetooth gets a shorter test that only reads.

You don't have to find the menu item. When an unverified mouse connects by cable or dongle,
MacRazer asks once, when no other window is open. A partly verified mouse is asked about just
what's missing. A mouse verified on one connection but not another (say, the dongle but not
the cable or Bluetooth) gets a note telling you which and how to switch. If you say Not Now, it reminds you once a
week later and then stops. A card at the top of the popover offers the same test until you send
a report or hide it. "Don't ask for this mouse" stops both for that model. If the mouse is
plugged in before Input Monitoring is allowed, the window starts with that permission. To turn
all of this off, use Settings › General › **Ask me to help test my mouse**.

### What a device report contains

You can read the whole report on the last screen before it goes anywhere.

- The mouse's name, product ID and firmware version, and whether it's on a cable or the dongle.
- Its USB interfaces: product IDs, usage pages and report sizes.
- What each step found: which transaction ids the mouse answered to, the battery level, the
  DPI and polling rate it read and wrote back, and the lighting brightness. Every command the
  test sent is listed, with the first 8 bytes of each answer.
- Whether the mouse answers about 30 more read-only commands: newer polling rates, the sleep
  timer, scroll wheel settings, profiles stored in the mouse, saved button functions and each
  lighting zone. These only read, so nothing on the mouse changes. They show which features
  are worth adding for it.
- If the mouse keeps a button function table, every entry in it. With the buttons you press,
  that is most of what's needed to remap them.
- If no transaction id answers, whether the mouse's other interfaces do.
- From the Bluetooth test: the Bluetooth services the mouse has, its standard battery level,
  and which of Razer's Bluetooth commands it answers, button table included.
- Which extra buttons you pressed during the button step, and how many you pressed that
  didn't show up, if you say. On a cable or dongle, also a timeline of the step: when each
  press came, counted from the step opening, and any change of the mouse's DPI or profile
  slot meanwhile. That shows buttons that change DPI inside the mouse. Never the time of day.
- The app and macOS versions.
- Only if you fill them in: a comment, a name to credit, and an email address for a reply.

Never in it: the mouse's serial number, or anything else about your Mac.

Where it goes depends on the button. **Copy** puts it on your clipboard. **Open GitHub issue**
makes it public, so it leaves out your email address; it opens a new issue on
[cortinadev/MacRazer-MX](https://github.com/cortinadev/MacRazer-MX/issues). Upstream's app can
also **Send** a report through its own server. MacRazer MX never contacts that server, so
nothing is sent unless you send it yourself.

Adding a model is a small change to a registry plus on-hardware verification. See
[CONTRIBUTING.md](CONTRIBUTING.md).

### Gesture mode

In Configure Buttons, any extra button can be set to **Gesture…**. Hold the button and move
the mouse up, down, left or right, and that direction's action runs. Press and release without
moving and the **Click** action runs.

- **Defaults** when you choose Gesture…: up Mission Control, down Launchpad, left the next
  Space, right the previous Space. Left and right move the Spaces the way a trackpad does, as
  if you grabbed the desktop and moved it; swap the two Space slots if you prefer it the other
  way. Down is Launchpad rather than App Exposé because App Exposé as a swipe needs its
  trackpad gesture on (below). Click is what the button did before (Back still goes back, the
  wheel click still middle-clicks). Gestures saved earlier keep what they have.
- **Launchpad** has no keyboard shortcut, so MacRazer MX opens the app itself. On macOS 26 that
  is **Apps**, which replaced Launchpad, and the menus call it that. It's in every button's
  Shortcut menu, next to the system presets, and fires once at 50 points in a gesture.
- **Each of the five slots** takes any ordinary action: a shortcut preset, Launchpad, a
  recorded shortcut, a mouse click, a media key, or None. A gesture can't be nested inside a gesture. The Cobra's
  DPI button has a sixth, **Hold** (see below).
- **Other actions fire once per hold**, as soon as the movement along the stronger axis reaches
  50 points, not at release. This is what Launchpad, a custom shortcut, a media key or a mouse
  click in a slot does. Going right and then back again counts as no movement, so it is still a click.
- **Mission Control, App Exposé, Space Left and Space Right follow the pointer.** In a gesture,
  these four presets don't type a shortcut. MacRazer MX sends the same kind of swipe events a
  trackpad does, so the Spaces transition, Mission Control or App Exposé moves with the pointer
  while you hold the button, and finishes or snaps back when you release. A flick finishes it
  even if it hasn't gone far; moving back to where you started cancels it. Settling and then
  nudging back a point or two before letting go doesn't: only coming back at 100 points per
  second or more cancels, so a swipe that is nearly done still finishes. Quitting MacRazer MX
  during a swipe snaps it back.
  - Nothing happens until the pointer has moved 12 points. Then the stronger axis is locked for
    the rest of the hold, as on a trackpad. A hold that starts towards another action can still
    turn into a swipe until that action fires at 50 points.
  - Which way is forward follows your slots: moving towards the slot that holds Space Left goes
    to the Space on the left, whichever slot that is. You can move back past the start into the
    opposite slot's swipe only when that slot holds the same swipe the other way (Space Right
    opposite Space Left, App Exposé opposite Mission Control). Otherwise the swipe stops at its
    start: you can take it back, but not turn it into something else. With the defaults, a
    swipe up taken back down stops at the start rather than opening Launchpad, and with the
    default Spaces the desktop moves with the pointer.
  - **Each one needs its trackpad gesture.** The Dock ignores the swipe while its gesture is
    off in System Settings › Trackpad › More Gestures: Mission Control, Swipe between
    full-screen applications for the Spaces, and App Exposé, which is off out of the box. That
    is what happened on a real Mac with each of them off. While one is off, its preset in a
    slot is its keyboard shortcut (⌃↑, ⌃←, ⌃→ or ⌃↓), fired once at 50 points. MacRazer MX reads
    these settings each time you press the button, the way the Dock reads them:
    `showMissionControlGestureEnabled` and `showAppExposeGestureEnabled` in `com.apple.dock`,
    and `com.apple.trackpad.threeFingerHorizSwipeGesture` or `fourFingerHorizSwipeGesture` set
    to 2 in this Mac's global domain (`defaults -currentHost read -g`) for the Spaces.
  - How far you have to move scales with the screen under the pointer: about one screen width
    for a Space, and the screen's height for Mission Control. These numbers are untuned
    starting points.
  - **On macOS 27 and later** the event fields above are ignored. macOS reads the swipe from an
    IOHIDEvent attached to the event instead, so MacRazer MX sends it that way there, through
    private IOKit and SkyLight calls it looks up at run time. macOS 27 reads that swipe's sign
    by the Natural scrolling setting, which MacRazer MX reads as each swipe begins, so the
    direction still follows your slots. **Tried on macOS 27.2.1**, with a Cobra HyperSpeed
    over Bluetooth: the Spaces and Mission Control swipes follow the pointer. If one of those calls is missing, the four presets go back to
    sending the keyboard shortcuts (⌃↑, ⌃↓, ⌃←, ⌃→). They then fire once at 50 points like any
    other action, and have to be switched on in System Settings › Keyboard › Keyboard
    Shortcuts › Mission Control.
  - The event format is undocumented macOS behaviour. It was learned from
    [Mac Mouse Fix](https://github.com/noah-nuebling/mac-mouse-fix), the macOS 27 sign from
    [OpenLogi](https://github.com/AprilNEA/OpenLogi) (see [NOTICE.md](NOTICE.md)), and written
    independently here; no code from either is used.
  - **Tested on real hardware**, on macOS 26.3: the Spaces animation follows the pointer for
    horizontal swipes, and a vertical swipe was driven. App Exposé as a swipe did nothing there
    with its trackpad gesture off, hence the fallback above. On macOS 27.2.1 the Spaces and
    Mission Control swipes follow the pointer too, and did nothing with their trackpad gestures
    off. Falling back to the shortcuts then is covered by unit tests but not yet tried on the
    mouse, and so are the end that ignores a nudge back, a hold turning towards a swipe before
    another action fires, and a quit cancelling a swipe. Not yet tried on macOS 27: App Exposé
    as a swipe with its trackpad gesture on, and Natural scrolling turned off. The
    attached-event tests run only on macOS 27 and later with the calls present, and skip
    elsewhere; an independent review measured no leak building 200,000 attached events.
  - **Turning it off.** The gesture editor has a checkbox, "Mission Control and Spaces follow
    the pointer", on by default and shown only where macOS can do these swipes. Off, in a
    gesture Mission Control, App Exposé and the two Space presets fire once as their keyboard
    shortcuts when the pointer has moved 50 points, like any other action, for mouse buttons
    and for the DPI button's long press alike. It is one setting for the app, not per mouse and
    not part of a profile. Changing it during a hold ends the hold and cancels an open swipe.
- **The pointer is not frozen** while you hold the button; it moves as usual. The button's own
  press, drag events and release are swallowed, so the app under the pointer doesn't see them.
- **Only the extra buttons** (the ones macOS reports as "other" mouse buttons) can be gestures,
  not the left and right buttons. The Click action fires when the button comes back up, so a
  gesture button can't be held to drag.
- **The DPI button** can be a gesture too (see [The DPI button](#the-dpi-button)). On the Cobra
  HyperSpeed over Bluetooth the gesture starts only once the mouse recognises a long press,
  about a second after you press, so hold the button until it starts, then swipe. A short
  press does the Click slot, and holding without swiping does the **Hold** slot when you let
  go. There, **None** and **DPI Cycle** are separate choices: None does nothing, and DPI Cycle
  makes MacRazer MX cycle the DPI stage itself. A new DPI button gesture starts with None in
  Click and Hold.
- Like every remap, it works while MacRazer MX is running and the mouse is connected, and needs
  Accessibility. It only watches for pointer drags while at least one button is a gesture.

### The DPI button

Upstream can turn the **Basilisk V3 X HyperSpeed's** DPI button into another action over
Bluetooth. MacRazer MX enables the same for the **Razer Cobra HyperSpeed over Bluetooth**, and
lets the DPI button take any action, **Gesture…** included. It's a section of Configure Buttons
that appears for a mouse on Bluetooth that supports it, and for the Cobra HyperSpeed on its USB
cable, where it works through driver mode alone.

The two mice work differently. The Basilisk V3 X makes the button type **F20** and turns that
into your action, as upstream does. The Cobra uses Razer's **device mode** instead, described
next.

**What has been tried on a real Cobra.** The remap itself (entry `0x60` of the button table,
the read before the write, the read back) was confirmed on hardware. For driver mode, a trace
on a real Cobra HyperSpeed over Bluetooth captured the mode write being accepted and read back,
the link staying stable, the two private keys below behaving as described, and normal mode
being restored on quit. The finished feature was then used on that mouse: hold and swipe on
the DPI button, the short press doing Click, the software DPI cycle stepping one stage per
press, the periodic check finding the mouse still in driver mode over a session of about an
hour, and normal mode restored at quit. A trace of the mouse sleeping and waking then showed
driver mode lost for up to 30 seconds after a wake, which is now fixed (see *It is checked
again as the mouse wakes* below); the fix itself has not been tried on the mouse yet. **Not
yet tried:** the Hold slot, App Exposé, and a gesture on a side button. The Basilisk V3 X
HyperSpeed is unchanged and its gesture behaviour is not verified. Please report what you see
in an issue.

#### Why the Cobra needs driver mode

The Cobra HyperSpeed's DPI button is a documented tap/hold "multifunction" button: a short
press cycles DPI, a long press invokes a function only Synapse knows. That is why, in normal
mode, whatever is programmed in function-table entry `0x60` only fires when a **short press is
released**, and a hold can't be seen through it. The long press has its own entry, `0x80`,
which is disabled from the factory.

The mouse also supports Razer's **device mode** over Bluetooth (read `01 82 00 00`, set
`01 02 00 00` with `03 00` for driver mode and `00 00` for normal). In driver mode the firmware
stops acting on the DPI button and reports it as "private keys" in HID input report 4:

- **Key `0xD2`** goes down when the firmware recognises a long press and stays down until the
  button is released. The firmware recognises it about a second after the press (Razer's
  documentation says so). The delay is the firmware's, and the app can't shorten it.
- **Key `0x52`** arrives as a pulse of about 55 ms when a short press is released.

#### What you get on the Cobra over Bluetooth

- **Gesture: hold the button until the gesture starts (about a second), then swipe.** It is a
  true hold that lasts until you release. Mission Control, the Spaces and App Exposé follow the
  pointer as in [Gesture mode](#gesture-mode), each while its trackpad gesture is on, and other
  actions, Launchpad among them, fire once. If the mouse disconnects during a swipe, the swipe
  snaps back. A new DPI gesture has the same swipes as any other.
- **A short press** runs the gesture's **Click** slot, where **DPI Cycle** and **None** are
  separate choices. With DPI Cycle, MacRazer MX cycles the DPI stage itself, because in driver
  mode the firmware no longer does: it reads the stage table, moves to the next stage (the
  first after the last) and writes it back. With None, what a new gesture starts with, a short
  press does nothing and the DPI stage stays where it is, so the button is only your gesture.
  A swipe direction can hold DPI Cycle too. A gesture saved by an earlier build keeps its
  Click, DPI Cycle or None.
- **A long press released without a swipe** runs the gesture's **Hold** slot, once, when you
  let go. It offers the same choices as Click and starts as None. If a swipe started (a
  direction fired, or a swipe began to follow the pointer), Hold doesn't run, and neither does
  it when something else ends the hold first (a disconnect, driver mode lost, a pause, another
  button). Only the DPI button on the Cobra has Hold: any other button's press without a swipe
  is its Click. A gesture saved before Hold existed reads with Hold on None.
- **Other software actions** on the DPI button (a media key, Double Click, Launchpad, a key
  the mouse can't type) fire on the short press, and on a long press as soon as the mouse
  recognises it, about a second in, while you still hold the button: once, and not again
  when you let go. The long press here, and a swipe snapping back when the mouse disconnects,
  are covered by unit tests and not yet tried on the mouse.
- **Functions the mouse carries out itself** in normal mode (an onboard keyboard shortcut or
  mouse button in entry `0x60`, or DPI Cycle) still work, with or without the app, and don't
  need driver mode.

How driver mode is handled:

- **When it is on.** Only while the Cobra is connected over Bluetooth or its USB cable (not
  the dongle), the DPI button has an
  action MacRazer MX carries out, and Accessibility and Input Monitoring are both granted
  (without them the button keeps cycling DPI in the firmware rather than doing nothing). The
  Buttons page shows where it stands, and why when it couldn't be set.
- **Accessibility applies at once; Input Monitoring needs a reopen.** The app looks at the
  permissions again when the popover or the Buttons page opens, and every 3 seconds while one
  of the two is all that is missing, so driver mode starts soon after you grant Accessibility.
  Input Monitoring turned on while the app runs takes effect only once MacRazer MX is reopened
  (seen on macOS 26.3). So while it is missing, the Buttons page says to turn it on in System
  Settings and then reopen MacRazer MX, and has a **Reopen MacRazer MX** button as well as the
  one that opens the settings. The reopen quits the app the way Quit does, so driver mode is
  given back first, and opens it again. The same button shows if the app still can't open the mouse
  after the grant.
- **It doesn't last, and the app keeps it up.** The mouse falls back to normal mode when it
  sleeps, reconnects or is switched off and on. The app sets it again on each new connection and
  after each wake (reading first, so a mouse already in it isn't written), and reads it about
  every 30 seconds to put it back if it fell out. A failed change is retried at the next check,
  at most three times per connection.
- **It is checked again as the mouse wakes.** Just after waking, the Cobra accepts driver mode
  and reads it back, then resets itself to normal mode a few hundred milliseconds later as it
  finishes starting up. Before this was known, gestures stopped working and the button cycled
  DPI in the firmware until the next check, up to 30 seconds later. So after setting driver
  mode on a new connection or after a wake, the app reads it again 1 second and 3 seconds later
  and puts it back if it went (and then checks 1 and 3 seconds after that, up to three rounds).
  While driver mode is on, the mouse's own notifications that it is starting up or going to
  sleep, or that its firmware changed the DPI, also make the app read the mode at once, at most
  once a second. A DPI change the app made itself in the last 2 seconds (its DPI cycle, a DPI
  picked in the app) doesn't count. These are single reads, not a timer, and stop when the mouse
  disconnects or the action is cleared.
- **It is given back.** Normal mode is written back and read back when the DPI button's action
  is cleared (DPI Cycle) and when MacRazer MX quits (waiting at most 3 seconds), while the
  mouse is connected. When the mouse disconnects, driver mode goes with it, so nothing is
  written to it when it comes back. If the app
  crashes or is killed, nothing writes it back at that moment: the DPI button **does nothing**
  until the mouse sleeps, reconnects or is switched off and on, or until MacRazer MX runs again.
  A run that does not need driver mode reads the mode once, about 10 seconds after the mouse
  answers, and writes normal mode back if it finds driver mode left over.
- **The old F20 binding.** A Cobra that still holds F20 in entry `0x60`, left by a build from
  before driver mode, keeps it: the app never writes the entry unless you pick a choice in the
  DPI button's menu. In driver mode the entry isn't run, so the button's action still works;
  in normal mode (the app closed, no action set, a permission missing) a short press types F20
  instead of cycling DPI. To put the factory function back, connect over Bluetooth and choose
  **DPI Cycle (default)** in the DPI button's menu, which also clears the button's action. Any
  other choice there replaces the F20 too, except reopening the gesture the button already
  has. Not tried on a mouse that still holds F20.

How the rest works (both mice):

- The mouse keeps what each button does in an onboard function table, and entry `0x60` is the
  DPI button's. For a function the mouse can do itself (a mouse button, a keyboard shortcut it
  can type, or DPI Cycle), MacRazer MX writes that function, and it keeps working without the
  app.
- **Basilisk V3 X only:** for anything else (media keys, Double Click, a gesture, a key the
  mouse can't type) it writes **F20** to the entry, so the button types F20. The event tap turns
  F20 into your action. That needs MacRazer MX running with Accessibility, and the tap then also
  sees key events, so **Input Monitoring** may be needed too. An F20 from a keyboard is captured
  while an action is set (not with ⌘, ⌃, ⌥ or ⇧ held). The Basilisk keeps the hold behaviour
  for its gesture through F20. Driver mode is not enabled there: it is unverified on that
  mouse, and another project reported Bluetooth instability writing the device mode on it.
- **Safety.** Before every write the app reads the entry, and if it can't confirm that the
  entry is the DPI button, or doesn't recognise what is saved there, it writes nothing. The one
  exception: when the entry is the DPI button's but holds a function the app can't name (a
  macro another app saved, say), it still writes **DPI Cycle (default)** over it, and nothing
  else, so the button can always get its own function back; the Buttons page offers this as
  **Restore DPI Cycle** beside the error. Covered by unit tests, not tried on a mouse. After a
  write it reads the entry back and reports a failure if it differs. **DPI Cycle (default)**
  writes the factory function back. The write goes to the mouse's onboard profile 1, so the app
  only writes while the mouse is on that profile and asks you to switch to it otherwise. The
  device mode is the only other thing written for the DPI button: `01 02 00 00` can only be
  built from the normal and driver modes, and only for mice with private keys.
- **Gesture trace.** If a gesture misbehaves, run
  `defaults write com.cortinadev.macrazer-mx gestureDebugLog -bool true` and relaunch. The app
  then writes a trace to `~/Library/Logs/MacRazer MX/gesture.log` of gesture holds, F20 timing
  and pointer movement; the mouse's raw HID reports (`HIDREPORT` lines; never keyboard keys
  other than F13 to F20); every characteristic of Razer's Bluetooth service (`GATT`) and
  any notification that isn't a reply (`BLE unsolicited`); read-only probes sent once per
  connection (`BLEREAD`); each read and write of the device mode and why, the re-checks as the
  mouse settles and the notifications that call for one (`DEVMODE`); the private keys going
  down and up (`PRIVKEY`); and the DPI stages a short press steps to (`DPI cycle`). The
  trace itself only reads from the mouse. The HID part needs **Input Monitoring**, so relaunch
  after granting it. Attach the log to an issue. Turn it off with
  `defaults delete com.cortinadev.macrazer-mx gestureDebugLog`.
- **On the USB cable (Cobra HyperSpeed only).** Plugged in by cable, the Cobra's DPI button
  works through the same driver mode, with the same actions, gestures and Hold slot as over
  Bluetooth: another action also fires on a long press, and unplugging the cable during a
  swipe snaps it back. The mode is set with a different command, but the keys it reports are
  the same (`0x52` short press, `0xD2` long press). The difference is that nothing is written
  to the button's entry over USB: **DPI Cycle (default)** is the firmware's own, and every
  other choice, a mouse button or a keyboard shortcut included, is carried out by MacRazer MX
  and needs it running with Accessibility and Input Monitoring. Tried on a real Cobra on its
  cable (macOS 27.2.1): short press, long press and hold and swipe work, and driver mode
  stayed on across the app's 30-second checks. **Not verified:** what happens to driver mode
  when you unplug the cable and the mouse moves to the dongle, sleep and wake on the cable,
  and whether the "DPI Cycle (default)" label is right on the cable if you had written
  another function to the button over Bluetooth (the entry can't be read over USB). The
  review fixes on the cable (another action on a long press, an unplug cancelling a swipe)
  are covered by unit tests and not yet tried on the mouse.
- **Not supported:** the 2.4 GHz dongle (`0x00DB`), where nothing has been tried, and the
  Basilisk V3 X on the cable or the dongle, where the firmware handles the DPI button onboard.
- **Credits.** The device-mode key and the private-key report format were learned from other
  open-source projects' documentation: [OpenRazer](https://github.com/openrazer/openrazer),
  OpenSnek (by gh123man), OpenSynapse and ergo-control. No code from them is used.

### Buttons MacRazer cannot see

Remapping works by watching macOS mouse events, so it can only reach buttons the mouse
actually reports to the Mac. Some buttons are handled *inside* the mouse and never send
anything, so no app can detect those as they are, MacRazer MX included. The exception is the
DPI button on the mice listed [above](#the-dpi-button), which MacRazer MX can see on the Cobra
(over Bluetooth or on its USB cable) by switching it to driver mode (it then reports the
button as private keys), and on the Basilisk V3 X over Bluetooth by asking the mouse to turn
it into an F20 key.

The clearest example of one that stays out of reach is the **Basilisk's multi-function
trigger** (the third side button), which ships assigned to **Razer Hypershift**. Hypershift is
a modifier: held down, it switches every other button to a second onboard layer. The firmware
resolves that layer itself, so pressing the trigger alone puts no report on the wire at all,
verified by watching every HID interface the mouse exposes while it was pressed.

To make it remappable, reassign it from Hypershift to a normal key or mouse button in
Razer Synapse (Windows only, Razer dropped macOS support). The assignment is stored in the
mouse's onboard memory, so it persists on the Mac afterwards and MacRazer MX will then see the
button like any other. Apart from the DPI button's entry and the side-button reset, MacRazer MX
deliberately does not reprogram onboard assignments itself; that would mean reverse-engineering
Synapse, which Razer's EULA forbids.

### Known limitation: two identical mice without a hardware serial

Per-device settings (custom DPI, button remaps, battery history) are keyed by the mouse's own
serial number when it reports one, otherwise by its USB product ID. If you own **two mice of
the exact same model and that model doesn't expose a serial**, both fall back to the same
PID-based key and will share one settings/history file: there's no other stable identifier to
tell them apart. This doesn't affect mixed setups (different models, or models that do report
a serial).

## Requirements

macOS 14 or later, on Apple Silicon or Intel.

**Connect over the 2.4 GHz dongle or a USB-C cable.** That's where Razer exposes its full
control protocol. The **Cobra HyperSpeed and Basilisk V3 X HyperSpeed also work over
Bluetooth**: battery, DPI stages, brightness, a static lighting colour and the DPI button remap.
Polling rate, other lighting effects, custom DPI values and profiles still need the dongle or a cable. On the
Basilisk V3 Pro 35K and Basilisk V4 HyperSpeed, only the battery is confirmed over Bluetooth so far. MacRazer asks for Bluetooth access the
first time it finds the mouse there.

Other models are a plain pointer over Bluetooth, so MacRazer can't read or change anything.
If your mouse has a mode switch, set it to 2.4 GHz. MacRazer tells you when it sees your
mouse on Bluetooth.

## Install

MacRazer MX has no published releases, so you build it from source. You need macOS 14 or
later and Xcode 16 / Swift 6.1 (full Xcode, not only the Command Line Tools, since the build
is universal).

```sh
git clone https://github.com/cortinadev/MacRazer-MX.git
cd MacRazer-MX
./Scripts/setup-signing.sh      # one-time: a stable self-signed identity (see Permissions)
./Scripts/build-app.sh          # produces "MacRazer MX.app"
open "MacRazer MX.app"
```

Move **MacRazer MX.app** to Applications if you want it there. To update, pull and build again.

The app is self-signed, not signed with a paid Apple Developer ID. An app you build on your own
Mac is not quarantined, so it normally opens straight away. If you copy it from another Mac,
or macOS blocks it ("MacRazer MX Not Opened", "is from an unidentified developer", or "is
damaged and can't be opened"), do **one** of:

- Go to System Settings › Privacy & Security, scroll to the bottom and click **Open Anyway**
  next to the MacRazer MX message. Confirm with your password or Touch ID.
- Or, from Terminal: `xattr -cr "/Applications/MacRazer MX.app"`, then open it normally.
- On macOS 14 and earlier you can also right-click (or Control-click) **MacRazer MX.app** in
  Finder, choose **Open**, then **Open** again. macOS 15 removed this shortcut.

On first launch it asks for **Input Monitoring** (and **Accessibility** for button remapping or
scroll reversal); see [Permissions](#permissions) below.

**Running it next to upstream's MacRazer.** The two have different bundle IDs and data folders,
so both can be installed. Quit one before starting the other.

## Build and run

To build from source: Xcode 16 / Swift 6.1.

```sh
# Run the menu bar app directly (easiest while developing; uses your Terminal's permissions):
swift run MacRazer

# Or build a standalone .app:
./Scripts/setup-signing.sh      # one-time: a stable self-signed identity (see Permissions)
./Scripts/build-app.sh          # produces "MacRazer MX.app", versioned "<version>-dev"
open "MacRazer MX.app"
```

The SwiftPM target and the executable inside the bundle are still called `MacRazer`, as in
upstream, so `swift run MacRazer` and the commands below are unchanged.

The screenshots in this README come from preview data, no mouse needed:
`./Scripts/render-screenshots.sh` writes them all to `dist/screenshots/`. They show upstream's
MacRazer and may not match this fork's windows exactly.

## Permissions

- **Input Monitoring** is required to send and receive HID reports to the mouse. The app
  requests it on launch; grant it in System Settings › Privacy & Security › Input Monitoring.
  It is also what lets the app see the DPI button's F20 key (Basilisk V3 X) and its private
  keys in driver mode (Cobra). Without it, the Cobra's DPI button keeps cycling DPI in the
  firmware. Granted while the app runs, it takes effect once MacRazer MX is reopened; the
  Buttons page says so and has a button that reopens it. The first time the app finds this is
  what the DPI button is missing, it asks macOS for the permission so that macOS lists the app
  with a switch. On a Mac with macOS 27.2.1 and an ad-hoc signed build, after a `tccutil reset`,
  the app still did not appear in the list and had to be added with the + button; the cause is
  not established.
- **Accessibility** is required for button remapping, gestures and scroll reversal (the event
  tap). A DPI button action on the Cobra needs it and Input Monitoring together. The remap screen has a button to open the right settings pane.
- **Bluetooth**, the first time it finds a mouse on Bluetooth.

macOS keeps these grants per app, by bundle ID. MacRazer MX is a different app from MacRazer, so
anything you granted upstream's app doesn't carry over: grant both again for **MacRazer MX**.

macOS binds a permission grant to the app's code signature. An ad-hoc build gets a new
signature on every rebuild, which resets the grant, so either run `Scripts/setup-signing.sh`
once (it creates a stable self-signed identity that `build-app.sh` then uses) or develop with
`swift run MacRazer`, which inherits your Terminal's grants.

If a build seems to stop dead at the codesigning step, it hasn't crashed: macOS is showing a
keychain prompt for the signing key (the build script says so once it has been waiting a few
seconds). Click **Always Allow** (not Allow), then run `Scripts/setup-signing.sh --repair`
once to grant codesign standing access so nothing prompts again.

## Command-line diagnostics

The same binary runs read-only probes when given a subcommand (handy for verifying a new
mouse). Run these from a terminal:

```sh
swift run MacRazer info                 # list the mouse's HID interfaces
swift run MacRazer battery              # read battery %
swift run MacRazer dpi [x] [y]          # read or set DPI
swift run MacRazer poll [125|500|1000]  # read or set polling rate
swift run MacRazer rgb static ff0000    # static colour (or: spectrum | wave [speed] | off)
swift run MacRazer rgb breathing ff0000 # breathing (two colours for dual, none for random)
swift run MacRazer brightness [0-100]   # read or set LED brightness
swift run MacRazer discover             # which transaction ids the mouse answers to
swift run MacRazer devicetest           # the in-app device test, printed as JSON
"MacRazer MX.app/Contents/MacOS/MacRazer" bluetoothtest  # the read-only Bluetooth test (quit the app first)
```

## How it works

The mouse speaks Razer's HID protocol. We did not reverse-engineer it: the command bytes were
ported from OpenRazer's Linux driver and reimplemented in Swift over Apple's IOKit HID
Manager. No kernel extension is needed because Razer mice respond to standard USB HID feature
reports that any userspace process can send.

Full details, including the protocol, the per-device hardware quirks, and a file-by-file map,
are in [Documentation/DOCUMENTATION.md](Documentation/DOCUMENTATION.md). The complete feature history is in
[CHANGELOG.md](CHANGELOG.md).

## Built with

Upstream's MacRazer was built with [Hiveship](https://hiveship.app/), an issue tracker for planning work,
tracking bugs, and handing issues to coding agents as well as the people on your team.

## Contributing

Pull requests and issues are welcome on
[cortinadev/MacRazer-MX](https://github.com/cortinadev/MacRazer-MX), especially **device
profiles** so this works on more Razer mice. Changes that aren't specific to the fork's features
may be better sent to [upstream](https://github.com/SorcRR/MacRazer). See
[CONTRIBUTING.md](CONTRIBUTING.md).

## License

GPL-2.0-or-later, see [LICENSE](LICENSE). The project is GPL because its HID protocol is
derived from OpenRazer. MacRazer MX is a modified version of SorcRR's MacRazer; full
attribution, the list of the fork's changes and the trademark notice are in [NOTICE.md](NOTICE.md).

## Support

This is a free, unpaid community project. The tip jar below is the original author's, for
upstream's MacRazer, which this fork is built on. If MacRazer is useful to you, you can leave
a tip: [ko-fi.com/sorcrr](https://ko-fi.com/sorcrr). The first goal is an Apple Developer ID
($99 a year), so MacRazer can be signed and opens without the security warning.
