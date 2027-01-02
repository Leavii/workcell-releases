# Workcell user guide

Workcell is a workstation for AI coding agents that you open in a browser. Your files, your chats and the agents run on the Workcell machine, so they carry on when you close the tab, and you pick them up on any other device.

Setting Workcell up and looking after it is in the [admin guide](admin.md). In Workcell, this guide is under **Help…** in the menu under your name.

## Signing in

An admin sends you a link. Open it and choose how you'll sign in:

- **A passkey**, if it's offered: your fingerprint, face or device PIN.
- **A password and an authenticator app** on your phone. Scan the code with the app, then type the six digits it shows.
- **Your organization's sign-in**, if there is a button for it.

The link works once, for seven days. If it's too late, ask for a new one.

The menu under your name has **Account…**. There you can:

- add a passkey for each device you use, and change your password
- see where you're signed in, and **Sign out everywhere else**
- see your own sign-ins and changes under **Account activity…**

You stay signed in for up to 30 days, or until you haven't used Workcell for a week.

**Lost your phone?** Sign in another way if you have one, and remove the old passkey. If you have no other way in, ask an admin to reset your sign-in. Your files and chats stay.

## Your first chat

1. **Sign in to an agent.** Under **Settings, Agents**, open Claude, Codex or Antigravity and choose **Sign in**. You use your own account with that agent. Open its sign-in page, approve, and paste the code back if it shows one.
2. **Make or get a folder.** In the list of folders, open the menu of **Directories** (right-click, or the ⋯ button) and choose **New folder**, **Clone repository…** or **Upload…**.
3. **Start.** Choose **New chat** in that folder's menu, or start one from Home.

An agent works in the folder its chat is in, so give each project its own.

## Folders and files

Each folder's menu has what you can do with it: **New chat**, **New folder**, **Upload…**, **Download as .zip**, **Open Shell** and more. You can also drop files onto a folder, up to 1 GB each. A folder or a `.zip` that you bring in with **Upload…** can be up to 20 GB.

Choose **Open** in a folder's menu to see its files. Click a file to read or edit it. Text files up to 2 MB can be edited, and **Save** keeps your changes. If the agent changed the file while you were editing, Workcell asks whose version to keep.

What you delete goes to **Trash**, at the end of the folder list, for 30 days. **Put back** restores it.

**Settings, Folders** sets how many chats show under a folder, and whether files do.

## Chats

A chat with an agent has two views, and you can switch between them in the chat's menu:

- **Chat view:** messages, the agent's steps, and buttons to answer it. Best on a phone.
- **Terminal:** the agent's own screen, with everything it can do. With Claude, **Shift+Enter** starts a new line instead of sending.

An agent in a terminal normally asks first whether you trust the folder. Workcell answers yes for you, because you chose to work there. That also lets a repository's own settings run commands without asking, so **look through a repository from someone you don't know before you open an agent in it**.

When an agent wants to change something, it asks: **Allow**, **Always allow**, **Allow the rest of this chat** or **Deny**. Under the message box you choose how much Claude asks (**Ask before edits**, **Accept edits**, **Plan** or **Auto**), the model, and the **Effort**. With **Plan** it looks around and proposes first. With **Auto** a safety check decides instead of you.

Attach files or images with the paperclip, by pasting, or by dropping them in.

**Closing a tab doesn't stop the chat.** It keeps running, and Home shows it. To stop it, end it from Home or the folders. **Settings, Chats** can change that, and which agent and view a new chat starts with.

**Old chats:** Home has your recent ones and **Search every chat**, whichever agent it was with. Open one to read it, **Resume** it, or export it as Markdown. **Chat history** in a folder's menu has that folder's. Chats are kept for good unless you choose a time under **Settings, Chats**.

## Activity and the browser

**Activity**, beside the chat, shows what the agent is doing: files it changed, with the differences, and the browser it uses.

That browser is a real Chrome in your workspace. You can watch, click and type in it. If a site needs you to sign in, do it there, and the agent carries on from where you are. It stays signed in, so don't use it for accounts the agent shouldn't touch.

With many tabs open there, scroll them with the mouse wheel, or pick one from **What’s open**, the list beside them. It also has what the agent opened and you closed.

If Chrome hangs, **Restart Chrome** above the picture helps.

## Agents

**Settings, Agents** has a page for each agent: its sign-in, default model, instructions, skills, commands, plugins, MCP servers, and how much you've used it.

- **An API key** instead of a sign-in: on the same page.
- **Bring your setup from your computer:** under **Import/Export** on the agent's page, **Import…**. It takes its settings, instructions, skills and chat history. You see what's in it before anything changes, and what it replaces goes to the trash. **Export…** takes them back out.

The instructions on an agent's page are read at the start of every chat, in every folder. For one project, put them in that folder instead, in `CLAUDE.md` (Claude) or `AGENTS.md` (Codex).

## Git

**Clone repository…** in a folder's menu gets a repository. For a private one, first give Workcell a way in under **Settings, Git**: **Make a key** and add it at your git host, or **Add a token…** for addresses that start with `https://`. Your name and email for commits are there too.

**Source control** in a repository's menu shows what changed. Click a file for the differences, stage what you want, write a message and **Commit**. **Pull**, **Push**, **Fetch** and branches are in the same place, and so is the history.

If a merge or rebase gets stuck, the page says so and offers **Abort**, which puts everything back as it was. Or ask the agent to sort it out.

## Sync with your cloud

A folder can stay the same here and in Nextcloud or OneDrive, both ways.

1. Add your account under **Settings, Sync**.
2. In the folder's menu, choose **Sync with…**, then the folder in your cloud. If both have the same name, they sync with each other. If not, the cloud's folder comes as a new folder inside yours.
3. If both sides already have files, choose which wins where they differ.

It syncs a little after you change something here, and looks every few minutes for changes in your cloud. The first time can take long for a big folder. **Sync** in the folder's menu shows how it's going, and has **Sync now**, **Pause** and **Stop syncing…**. When you stop, your cloud keeps its files, and you choose whether the copy here stays or goes to the trash.

- **A conflict:** the file changed on both sides. Both versions are kept: open them, then keep one.
- **It stopped to ask:** a lot of files were deleted or changed at once. Check that you meant that before you choose **Sync anyway**.

**Not synced:** `node_modules` and `.venv`, on either side. What's in them is made for one kind of computer: install it again on the other one. Nor is `.htaccess`, which Nextcloud refuses. The other side doesn't keep links, or whether a file can be run as a program.

### Projects with git in them

A folder with git repositories syncs whole, commits and branches too, so you can go on where you stopped on another computer. Sync all of a repository, not a folder inside it.

**Work on one computer at a time, and let it finish:** before you change computers, wait until both say they're done. While a repository is on its way, the other side can have half of it.

If branches changed on both sides anyway, Workcell copies nothing and tells you. Choose **Keep this one** or **Keep the cloud's**. The other goes to the trash here first, commits and all.

**Coming from Windows:** text files there often end their lines in another way. Git doesn't show them as changed here, but a script with such endings doesn't run. Ask the agent to convert it.

**To move a project here without waiting for all of it to download:** pack it as a `.zip`, bring it in with **Upload…**, then choose **Sync with…** in its menu, and the same project in your cloud. Both folders need the same name. What's already the same isn't sent again.

## Systems and the vault

**Settings, Systems** is for the servers, Windows machines and websites the agent should reach for you. The agent signs in through Workcell and **never sees the password, key or code**.

1. **Add a credential…**: the username, with a password, an SSH key or an authenticator's setup key.
2. **Add a system…**: its address, how to connect (SSH, PowerShell, a website, VNC or Remote Desktop) and which credential it uses.
3. Test the connection. The first time, Workcell asks if you trust the machine that answers.
4. Tell the agent, for example: "go to web01 and check why the disk is full".

- **Import…**, under **Credentials**, adds many at once from a CSV file, as password managers and browsers export it. What you have already stays as it is. Delete the file afterwards: it isn't protected.
- The agent can ask for a new system or a change. It waits until you confirm it.
- **A secret** is either **brokered** (only Workcell uses it) or **readable** (the agent may read it). Choose readable only if a program needs the value.
- **Answer sudo with the login password** gives the agent that password. It's off unless you turn it on.
- **Recent use** shows each time something was used.

Your vault is yours: other users can't open it, and Workcell doesn't show it to admins.

What the agent can reach also depends on your workspace's network, which an admin sets. If a machine on your network doesn't answer, ask them.

## Tasks

A task gives an agent the same job again and again, or once at a set time. On Home, write what it should do, choose **Schedule…**, then when. Every run is a new chat.

If the agent needs an answer during a run, the task waits and you get a notification. A task can run without asking, but only if you allow that under **Settings, Chats** and then for that task. Nobody is watching then, so keep it to jobs that can't do harm.

An agent can make tasks too, if you ask it. Those always ask.

## Sharing a chat

You can invite people on your teams into a Claude chat in the chat view. **Settings, Teams** shows who they are; an admin puts people on teams.

1. Choose **Share…** in the chat's menu and pick someone.
2. They get an invite under **Shared with you**, and choose **Join** or **Decline**.
3. You both see the chat and can both write in it.

**What a guest can do:** they work in that folder, as you. Commands can't touch anything outside it. You decide whether they may approve what the agent does. But what they leave there, such as a script, can do harm when you run it later. **Share only with people you trust with that folder.**

Remove someone, or **Stop sharing**, and they're out at once. After a guest has written in a chat, it keeps asking before changes and commands, even once they've left. **Lift limits** gives you your own rules back.

## Notifications

Turn them on for each device under **Settings, General**. You hear when a chat needs you or is finished. **Account…** lists your devices and what each one hears about, and can **Send a test**.

On an iPhone they work only in the app on your Home Screen: see below.

## On a phone

Everything works on a phone. The bar at the bottom switches between **Folders**, **Chat** and **Activity**.

**Install it as an app:** choose **Install app…** in the menu under your name. On an iPhone, open Workcell in Safari, tap Share, then **Add to Home Screen**, and sign in again from the new icon.

- In a list, swipe a recent chat to the side for quick buttons. **Settings, Chats** sets which.
- In a terminal, the row above the keyboard has the keys a phone lacks: Esc, Ctrl, arrows and more.
- The chat view is easier than the terminal on a small screen.

## When something doesn't work

- **It says it's reconnecting:** wait, or reload the page. Nothing is lost: chats run on the Workcell machine.
- **An agent doesn't start or answers with an error:** look under **Settings, Agents** whether it's still signed in.
- **"Your workspace is starting" and it stays that way:** ask an admin to restart or repair it.
- **You can't save or upload:** your workspace may be full. Delete what you don't need and empty the trash, or ask an admin for more room.
- **A deleted file or folder:** look in **Trash**.
