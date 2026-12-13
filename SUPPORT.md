# Controller Tester Support

A diagnostic iOS app for game controllers: buttons, sticks, triggers, d-pad, drift, reaction time. Built for the FGC.

Controller won't work? You're in the right place. Start here.

## Does my controller work?

iOS sees a controller through Apple's GameController framework. If iOS recognizes it as an Extended Gamepad, so does the app.

**Works natively:**

- PlayStation DualSense, DualSense Edge *(back paddles and `Fn` buttons aren't exposed as standalone inputs on iOS — they emit whichever standard button is mapped in the onboard profile)*, DualShock 4
- Nintendo Switch Pro Controller (**Bluetooth or wired USB-C**), Joy-Cons, and NSO N64 Controller (Bluetooth)
- Xbox Wireless Controllers (Series / Bluetooth models) and **wired Xbox 360** gamepads
- 8BitDo pads in specific modes:
  - **8BitDo Ultimate Wireless (PC):** works in **2.4G** mode and wired USB-C **D-Input** mode *(Apple's generic HID driver doesn't expose gyro or vibration in wired D-Input mode)*
  - **8BitDo Ultimate 3 Pro:** works **only in Switch mode** — hold **POWER + Y** to turn it on *(iOS sees a Nintendo Pro Controller, so face positions follow Nintendo layout rather than the printed Xbox labels)*
  - **8BitDo 64:** works **only over Bluetooth in `S` mode** *(see below)*
- GameSir controllers *(tested with **GameSir G8 Galileo** and **GameSir Tegenaria Lite / T3 Lite — MenaRD Collaboration Edition** over USB-C; see mode switching below)*
- **Retro-Bit Street Fighter II Sega Genesis USB Dual Link** *(wired USB; all 6 face buttons, Start, Mode, and 8-way D-pad work)*
- Most generic Bluetooth gamepads
- Arcade sticks and leverless boards that iOS recognizes as a native gamepad over Bluetooth or USB:
  - **Hori Fighting Stick Alpha** *(wired **PS5** and **PS4** modes work; touchpad is not exposed on iOS, and **PC mode** doesn't register on iOS)*
  - **Varmilo FK2** *(wired USB-C)*
  - **JunkFood Arcades SWORL — Standard edition** *(wired USB-C in **PC mode**)*
  - **JunkFood Arcades SWORL — Multiconsole (Brook board)** *(wired USB-C **only in Switch mode**, where it appears as `POKKEN CONTROLLER` without analog domes/L3/R3/Options; PS5/PS4/PC modes don't register on iOS)*
- Keyboards, which covers fightsticks and leverless boards running in **keyboard mode** (such as the **Varmilo HA10**)

**Doesn't work natively on iOS:** anything that leans on Sony's PS5 authentication chip, uses a non-allowlisted vendor USB/Bluetooth HID profile, or requires a proprietary desktop driver. iOS only speaks those protocols for first-party Sony, Microsoft, and Nintendo controllers (plus MFi), so these won't show up on their own:

- **Victrix Pro BFG** and **Pro KO** *(all PS5 / PS4 / PC modes fail natively on iOS; Pro BFG works natively over wired USB on **Android**)*
- **Qanba Obsidian / Obsidian 2** and **Sapphire** *(fail natively on iOS; Obsidian works natively over wired USB on **Android**)*
- **Corsair Novablade PRO** *(wired PS5 / PS4 / PC and Bluetooth all fail on iOS — iOS Settings shows a controller icon over Bluetooth, but iOS never exposes inputs to apps; wired PS5 & PS4 modes work on **Android**)*
- **Brook FGC / FGC 2** converters and DualSense-impersonator boards *(FGC doesn't appear at all; FGC 2 cycles connect/disconnect on most pads)*
- Third-party wired Switch-HID pads such as the **PowerA Nintendo Switch Fusion FightPad** *(unlike the official Nintendo Switch Pro Controller, third-party wired Switch pads aren't recognized over USB on iOS — works over wired USB on **Android**)*
- **Valve Steam Controller** *(relies on Valve's Steam Input driver rather than MFi / standard HID, so iOS exposes no gamepad profile)*

Don't give up on Sony-auth-blocked sticks and pads. A **MAYFLASH Magic NS2 in macOS Mode** rescues most of them (confirmed with **Qanba Obsidian**, **Qanba Sapphire**, and **Brook-adapter** pads), and an original **MAYFLASH Magic NS in PS4 Mode** is confirmed working with the **Hori NOVLA**. More on that below.

### Tested controllers: mode quirks & Android-only support

Several controllers only work in a specific hardware mode on iOS — or work natively over USB on **Android** even when iOS blocks them:

| Controller | iOS (tested) | Android (tested) | Mode / notes |
|---|---|---|---|
| **8BitDo 64** | **Bluetooth `S` mode only** | — | Wired USB (`S` or `D`) and Bluetooth `D` fail on iOS. |
| **8BitDo Ultimate 3 Pro** | **Switch mode only** | — | Hold **POWER + Y** to power on; maps as Nintendo Pro Controller. |
| **8BitDo Ultimate Wireless (PC)** | **2.4G** & **wired D-Input** | — | No gyro/rumble in wired D-Input; flipping back switch while wired drops USB. |
| **GameSir Tegenaria Lite / T3 Lite** | **Wired USB-C** (DS4 / Switch) | — | Auto-detects host; hold **Home + B** (2s) for DS4 mode *(see below)*. |
| **Hori Fighting Stick Alpha** | **Wired PS5 & PS4 modes** | **Wired PS4 mode** | Touchpad not exposed & **PC mode** fails on iOS; choose **Other Device** on USB audio popup. |
| **Hori NOVLA** | **Via MAYFLASH Magic NS (PS4 Mode)** | — | Confirmed working through the original MAYFLASH Magic NS adapter. |
| **JunkFood SWORL (Standard)** | **Wired USB-C PC mode** | — | Native `Xbox One` profile, 1000 Hz, analog domes work. |
| **JunkFood SWORL (Multiconsole / Brook)** | **Wired USB-C Switch mode only** | — | Enumerates as `POKKEN CONTROLLER` (250 Hz, no domes/L3/R3/Options); PS5/PS4/PC modes fail on iOS. |
| **Retro-Bit SF II Sega Genesis USB** | **Wired USB** | **Wired USB** | All 6 face buttons (`X/Y/Z/A/B/C`), Start, Mode, and D-pad work. |
| **Varmilo FK2** | **Wired USB-C** | — | Works natively as an Xbox-class gamepad. |
| **Varmilo HA10** | **Keyboard mode only** | **AUTO/PS5, PS4, Switch, & Keyboard** | Slide top-right toggle **right** for iOS; all 4 Brook controller modes fail on iOS (PC/XInput fails on Android too). |
| **Corsair Novablade PRO** | **No** (all wired & BT modes) | **Wired PS5 & PS4 modes** | Android-only natively (wired PC/XInput mode is ignored on Android too). |
| **PowerA Switch Fusion FightPad** | **No** (wired USB) | **Wired USB** (`DP`/`LS`/`RS`) | Android-only natively; third-party wired Switch-HID isn't allowlisted on iOS. |
| **Qanba Obsidian / Obsidian 2** | **No natively** (rescued via **Magic NS2**) | **Wired USB** | Works natively on Android; use **MAYFLASH Magic NS2 (macOS Mode)** on iOS. |
| **Qanba Sapphire** | **No natively** (rescued via **Magic NS2**) | — | Use **MAYFLASH Magic NS2 (macOS Mode)** on iOS. |
| **Victrix Pro BFG** | **No natively** (PS5 / PS4 / PC) | **Wired PS5 & PC/XInput** | Works natively on Android; use **MAYFLASH Magic NS2 (macOS Mode)** on iOS. |
| **Victrix Pro KO** | **No natively** | — | Same Sony-auth block as Pro BFG; use **MAYFLASH Magic NS2 (macOS Mode)** on iOS. |
| **Valve Steam Controller** | **No** | — | Requires Steam Input driver; no MFi/standard HID gamepad profile on iOS. |

## Top fixes

### It doesn't show up at all

1. **Switch the controller into a different mode.** Try **XInput / PC**, **PS4**, or **Keyboard** (most sticks and pads have a hardware mode switch). Those play nicest with iOS. PS5 mode is the usual culprit.
2. Pair through **iOS Settings, then Bluetooth**, not the app. Once iOS sees it, the app sees it.
3. Open the app and tap **Rescan** in the device-info panel.
4. Still nothing? Reach for a **MAYFLASH Magic NS2 set to macOS Mode.** It hands the controller to iOS in a form iOS will take, and it's the dependable rescue for pads that won't connect on their own. Confirmed with **Qanba** boards and **Brook-adapter** pads.

### It pairs but no buttons register

Tap **RAW** in the buttons-panel header. That shows every input element your controller reports. Press buttons one at a time and watch the cells.

- Cells light up but the glyphs are wrong? That's a mapping quirk. Send me a note (bottom of page). Usually a few lines to fix.
- If nothing lights up even in RAW, iOS isn't routing the controller's inputs to apps at all. Try **wired USB** instead of Bluetooth, or switch the board to **Switch / PC / XInput** mode. Common with Sony-licensed pads.

### It connects, then disconnects, over and over

A red banner at the top flags this. Nearly always it means a PS5 emulator board is waiting on a Sony console-side auth handshake that iOS can't give it, so it keeps cycling modes.

Three things to try, in order:

- **Wired USB instead of Bluetooth.** Plenty of controllers skip the auth dance entirely over USB.
- **Switch the firmware to Switch / PC / XInput.** Non-Sony modes work. Sony modes keep failing.
- **A MAYFLASH Magic NS2 in macOS Mode** (see above), the most reliable rescue here.

> On a Lightning iPhone, a wired controller needs Apple's **Lightning to USB 3 Camera Adapter (A1619)** with **external power** plugged in. The port alone doesn't supply enough.

### My fightstick pairs as a keyboard

That's fine. When a keyboard is connected and no gamepad is, the buttons panel shows live key presses automatically. The **Varmilo HA10** works this way: slide the top-right toggle **right** into **Keyboard Mode** for iOS (its Controller Mode uses an internal Brook board whose PS5/AUTO mode stalls on Sony's USB handshake, and whose PC, PS4, and Switch modes don't register over USB on iOS).

### 8BitDo 64 controller connects over USB but no buttons work

Over wired USB-C on iOS, the **8BitDo 64** either shows up as **N64 Controller** with zero inputs (`S` mode) or as a keyboard/mouse (`D` mode). Pair it over **Bluetooth** instead:

1. Unplug the USB-C cable.
2. Flip the switch on the back to **`S`**.
3. Press **Start** to turn it on, then hold the small **Pair** button on the top edge (next to the USB-C port) for **3 seconds** until the LEDs blink rapidly.
4. On iPhone or iPad, open **Settings → Bluetooth** and tap **N64 Controller**.

### Switching modes on GameSir controllers (tested on GameSir Tegenaria Lite / T3 Lite)

Many GameSir controllers auto-detect the host platform by default, which can land them in a different mode than you expect on iOS. For example, on the **GameSir Tegenaria Lite (T3 Lite) — MenaRD Collaboration Edition**, plugging in over USB-C can enumerate in **Switch mode** (`Pro Controller`, 1000 Hz, digital `ZL`/`ZR` triggers) instead of **DS4 mode**.

To check or manually switch modes *(tested on the **GameSir Tegenaria Lite / T3 Lite**; hold **M** to check the current LED color)*:

- **DS4 mode (Blue — iOS / PC / Android):** Hold **Home + B** for **2 seconds**.
- **Switch mode (Red):** Hold **Home + Y** for **2 seconds**.
- **Xbox / PC mode (Green):** Hold **Home + X** for **2 seconds**.
- **Android mode (Yellow):** Hold **Home + A** for **2 seconds**.
- **Restore auto-detection:** Hold **Home** for **10 seconds** *(manually switching modes disables auto-detect until restored)*.

### Using a mouse or trackball on iPhone (AssistiveTouch required)

iPadOS enables wired and Bluetooth pointer input automatically. On **iPhone**, iOS detects a plugged-in mouse or trackball but blocks live clicks and movement until **AssistiveTouch** is turned on:

1. Open **Settings** and tap **Accessibility**.
2. Tap **Touch**.
3. Tap **AssistiveTouch** and toggle **AssistiveTouch** **ON**.

<p>
  <img src="./images/mouse-iphone/01-settings-accessibility.png" width="230" alt="Step 1: Settings -> Accessibility">
  <img src="./images/mouse-iphone/02-accessibility-touch.png" width="230" alt="Step 2: Accessibility -> Touch">
  <img src="./images/mouse-iphone/03-touch-assistivetouch.png" width="230" alt="Step 3: Touch -> AssistiveTouch">
</p>

> If you don't want the floating AssistiveTouch menu circle on screen, you can lower **Idle Opacity** or turn off **Always Show Menu** inside **Settings → Accessibility → Touch → AssistiveTouch**.

### iPhone asks "Headphones" or "Other Device" when plugging in a wired controller

Many fightsticks and controllers with a built-in 3.5 mm headset jack (such as the Hori Fighting Stick Alpha, Victrix Pro BFG, and DualSense) trigger an iOS USB audio popup when plugged in. Choose **Other Device**.

If you accidentally tapped **Headphones**, undo it like this *(keep the controller plugged in if **USB Audio Accessories** doesn't appear)*:

1. Open **Settings** and tap **Sounds & Haptics**.
2. Scroll down to **Headphones** and tap **Headphone Safety**.
3. Tap **USB Audio Accessories**.
4. Toggle **Connected To Headphones** **OFF** (`4a`) for the plugged-in controller, or tap **Forget All USB Audio Accessories** (`4b`) so iOS asks again on replug.

<p>
  <img src="./images/usb-audio-iphone/01-settings-sounds-haptics.png" width="205" alt="Step 1: Settings -> Sounds & Haptics">
  <img src="./images/usb-audio-iphone/02-sounds-headphone-safety.png" width="205" alt="Step 2: Sounds & Haptics -> Headphone Safety">
  <img src="./images/usb-audio-iphone/03-headphone-safety-usb-audio.png" width="205" alt="Step 3: Headphone Safety -> USB Audio Accessories">
  <img src="./images/usb-audio-iphone/04-usb-audio-forget.png" width="205" alt="Step 4: Toggle Connected To Headphones OFF or Forget All USB Audio Accessories">
</p>

### Pressing the controller Home button closes the app (or opens Games / App Library)

By default, iOS maps your controller's **Home** button (PS / Xbox / Guide / Home) to jump out of the app and open **Games** or **App Library**. To stop it from closing or leaving the app when you press Home:

1. Open **Settings** and tap **General**.
2. Tap **Game Controller**.
3. Under **Home Button**, tap **Press Home Button to Open**.
4. Choose **Fighter CT** *(if it isn't listed yet, tap **Other App** to select it)*.

<p>
  <img src="./images/home-button-iphone/01-settings-general.png" width="205" alt="Step 1: Settings -> General">
  <img src="./images/home-button-iphone/02-general-game-controller.png" width="205" alt="Step 2: General -> Game Controller">
  <img src="./images/home-button-iphone/03-game-controllers-home-button.png" width="205" alt="Step 3: Game Controllers -> Press Home Button to Open">
  <img src="./images/home-button-iphone/04-press-home-button-fighter-ct.png" width="205" alt="Step 4: Press Home Button to Open -> Fighter CT">
</p>

### How is reaction time measured?

Results show in milliseconds and in **frames at 60 fps**, the FGC standard, so the number means the same thing across devices. On ProMotion screens (iPad Pro, iPhone 13 Pro and later) input sampling runs up to 120 Hz. Good for A/B-ing two boards: if one adds 3 frames of latency, you'll see it.

### Reaction Test triggers "TOO SOON" on Android before I touch the screen

Some Android phones report a touch-down event when a finger hovers very close to the glass — sometimes more easily in specific areas of the display or under a screen protector. Because Fighter CT treats standard Android touch-down events directly as a press with no extra filtering (to avoid adding input lag), an early touch reported by the screen counts as **TOO SOON**.

Things to try:

- **Turn off Touch sensitivity / Screen protector mode.** On Samsung devices, go to **Settings → Display → Touch sensitivity** and switch it off (other Android phones may label this *Increased touch sensitivity*, *Screen protector mode*, or *Glove mode*).
- **Compare plugged in vs. unplugged.** Try a quick test while unplugged to see whether the phone reports hover touches any differently on battery vs. on a charger or USB cable.
- **Hover a few millimeters higher, or try another spot on the pad.** Sensitivity can vary across different areas of a touchscreen, so holding your finger slightly farther from the glass — or tapping a different spot on the Reaction pad — usually avoids more sensitive spots.
- **Watch your grip on the edges.** Make sure the hand holding the phone isn't brushing the edges of the Reaction pad or the virtual buttons below it while you wait for green.
- **Check where touches are firing (optional).** Android's **Settings → Developer options → Pointer location** draws a crosshair at the exact spot (and pressure reading `Prs`) where the phone reports a touch. It's a quick way to confirm whether hovering or an edge brush triggered the early press — just turn Pointer location back off when you're finished.

## Using the Combo Editor

Combo Practice plays back a combo as a scrolling note highway and grades your timing against it. The **Combo Editor** is where you build or tune one. Open it from the Combo Practice screen with **Combo Editor**, or from a recording's menu.

**Record a combo.** Tap **REC**, then play the inputs on your controller. Each press drops a note on the timeline at the frame it landed. Tap **REC** again to stop. Prefer to build it by hand? The generated combos in the library are a good starting point to copy and edit.

**Read the timeline.** Time runs top to bottom; the yellow line is the playhead. Each note shows its input glyph (directions as arrows, buttons as your controller's face glyphs). The header reads out how many inputs and frames the combo is.

**Select a note.** Tap a note to select it — or step through notes with the **◀ ▶** buttons on your controller. The **Inspector** below fills in with that note's frame, hold length, and timing window.

**Select several at once.** Drag across empty timeline space to draw a selection box (a marquee) around a group of notes. Everything inside is selected together.

**Deselect.** Tap any empty part of the timeline to clear the selection.

**Move a note.** Drag a selected note up or down to shift it earlier or later; drag a whole selected group to move them together. For frame-exact nudges, use **−1f / +1f** in the Inspector.

**Set the timing window.** A note's window is how many frames **early** or **late** a press still counts as a hit. Loosen it for a lenient link, tighten it for a strict one — or leave **USE GLOBAL** on to follow the app-wide leniency.

**Trim and loop.** After a recording, drag the amber handles to trim off dead space at the ends. Mark a **loop** region to practice or re-record just one link instead of the whole combo.

**Save.** Tap **SAVE** to keep your changes. Saved combos show up in Combo Practice and in the library, ready to grade against.

## How combo grading works

Combo Practice grades you the way the game would, not against a metronome.

**Your timing is measured against your own hands.** Each input's window rides on your previous press. Roll the motion at your pace and time the button to your motion — that gap is what gets graded, with PERFECT / GREAT / GOOD tiers from each input's timing window (most bundled combos use windows measured from the real game).

**Motions are game-strict.** A special's arrows have to actually happen, in order, before the button counts:

- Rolling through a diagonal covers its neighbors — a clean down-forward roll satisfies the down and the forward steps.
- Down then forward with **no diagonal** fails the down-forward step, just like in-game.
- **Holding** a direction counts for the first step — holding crouch into a crouching attack is a real crouch. Holding one diagonal never shortcuts a whole motion; the rest of the arrows need real presses.
- A standing button when the combo starts crouching fails the crouch.

**The miss lands on what you actually missed.** If an arrow never happens, that arrow goes red at the line the moment its window passes. If you press the button but the motion wasn't complete, the move doesn't come out: the first missing arrow takes the miss, the correct direction lights up on the pad diagram, and the results list says which arrow dropped the motion. Arrows never cost score by themselves — the dropped attack carries the points.

**Misses are shown and felt, not squawked.** Hits play the punch sound; a miss deliberately plays no sound — you see the red note at the line, feel the miss haptic, and hear the *silence* where your hit should have landed. That's how most rhythm games do it, and it keeps a rough practice session from turning into a wall of error noises.

**The replay shows your hands.** After a failed run, the replay slows into each miss and draws the inputs you *actually pressed* as ghost markers at their true times, right next to the chart — so you can see a wrong arrow or an early button instead of guessing.

**Practicing a drop** loops just the move you missed. Until your first press, the rep waits for you — hesitating at the count-in doesn't fail anything. Drop it and it restarts in under a second; land it clean three times and the move locks in. If it ever parks on "ready", press anything to re-arm.

A few extras working in your favor: a real dragon-punch motion performed game-true always counts even if the chart spells it differently; simultaneous inputs (like forward + attack) grade as one moment so Bluetooth packet order can't split them; and if your device drops frames during a run, the app annotates the run instead of blaming your hands.

## Privacy

Controller Tester collects nothing. No analytics, no telemetry, no remote calls. Input data lives in memory only while the app is open, then it's gone. Full [Privacy Policy](./PRIVACY_POLICY).

## Contact

Bug reports and compatibility reports are the most useful thing you can send:

**lowekeyflexin@gmail.com**

When a controller won't work, more detail is better:

- Make and model (for example "Razer Wolverine V2 Pro" or "8BitDo Ultimate")
- Bluetooth or USB
- The mode it's in (PS5 / PS4 / Switch / XInput / PC)
- What the app shows: does it appear in the device list, do any buttons light up, what does RAW mode show
- iOS / iPadOS version and device model

This is a small project I keep up in spare time. Got a leverless board, stick, or oddball controller that isn't on the list? Send the info above. Adding a new controller class is usually a small change once I know what iOS reports for it.

Aaron Lowe

## Controller polling rate and screen refresh

**One Fighter CT frame is 16.67 milliseconds.** Reaction Test uses 60 frames per second as its ruler and displays the result to one decimal place. Your screen’s refresh rate determines how often a new frame can appear. Your controller’s polling rate determines how often it can report an input.

| Screen or controller | Rate | Interval | Interval in Fighter CT frames | Example scores one interval apart |
|---|---:|---:|---:|---|
| Phone or tablet display at 120 Hz | 120 Hz | 8.33 ms | 0.50f | 11.1f → 11.6f → 12.1f → 12.6f |
| Galaxy A13 5G display at 90 Hz | 90 Hz | 11.11 ms | 0.667f | **11.1f → 11.8f → 12.5f → 13.1f** |
| Phone or tablet display at 60 Hz | 60 Hz | 16.67 ms | 1.00f | 11.1f → 12.1f → 13.1f → 14.1f |
| DualSense Edge (wired) or SWORL Standard (wired, PC mode) | 1,000 Hz | 1.00 ms | 0.06f | 11.1f → 11.2f → 11.3f → 11.3f |
| SWORL Brook Multiconsole (wired, Switch mode) | 250 Hz | 4.00 ms | 0.24f | 11.1f → 11.4f → 11.6f → 11.9f |
| Nintendo Switch Pro Controller (wired) | 125 Hz | 8.00 ms | 0.48f | 11.1f → 11.6f → 12.1f → 12.6f |
| PowerA Fusion FightPad (wired, tested on Android) | 100 Hz | 10.00 ms | 0.60f | 11.1f → 11.7f → 12.3f → 12.9f |
| 8BitDo 64 (Bluetooth, S mode) | ~100 Hz | ~10 ms | ~0.60f | Approximately 11.1f → 11.7f → 12.3f → 12.9f |

**How to read the scores.** Each row starts at the same example time, about 11.133 frames, displayed as 11.1f. Each step adds one interval before rounding. At 90 Hz that’s two-thirds of a Fighter CT frame per step. At 1,000 Hz two neighboring steps can round to the same displayed score, as the two 11.3f results show. Each row illustrates the spacing from one clock with a fixed starting offset. In a real trial, when the screen shows GO and when the controller reports the press depend on separate clocks, so other scores can appear.

The controller rates are estimates from the timing of input changes delivered to the operating system in the connections and modes shown. A 1 ms polling interval describes how often a controller can report. Total latency also includes the time for the device, app, and display to handle the input.

## Android display refresh for Reaction Test

On some Android phones, the display drops to a lower refresh rate while Reaction Test waits for green. Switching back to the higher rate can delay the first visible green frame. For repeatable results, use the same display mode, controller connection and input method each time.

1. Open **Settings → Display**. Look for **Refresh rate**, **Smooth Display**, or **Motion smoothness** on Samsung. Choose the highest fixed mode if the phone offers one. Otherwise, enable the high or adaptive option.
2. Turn off **Battery Saver** or **Power saving** during the test. Samsung sets the display to Standard while Power saving is on. [Samsung display settings](https://www.samsung.com/us/support/answer/ANS10003396/)
3. If your phone has **Developer options → Show refresh rate**, check the number while Reaction Test is waiting for green. Watch for a change at GO. Turn the overlay off for your final runs. A 60 Hz screen presents on a 16.67 ms cadence, a 90 Hz screen on an 11.11 ms cadence, and a 120 Hz screen on an 8.33 ms cadence. Reaction scores still use the same 60 fps ruler.

### Optional 90 Hz lock for the Galaxy A13 5G

We tested this on a Samsung **Galaxy A13 5G (SM-A136U, Android 13 / One UI 5.1)**. The panel supports 60 and 90 Hz. With both Android refresh limits set to 90 Hz, we observed zero display-mode changes across six seeded green cues on this device. Results can vary by model and firmware. This setting applies across the phone and can increase battery use. [Samsung A13 5G specs](https://news.samsung.com/us/samsung-introduces-galaxy-a13-5g-us/) · [Android refresh-rate policy](https://source.android.com/docs/core/graphics/multiple-refresh-rate)

With [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools) installed and [USB debugging](https://developer.android.com/tools/adb#Enabling) enabled, connect the phone and save both current values before changing them:

```sh
adb shell settings get system min_refresh_rate
adb shell settings get system peak_refresh_rate
adb shell settings put system peak_refresh_rate 90.0
adb shell settings put system min_refresh_rate 90.0
```

Check the refresh indicator again during the static wait. To restore the original settings, use `settings put system` with each saved numeric value. For each value that originally read `null`, delete that override instead:

```sh
adb shell settings delete system min_refresh_rate
adb shell settings delete system peak_refresh_rate
```

Package removal and other system tuning are unnecessary for this refresh-rate adjustment.
