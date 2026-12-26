# Changelog

## 1.1.0

It keeps your tabs, history, bookmarks, passwords and settings from 1.0.0-beta. Version 1.0.0-rc.1 was never published, so this update also brings everything in its list: moving from Chrome with your sign-ins, opening files from your computer, sharing your screen, sleeping tabs, encrypted cookies and more.

New

- A new first start: choose your look, search engine and model, and move over from another browser. The window changes while you choose. Then a short tour lets you try six things yourself. You can skip every step and start again from Settings.
- Press Ctrl+K to find an open tab, a page you visited, a bookmark or something to do, such as "mute tab". Ctrl+L still goes to the address bar.
- The address bar finds open tabs, bookmarks and old visits, and puts the ones you use most first.
- Site shortcuts: type `yt cats` to search YouTube for cats. Eight are ready, and you can add your own in Settings, Search.
- Workspaces: keep School and Personal apart in one window. Each workspace has its own tabs, sign-ins, history, bookmarks, passwords and site permissions, like a profile in Chrome, so you can be signed in to one site with two accounts. Click a coloured letter above your tabs, or use Alt+PageUp and Alt+PageDown.
- Split view: two pages side by side, with a divider you can drag. Press Ctrl+Shift+E, or use the menu of a tab or a link.
- Preview: hold Shift and click a link to look at it over the page. Escape closes it, or you can keep it as a tab.
- Ask is a chat now. It remembers what you asked before, and it can read up to 5 tabs for one answer. Every answer links to the page and the words it came from.
- Select text and choose “Ask the model on this computer” to explain, translate, shorten or rewrite it. In a form, one button puts the new text in its place.
- Save your own questions as buttons.
- Notes: select text and press Ctrl+Shift+H to highlight it, and add your own words. The highlight is there when you come back to the page.
- Keep a page to read without the internet (Ctrl+Shift+S), with its pictures.
- Keep answers from the model in Notes too, and export everything as one text file with the source of each part.
- Your own look: a colour for the whole browser with a strength you choose, and tabs at the side or on top.
- Compact mode (Ctrl+Alt+C) hides the bars. Move the mouse to the left or top edge to see them.
- You can change every keyboard shortcut except Esc, or remove it.
- The new tab page can be arranged: clock, search, your links, recent pages, a note and your own picture.
- Import can put each Chrome profile into its own new workspace, all in one go.

Fixed

- If the interface crashes, it draws itself again and keeps your tabs.

- A page that finished loading took the keyboard away from the address bar, or from another tab you had moved to. Shortcuts then did nothing until you clicked.

## 1.0.0-rc.1

A release candidate for 1.0.0. It keeps your tabs, history, bookmarks, passwords and settings from the beta.

New

- Move from Chrome or Chromium: Settings, Import now also brings saved passwords, the accounts you are signed in to, site data and open tabs. You can leave these out.
- Open files from your computer: pages, PDFs, pictures and text. Use Ctrl+O, the address bar or your file manager.
- Inset can offer to save a password after you sign in. This works only when saving passwords is on.
- Share your screen with a site, after you agree.
- See which tab plays sound and mute it. Tabs you have not used for an hour go to sleep and use less memory. You can turn that off.
- Move tabs by dragging, with the keyboard or from the tab's menu.
- Downloads can be paused, resumed and tried again. The list stays after a restart. Inset warns you before it opens a program.
- Save a page to your computer, and see all keyboard shortcuts on one page.
- Choose a folder when you add a bookmark, and export your bookmarks to a file that other browsers can read.
- Clear history, downloads, cookies and cached files separately, and choose how far back for history and downloads.
- F6 moves between the page and the address bar.

Safer

- Cookies are encrypted on the disk.
- Inset keeps a second copy of your data and uses it when a file is damaged. It tells you when something cannot be saved.
- It asks before you quit or close a window while a download is running.
- "Don't allow" is remembered for each site. Camera and microphone are asked for separately.
- A question that appears just as you click is not answered by that click.
- A page can no longer look up site names ahead of time, which could have leaked a detail from the agent's tab.
- The lists of ads and trackers are from 25 December 2026.

The agent

- It is still an experiment and still off until you turn it on. It finished 30 of 36 new tasks (83%). In 2 of them it sent something wrong that the test had approved, so read each card.
- Before it asks you to approve something, Inset compares it with your task. A different date, time, number or file name is shown at the top of the card.
- When a task ends, Inset lists what was really sent. The model's own words come after that.
- It stops waiting after 30 seconds when a site does not answer.

Fixed

- Importing from Chrome missed the bookmarks of people who are signed in to Chrome.
- History keeps 20,000 visits, up from 5,000.
- An error from the last address could cover the next page.
- Long names, Thai text and buttons were cut off in small windows.

Inset is now free software under the MIT License.

## 1.0.0-beta

- The first public beta, for 64-bit Linux. It brings together everything from 0.1.0 to 0.4.0.
- Beta versions can now find updates.
- Licence notices for the software and lists that Inset uses are in the package.
- "Make default" now works on GNOME, and the menu entry keeps its icon.
- The agent stays off until you turn it on. It finished 25 of 30 new tasks (83%), and our bar for turning it on by default is 85%.
- No outside expert has reviewed Inset. Do not use the agent for anything you cannot undo.

## 0.4.0

- Ask about this page: summarize, explain, translate between Thai and English, or ask a question. Each part links to the text it came from.
- Model setup: Inset checks your memory and graphics card, recommends one tested model and can download it.
- The agent asks before it opens links that look like they change something, in English and Thai.
- After you share details, a page cannot send them to another site, or contact a new site without asking.
- After you say no, the agent may try one other way. It never asks for the same thing again.
- Security fixes from a review: false addresses in popups, direct connections after a task, and approvals that covered more than you agreed to.
- Pages with thousands of images no longer freeze in the agent's tab.
- A new icon.

## 0.3.0

- Bookmarks with folders, search and a bar you can hide.
- Import bookmarks and history from Chrome, Chromium, Firefox and Zen. Passwords and cookies are never imported.
- Private windows that leave nothing on disk.
- Ad and tracker blocking, with a switch for each site.
- Saved passwords, off by default and encrypted with your system keyring.
- Sign-in prompts from sites, PDF viewing, "Make default" and your tabs back after a crash.

## 0.2.0

- Inset updates itself. It checks once a day, downloads new versions and installs them when you press "Restart to update". You can turn this off in Settings.
- Only files signed with the Inset key are installed. Altered, unsigned and older versions are refused.
- Inset warns you when it is more than 30 days old and probably missing security fixes.

## 0.1.0

- First version: tabs, groups, pinned sites, history, downloads, find in page and session restore, with an experimental local agent.
