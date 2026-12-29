# Cyclops

Your own AI assistant for this PC. Models can run on your own graphics card, free of charge. Web search and online models use the internet. Start it with `Cyclops-4.1.1-portable.exe`.

## Portable version

1. Download `Cyclops-4.1.1-portable.exe` from **Releases** and put it into a folder of your own, such as Documents. It needs a 64-bit Windows 10 or 11, Microsoft Edge WebView2 (most PCs have it) and 2 GB of free space.
2. Start it. Windows may say that it does not know this program, because the file is not signed: **More info**, **Run anyway**.
3. The first start takes a little longer: Cyclops unpacks itself into the folder `Cyclops` beside the file. Keep the two together. To move Cyclops, close it and move both.

- **Models**: it comes without models and keys. For an online model: Settings, **Big models**, with a key of your own. For free models on the PC you need an NVIDIA graphics card and [LM Studio](https://lmstudio.ai): open LM Studio once and let it install its CUDA llama.cpp runtime. Then press **Get a model for this PC** in Cyclops and choose one from the list, about 2 to 12 GB each.
- **Rules**: for people aged 18 and over. See the [terms of use](TERMS.md) and the [privacy policy](PRIVACY.md).
- **Your data**: chats, settings and keys are in `Cyclops\app\data`. They are kept on this PC. Online models, web search, the phone, connectors and rented servers get what they need when they are used: see the [privacy policy](PRIVACY.md). Keys are encrypted for your Windows account, so on another PC you enter them again.
- **New version**: close Cyclops, also the icon near the clock, put the new file beside the folder `Cyclops` and start it. Chats and settings stay.
- **Remove it**: follow "How to delete your data" in the [privacy policy](PRIVACY.md). Deleting only the file and the folder can leave copies of your chats, a Windows start entry and keys on a rented server.
- **Not in it**: pictures, videos, Kokoro voices, speech to text and n8n need programs that are installed separately on the main PC.

## Everyday use

| You want to | Do this |
|---|---|
| Ask something | Type and press Enter. **Stop** ends the answer. |
| Let it work in a folder | **Open a folder** at the top right. Type `@` to send a file along, or the list of files in a folder. |
| Add something while it works | Type it and press Enter: it is sent when the answer is finished. With **Send now**, Cyclops reads it before its next step. |
| Get a document | Ask: "Make a PDF of …", "Make an Excel file with …" or "Write a Word letter to …" |
| Get the files it made | They are under the answer. **Download** puts a copy in your Downloads folder and never replaces a file there. **Download all** makes one zip file. Programs and scripts are not opened, only shown in their folder. |
| Get files from your rented server | Settings, **Big models**, **Files on the server** (or the + next to the message box). Choose files or whole folders and press **Download**. A download that was cut off goes on where it stopped, also after a restart. Or ask in the chat: "Download the results folder from my server". |
| Let it see your screen | Ask: "Look at my screen and …" |
| Use different models in different chats | Click the name of the model under the message box. The choice counts for the open chat, which keeps it. What you choose in a new chat, or in Settings, **Models**, is also what the next new chats start with. |
| Plan first, then let it work | Switch from **Do** to **Plan** under the message box and write what you want. Cyclops only looks, asks what is unclear and writes a plan; nothing is changed. Write what should be different until you like it, then press **Do it**. Each chat has its own switch. |
| Let a big model plan and a cheap one work | Switch to **Plan** and click the name of the model: that choice is only for plans. Switch to **Do** and choose the model that works. In the same list, **Helpers** is the model for parts of a big job that can be done at the same time. A plan names these parts. |
| Choose how much it may do | The button under the message box: **Ask first**, **Edit files**, **Full access**. |
| Undo what it did to files | The back arrow under the answer takes back its file changes, also what its commands changed in the open folder. To take back only one file, open that step and press **Undo** next to it. The clock under one of your messages (**Go back to here**) takes back everything since that message. **Put it back**, right after an undo, cancels the undo. The **Changes** tab lists the last 100 changes in the folder. |
| See what it changed | **Review changes** under the answer shows every changed file, for this reply or the whole chat. **Open in VS Code** (or Cursor) shows the old and the new version side by side. |
| Read, change and run files yourself | The side panel next to the chat. Drag its edge to make it wider or narrower. What you typed there and did not save is asked about when you close Cyclops, and is offered again after a crash. In the **Run** tab, **Stop** ends a command and everything it started. |
| Use a bigger model | Click the model name, then **Connect a big model**. |
| Get better sums and reasoning | Switch on **Think longer** under the message box (**Max thinking** for Hostinger's models and a server you rent). It can be slower and cost more. Some rented models always think, and some never do: the button then says so or is not there. |
| Set how much of a chat a model reads | Settings, **Models**, the two **Chat memory** bars: one for models on this PC, one for big models. Less costs less with paid models. For one chat only: click **Chat memory** below the message box. A new chat starts as in Settings. When two chats use the model on this PC with different sizes, it is loaded again at each switch, which takes some seconds. |
| Ask several models the same question | **+** in the message box, **Compare models**. Choose 2 to 4 models; the price of each is there before you send. They answer without the web, your files and commands. Models on this PC answer one after the other, online ones together, and each online answer is paid. **Keep this one** makes a normal chat of that answer and deletes the others. |
| Change model quickly | The two arrows next to the model's name go to your next big model. Click the name for the full list, with **All**, **Uncensored** and **Big models** at the top. |
| Bring Cyclops to the front | Ctrl+Alt+Space, or Ctrl+Shift+Space when another program already uses that. |
| Ask something quickly from any program | Ctrl+Alt+A, or Ctrl+Alt+Shift+A when another program already uses that. A small box opens. Text you have marked goes along, a picture of the screen only when you press the camera. The answer becomes a normal chat; **Open in Cyclops** shows it there. Esc, or the same keys, close the box. While a long task uses the model on this PC, choose there between waiting and an online model. |
| Make the text larger or smaller | Ctrl and + or -. Ctrl+0 goes back. |
| Go on after an answer that was cut off | Press **Continue** under it. **Try again** starts that answer from the beginning. When a crash, a restart or a lost connection cut an answer off, Cyclops says so at the next start and offers **Continue**. |
| Split a big job | Ask: "Use helper chats for …", or make a plan first. The chat starts up to 8 others, waits for them and puts their answers together. Online up to 4 work at the same time, and each one costs; on this PC they work one after another. Two helpers never change the same file. What a helper does not finish, the chat does itself, and it runs the tests at the end. At the amount in Settings, **The most that one task may cost**, all of them stop, and **Continue** goes on. Click a helper in the step to see it, to answer its question or to take back its file changes. Deleting the chat deletes its helpers. |
| Let chats work together | Ask in one of them: "See what the chat … is doing" or "Tell the chat … that the prices have changed". A chat that is working reads it before its next step; one that is not working does it now, and its answer comes back. |
| Find anything | **Search everything**, or Ctrl+K: chats and single messages, files in the open folder by name and by text, what Cyclops made, settings, models, skills and actions. Choose what to look for with the buttons and lists, or type it: `kind:file`, `in:"Invoice tool"`, `after:2026-12-01`, `before:`, `model:`, `is:working`. Quotes find exact words, and a `-` before a word leaves it out. Ctrl+F searches the open chat. |
| See the chats of one folder together | **By folder** above the list of chats. |
| Get back to something from an older chat | Ask: "What did we decide about … last week?" Cyclops searches your other chats and reads the right one. To switch this off: Settings, **Memory and instructions**. |
| Ask your own documents | **+** in the message box, **Ask my files**: choose folders with PDF, Word, Excel, PowerPoint or text files, in English or Bengali. Answers name the file with its page, sheet and rows, slide or heading. The text stays on this PC; before parts of a folder go to an online model or the rented server, Cyclops asks once for that folder. Scans are read only when you ask for it. What cannot be read is listed. Removing a folder removes its text from the index, but not what stands in your chats. |
| Give it a job at a set time | Settings, **Schedules**. Cyclops must be open at that time, or in the background. |
| Let it read your mail, calendar and Drive | Settings, **Connectors**, **Sign in with Google**. The first time you make a client ID on a page of Google; the window says how. Cyclops can write drafts, but not send them. |
| Give it a task from the phone | Settings, **Phone**. It works through a Telegram bot of your own; the page says how to make one. You see how the work goes, answer its questions, get a plan first with `/plan` before the task and then press **Do it**, get the files it made, and can send pictures, files and voice messages. To take a chat from this PC along, choose **Continue on the phone** in its menu. Everything there goes through the servers of Telegram. |
| Run schedules while the PC is off | Settings, **Schedules**, **While this PC is off**. Needs a small rented Linux server and a model behind an API key. The tasks there can search the web and write a report; Cyclops fetches the answers. |
| Let it work longer in one go | Nothing to do: with a model on this PC or your rented server, Cyclops goes on by itself until the job is done, for 12 hours at most. When the model goes in circles or has used up its steps, Cyclops clears its memory, gives it a record of what is done, and it goes on from there. Before a long job ends, the model compares what you asked for with what is done, and does what is missing. For paid models, choose it in Settings, **General**, **Go on by itself in long tasks**, with the most that one task may cost. **Steps in one reply** sets a fixed end instead. |
| Close the window while it works | Just close it. During a task, or while a schedule is switched on, Cyclops goes on as an icon near the clock and tells you when it needs you. Click the icon to open the window; right-click it and choose **Quit Cyclops** to close it. To switch this off: Settings, **General**, **Closing the window**. |
| Be told when it needs you | While another program is in front, Windows shows a message with the name of the chat when it needs your answer or has finished a longer task, with a short sound. Click the message to open that chat. To switch the sounds off: Settings, **General**, **Sounds**. |
| Let it work for hours | The PC does not fall asleep while Cyclops works, as long as it is plugged in. The screen may turn off. To switch this off: Settings, **General**, **Keep the PC awake while Cyclops works**. |
| Have it ready after a restart of the PC | Settings, **General**, **Start with Windows, as an icon near the clock**. Off until you switch it on. |
| Choose the film at the start | Settings, **General**, **Film at the start**: with one of two sounds, without sound, or off. A click or any key ends it. It does not play when Windows opens Cyclops as an icon. |
| See what the models cost | Settings, **Usage**: today, the last 7 days or this month, for each model. A limit in dollars for a month pauses the paid models. Type the price per hour of your rented server once, and you see about what it costs since Cyclops connected. After 30 minutes without work, Cyclops reminds you that it is still on. |
| Make a Windows program (.exe) from a Python project | Open its folder and type `/make-exe`. Cyclops tests it, builds it, starts it once and puts it into the folder `Releases`. The steps are a skill that you can change: Settings, **Skills**. |
| See and control its chats in Heimdall | Settings, **General**, **Let Heimdall see and control the chats**. Off until you switch it on. |
| Let it work on each new file | Settings, **Schedules**, **New schedule**, **When a new file comes**. Choose the folder, and if you like only some files, such as `*.pdf`. It starts within a minute after the file is complete. **Run now** tries it with the newest file. |

With **Full access**, Cyclops changes and deletes files and folders without asking, and also throws away work in Git when the task needs it. It asks only before a command that can wreck the PC itself: wiping a drive, damaging Windows, its accounts or its virus protection, emptying the Recycle Bin, restarting, or deleting a whole main folder (such as Documents, or a folder that lies directly on a drive). The other modes also ask before commands that delete a folder or throw away work in Git.

## What Undo covers

- **Covered**: files that Cyclops makes, changes, moves or deletes. Also what its commands and small programs, the **Run** tab and the **Run** button on code change in the open folder, with `.env` and files that Git ignores.
- **Not covered**: anything a command does outside the open folder, installed programs, Windows settings, the Git history, what was sent, and what connectors or other apps do. For commands also files over 50 MB, `.git`, folders that are made again anyway (`node_modules`, `venv`, `dist`, `build` and similar), links, OneDrive files that are only online, files that another program keeps locked (an open Excel file, for example), and very long paths.
- **No copy is made** when no folder is open, when it is one of the main folders of this PC, when it has more than 20,000 files or 2 GB, or when the first copy takes more than a minute. Then the changes of a command cannot be undone. Cyclops says so on the permission card and on the step.
- **A program that keeps running**: the files that changed until it ended, or until the answer was finished, are listed under its step. Some of them can be your own work, so they are undone one by one.
- **Your own later work**: when a file was changed after Cyclops wrote it, Undo asks first and keeps a copy of the newer version.
- The versions from before are kept in `data\backups`, 5 GB at most, and the oldest go first. Deleting a chat deletes its versions too. A copy of each folder that commands worked in is kept in `data\snapshots` until 14 days after the last command. These copies are not encrypted.

## Working on code

- **Mistakes**: after each edit Cyclops checks that Python, JSON and JavaScript files can be read (JavaScript only when Node.js is installed). The file is not run. What it finds stands on the step, and Cyclops is told to correct it.
- **Tests**: when Cyclops changed code and knows how this project is tested, it is told once to run the tests before it answers. The usual permission rules apply. **Not tested** under an answer means that the tests did not run after the last change.
- **Large projects**: searches and file lists leave out what Git ignores, and folders that are made again anyway.
- **Git**: the **Git** tab shows what changed in each file since the last commit. **Review my changes** sends whole files, as many as the model has room for, and names the ones it left out. Files that may hold passwords, going by their names (`.env`, for example), are not sent. In folders with special Git settings (worktrees and submodules, for example) Cyclops does not use Git, because such settings can start other programs. The tab then says so.
- **Your rules for a project**: Cyclops reads `CYCLOPS.md`, `CLAUDE.md` or `AGENTS.md` (the first one it finds), and also `.clinerules` and `.cursorrules`.

## Big models

- **With a key**: Settings, **Big models**, pick a service, paste the key. You pay that service per use. For a service that is not in the list, choose **Another service** and enter its address; you can add as many as you like. **Hostinger AI Router** uses your Hostinger Credits.
- **On your Hostinger server**: Settings, **Big models**. Enter the address and password from Hostinger once. The first time, press **First time? Set up this server**. Cyclops looks up the graphics card by itself and offers only what fits it. Choose the model, then **Install and connect**. Later, press **Connect**. Hostinger bills the server until you delete it **in Hostinger**: Disconnect in Cyclops does not stop the bill.

## Where things are

- Chats and settings: `data` (keys are encrypted for your Windows account)
- Copies of the chats and settings: Settings, **General**, **Show the copies**. One a day, the last 7 stay. Pictures and files you attached are not in them. When the original is damaged, Cyclops offers the newest copy at the start.
- What went wrong: Settings, **General**, **Show the log**
- Local models: `01_LLM_Models` beside the program folder
- Pictures, videos and sound: `05_Outputs` beside the program folder
