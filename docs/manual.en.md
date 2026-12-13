---
title: User Manual
---

# Savanna Overlay Translator User Manual

**A Windows app that translates text on your screen and audio playing on your PC in real time**

<small>Applies to v2.2.3 and later · Updated 2026-12-13</small>

## 1. Introduction {#intro}

Place a "translation frame" anywhere on your screen and Savanna Overlay Translator keeps reading and translating the text inside it. Use it for YouTube / Twitch subtitles, games on Steam, web pages, PDFs, screen sharing in online meetings and live-stream chat.

- **Translate on-screen text**: reads the frame with Windows OCR and translates it with AI. It only re-reads when the screen changes, so it stays light.
- **Translate PC audio**: transcribes speech from videos, streams and meetings on your PC and shows it as subtitles.
- **Screen + audio notes**: lines up screenshots of meetings, YouTube, streams or lectures with what was said, and builds a summary page with an AI summary that you can correct in your browser.
- **Choose your AI engine**: Gemini, ChatGPT (OpenAI), Claude, DeepL, Groq, DeepSeek, Ollama (local AI), plus a free engine that needs no key.

### System requirements

| Item | Details |
|---|---|
| OS | Windows 10 (64-bit) / Windows 11 (64-bit) |
| Memory | 8 GB or more recommended (for audio translation) |
| Network | Internet connection required for translation (except with Ollama) |
| OCR | Uses the built-in Windows OCR. The Windows language pack for the source language must be installed |

### Editions

| Source | Format | Notes |
|---|---|---|
| Microsoft Store | MSIX package | Launch from the Start menu; updated by the Store |
| Gumroad (full version) | Portable ZIP | No installation. Activate with your license key on first launch (one key = up to 2 PCs) |
| BOOTH free trial | Portable ZIP | All features for 7 days from first launch (audio translation: 10 minutes per day) |

## 2. Getting started {#start}

### Launch (portable ZIP)

1. Right-click the ZIP → **Extract All** to any folder (do not run it from inside the ZIP).
2. Double-click `OverlayTranslator.exe` in the extracted folder.
3. If you see "Windows protected your PC", choose **More info** → **Run anyway**.
4. The full version shows a **License activation** window on first launch. Enter the license key from your Gumroad receipt and press **Activate** (internet required).

!!! info "About license keys"

    - One license key works on up to **2 PCs**.
    - The free trial becomes the full version when you enter a key via right-click → **🔑 License activation** (settings and history are kept).
    - If you replace a PC and run out of activations, contact support.

A semi-transparent **translation frame** with a **menu bar** on top appears. Closing every frame keeps the app in the system tray; press a shortcut key to bring it back.

### Place the frame

- Drag the frame to move it; drag its edges to resize it.
- Press :material-crop: **Select area** (++alt+s++), then drag around the area you want to translate.
- Hold ++ctrl++ while selecting to **add another frame** and keep the current one. ++ctrl++ + right-drag also starts a selection.

### Translate

- **📷 Manual** (++alt+t++): translates the frame once.
- **▶ Auto**: keeps watching the frame and translates whenever the text changes. Press again to stop (⏸).

!!! tip "Start with the free engine"

    The free engine works out of the box without a key. For more natural translations, Vision translation, or AI summaries in screen + audio notes, set up an [AI engine API key](#engines).

## 3. Menu bar buttons {#menubar}

Each button shows its icon and the assigned shortcut (e.g. `📷 A+T` = ++alt+t++). When space is tight, `Alt` is shortened to `A`. As the frame gets narrower, buttons on the right are hidden automatically.

| Button | Shortcut | Function |
|---|---|---|
| ▶ Auto | — | Start / stop automatic translation (stopping also clears the translation left on the frame) |
| 📷 | ++alt+t++ | Translate once |
| :material-crop: SEL | ++alt+s++ | Reselect the area to translate |
| 📸 SNP | ++alt+x++ | Snapshot: translate and copy a dragged area without moving the frame. Right-click for "copy text only" and "ignore areas". **While recording notes, it adds the current screen to the notes** |
| 🖱 | ++alt+z++ | Click-through: click the game or page behind the frame (the frame turns yellow) |
| 🔲 FLT / 🪟 SEP | ++alt+w++ | Switch display mode ([chapter 4](#modes)) |
| 🎧 | ++alt+a++ | Start / stop PC audio translation (green while running) |
| 📝 REC | — | Start / stop screen + audio notes (orange while recording). Right-click for "What to record", "Rebuild notes summary" and "Open notes folder" |
| Copy | ++ctrl+shift+c++ | Copy the latest translation. Right-click to copy the original, both, or all history, or toggle auto-copy |
| 📜 | — | Open translation history |
| 👁 | — | Temporarily hide / show the overlay |
| 📌 | — | Window lock: pins the frame to the window behind it (video player, game) and follows it when it moves (red dashed frame) |
| ⚙ | — | Open settings |
| ✕ | — | Close the frame |

Choose which buttons appear under **Settings → 🎨 Display & Keys**. ++alt+m++ hides only the menu bar (the frame stays).

### Frame colors

| Color | Meaning |
|---|---|
| Cyan / blue | Normal (cyan while Auto is on) |
| Yellow | Click-through |
| Pink | Live chat mode |
| Orange | Recording screen + audio notes |
| Red dashed | Window lock |

## 4. Display modes {#modes}

Switch with ++alt+w++ or the 🔲 / 🪟 button.

- **🔲 FLT (overlay)**: draws the translation directly over the original text — like reading the game UI in your language.
- **🪟 SEP (results window)**: shows translations with timestamps in a separate window you can scroll back through.

In the results window, the colored bar and label on each card tell you where it came from.

| Label | Color | Source |
|---|---|---|
| 📷 Screen | text color | Text in a translation frame |
| 🎧 Audio | green | PC audio translation |
| 💬 Chat | pink | Live chat mode |

Use the 🔊 button to read the original or translation aloud.

## 5. PC audio translation {#audio}

Translates **audio playing on your PC** — videos, streams, games, online meetings. The microphone is not captured.

### How to use

1. Press **🎧** on the menu bar (or ++alt+a++). The button turns green while running.
2. Speech appears as subtitles.
3. Press **🎧** again to stop. Anything that was still being spoken is finished and translated before it stops.

!!! note "First run takes a moment"

    The first time, the speech-recognition model is downloaded automatically (1–2 minutes). Transcription runs entirely on your PC and the audio is never uploaded (only the text is sent to the AI engine you chose for translation).

### Settings (Settings → 🎧 Audio)

| Item | Details |
|---|---|
| Recognition quality | **Standard (fast)** / **High (slower, more CPU)** / **Light (for low-spec PCs, less accurate)** |
| Translation engine | Use a different AI engine just for audio. Default: same as text. Engines without a key can't be selected |
| Display | **Subtitle bar** (movie-style subtitles) / **Results window** / **Don't show** (keep history and screen + audio notes only) |
| Subtitle bar font size | 14–64 px |
| Subtitle bar lines | How many utterances to show at once (1–6, default 2). 3–4 helps with fast speakers |
| Subtitle bar position | **Bottom of screen** (default) / **Top of screen**, plus the distance from the screen edge. Right-click a frame → **🎧 Adjust subtitle bar position** to drag it anywhere |
| Show original | Shows the original text in small type on the subtitle bar |
| Shortcut | Default ++alt+a++ |

!!! tip "Better accuracy"

    Set the source language under **Settings → 🌐 AI Translation Engine** to the actual language (e.g. English) instead of Auto for faster, more accurate recognition.

## 6. Live chat mode {#chat}

For translating the **chat column of a live stream** on YouTube, Twitch and others.

1. Fit a translation frame exactly over the chat column.
2. Right-click the frame → **💬 Live chat mode** (the frame turns pink and Auto starts).
3. Only newly arriving comments are translated and added to the results window.

- @user names, emotes and badges are removed and wrapped lines are joined before translating.
- Comments already translated aren't translated again when they scroll.
- It can be turned on per frame (use one frame for screen text and another for chat at the same time).

## 7. Screen + audio notes {#meeting}

While you watch an online meeting, YouTube video, stream, webinar or lecture, the app collects **screenshots** and **transcribed, translated speech**, and when you stop it opens a **summary page with an AI summary** in your browser. No recording file is needed.

### How to use

1. Fit the frame over the area to record (for example the slide area of your meeting app or a video player).
2. Press **📝 REC** on the menu bar (also available from the frame's right-click menu, **📝 Start screen + audio notes**, and the tray menu).
    - The frame and button turn orange.
    - Audio translation starts automatically if it was off.
3. To keep a particular screen, press **📸 SNP** while recording and it is added right away (or right-click the frame → **📸 Add the current screen to the record**).
4. When you're done, press **⏹ REC**.
5. After the last utterance is processed, the AI summary is created and the summary page opens in your browser.
    - While it is being built, the progress bar in the menu bar moves through **Preparing → Summarizing (long notes show the part, e.g. "Summary 2/5") → Merging → Building page → Summary ready**.

!!! tip "Record without showing subtitles"

    Set **Settings → 🎧 Audio → Display** to **Don't show** to record notes without subtitles on screen.

!!! tip "Record without translating the frame"

    Start recording with **▶ Auto** (automatic translation) turned off. The frame just shows the recorded area with an orange line, and screenshots and speech are still recorded. Turning ▶ Auto off while recording also clears the translation left on the frame.

### Choosing what to record

**Right-click 📝 REC** (or the frame, or the tray menu) → **🎛 What to record**.

| Choice | What is recorded |
|---|---|
| Screen + audio (default) | Screenshots and speech |
| Screen only | Screenshots only (no audio) |
| Audio only | Speech only (no screenshots) |

- **You can switch while recording.** Switching to a choice with audio starts audio translation automatically; switching to one without audio stops the audio translation that the recording started (subtitles you were already using keep running).
- Your choice is kept for the next recording.

### How your notes are protected

Notes are designed not to get lost:

- **Autosave and recovery**: progress is saved every 10 seconds while recording. If the app or PC stops, the notes are restored automatically the next time you start the app, and you are notified.
- **No speech is dropped**: lines whose translation failed (AI busy, rate limits, etc.) are kept in the original language.
- **Follows audio output changes**: if you switch to earphones or Bluetooth while recording, audio capture continues from the new output. If audio capture stops with an error, it restarts automatically (not when you stop 🎧 yourself).
- **Keeps shooting in long sessions**: as screenshots pile up, the interval widens gradually so shooting continues to the end. The screen at the moment you stop (e.g. the last slide) is also saved.
- **Tells you when it can't capture**: you are notified when the frame is off-screen or too small, or when saving fails.

!!! warning "Prime Video, Netflix and other protected video"

    Copy-protected video turns black in screen capture because of how Windows works, so it can't be captured. When the screen stays black, the app tells you that protected video can't be captured (audio keeps recording) and does not save the black screens. The summary page also notes that some screens couldn't be captured.

### What the summary page contains

- **AI summary**: overview, flow of the discussion (with times), main topics, decisions and action items, key terms
- **Timeline**: each screenshot followed by what was said while it was on screen (translation and original). Click an image to enlarge it.

### Correcting and saving the summary page

You can fix misheard words or names directly on the summary page.

1. Press **✏️ Edit** at the top of the page.
2. Click any text and correct it. To drop an unwanted screen, press the **✕** that appears at its top right; its lines are removed too.
3. Press **💾 Save** and overwrite `index.html` in the notes folder (if a save dialog opens, choose that `index.html`).
    - Some browsers save to your Downloads folder instead. In that case, replace `index.html` in the notes folder with the downloaded file.

### Rebuilding the AI summary

You can recreate just the AI summary from your corrected lines.

1. Right-click **📝 REC** on the menu bar (or use the frame's right-click menu or the tray menu) → **🔄 Rebuild notes summary…**.
2. Choose the notes folder.
3. The saved summary page (your corrections and deleted screens) is read back, the AI summary is recreated, and the page reopens.

!!! note "Notes made with v2.2.2 or later only"

    Rebuilding uses the `record.json` file saved in the notes folder. Notes made with v2.2.1 or earlier can't be rebuilt.

### How screenshots are taken

The frame is checked every second, and a screenshot is saved **when the screen changes and then settles**. Screens in mid-transition and duplicates are skipped, as are small movements such as a webcam tile in the corner.

**When the screen keeps moving, as in a video**, shots are taken at a fixed interval instead of waiting for it to settle (about every 15 seconds at sensitivity 3).

Adjust how many are taken under **Settings → 🎧 Audio → 📝 Notes screenshot sensitivity**.

| Sensitivity | When a shot is taken | Best for |
|---|---|---|
| 0 No automatic shots | Only screens you take with 📸 SNP | Picking the screens yourself |
| 1 Low | Only when the whole screen changes (videos: about every 60 s) | Slide-based meetings |
| 3 Standard | Normal slide changes (videos: about every 15 s) | Most meetings, lectures and YouTube |
| 5 High | Even small changes such as handwriting (videos: about every 5 s) | Whiteboards, hands-on screen sharing |

### AI engine used for the summary

The summary uses the engine selected under **Settings → 🌐 AI Engine** (if that key is missing, another engine with a key is used). **An API key is required.** See [chapter 8](#engines).

**Every utterance** is used, even in long recordings. When it doesn't fit in one request, each part is summarized first and then merged. Gemini accepts the most text per request, so it suits long recordings.

### Where files are saved

`Documents\SavannaTranslator_Output\Recordings\date_time_window-name\`

Right-click **📝 REC** on the menu bar → **📂 Open notes folder** to open it quickly.

| File | Contents |
|---|---|
| `index.html` | The summary page for your browser (edit and save here) |
| `record.md` | The same content as Markdown (for Obsidian, Notion, etc.) |
| `record.json` | Data used to rebuild the summary |
| `images\` | Screenshots |

## 8. AI engines and API keys {#engines}

Choose the translation engine under **Settings → 🌐 AI Translation Engine**.

| Engine | Key | Notes |
|---|---|---|
| ⚡ Free unlimited | Not needed | Works right away. Not available for notes summaries or Vision translation |
| Google Gemini | Required (free tier) | Fast and accurate; strong at image translation and summaries of long notes. **Recommended to start** |
| OpenAI (ChatGPT) | Required (paid) | GPT-5.4 mini (recommended) / nano (cheapest) / GPT-5.4 (most accurate) |
| Anthropic Claude | Required (paid) | Natural phrasing. Haiku 5.5 (recommended) / Sonnet 5.5 / Opus 5.5 |
| DeepL | Required (free plan) | Natural sentences. No context memory or summaries |
| Groq | Required (free tier) | Very fast; the free tier has tight limits |
| DeepSeek | Required (paid, low cost) | Low-cost AI |
| 🏠 Ollama | Not needed | Local AI on your PC. Requires installing Ollama separately |

### Getting an API key (example: Google Gemini)

1. Open **Settings → 🌐 AI Translation Engine** and choose **Google Gemini**.
2. Press the **🔗 Get free API key at Google AI Studio** button to open the key page in your browser.
3. Sign in with your Google account, press **Create API key** and copy the key.
4. Back in the app, paste it into the API key field.
5. Press **🔍 Test Connection**; when it succeeds, press **Save Settings**.

Other engines work the same way — each has a button that opens its key page.

| Engine | Key page |
|---|---|
| Google Gemini | <https://aistudio.google.com/app/apikey> |
| OpenAI | <https://platform.openai.com/api-keys> |
| Anthropic Claude | <https://console.anthropic.com/settings/keys> |
| DeepL | <https://www.deepl.com/your-account/keys> |
| Groq | <https://console.groq.com/keys> |
| DeepSeek | <https://platform.deepseek.com/api_keys> |

!!! warning "Keep your key private"

    API keys are stored only in the settings file on this PC and are never sent to anyone else, including the developer. Don't share your key. Paid engines bill you for what you use.

!!! tip "It keeps going"

    If the chosen engine hits its limit or fails, the app automatically switches to another engine (such as the free one) and keeps translating.

## 9. More features {#more}

| Feature | Shortcut | Details |
|---|---|---|
| Quick translate selection | ++alt+q++ | Select text in a browser or PDF and press to show a small translation popup next to the cursor |
| Vision translation | ++alt+v++ | AI reads vertical manga, stylized fonts and handwriting directly from the image (API key required) |
| Copy text only | ++alt+c++ | Drag an area to copy its text without translating |
| Boss key | ++alt+h++ | Instantly hide / show every frame |
| Hide menu bar | ++alt+m++ | Hide only the menu bar |

### AI Plus & glossary (Settings → 🧠 AI+ & Glossary)

- **Tone**: standard, business, casual, technical or literal.
- **Context memory**: sends the recent lines so pronouns and conversation flow are translated naturally.
- **Glossary**: fixed translations for names and terms (CSV / TSV import).
- **Persistent cache**: sentences translated once show instantly next time without network access.

### Profiles (Settings → 🎮 Profiles)

Switches settings automatically per application (for example per game).

### History and auto-save (Settings → 📝 History)

Translations are saved automatically to dated Markdown files in `Documents\SavannaTranslator_Output` (changeable in settings).

| File | Contents |
|---|---|
| `Translation_date.md` | On-screen text |
| `Audio_date.md` | PC audio |
| `Chat_date.md` | Live chat |

All three use the same timestamp format so you can line them up by time. Repeated lines and sentences that are still growing are merged automatically so no duplicates remain. Use **✨ AI Minutes & Summary** in the history window to turn the log into notes.

## 10. Shortcut keys {#shortcuts}

All can be changed under **Settings → 🎨 Display & Keys** (audio under the **🎧 Audio** tab).

| Key | Function |
|---|---|
| ++alt+s++ | Select translation area (++ctrl++ to add a frame) |
| ++alt+t++ | Manual translation |
| ++alt+x++ | Snapshot translate & copy |
| ++alt+c++ | Copy text only (OCR) |
| ++alt+q++ | Quick translate selection |
| ++alt+v++ | Vision translation |
| ++alt+a++ | PC audio translation on / off |
| ++alt+w++ | Switch display mode (FLT ⟷ SEP) |
| ++alt+z++ | Click-through on / off |
| ++alt+h++ | Hide / show all windows |
| ++alt+m++ | Hide / show the menu bar |
| ++ctrl+shift+c++ | Copy the latest translation |

## 11. FAQ {#faq}

??? question "Text isn't recognized or translated"

    - Make sure the Windows **language pack** for the source language is installed (Settings → Time & language → Language & region).
    - If the text is very small, zoom in or fit the frame tightly around it.
    - For stylized fonts or vertical text, try **Vision translation (++alt+v++)**.

??? question "Audio translation skips parts"

    When your PC falls behind, queued audio is merged and processed together instead of being dropped. If it's still slow, set recognition quality to **Standard** or **Light**, or fix the source language.

??? question "The AI summary of my notes couldn't be created"

    No AI engine key is set, or the free engine is selected. Set up a key such as Gemini following [chapter 8](#engines). The screenshot and speech timeline is saved even without a summary. After setting a key, use **🔄 Rebuild notes summary…** to create the summary later.

    If your key is fine but the AI was busy or rate-limited, the app switches models and retries. Notes that still couldn't be summarized are rebuilt automatically **every 10 minutes** while the app is running and **the next time you start it**, and you are notified when it's done. A failed rebuild never overwrites your existing summary page (including your edits).

??? question "Screens aren't captured when recording Prime Video or Netflix"

    Copy-protected video turns black in screen capture because of how Windows works, so screenshots can't be taken. The app doesn't save the black screens, shows a notice, and keeps recording the audio. To keep screens too, use video or material that isn't copy-protected.

??? question "I pay for Claude (or ChatGPT), but the connection test fails"

    Monthly plans such as Claude **Pro / Max** or ChatGPT **Plus / Pro** are billed separately from the **API** this app uses. Even with a monthly plan, your API credit balance starts at zero.

    - **Claude**: buy credits under Plans & Billing in the [Claude Console](https://console.anthropic.com/settings/billing). Without credits, the connection test shows "Claude HTTP Error 400" or "Error (400): Your credit balance is too low…".
    - **ChatGPT (OpenAI)**: buy credits under Billing on the [OpenAI Platform](https://platform.openai.com/settings/organization/billing).
    - It can take a few minutes for credits to apply. You can keep using the same API key.
    - To avoid extra cost, use **Google Gemini** (free tier) or the **⚡ Free unlimited** engine, which needs no key.

??? question "Too many / too few screenshots"

    Lower or raise **Settings → 🎧 Audio → 📝 Notes screenshot sensitivity**. Unwanted screens can be removed with ✕ while editing the summary page.

??? question "Do the frames show up in screen sharing or recordings?"

    On Windows 10 (2004 or later) / 11, translation frames are excluded from screen capture.

??? question "After replacing my PC it says the key is already used on 2 PCs"

    Send your license key to support (tri.harbor5593@gmail.com) and we'll free up an activation for the new PC.

??? question "Where are settings and history stored?"

    History and screen + audio notes are saved in `Documents\SavannaTranslator_Output`. Settings and history carry over when you extract a new version over the old folder.

## 12. Support {#support}

- Support: tri.harbor5593@gmail.com
- BOOTH: <https://savanna5593.booth.pm/items/9093286>
