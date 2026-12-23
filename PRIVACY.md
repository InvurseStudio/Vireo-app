# Vireo privacy policy

_Last updated December 23, 2026, for Vireo 1.0.1 (Mac and Windows)._

Vireo (formerly InvurseChat) is made by Invurse Studio. It runs AI models on your own Mac or
Windows PC, and it's built so that your conversations stay with you.

## What we collect

Nothing. Vireo has no accounts, analytics, crash reporting, advertising
or tracking. Invurse Studio doesn't receive your chats, files, prompts or
usage information, and has no servers that could.

## Where your data lives

- **Chats and settings** are saved as files on your computer:
  - **Mac:** `~/Library/Application Support/Vireo`
  - **Windows:** `%LOCALAPPDATA%\Vireo` (pairing tokens, if you connect to a Mac, are encrypted with Windows DPAPI)
- **The model** runs locally on your GPU, on Vireo's own engine (Syrinx). Your messages
  are not sent to any AI service. The engine only accepts connections from your own computer.
  On Windows, you can optionally pair with Vireo running on your own Mac over your local network.
- **Files you attach** are read locally, and a copy is kept with the chat.
- **Scheduled tasks** you set up run locally, and their results are saved as chats like any
  other. Changes a task wants to make wait for your approval, unless you chose "Don't ask
  again" for that kind of change. On Mac, a task can also start when new files arrive in a
  folder you choose, or when its private link is opened.
- **Calendar and Reminders** *(Mac)* are read on your Mac once you allow access in macOS.
  The assistant asks you before it adds, moves, changes or completes anything, unless you
  chose "Don't ask again" for that kind of change, and always asks before deleting. Vireo
  doesn't copy them anywhere. Event details the assistant reads become part of that chat.
- **Voice** *(Mac).* When you ask Quick Ask by voice, or turn on the wake word, your speech
  is turned into text on your Mac with Apple's on-device speech recognition. Audio isn't saved
  or sent anywhere. The wake word is off until you turn it on.
- **Memory** holds facts you ask the assistant to remember. It asks before saving one. Facts
  are stored locally and added to your chats' instructions. You can see, edit or delete them
  in Settings › Memory, or turn memory off.
- **Earlier chats.** So the assistant can find something you discussed before, it searches
  your chats locally.
- **Skills** are files on your computer. The assistant saves or changes one only when you ask
  and approve it.
- **Contacts** *(Mac)* are read only to find the email address or phone number of someone
  you ask the assistant to email or message by name, once you allow access in macOS.
- **Messages** *(Mac)* are sent only when you ask the assistant to message someone. It shows
  you the message and asks first, unless you chose "Don't ask again" for messages. They go
  from your own Messages account, like any message you send.
- **Mail drafts** *(Mac).* When you ask the assistant to draft an email, it opens an unsent
  compose window in Apple Mail (using macOS Automation once you allow access) with the
  recipient, subject, body and any attachments you asked for. Vireo never sends emails
  automatically; you review and send them in Mail.
- **Your screen and scanned files (OCR).** On Mac, when you ask about what's on screen, the
  assistant reads it with Apple's on-device text recognition (Vision) after asking and with
  macOS Screen Recording permission. On both Mac and Windows, when you ask the assistant to
  read a scanned PDF or local image file (such as a receipt or screenshot), it extracts text
  locally on your device (Apple Vision on Mac, Windows OCR on Windows). Images aren't saved
  or sent anywhere; the extracted text becomes part of that chat.
- **Shell commands and Shortcuts** run only when you ask, and the assistant asks before each
  one. A command or shortcut can do anything it was built to do, including going online, and
  Vireo can't undo it.
- **Undo copies.** When the assistant changes or replaces a file, it keeps a private copy of
  what was there locally, so **Undo this run** can put it back. Copies are deleted after 14
  days. Files it deletes go to your Trash (Mac) or Recycle Bin (Windows).

You can delete chats in the app. Uninstalling the app and removing
`~/Library/Application Support/Vireo` (Mac) or `%LOCALAPPDATA%\Vireo` (Windows) removes
everything it stored. On Mac, if you used Vireo 0.9 or earlier, its files are in
`~/Library/Application Support/InvurseChat` until you remove them (Settings › Advanced ›
Files from Vireo 0.9 does this).

## When the app goes online

Vireo connects to the internet only for these things:

| When | Service | What it receives |
| --- | --- | --- |
| The app checks for updates (if automatic checks are on, or when you choose Check for Updates) | GitHub, where releases are published | A normal HTTPS request to the release feed / GitHub Releases API, naming the app and its version |
| You download or search for a model | Hugging Face | The name of the model or search |
| A request needs the web (for example, you ask about current events) | DuckDuckGo (web search and instant answers), with Bing as a fallback | The search words |
| You ask for the weather | Open-Meteo, with `wttr.in` as a fallback | The city name you asked about (or, if no city is named, an IP-based area lookup via `wttr.in` so local weather can be estimated) |
| The assistant opens a web page | That website | A normal page request (if a page blocks plain requests or needs JavaScript, Vireo may load it in a private, in-memory web view — WebKit on Mac, InPrivate WebView2 on Windows — that stores no cookies or history) |

These services have their own privacy policies. The app never sends your chat
history to them, only what the request needs.

## Other apps

The OpenAI-compatible API is off until you turn it on in Settings › Developer.
Then apps on your computer can use your model through it, with an API key if you ask
for one. Other devices can't reach it.

## Children

Vireo isn't directed at children under 13, and it doesn't knowingly
collect anyone's information.

## Changes

If this policy changes, the new version will be posted here with a new date.

## Contact

Questions: [hello@invursestudio.com](mailto:hello@invursestudio.com)
