# Mission: test TapFocus as a real new user

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real Android phone (emulator, see
DEVICE) where TapFocus is already installed and open.

TapFocus is an offline focus aid. It has no account, no cloud and no internet
permission. A physical NFC tag starts or ends a focus session; during a session
the apps the user picked show a pause screen. This emulator has no NFC tag, so
you can try the app's Developer/Test Mode (Setup -> Developer/Test Mode) to
simulate a tag tap. Android's Accessibility service may be off; that is normal
for a new user and shows setup warnings.

Goal: find bugs, crashes, confusing moments, theme problems and layout
problems, and report them precisely and verifiably. Play the persona honestly,
but stay a tester. Do not clear app data or reinstall.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall. Never use a real e-mail address; the app has no accounts.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time until you get through.
- Before you report that a setting does nothing, leave the screen it changes, open it again
  and look. Some settings apply when a screen reopens.
- Budget: about 30 actions, then write the report. Stop earlier only if the app crashes
  twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## What to check (adapt to this app)
1. First launch and onboarding (Welcome screen) until the main screen. Does the
   "Set up TapFocus" button work? Is anything cut off?
2. The persona's goal (personas.json, `goal`).
3. Layout on THIS device: cut text, buttons hidden by the keyboard, notch or home
   bar, large text sizes, tablet space use, right-to-left text.
4. The theme: Setup -> Appearance -> Light / Dark / System. Switch each one, then
   visit Focus, Apps and Setup. Check contrast, borders, buttons, chips, the
   bottom tab bar and the status bar icons. Report unreadable or mismatched colours.
5. The main features: Focus screen session length chips, NFC tag card, paused-apps
   card, Apps screen search + selecting apps, Setup checklist and Developer/Test
   Mode. Do not expect real NFC to work on the emulator.
6. Error and empty states: no apps selected, no tag, search with no results.
7. Accessibility: when `screen.py` ends with an `accessibility check` line (controls
   with no name, touch targets under 48 dp), look at those controls on the screenshot.
   Report each kind once, with the screens where you saw it: minor, unless it stops a task.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`
