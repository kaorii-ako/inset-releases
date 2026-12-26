# Privacy

Inset has no telemetry, no accounts, and no crash reports. Your browsing, tasks, details and model stay on your computer.

## Requests Inset makes by itself

| Request | When | Where it goes |
|---|---|---|
| Site icon | When you open a page that names an icon | The address the page gives, without cookies |
| Local model | Only while a model is running | A server on this computer (`127.0.0.1`), with a random port and key |
| Model download | Only after you press Download | `huggingface.co` and the file servers it sends Inset to, without cookies. They see your IP address |
| Update check | 15 seconds after the AppImage starts, then once a day. Off in Settings, under Updates | The Inset releases repository, at `raw.githubusercontent.com`, for `latest.json` and `latest.json.sig`. Without cookies |
| Update download | When a check finds a newer signed version | That repository's release page at `github.com`, and the file servers it sends Inset to, for the new AppImage |

That is the whole list. GitHub sees your IP address and the browser name when Inset checks, as it would for any visit. Nothing about you or your browsing is added. A clean copy of 0.1.0 left open for 40 seconds on 23 December 2026 made no network requests; the update check was added after that. The spelling dictionary that Chromium normally downloads from Google is turned off.

## Requests you cause

- Opening a page contacts that site and whatever the page itself loads.
- A file you open from your computer stays on your computer. The page can load pictures, styles, fonts and media from its own folder, and anything it names on the web.
- The tour opens a Wikipedia page only if you press "Open a page to try on".
- "Try again" on a download asks the same address for the file again.
- Camera, microphone, notifications and your screen are shared with a site only after you agree. Your location is never shared.
- Text in the address bar that is not an address goes to your search engine when you press Enter. DuckDuckGo is the default. Suggestions while you type come only from your own history and tabs.
- Site names are looked up through your computer's normal name service, when a page is opened or loads something. Looking names up ahead of time is turned off.
- During a task, the agent opens pages in its own tab. Requests other than reading are held until an approval covers them.

## What is kept on this computer

- History, open tabs, settings and saved site permissions are plain files in Inset's own folder, readable only by your user account. Inset keeps the save before the last one beside each file, in case the file is damaged. You can turn off history and reopening tabs in Settings, and clear data there. Clearing or removing something also deletes it from the older copy.
- Each workspace has its own cookies, site data, history, bookmarks, passwords and site permissions, in separate files. A site cannot see your sign-in from another workspace. It can still see the same IP address. The command bar shows the names of open tabs from all your workspaces. Deleting a workspace deletes its data.
- The list of downloads keeps each file's name, address, folder and time, up to 50 entries. You can remove entries or clear the list.
- The details you give the agent are encrypted with your system keyring when there is one. Without a keyring they are stored as plain text in the same folder.
- Bookmarks are a plain file in the same folder. Exporting them writes a file where you choose.
- Saved passwords are off until you turn them on. They are encrypted with your system keyring, and Inset refuses to save them without one. While saving is on, Inset reads the password field when you sign in on a page, so that it can offer to save it. It keeps that in memory for 3 minutes at most and forgets it if you say no. It never does this in private windows, in frames or in the agent's tab. A copied password is cleared from the clipboard after 30 seconds, or when Inset quits, if it is still there. The agent has no access to them.
- Importing reads temporary copies of another browser's files and deletes the copies. Nothing is sent anywhere. From Firefox and Zen it reads only bookmarks and history. From Chrome and Chromium it also reads saved passwords, cookies, site data and open tabs, unless you clear that box. To unlock them it asks your system keyring for Chrome's key when you press Import, and does not keep the key. Imported passwords are encrypted like the ones you save in Inset. Sites see your sign-ins only when you open them. The tab you last used in each Chrome window opens at once. The others wait until you choose them.
- Private windows keep cookies, site data, cache and permissions in memory and add nothing to history. Files you download and bookmarks you add there stay on the computer. The list of downloads does not, and no password is offered.
- "Ask about this page" gives the text of the current tab, and of up to 4 other tabs you choose, to the model on your computer when you ask. What you typed into forms, hidden text and card numbers are left out. If you select text and ask about it, the model gets that text, even if you typed it yourself. Password fields are never offered. The chat is kept in memory until you press New chat or quit. The buttons you make are saved on your computer.
- Notes, highlights and pages you keep are saved on your computer, without encryption, in the folder of their workspace. A website can find out that you highlighted something on its own page, but not what you wrote about it.
- Ad and tracker lists come with each version of Inset. Blocking makes no requests of its own.
