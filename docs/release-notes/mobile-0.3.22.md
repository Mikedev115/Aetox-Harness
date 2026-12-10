# Aetox Mobile Android 0.3.22

This version makes chat on the phone easier to read, and the phone now tells you when the PC finishes a job or needs an answer, even when the app is closed.

## What's new

- **Notifications from Android itself.** Before, the app had no working notifications: the screen runs inside a WebView, which has no web notification API. Now there are three kinds, each with its own switch in Android's settings:
  - **Work in progress.** One quiet notification while a job runs on the PC, showing the chat's name and what it is doing. It keeps the app awake while the job runs, so the phone hears when the job ends. It goes away when the job ends.
  - **Work finished.** Shows the chat's name and "Done" with the first line of the answer, or why the job stopped. Tap it to open that chat.
  - **Waiting for you.** A question or a permission request from the job, with its answers as buttons. A question you can type an answer to has a reply field, so you can answer without opening the app.
  - The app asks for notification permission the first time you open it. You can turn notifications off in Settings › Notifications.
- **Tables you can read.** On a phone, a table with three or more columns becomes one card per row. Short values show as tags next to the title. Long values get a small heading. **Full screen** shows the original table, and **Copy** copies it as markdown. Two-column tables stay as tables, but a column no longer gets squeezed to one letter per line.
- **Smoother streaming.** The answer appears one word at a time, and each new word fades in already in its final colour. A dot marks where the answer is still being written. Half-written markdown (a table row, `**`, a backtick) waits until it is complete, so raw `|` and `**` no longer flash on screen.
- **Your question stays at the top.** After you send, your message moves to the top of the screen and the answer grows below it. The screen no longer scrolls along with every frame. A ↓ button takes you to the latest message.
- **A floating input box.** The input box floats above the chat with a soft shadow, and the chat scrolls underneath it. The box grows to six lines, then scrolls inside. On a new chat, the recent-chats list steps aside while you type, so the keyboard no longer covers the box.
- **Select part of an answer.** A new button under each answer opens its text as plain text you can select from.
- Long chats only draw what is near the screen, so scrolling stays smooth.

## Requirements

Android 10 or later. Installs over 0.3.21 (same signing key `c6330d76…`).

## Test status

- `npm --prefix mobile run test`: 215 tests passed in 32 files. New cases cover holding half-written markdown, three-column tables as cards, word-at-a-time steps and the Android notification bridge.
- `npm --prefix mobile run build:android` passed: gradle unit tests (46), lint (no new warnings) and the signature check.
- Checked in the mobile lab at 375 px: cards, full-screen table, streaming, the floating input box, the question moving to the top after sending, and the input box staying on screen at a 430 px tall screen.
- `apksigner verify` passed. Cert SHA-256 `c6330d76ba48be84e4b7bbbc3928a6ee486fb234ae46012c78c6f8423ee7fb5b` matches 0.3.21.
- APK: 8,791,894 bytes. SHA-256 `374406de01fc9a5a1ddf018c86f61d40e05dc1c45348518334971250be2c6769`.
- **Not yet tested on a real Android phone.** Not yet confirmed: notifications, their buttons, the app staying awake while a job runs, and the keyboard.
