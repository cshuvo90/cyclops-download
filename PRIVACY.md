# Privacy policy

Cyclops 4.1.0 for Windows. Last updated: 29 December 2026.

Published by the GitHub account [cshuvo90](https://github.com/cshuvo90). Questions: [open an issue](https://github.com/cshuvo90/cyclops-download/issues). Issues are public, so leave private details, chats and keys out of them.

## In short

- Cyclops runs on your PC. It has no account, no advertising, no usage tracking and no automatic crash reports.
- The publisher runs no server for Cyclops and does not receive your chats, files or keys.
- Some features use online services. They get what you or the model send to them, and their own privacy policies apply.
- With web search on, Cyclops goes online even when the model runs on your PC.

## What goes online, and when

A fresh Cyclops with nothing connected is not built to send anything by itself. Its window uses Microsoft Edge WebView2, a program of Microsoft that most Windows PCs have. Microsoft decides what WebView2 and Edge send.

| Feature | What is sent, and to whom |
|---|---|
| **Online model** | Your messages, the earlier chat, attached files and pictures, your standing instructions, saved memories, folder paths (these can contain your Windows user name), and what the tools return go to the service you connected, for example OpenRouter, Anthropic, OpenAI, Google or Hostinger, or to an address that you enter. Tool results can be file contents, web pages, the clipboard, other chats, mail, calendar or Drive content, and screen pictures. A chat that you held with a model on your PC can reach an online model later, when that model looks into your other chats. |
| **Web search and reading pages** | On by default, and used by the model without asking. The search words go to Tavily or Brave if you saved a key for them, otherwise to DuckDuckGo, and to Wikipedia and Google News when needed. Websites that are opened see your internet address. You can switch it off for chats with the globe under the message box. Each scheduled task has its own switch. |
| **Browser page and previews** | The websites you or the model open. A preview of an HTML page can load things from the web by itself. |
| **Commands and programs** | Commands and code that the model runs can contact any address, for example to install a package. |
| **Ad maker voices** | The text to be spoken goes to Google when you choose a Google voice, and to Microsoft or Google for the free voices. The voice "on this PC" also uses these online voices when it is not installed or fails. |
| **Phone (Telegram)** | Once you connect a bot, Cyclops asks Telegram for new messages while it is open. Messages, answers, questions for permission, files and screen pictures of the chats on your phone go through Telegram. |
| **Google Mail, Calendar and Drive** | After you sign in with Google, what the model reads or does there goes through Google, and what it reads also goes to the model you use. |
| **Other connectors** | Each connector is a program or website that you add. What it sends is up to its maker. |
| **Rented server** | Chats with a model there, descriptions of pictures and videos that you have made there, and your sign-in to it. Cyclops may sign in when you fill in the set-up form. |
| **Tasks while the PC is off** | Your tasks, and the keys they need (model, web search, Telegram), are stored on the server that you rent, in readable form. |
| **Buttons in Automations** | What you wrote for the button, and the time, go to the web address that you entered. |
| **Models** | Search words and model names go to Hugging Face and GitHub. Models are downloaded from Hugging Face. |

Scheduled tasks run without you and use the model that is selected at that moment, which can be an online one.

## What is stored on your PC

Everything below is in the folder `Cyclops`, unless it says otherwise. **Chats and files are not encrypted**: whoever can open your Windows account can read them.

- Chats, memories, instructions, schedules, settings and token use, in `app\data`.
- Attached files and screen pictures, and the text of folders that you add to **Ask my files**.
- Earlier versions of files that Cyclops changed (5 GB at most), and copies of folders in which commands ran. The copies are removed at a start of Cyclops when no command ran there for 14 days.
- One copy of all chats for each day that Cyclops is open; the newest 7 are kept. If `Cyclops` is not on the same drive as your Windows user folder, these copies are in `%LOCALAPPDATA%\Cyclops\backups`.
- A log of starts and errors. It is built to leave out chat text and keys. The program that runs models on your PC keeps its own log in `_cache\temp`, which may contain parts of chats. Cyclops sends neither.
- Cookies and sign-ins of the browser inside Cyclops, in `_cache\browser_profile`.
- Pictures, videos, sound and reports, in `05_Outputs`.
- Outside the folder: files that Cyclops makes in the folder you opened, or in Documents when none is open; files that it deleted, in the Recycle Bin; files saved to **Downloads**; a folder `.cyclops_backups` in projects where you edit files in Cyclops; and the Windows start entry if you switch it on.

Keys and passwords that you enter in their own fields in Settings are encrypted for your Windows account. This does not cover keys in chats, files, instructions, webhook addresses or the command line of a connector.

## How to delete your data

- **One chat**: its menu, **Delete**. Its messages, attachments and kept file versions go. The daily copies keep it until 7 newer ones exist. Files that Cyclops made, copies of folders, memories and pictures taken with the screenshot button stay.
- **A memory**: Settings, **Memory and instructions**. The daily copies keep it until 7 newer ones exist, and the chat that it came from still has the text.
- **Everything on the PC**: first switch off **Start with Windows**, sign out of Google, disconnect the phone and remove the server for tasks. Then close Cyclops, also the icon near the clock, and delete the .exe, the folder `Cyclops` and `%LOCALAPPDATA%\Cyclops` if it exists. Delete the files outside the folder, listed above, by hand.
- **Online**: what a service received stays there under its rules. Delete it in your account at that service. Delete rented servers at their provider.

The publisher has no copy of your data and so cannot show, change or delete it for you.

## Age

Cyclops is for people aged 18 and over.

## GitHub

The download comes from GitHub. GitHub handles your visit under [its own privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).

## Changes

A new version of this text appears on this page with a new date. Earlier versions stay visible in the history of the file.
