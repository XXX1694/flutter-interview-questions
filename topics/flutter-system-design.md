# Flutter System Design interview questions

The design round: feeds, chat, offline-first sync and conflicts, live updates, media, background uploads, server-driven UI. Senior · 17 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/flutter-system-design/)** · [All Flutter topics](../README.md#all-topics)

### 1. You get 45 minutes in a mobile system design round: what do you spend them on, and what is the interviewer actually scoring?

Agree on scope and numbers first, draw the client's layers and the API they need, then spend most of the time on the one or two problems that make this product hard. Interviewers score how you reason about trade-offs and mobile limits, not how much of the board you fill.

[Full answer →](https://irbisa.com/topic/flutter-system-design/#q-73701)

### 2. Which mobile constraints do you raise in a design round (flaky network, process death, battery, old app versions), and how does each one change the design?

A phone app runs on a network that drops, in a process the OS may kill at any moment, on a battery, and in versions you can no longer update. Each of those becomes a design rule: cache and queue, persist early, batch, and keep the API backward compatible.

[Full answer →](https://irbisa.com/topic/flutter-system-design/#q-73702)

### 3. A Flutter home screen awaits five endpoints with `Future.wait` and shows nothing until all answer. What do you change in the app, and what do you ask the backend for?

Stop waiting on all five together: give each section its own request and its own loading, error and data state, and paint from the local cache first. Then ask the backend for one screen-shaped endpoint, so the important part of the screen costs one round trip.

[Full answer →](https://irbisa.com/topic/flutter-system-design/#q-73703)

### 4. Polling, long polling, server-sent events, WebSockets or push: how do you choose the transport for live updates in a Flutter app?

Pick by direction, frequency and app state: polling for data that changes every few minutes, SSE for a one-way stream, a WebSocket when both sides talk often, push to reach a closed app. Any of them can drop events, so catch up after every reconnect.

[Full answer →](https://irbisa.com/topic/flutter-system-design/polling-long-polling-server-sent-events-websockets-or-push/)

### 5. How would you design an offline-first Flutter app: what the screens read, where a write goes with no network, and what the UI shows until the server confirms?

Every screen renders from a local database it subscribes to, and network responses only ever land in that database. A write updates the row and appends an operation to an outbox in one transaction, the UI marks the row pending, and a sync worker sends the queue when it can.

[Full answer →](https://irbisa.com/topic/flutter-system-design/how-would-you-design-an-offline-first-flutter-app/)

### 6. Two devices edit the same note offline and both sync later. How do you resolve the conflict (last write wins, field merge, CRDT), and what does each choice cost?

Detect the conflict on the server by version, then use the cheapest rule the data allows: last write wins where losing one edit is acceptable, a three-way field merge for records, and a CRDT only for text or lists that people really edit together.

[Full answer →](https://irbisa.com/topic/flutter-system-design/#q-73706)

### 7. A field-sales app must search a 50,000-product catalogue offline. How do you design the first download, the delta updates and the local search index?

Ship the first copy as one prebuilt SQLite file instead of 50,000 JSON rows, keep it current with a feed of changes and tombstones since a server cursor, and search it through an FTS5 index in a bundled SQLite, off the UI isolate.

[Full answer →](https://irbisa.com/topic/flutter-system-design/#q-73707)

### 8. Design the feed of an Instagram-like app in Flutter: API and pagination, local cache, image loading, and a smooth scroll that keeps its position after a restart.

Page by a server cursor into a local table the list watches, build rows lazily with their height reserved from each image's aspect ratio, decode images at display size, and remember which post sat at the top of the screen, so a restart reopens at the same place.

[Full answer →](https://irbisa.com/topic/flutter-system-design/#q-73708)

### 9. Design a TikTok-style vertical video feed in Flutter: preloading the next clips, a pool of players, memory limits, and what happens on a slow network.

A vertical `PageView.builder` over a small pool of players: the current clip plays, the next one or two are initialised and buffered but paused, and everything further away is disposed. A poster image covers each page until its first frame, and HLS renditions absorb a slow network.

[Full answer →](https://irbisa.com/topic/flutter-system-design/#q-73709)

### 10. Design a messenger like Telegram in Flutter: the transport, message states (sending, sent, read), an offline send queue and paging through years of history.

The chat screen watches a local database that one socket service outside the widget tree keeps filling. A sent message is a local row first, under an id the app made up; the ack returns that id and flips the row to sent. Old history is fetched only when local rows run out.

[Full answer →](https://irbisa.com/topic/flutter-system-design/#q-73710)

### 11. Design push notifications for a messenger: what the server sends, muting the push for the chat already open, grouping per chat, and clearing them once read elsewhere.

The server decides who gets a push and shapes the payload per platform; the app draws chat notifications itself where it can, skips the chat that is on screen, keeps one notification per chat, and cancels it when another device reports the chat as read.

[Full answer →](https://irbisa.com/topic/flutter-system-design/#q-73711)

### 12. Design live courier tracking on a map: how location updates reach the customer's app, how the marker moves smoothly, and what the screen shows when updates stop.

The courier's app sends a fix every few seconds to the server, which fans it out over a socket while the customer's tracking screen is open, and through push and a lock-screen live notification when it is not. The client animates the marker between fixes and shows how old the last one is.

[Full answer →](https://irbisa.com/topic/flutter-system-design/#q-73712)

### 13. Design a photo backup feature that uploads thousands of photos in the background, survives the app being killed, and respects battery and mobile data.

Keep the backup queue in your own database, one row per photo, and hand only a small window of uploads to the OS background transfer service, which keeps going while the app is suspended. Uploads are resumable and deduplicated by content hash, and Wi-Fi only unless the user says otherwise.

[Full answer →](https://irbisa.com/topic/flutter-system-design/#q-73713)

### 14. Design daily reminders for a habit tracker: local notifications at the user's local time that survive time-zone changes, reboots and weeks without opening the app.

Let the OS repeat them: `zonedSchedule` from `flutter_local_notifications` with `DateTimeComponents.time` fires daily with no app running. Store the zone each was scheduled in, reschedule all of them when it changes, and rely on the plugin's boot receiver after an Android reboot.

[Full answer →](https://irbisa.com/topic/flutter-system-design/#q-73714)

### 15. A trading screen gets thousands of price updates a second for 500 instruments. How do you design the pipeline from socket to widgets so the UI stays at 60 fps?

Cut the volume at every stage: subscribe only to the instruments on screen, decode in a long-lived background isolate, keep only the latest tick per instrument, and push into per-row notifiers at most ten times a second, so a tick repaints one row and never the list.

[Full answer →](https://irbisa.com/topic/flutter-system-design/#q-73715)

### 16. How would you build analytics and logging into a large Flutter app so events survive offline, respect consent, and the vendor can change without touching feature code?

Feature code talks only to your own typed `Analytics` class, which returns at once and can never crash the caller; it stamps context, checks consent and buffers to disk. An uploader ships the buffer in batches, and each vendor is an adapter you can swap without touching features.

[Full answer →](https://irbisa.com/topic/flutter-system-design/how-would-you-build-analytics-and-logging-into-a-large-flutter-app-so-events/)

### 17. Product wants to rearrange the home screen without a store release. When does server-driven UI pay off in Flutter, how do you build it, and where does it backfire?

It pays off on screens whose layout changes every week while the building blocks stay the same: a storefront home, campaign pages, onboarding. The backend returns JSON naming components the app already ships, with their data and named actions, and a registry turns each node into a widget.

[Full answer →](https://irbisa.com/topic/flutter-system-design/#q-73717)
