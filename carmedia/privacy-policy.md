# PersonalConsole Privacy Policy

Effective date: December 20, 2026

PersonalConsole (formerly CarMedia) is a personal music and podcast app with optional tools that you turn on. It has no advertising and no analytics SDK of its own. PersonalConsole is an independent app. It is not affiliated with Google, Apple, Open-Meteo, LRCLIB, Finnhub, Sigma, participating libraries, or podcast publishers.

The developer runs no server for PersonalConsole, so the developer does not receive, sell, or share your personal data, such as your music, chats, notes, location, contacts, or schedules. There is one exception you should know about: the optional Gemini Nano feature uses Google ML Kit, and Google ML Kit collects diagnostic data about the app and device when that feature is used. See "Optional Gemini Nano and Local Prompts" below.

Every other network request described here goes straight from your phone to a service you chose for that feature. Examples include your own Google Drive account, Apple's podcast directory, a podcast publisher, LRCLIB, Open-Meteo, Finnhub, Sigma, or a library catalog you selected. These services receive normal connection information, such as your IP address and a basic description of the app or phone software making the request.

## Music And Podcasts

PersonalConsole reads only the music files or folders that you let Android share with it. Music details, favourites, queues and playback state stay on the phone.

When you search for a podcast by name, the app sends the search term and your phone's region (country) to Apple's podcast directory. The search term can be a spelling or name variant suggested on the phone. Before a feed is added, the app checks it with its publisher. Feed and episode requests go to the publisher when you verify, refresh, download or play them.

### Lyrics search

Lyrics lookup sends a song title, and the performer when known, to LRCLIB. One search can try up to several versions of the title, taken from the song's tags, its file name (never the folder path), or suggestions made on the phone. If you turn on **Automatic lyric download** (off by default), the app looks up lyrics for the playing song in the same way without a tap, and keeps a result only when it clearly matches. Audio files, folder paths and Buddy conversations are never sent. Lyrics you choose can be saved on the phone.

## Accounts, Credentials, And Backups

Library usernames may be stored on the phone and are included in normal settings backups. Library passwords stay in the phone's selected password manager or in an encrypted store on the phone, unless you choose **Include credentials** and **Saved library catalog passwords** for a backup.

Portable `.cmcfg` backup files are always encrypted with a Decode key that you supply. If you connect Google Drive backup, PersonalConsole asks only for the private Drive app-data permission and keeps one app backup that is hidden from your normal My Drive. The default Google backup (with no Decode key) leaves out passwords and API keys. For either kind of backup, **Include credentials** lets you choose the Finnhub API key and saved library catalog passwords separately. Google backup then encrypts the whole backup with your Decode key. Backups never include Google sign-in tokens, biometric Decode-key material, device identifiers, diagnostics, request drafts, transient caches, Buddy chat history, or Call contacts.

## Optional Features

Optional tools are turned on by you, mostly through Settings → Grid. Their permissions are requested only when you use them.

- **Buddy profile ("Get to know me").** Stores the preferences you review and save on the phone. Saved sections can be included in settings backups, including private Drive backup if you use it, and in Android backup or device transfer where eligible. Clearing the profile does not erase copies already in earlier backups. Profile dictation uses on-device speech recognition when available. Drafts are not backed up.
- **Buddy weather.** Off until your first weather question. Buddy then asks you to choose **Use location** or **City only** (or Cancel). Weather is fetched only when you ask for it, from Open-Meteo:
  - For a named place, Open-Meteo's place search receives only the place name before any comma. For example, "Cambridge, England" sends "Cambridge". The region is matched on your phone.
  - The forecast request sends the latitude and longitude of the chosen place, the number of forecast days, and the units to use (°F and mph on US-region phones). For a named city these are the city's public coordinates.
  - With **Use location**, Buddy takes one foreground location reading while you ask. If you asked about a named city with several matches, the reading is used only on the phone to pick the nearest one and is not sent. If you asked about weather "here", the reading is rounded to one decimal place (an area of about 11 km) before it is sent as the forecast location, even if you allowed precise location for another feature such as saving a parking spot.
  - If location is off or unavailable, Buddy can use a fallback city that you save.
  - PersonalConsole does not save location readings or forecast results on the phone. Open-Meteo's own server logs may keep request details, such as the forecast coordinates and your IP address, for up to 90 days. See [Open-Meteo's terms and privacy information](https://open-meteo.com/en/terms).
- **Buddy location questions.** When you ask where you are and allow precise location, Buddy takes one fresh foreground reading. Your coordinates and estimated accuracy appear only on the phone. They stay out of the model, spoken replies, chat history and backups. Android’s geocoder may receive coordinates rounded to two decimal places to estimate the city. Weather can use an approved precise fix locally when you allow weather location. It still sends only a rounded forecast area or a named city. Turn precise lookup off under **⋯ → City lookup privacy**.
- **Buddy place searches.** A nearby question can offer a Maps button. If you tap it, Maps or your browser receives the place category or cuisine and “near me”. Maps handles location and opening hours. If you choose the separate suggested cuisine button, that cuisine is included in the search. The generic button sends only the category. The rest of your preferences and chat stay on the phone.
- **Nearest shops.** An explicit request to find a nearby shop can open a Google Maps search after a five-second countdown. You can cancel. The search passes the shopping term and “near me”. Maps or the browser may use its own location permission to show results.
- **Phone commands.** Buddy checks launchable apps on your phone to match a requested name. It keeps that lookup on this phone. You can cancel before opening an app, sending a duration or alarm time to Clock, or starting the built-in stopwatch. A voice command can use the microphone during the visible countdown to hear you cancel. If voice cancellation is unavailable you must tap to proceed.
- **Buddy-Doubts-List.** Buddy can automatically add a short preset description of a request it could not handle. This is on by default. Turn it off in Buddy under **⋯ → Buddy-Doubts-List**. Automatic entries omit your original words, recordings, people and places. Ordinary chat history follows the separate rules below. You can add details yourself, edit, delete or share selected items. These entries use the same storage and backup choices as other lists.
- **Phone drafts.** After you review a draft, Buddy can pass a number and message to Messages, a number to the dialer or WhatsApp, or a title to Calendar. The receiving app handles the next step and its own data. Buddy does not automatically place a call or send a message from these drafts.
- **Custom nearby searches.** You can edit the search before opening Maps. The destination receives the category followed by “near me”. If you choose to save it, the category goes into My lists.
- **Buddy in Android Auto.** Tap to start a voice command. A compatible installed on-device model can answer short general questions. Buddy does not listen continuously.
- **My lists.** Names and entries use app-private storage without a separate list encryption key. Sharing requires selecting items, reviewing their text and choosing a receiving app. Buddy, the list editor and dictation use the same lists. Reading a list aloud can expose its contents to people nearby. Selecting **Saved notes, lists and recordings** includes them in local and Drive backups. The current dictation destination stays on the device. Deleting a list leaves older backup copies intact.
- **Nearby store hours.** Choose Search Google or Open in Google Maps by voice or touch. Google or your browser receives the store name and any place you named. The search can include “near me” and the day you asked about. Buddy sends no device coordinates for this search. Google may use its own location permissions. Results appear in Search or Maps. Buddy does not automatically visit store websites.
- **Saved branches.** Buddy checks names of saved destinations on this phone. If you open a particular destination, the mapping app receives that destination. An optional Google Places lookup appears only in builds with an initialized Places service. Choosing it sends Google the business or category and, for a nearby search with location access, a foreground position rounded to two decimal places. Selected results and schedules stay out of chat history. Opening a Google result sends its place ID and address to Maps.
- **On-device tools.** Search looks in the selected Buddy notes or current chat on your phone. A compatible model may compare text by meaning. Search vectors are discarded after the request. Writing previews and shortcut suggestions are processed locally. The suggested action needs a tap, and the normal permission or confirmation rules still apply. Copying a preview puts that text on the clipboard.
- **Public web pages.** When you confirm a page, the site receives a request for its path. Sites and directory operators see your IP address and may keep logs. Buddy does not send chat history, sign-in cookies or GPS coordinates to the store website. The displayed page excerpt, nearby reading and store-hours result stay out of saved chats and backups.
- **Web messages.** A draft stays on the phone until you act. Check form requests the page without sending the draft. On supported contact pages, Send once sends the displayed text to the displayed address. The site controls what happens to that message. A failed request may already have arrived. Check before trying again. Copy & open puts the text on your clipboard and opens the page in your browser for you to fill in.
- **Buddy speech.** A tap on the microphone or a Floating Buddy voice shortcut starts on-device recognition. You have five seconds to start speaking. A normal pause between words lasts about two seconds. An unfinished phrase gets an extra second. Holding the mic button when starting a turn allows five-second pauses. While a spoken question is pending, Buddy can listen briefly for you to continue. The listening indicator stays visible. Choosing Copy reply puts that reply on the system clipboard. Speak answers uses an installed offline English voice. Other people nearby may hear replies. Choose **Never** to turn it off. When you enable Hands-free follow-ups, a spoken question and completed voice reply start another three-second listening window in the visible phone chat or Floating Buddy. Recognized speech can start another turn. Silence or “that’s all” ends the conversation with a short tone. You can interrupt playback by touching the chat.
- **Teach Buddy.** You can choose how Buddy handles shopping questions. Local backups and Google Drive backups that include **App settings** store only the on/off choices for these lessons. The lessons contain no example text, shopping history, location or chat content. You choose whether to open a search or Maps. Uncheck a lesson and save, or use **Forget all** in Teach Buddy. Older backups may still contain the choices.
- **Buddy preferences.** While history and suggestions are on, Buddy can recognize repeated requests about feels-like temperatures, weather units, answer length and restaurant cuisine. A temporary hint for each topic stays in memory. The suggestion feature does not keep a second copy of your questions or a location history. Regular chat retention is explained below. Buddy stores your confirmed choices, how and when they were set, and muted topics in the encrypted chat file on this phone. Only the answer-length instruction is added to general on-device answers. Review, change or forget preferences under **⋯ → What Buddy knows about me**. Turning suggestions off clears temporary hints and keeps confirmed choices. “Forget everything” also clears learned preferences and muted topics. You can delete the separate **Get to know me** profile in Nearby.
- **Buddy history.** Buddy keeps chat excerpts, short recaps, notes you ask it to remember, weather settings (automatic location on or off, fallback city), and the last weather request (city, day and time of day) in one encrypted file on the phone. The file is encrypted with a key held in Android's keystore and is excluded from all backups. The last weather request is used for follow-up questions for up to ten minutes. History stores only "Weather" placeholders, never forecast results or coordinates. In **History & settings** you can review or delete items, change how much is kept, turn off chat retention, or say "Forget everything". Ask and Floating Buddy share this history. The Buddy profile is stored separately.
- **Buddy routines and reminders.** Greetings and reminders are scheduled and delivered on the phone. Buddy sends confirmed alarms to your phone’s Clock app, which can set the alarm without showing its own screen. Routine settings are included in settings backups.
- **Nearby.** Asks for approximate foreground location and takes one reading when you tap to use it. On Android 13 and later, the reading is rounded to two decimal places and passed to Android's built-in place-name service (the geocoder, usually provided by Google) to show your area's name. When you choose a place category, Google Maps opens with your location, the category and, for restaurants, your optional cuisine choice. If Google Maps is not installed, the same search opens in your browser on google.com/maps. Your private Buddy preferences are not included in that search.
- **Floating Buddy.** After you grant the required permissions, the phone shortcut appears over other apps by default when you open PersonalConsole. It can return after unlocking. Hiding it turns it off until you enable it again. Its ongoing notification can hide the shortcut. Floating Buddy does not listen in the background or read other apps. Tapping a voice shortcut opens Buddy and starts on-device recognition.
- **Stocks.** Sends the ticker symbols you ask for, and your own Finnhub API key, to Finnhub. The key is stored securely on the phone and is left out of ordinary backups. It is included only if you choose it for an encrypted backup. Stock data is subject to the terms of your Finnhub plan. PersonalConsole does not bundle a shared key or pass on a common data feed, and it does not give investment advice.
- **Maps.** Asks for foreground location when you choose to save where you are. After you confirm, parking history stores the coordinates and time. Opening a saved spot passes its coordinates to Google Maps. You can delete one entry or clear the whole history in the app. Parking history is included in manual local and Google Drive backups, and can be included in Android backup and device transfer when those are on.
- **Sigma Schedule.** Requests public schedule data from Sigma Martial Arts.
- **Library Cards.** Makes Codabar barcodes on the phone from saved card numbers. It connects to a catalog only when you choose a catalog action. The built-in Medford setup uses the Minuteman Library Network. You can save your own HTTPS library links as unverified "Try it" entries. If you have saved credentials, PersonalConsole names the destination site and asks you to confirm before trying them on a custom catalog. Card photos are not bundled or selected.
- **Call.** Stores the contact names, numbers and calling methods you enter, privately on the phone. It does not read, change, sync or export your phone's contacts. A Phone action passes the chosen number to the phone's calling app. Direct calls need the optional Phone permission. Without that permission, the app explains the setup needed and starts no call or dialer. WhatsApp calling is currently unavailable. Call contacts are left out of app and Android backups. You can delete them one at a time, or by clearing app data or uninstalling.
- **Voice controls and Voice Memos.** These ask for microphone access only when used. Speech recognition is handled by the recognition service set up on the phone.
- **Feature Requests.** Can attach photos you select or take, and opens a draft in your email app. Nothing is sent until you review the draft and tap Send.
- **Diagnostics.** Off by default, and turned on only after you agree. Logs record app events, counts, durations and other non-personal state. They leave out credentials, API keys, card numbers, user names, media and recording names, paths, searches, voice transcripts, web addresses and request text. Logs leave the phone only when you choose Share or Send. Send opens an email draft for you to review rather than sending automatically.

## Optional Gemini Nano and Local Prompts

When you use a feature that relies on Nano, such as Ask (Buddy), Floating Buddy, Read via LLM, or an alternate media name lookup, PersonalConsole starts Google ML Kit once per app session. It may also download or prepare Gemini Nano through Android's AICore service. At your request, the on-device model receives one of these, depending on the action you take:

- bounded public Sigma schedule text
- your Google Calendar entries on the phone, or saved church assignments
- the text you type or dictate into Ask
- for media help, the show name you enter, the song's file name with its title and artist tags, or your spoken podcast request with saved show names

The model runs on the phone. Your prompts and its answers are not sent to a cloud AI service. If the app uses a suggested name for a podcast directory or lyrics search, that name is sent as described above. The Dictate button uses on-device speech recognition when available and does not quietly switch to cloud speech. Calendar results are checked and shown for a short time; they never overwrite saved or manual schedules. Buddy conversations are kept only in the encrypted Buddy history described above, which you control. The model has no tools to control the app and cannot get past website logins.

Google says that ML Kit collects the following, for diagnostics and usage analytics:

- device and app information
- device and per-installation identifiers
- performance metrics and API settings
- input and output sizes (not their content)
- feature versions, event types and error codes

This is separate from PersonalConsole's optional diagnostic logs. ML Kit starts only when you use a Nano feature, and you can use the rest of the app without it. Google says it encrypts this data in transit and does not pass it to third parties. See [Google's ML Kit data disclosure](https://developers.google.com/ml-kit/android-data-disclosure) and [ML Kit terms and privacy](https://developers.google.com/ml-kit/terms).

## Permissions And Retention

PersonalConsole explains why it needs access right before Android's permission dialog or picker appears, and offers a **Not now** choice.

- **Audio library:** used only to find and play audio on the phone.
- **Microphone:** voice commands do not save audio in PersonalConsole. Voice Memos record to private app storage.
- **Camera:** photos are taken by the phone's camera app, which returns only the photo taken.
- **Photo and folder pickers:** give PersonalConsole access only to the items or folders you pick.
- **Location:** used only in the foreground and only when you ask, for Maps, Nearby, Buddy weather and city questions. PersonalConsole never tracks your location in the background.

You can turn permissions off in Android Settings. You can delete app data, downloads, credentials, logs, Buddy history and backups with their controls in the app, or by clearing app data or uninstalling. Google Drive backup is manual only and runs only after you tap **Back up now**.

## Contact

For privacy or support questions, contact Vishal Goel at goelhss@yahoo.com.

Copyright (c) 2026 Vishal Goel. All rights reserved.
