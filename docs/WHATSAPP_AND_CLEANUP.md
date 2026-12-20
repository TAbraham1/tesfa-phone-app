# Tesfa Phone – WhatsApp, Messenger and phone cleanup

This document covers two additions: using **WhatsApp and Messenger by voice**, and a
**phone cleanup** screen for the sighted helper. It holds the user guide, the requirements
and the test cases for both, so the main documents only need a link here.

## 1. What Android allows (please read first)

WhatsApp and Messenger do not offer any official way for another app to make calls or
send messages for the user. Tesfa uses the three routes that Android itself offers to
assistive apps. Each has limits:

| Route | What Tesfa does with it | Limits |
|---|---|---|
| **Contact rows that WhatsApp adds** to the phone's contacts ("Voice call +251…", "Video call…") | Starts a WhatsApp voice or video call to a contact directly. | Only works for contacts that are on WhatsApp and saved in the phone's contacts. WhatsApp could change this without notice. Messenger adds no such rows, so **Tesfa cannot start a Messenger call**. |
| **Notification access** (Tesfa reads WhatsApp and Messenger notifications) | Reads new messages aloud, replies by voice through the notification's own reply box, announces incoming calls and lets the volume keys answer, decline and hang up, and "call back" after a missed call. | Only sees what WhatsApp and Messenger show in notifications, so their notifications must stay on with previews. Messages read in the app itself are not repeated. The buttons on notifications are matched by their English labels (Answer, Decline, Hang up, Call back); on a phone in another language these words must be translated in `strings_chat.xml`. |
| **The volume key service** (an accessibility service, already used for the volume keys) | Presses WhatsApp's **Send** button once after the user says "yes" to a new WhatsApp message, then returns to Tesfa. | If WhatsApp changes its screen, Send may not be found. Tesfa then says the message was not sent and returns to its home screen. |

In short:

| | WhatsApp | Messenger |
|---|---|---|
| Start a voice call | Yes | **No** (Tesfa offers WhatsApp or a phone call instead) |
| Start a video call | Yes | No |
| Send a new message to anyone | Yes | **No** |
| Hear new messages | Yes | Yes |
| Reply to a message by voice | Yes | Yes |
| Hear who is calling, answer / decline with volume keys | Yes | Yes |
| Hang up with a long press of volume down | Yes | Yes |
| Call back after a missed call | Yes | Yes (if Messenger shows a Call back button) |

**Tip for the family:** because Messenger calls cannot be started from Tesfa, the easiest
setup is that family members **call him** on Messenger (he answers by tapping the screen) and he
**calls them** on WhatsApp or by phone.

## 2. User guide – for the user (read aloud)

Hold volume down (or tap the screen) and say:

- "**WhatsApp call Mike**" – calls Mike on WhatsApp. "**WhatsApp video call Mike**" makes a video call.
- "**WhatsApp message Mike**" – Tesfa asks for the message, reads it back, and sends it when you say "send".
- "**Read WhatsApp messages**" or "**Read Messenger messages**" – reads the newest first. After each one say "next", "reply", "call" or "stop".
- "**Reply**" – right after a message was read out, answers it.
- "**Call back**" – after a missed WhatsApp or Messenger call, calls that person back in the same app.
- "**WhatsApp help**" – lists these commands.

When a message arrives, Tesfa says for example "WhatsApp message from Mike: I'll come at six".

When a WhatsApp or Messenger **call comes in**, Tesfa says "WhatsApp call from Mike". Press
**tap the screen to answer** (the whole screen becomes a green Answer button) or **tap the red strip at the bottom to decline**. Volume up / down also work on phones that pass them on. During the call, **hold volume down
to hang up**. This is the same as for normal phone calls.

If the helper turned on "call uses WhatsApp", simply saying "**call Mike**" uses WhatsApp
whenever Mike is on WhatsApp, and a normal phone call otherwise.

## 3. User guide – for the helper

### 3.1 Turn it on

1. Make sure **WhatsApp** (and Messenger if wanted) is installed, signed in, and allowed to
   see contacts (WhatsApp → Settings → Privacy, or Android App info → Permissions → Contacts).
   Open WhatsApp once so it adds its rows to the contacts.
2. In WhatsApp and Messenger keep **notifications on, with message preview**.
3. Open Tesfa **Helper setup** → **WhatsApp and Messenger calling**.
4. Tap **Open notification access** and allow **Tesfa Phone**. If it is greyed out, use the
   "Allow restricted settings" button in Helper setup first.
5. The status at the top must show WhatsApp installed, Notification access **Done** and the
   volume key service **Done**. After updating Tesfa, Android may ask to turn the volume key
   service off and on again, because it now also needs to see the WhatsApp screen to press Send.

### 3.2 Options

- **Read new messages aloud** (on by default).
- **Read the message text too** (on by default). Turn off if others may be listening and
  only the sender's name should be said.
- **Press Send in WhatsApp automatically** (on by default). If turned off, Tesfa opens the
  chat with the message typed in and someone sighted must press Send.
- **A plain "call Mike" uses WhatsApp** (off by default). Useful if calls are cheaper or
  better over WhatsApp.

### 3.3 Phone cleanup (screen only, nothing is spoken)

Open **Helper setup** → **Tools** → **Phone cleanup**. The apps are listed in groups, each with its icon: **Can be uninstalled** (orange), **Built in, can be turned off** (grey), **Already turned off**, and **Keep, Tesfa needs these** (green, with the reason).

New phones come with many apps the user will never use. Because Tesfa is the home screen he
never sees them, but they still make sounds, show pop-ups and use battery. The cleanup list
helps the helper remove them:

- Every app on the phone is listed. Apps Tesfa needs are at the bottom, marked **KEEP** with a
  reason (this app, WhatsApp / Messenger, phone, text messages, speech and voice
  recognition, reading apps, Settings, Play Store, the phone's own home screen).
- **Tap an app** to choose **Uninstall** (apps that were added later) or **Open App info**
  (built-in apps: use **Disable**, or turn off its notifications).
- **Go through every app not marked KEEP** offers each app in turn with Uninstall / App
  info / **Skip, keep this app** / **Stop**.

Android never lets an app remove other apps silently: each removal is confirmed on
Android's own screen. Disabled built-in apps can be turned back on from Settings → Apps.
If unsure about an app, choose Skip. Never remove Google, Speech Services by Google or
Android System WebView.

## 4. Requirements

| ID | Requirement |
|---|---|
| WA-01 | "WhatsApp call <name>" shall start a WhatsApp voice call to the best-matching contact that has a WhatsApp voice call row. |
| WA-02 | "WhatsApp video call <name>" shall start a WhatsApp video call in the same way. |
| WA-03 | If the contact is not on WhatsApp, Tesfa shall say so and offer a phone call (yes / no). |
| WA-04 | "WhatsApp message <name>" shall ask for the message, read it back, and on "send" open the WhatsApp chat with the text and press Send through the volume key service, then return home and say "Sent to <name>". |
| WA-05 | If Send is not pressed within 15 seconds, Tesfa shall return home and say the message was not sent. |
| WA-06 | With notification access, Tesfa shall announce new WhatsApp and Messenger messages (sender, group, and text if enabled) unless a phone, WhatsApp or Messenger call is in progress. |
| WA-07 | "Read WhatsApp / Messenger messages" shall read the stored messages newest first with next / reply / call / stop. |
| WA-08 | "Reply" shall answer the last message (within 15 minutes) or the one being read, through the notification's reply box, after read-back and confirmation. |
| WA-09 | An incoming WhatsApp or Messenger call shall be announced every 7 seconds; the full-screen Answer / Decline screen shows; tapping it (or volume up / down) answers or declines. |
| WA-10 | During a WhatsApp or Messenger call, holding volume down shall hang up. |
| WA-11 | After a missed WhatsApp or Messenger call (within 2 hours), "call back" shall use the notification's Call back button. |
| WA-12 | "Messenger call <name>" shall explain that Messenger calls cannot be started, and call on WhatsApp instead if possible, otherwise offer a phone call. |
| WA-13 | Notifications from all other apps shall be ignored. |
| WA-14 | Helper options: announce messages, read text, auto-send, plain "call" prefers WhatsApp. |
| WA-15 | Every plain call by name to a person ticked in "Choose who to call on WhatsApp" (or to anyone, with "plain call uses WhatsApp") shall be a WhatsApp voice call: "call Mike", "call" then "Mike", a name confirmed by "yes" or two taps, and "call" in the contact list. Drawn speed dial numbers stay phone calls. With no internet, or with no WhatsApp entry for a ticked person in the contacts, Tesfa shall say why and make a phone call. |
| CL-01 | The helper screen shall list all launchable apps with a KEEP mark and reason for apps Tesfa relies on. |
| CL-02 | Tapping an app shall offer Android's Uninstall screen (non-system apps) and the App info page (all apps). |
| CL-03 | A walk-through shall offer every enabled app not marked KEEP in turn, with Skip and Stop, skipping apps already removed or disabled. |
| CL-04 | The cleanup tool shall never remove or disable an app without the helper confirming on Android's own screen. |

New permission: `REQUEST_DELETE_PACKAGES` (lets Tesfa open Android's Uninstall screen; it
cannot uninstall by itself). New service: notification listener `ChatListener`. The
accessibility service now also reads window content (to press WhatsApp's Send).

## 5. Test cases

Use a test phone with WhatsApp and Messenger signed in and a second phone as "Mike".

The same cases, with step-by-step instructions (what to press, what to say, what you hear), are in TEST_PLAN.md parts B7 and B16.

| ID | Steps | Expected |
|---|---|---|
| T-WA-01 | Say "WhatsApp call Mike". | "Calling Mike on WhatsApp", WhatsApp voice call starts (note if WhatsApp shows an extra confirmation). |
| T-WA-02 | Say "WhatsApp video call Mike". | Video call starts. |
| T-WA-03 | Say "WhatsApp call <contact not on WhatsApp>", then "yes". | Tesfa says not on WhatsApp, then makes a phone call. |
| T-WA-04 | Say "WhatsApp message Mike", "See you at six", "send". | Chat opens, Send is pressed, Tesfa home returns, "Sent to Mike". Mike receives it. |
| T-WA-05 | Turn off the volume key service, repeat T-WA-04. | Chat opens with text; Tesfa says Send still has to be pressed. |
| T-WA-06 | Mike sends a WhatsApp message. | Tesfa says "WhatsApp message from Mike: …". |
| T-WA-07 | Mike sends a message in a group. | "… from Mike in <group>: …". |
| T-WA-08 | After T-WA-06 say "reply", "OK", "send". | Mike receives "OK". |
| T-WA-09 | Say "read WhatsApp messages", then "next", "stop". | Messages read newest first. |
| T-WA-10 | Repeat T-WA-06 and T-WA-08 with Messenger. | Same results. |
| T-WA-11 | Mike WhatsApp-calls the phone. Tap the green screen. | Announced once ("Call from Mike…" the first three times, then "Mike calling."); call answered; Tesfa's call screen comes back. |
| T-WA-12 | Mike calls again. Press volume down. | Call declined. |
| T-WA-13 | During a WhatsApp call, hold volume down. | Call ends, "Call ended". |
| T-WA-14 | Repeat T-WA-11 to T-WA-13 with a Messenger call. | Same results. |
| T-WA-15 | Mike calls on WhatsApp and hangs up. Say "call back". | "Calling Mike back on WhatsApp", call starts. |
| T-WA-16 | Say "Messenger call Mike". | Explains, calls on WhatsApp or offers a phone call. |
| T-WA-17 | Receive an email or other app notification. | Nothing is said. |
| T-WA-18 | Turn off "read the message text". Repeat T-WA-06. | Only "New WhatsApp message from Mike". |
| T-WA-19 | Turn on "call uses WhatsApp". Say "call Mike". | WhatsApp call. "Call <non-WhatsApp contact>" makes a phone call. With no internet, a phone call (WhatsApp cannot connect). |
| T-WA-20 | Tick Mike. Say "call", then "Mike"; say a name that sounds like Mike and confirm; call Mike from the contact list. | A WhatsApp call each time. With WhatsApp contact sync off: "I cannot find Mike on WhatsApp, so I am calling on the phone." |
| T-CL-01 | Open the cleanup list. | All apps listed; Tesfa, WhatsApp, Messenger, Phone, Messages, Google, Settings, Play Store marked KEEP. |
| T-CL-02 | Tap an added app → Uninstall. | Android's uninstall dialog; after OK the app disappears from the list. |
| T-CL-03 | Tap a built-in app → Open App info → Disable. | App disabled; shown as already disabled or gone. |
| T-CL-04 | Start the walk-through; Skip one, uninstall one, then Stop. | Offers apps in turn; Stop ends it. |
