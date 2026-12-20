# Tesfa Phone

**A free, voice-first phone for blind people.** Tesfa Phone turns an ordinary Android phone into a phone a blind person can use on their own, with **taps, simple gestures and their voice**. It replaces the home screen and the phone app, speaks when it matters and beeps the rest, and needs a sighted helper only once, for setup.

[**⬇ Download the latest APK**](https://github.com/TAbraham1/tesfa-phone-app/releases/latest/download/TesfaPhone.apk) · [User guide](docs/USER_GUIDE.md) · [Report a problem or idea](https://github.com/TAbraham1/tesfa-phone-app/issues)

## How it works

The whole screen is one big button. There is nothing to find.

| Do this | What happens |
|---|---|
| **Tap once** | A rising bloop, then say what you want ("Call Sara", "Play the Bible") |
| **Tap twice** | Hear the menu of things you can say (tap twice again for more) |
| **Draw a number (1–9)** with one finger | Speed dial: Tesfa says the name and calls (tap once to stop) |
| **Hold volume down** | Talk to Tesfa from anywhere, or hang up during a call |
| **Hold volume up** | Hear the time, the battery and whether the internet works |
| **Volume up / down while it rings** | Answer / decline |
| **Power button** | Screen off and on; when it comes on, three rising notes and "Tesfa is ready", the time and battery |
| **Two fingers, tap twice** | Helper setup (for a sighted helper) |

**Calls** get Tesfa's own call screen: the whole screen is a green **Answer** button with a red **Decline** strip at the bottom. During a call, the top turns the speaker on or off and the bottom hangs up. Tesfa says who is calling. This works for normal calls and for WhatsApp and Messenger calls.

**Beeps instead of talk.** Repeated actions use a short sound code (with matching buzzes) instead of sentences: a rising bloop means talk now, two low ticks mean heard, rising beeps mean done, falling beeps mean cancelled, two quick beeps mean "tap twice to confirm", three falling beeps mean the call ended. Tesfa says the full sentences only the first few times. Each sound's tone, pitch and volume can be changed in Helper setup → Sounds, and the user can say "learn the sounds" to hear and change them, or "sound quiz" to practise. See "The sound code" in the [user guide](docs/USER_GUIDE.md#the-sound-code).

## What you can say

| Say | What happens |
|---|---|
| "Call Ben" · "Call 3" · "Call 0911 234 567" | Calls a contact, a speed-dial number or a number. Names are matched by sound; if unsure, Tesfa asks first |
| "WhatsApp call Ben" | Calls on WhatsApp (or set per person to always use WhatsApp) |
| "Who called" · "Call back" | Reads missed calls and returns the last one |
| "My contacts" | Reads the contacts one at a time: swipe to move, tap twice to call |
| "Play the Bible" · "Read John chapter 3" · "Next chapter" | Bible from the phone's own audio files, or online |
| "My library" · "Play music" · "Play the book …" | Music and audiobooks on the phone (also kept up to date from a shared Google Drive folder), or free LibriVox books |
| "Play the news" · "Play the radio" | News podcast and internet radio |
| "Pause" · "Continue" | Remembers the place, even after a restart |
| "What time is it" · "Battery" · "Where am I" · "Weather" · "Wi-Fi" | Speaks the answer |
| "Who is …" · "What is …" · "Ask Google" | Answers from Wikipedia, or hands over to Google Assistant |
| "Louder" · "Quieter" · "Repeat" · "Cancel" | — |
| "Menu listening" · "Part 6" | Goes straight to that part of the 9-part menu |
| "Emergency" · "Help me" | Texts the emergency contact with the location, then calls them |

**Battery:** Tesfa says when the battery is low (20, 15, 10, 5 and 3 percent), when the charger goes in or out, and when it is full.

**Without internet:** calls, speed dial, the time, battery, contacts, the emergency call and music or books saved on the phone all work. Voice commands work offline once Google's offline English pack is downloaded (a button in Helper setup does it).

## Set up a phone (a sighted helper, about 10 minutes)

1. On the phone, open the [download link](https://github.com/TAbraham1/tesfa-phone-app/releases/latest/download/TesfaPhone.apk), open the file and allow **Install unknown apps** when asked.
2. Open Tesfa Phone. **Helper setup** opens with a list of buttons. Red means still to do, green means done. Make these four green:
   1. **Permissions**: allow everything.
   2. **Volume keys**: turn on *Tesfa Phone volume keys* in Accessibility.
   3. **Phone app**: choose Tesfa Phone.
   4. **Home screen**: choose Tesfa Phone.
3. Tap **Keep Tesfa running** and allow it (so the buttons work with the screen off).
4. Tap **Emergency contact** and **Speed dial** to choose people from the contacts, set the user's name, look at **Buttons and alerts**, and tap **Done, back to Tesfa**.

If a setting is greyed out (Android 13 and newer), tap **Allow restricted settings** in Helper setup. Full instructions: [User guide, part B](docs/USER_GUIDE.md#part-b--for-the-helper).

**To leave Tesfa** (for the helper): two fingers, tap twice → Helper setup → **Leave Tesfa**. Home always brings Tesfa back, and Tesfa never switches screens by itself.

**Requirements:** Android 8 or newer (10 or newer recommended), the Google app (for speech recognition), a SIM card. Tested on Xiaomi; Samsung Galaxy is the next target.

## Feedback and ideas

Found a problem, or have an idea? [Open an issue](https://github.com/TAbraham1/tesfa-phone-app/issues/new/choose) and pick **Something went wrong** or **Idea or request**.

Tesfa also collects feedback on the phone itself:

- **Voice notes:** the user says "Feedback" (or taps with three fingers) and speaks a short note.
- **Crash reports:** if Tesfa stops unexpectedly, the technical details are kept.
- **Usage counts (opt-in, off by default):** counts only, such as how often calls are made or how often Tesfa did not understand. No names, numbers or messages.

Nothing leaves the phone by itself. In Helper setup, under Tools, the **Feedback** page shows what is waiting, and **Send on GitHub** opens a pre-filled report that the helper reads and then submits. See [Feedback and privacy](docs/USER_GUIDE.md#b9-feedback-and-privacy) in the user guide.

If something goes wrong on a phone, open Helper setup → **Problem report** → **Copy problem report** and paste it into the issue.

## Dedication

<p align="center"><img src="docs/images/father.jpg" alt="Tesfayohannes Bairu" width="240"></p>

Tesfa Phone is dedicated to my father, **Tesfayohannes Bairu**.

He is a hard-working, devoted and loving family man who has always loved reading. When he was about 55, he went into Menelik Hospital for a glaucoma operation. The day before, he sat in the hospital reading a book without glasses, because he had left his reading glasses at home. The operation went wrong and took his sight. Since then he can hardly tell day from night.

He did not let it take his joy. He adapted to life without sight, and he lives each day with gratitude and thanks to God. He still loves listening to audiobooks and the Bible, and he keeps up with the news. He lives at home with my mother, **Sofia Okbazgi**, who supports him every day.

I built this phone for him, and for everyone like him, so that they can call, message and stay close to the people they love using only their voice.

*With love, Abraham*

## Documents

- [User guide](docs/USER_GUIDE.md) (for the user and the helper)
- [WhatsApp and Messenger](docs/WHATSAPP_AND_CLEANUP.md)

## Known limits

- Messenger does not let other apps start calls, so Messenger calls can be answered but not started.
- TalkBack is still useful inside other apps such as WhatsApp; Tesfa works alongside it.
- Tesfa shows over the lock screen, so it is best used without a screen lock PIN.
- Each new version is installed by uninstalling the old one first.

---

Tesfa Phone is free to download and use. Made by Abraham. The source code is not public.
