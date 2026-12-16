---
title: Install guide
permalink: /install
---

# Install guide: AI for Business Chat Assistant

Let **Claude** or **ChatGPT** help you with WhatsApp: who is waiting for your reply, what a group talked about, and drafts of your replies.

- **Never sends a message by itself.** There is no send feature. You always press send yourself.
- **Your data stays on your computer.** No server in between, no account to create. (What your AI reads goes to Claude or ChatGPT to answer you, the same as pasting a chat into it.)
- Works on Mac and Windows. Takes about 15 minutes.

> **Read first:** this is an unofficial tool, not affiliated with or approved by WhatsApp or Meta. It reads WhatsApp Web's own page. WhatsApp may limit accounts that use automation (reading only lowers the risk; it does not remove it). **Try it with a spare or work number first.** When WhatsApp updates its website, reading may stop until we release an update.

---

## What you need

1. **Google Chrome** on your computer.
2. **web.whatsapp.com** open in Chrome and logged in (scan the QR code with your phone).
3. One of these AI apps:
   - **Claude Desktop** (easiest)
   - **ChatGPT desktop** in **Work** mode, or **Codex** (needs Node.js, see step 3B)
   - **Claude Code**
4. The files you need from the [download section](https://github.com/aiforbusiness-hq/WhatsApp-MCP-for-ai-agent/releases/latest). The Chrome extension comes from the Chrome Web Store (step 1), so you only download the plugin for your AI app:

   | I use | Download |
   |---|---|
   | Claude Desktop | `AI-for-Business-Chat-Assistant-Claude-Desktop-v<version>.mcpb` |
   | ChatGPT desktop (Work) on a Mac | `AI-for-Business-Chat-Assistant-ChatGPT-Mac-v<version>.zip` (keep it as a zip) |
   | ChatGPT desktop (Work) on Windows, Claude Code or Codex | nothing (two commands) |
   | Chrome, if you can't use the store | `AI-for-Business-Chat-Assistant-Chrome-Extension-v<version>.zip` |
   | Everything in one zip (offline) | `AI-for-Business-Chat-Assistant-Full-Package-v<version>.zip` |

   Check a file wasn't changed: compare it with `SHA256SUMS.txt` from the same release. Mac Terminal: `shasum -a 256 <file>`. Windows PowerShell: `Get-FileHash <file>`. The result must match exactly.

---

## Step 1: install the Chrome extension (about 2 minutes)

**Easiest: from the Chrome Web Store**

1. Open the [AI for Business Chat Assistant page](https://chromewebstore.google.com/detail/cmpndcpodgfcdlabhcopofojdneafpgg) in Chrome.
2. Press **Add to Chrome**, then **Add extension**.
3. Click the puzzle icon at the top right of Chrome and **pin** the yellow **AI+** icon.

**Only if you can't use the store** (for example a locked work computer): load it from the release zip.

1. Type `chrome://extensions` in Chrome's address bar and press Enter.
2. Turn on **Developer mode** (top right).
3. Click **Load unpacked** (top left) and choose the folder you unzipped from `AI-for-Business-Chat-Assistant-Chrome-Extension-v<version>.zip`.
4. Pin the yellow **AI+** icon (puzzle icon at the top right of Chrome).

> If the **Errors** button shows "connection failed", ignore it: the extension is looking for the AI side, which isn't running yet.

> The extension is in English. To switch it to Chinese: the yellow **AI+** in WhatsApp Web's left bar → **Settings** → **Language** → the Chinese option.

## Step 2: check the extension can read WhatsApp

1. Make sure the web.whatsapp.com tab is open and logged in.
2. Click the extension icon in the toolbar.
3. You should see the **Waiting / AI drafts / All** tabs and your chats. The top right shows red **AI not connected yet**: that's normal until step 3.

## Step 3: connect your AI (pick one)

### 3A. Claude Desktop (easiest)

1. Double-click **`AI-for-Business-Chat-Assistant-Claude-Desktop-v<version>.mcpb`**.
2. Claude Desktop shows an install screen. Press **Install**. If it warns the extension isn't reviewed, continue only if you downloaded the file from the official Releases page and the SHA-256 matches.
3. Done. Nothing else to install.

### 3B. ChatGPT desktop (Work mode)

You need **Node.js 18 or newer** first: download the **LTS** version from nodejs.org and click through the installer.

> **Already have it?** Open ChatGPT's **Plugins** page and remove **AI for Business Chat Assistant** first. Two copies stop each other from working. Use only **one** of the ways below.

**Way 1: upload the zip (Mac, easiest, no Terminal).** Download `AI-for-Business-Chat-Assistant-ChatGPT-Mac-v<version>.zip` (v0.17.1 or newer) from the [download section](https://github.com/aiforbusiness-hq/WhatsApp-MCP-for-ai-agent/releases/latest). **Don't unzip it.** In ChatGPT, open **Plugins**, press **Add**, and upload the zip. Safari unzips downloads by itself: if you get a folder and not a zip, download it with Chrome.

**Way 2: two commands (Mac or Windows).** Download and unzip `AI-for-Business-Chat-Assistant-Full-Package-v<version>.zip` from the [download section](https://github.com/aiforbusiness-hq/WhatsApp-MCP-for-ai-agent/releases/latest) somewhere you won't move it (Mac `~/Documents/AI-for-Business-Chat-Assistant`, Windows `C:\Users\<your name>\Documents\AI-for-Business-Chat-Assistant`; not under `C:\`, `C:\Users\Public`, `/Users/Shared` or a USB drive). On a Mac, open **Terminal** and run these one at a time, with your folder in place of `~/Documents/AI-for-Business-Chat-Assistant`. On Windows, run them in PowerShell with plain `codex` from ChatGPT's install folder. If your Mac asks to install "command line developer tools", press **Install**, wait until it finishes, then run the command again.

```bash
"/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex" plugin marketplace add ~/Documents/AI-for-Business-Chat-Assistant
```

```bash
"/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex" plugin add aiforbusiness-chat-assistant@aiforbusiness
```

**After any of these:**

1. **Fully quit ChatGPT (Mac: Cmd+Q) and open it again.**
2. Start a **new Work chat**, type `@` and pick **AI for Business Chat Assistant**. You should see it only once under Plugins.
3. Ask **"What's my WhatsApp status?"**. It gives you the pairing code for step 4.

**To update later:** uploaded the zip? Remove the plugin on the Plugins page and upload the new zip. Used the commands? Unzip the new Full Package over the same folder, run `"/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex" plugin marketplace upgrade aiforbusiness`, then the second command again, and restart ChatGPT.

Using Codex on the command line? Run the same two commands with plain `codex`.

You can turn the plugin off or remove it on ChatGPT's **Plugins** page.

> This plugin only works in the ChatGPT **desktop app**, in **Work** mode (or Codex). ChatGPT's Chat mode, the website and the phone app can't reach a program on your computer.

### 3C. Claude Code

Install Node.js first (as in 3B), unzip the Full Package as in 3B Way 2, then type in Claude Code (with your folder):

```
/plugin marketplace add ~/Documents/AI-for-Business-Chat-Assistant
/plugin install aiforbusiness-chat-assistant@aiforbusiness
```

Restart Claude Code. `/plugin` shows it and lets you turn it off or remove it.

## Step 4: pair (once, about 1 minute)

1. Start a new chat in your AI and ask: **"What's my WhatsApp status?"**
2. The AI replies with a **6-digit pairing code** (for example `123 456`; the space is optional). The code is only used on your computer and never sent over the internet. It is **valid for 3 minutes**; if it runs out, ask again for a new one.
3. Click the extension icon in Chrome → type the code into the yellow **Needs pairing** box → press **Pair**.
4. The top right turns green: **AI connected**. Done.

From now on your AI connects by itself. No need to pair again.

---

## How to use it

Just ask your AI. You don't need to say "WhatsApp". For example:

- "Who is waiting for my reply?" (the AI also drafts replies for the clear ones)
- "Summarise what the XX group talked about this week in 3 points"
- "Reply to XX, say tomorrow is fine"

The AI reads the chats and saves replies as drafts without asking first. Drafts are **never sent**. If a reply needs a fact it doesn't know (a price, a date), it asks you first.

**After a draft is saved:**

1. Click the **Open in WhatsApp** link under the draft in your AI's reply. Or use **Draft** on the dashboard's Overview or in the popup's **AI drafts** tab. Opening a chat marks it as read, so the other person sees blue ticks.
2. The chat opens with the draft filled into the message box, and a yellow **AI draft** bar sits on top of the box.
3. Check it, edit it, then **press send yourself**.
4. Don't want it? Click the bar's **View** → **Dismiss**.
5. To delete a draft completely: **Remove** in the popup's **AI drafts** tab or on the dashboard, then click again to confirm.

Drafts stay only on your computer, for 90 days.

### Dashboard

WhatsApp Web's left bar (Chats, Status and so on) gets a **yellow "AI+" icon** below Meta AI. Click it to open the dashboard:

- **Overview:** **new AI drafts** at the top (yellow background, "New" tag, **Draft** goes straight to the chat); then who is waiting for your reply, unread chats, the "your data stays on your computer" diagram, messages per day, and when people usually message you.
- **AI activity:** what Claude or ChatGPT read, and when.
- **AI replies:** start Claude drafting for everyone waiting or turn on Live watch; **drafts to check** (each with **Draft**); and, folded at the bottom, **How the AI drafts did**: each AI draft next to what you actually sent afterwards.
- **Media & files:** photos and files the AI downloaded, with safety checks. Archives (ZIP / RAR) wait here until you confirm twice.
- **Export:** a chat timeline and CSV / JSON of drafts and activity, saved to your Downloads folder.
- **My data:** what is stored, with buttons to clear it.

Press ✕ at the top right or Esc to go back to WhatsApp.

---

## Troubleshooting

| You see | What to do |
|---|---|
| Yellow **AI not connected yet** | Not paired yet: do steps 3 and 4 (you can also type the code at the top of the dashboard) |
| Red **AI is closed** | You paired before; Claude or ChatGPT just isn't open. Open it and it connects by itself |
| Dashboard says the extension was just updated and this page lost connection | Reload the WhatsApp tab (⌘R / Ctrl+R) |
| Someone keeps appearing under "waiting" but needs no reply | Click **Hide** next to them, or open that chat and click **Hide** under the title (**Hide always** keeps them off the list until you unhide them). Hiding changes nothing in WhatsApp. They come back only when they send a new message, and the AI won't list them either |
| Personal chats mixed in with work | Dashboard → **Settings** → **Work focus** → On. Write personal words (e.g. "mum, family") and/or tell your AI "sort my chats": it suggests work or personal, and you confirm. Personal chats leave every list, the card and the AI's lists; nothing changes in WhatsApp |
| Lots of very old chats under "waiting" | Dashboard → **Settings** → **Auto hide** → 7 / 14 / 30 days. Older ones stop counting until the other person writes again |
| Yellow **Needs pairing** | Type the pairing code as in step 4 |
| The AI says WhatsApp Web isn't open | Open web.whatsapp.com in Chrome and log in |
| The AI says only some messages are stored | Normal: WhatsApp Web keeps only recent messages on the computer. Older ones you scrolled on your phone aren't there |
| Some chats "can't be judged" for waiting | Those chats have no messages stored on the computer, so it doesn't guess |
| ChatGPT says the plugin **"isn't installed"** or `get_status` **isn't available**, but the Plugins page shows it | You have an old zip copy, or two copies. Remove every copy on the Plugins page, install once as in step 3B, fully quit ChatGPT, open it again and start a **new** Work chat |
| You see **AI for Business Chat Assistant** twice under Plugins in ChatGPT | Two copies stop each other from working. Remove both on the Plugins page, then install once as in step 3B |
| ChatGPT says **"Expected a single plugin archive"** | You chose the wrong file. Upload only the `ChatGPT-Mac` zip, and don't unzip it. On Windows, install as in step 3B |
| ChatGPT still can't find the WhatsApp tools | Make sure Node.js 18+ is installed (nodejs.org, LTS), then fully quit ChatGPT and open it again |
| You used the old manual `codex mcp add aiforbusiness-chat-assistant` fix | Remove it once: `"/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex" mcp remove aiforbusiness-chat-assistant`, then restart ChatGPT |
| Too many wrong pairing codes | Fully quit the AI app, open it again, and ask "What's my WhatsApp status?" for a new code |
| Windows firewall prompt | The program only uses 127.0.0.1 on your computer; it still works if you choose **Cancel** |
| You moved the unzipped folder | Load the Chrome extension again with **Load unpacked**. Plugins installed with the commands aren't affected (they were copied when installed); reinstall them when you update |

## Upgrading from the old name "WhatsApp Assistant"

Since 0.12.0 it is called **AI for Business Chat Assistant** and works the same. Remove the old AI plugin first, or you'll have two (plugin names `whatsapp-assistant` or `chat-assistant` are old ones):

1. Claude Desktop: Settings → Extensions → remove "AI for Business – WhatsApp Assistant", then double-click the new `AI-for-Business-Chat-Assistant-Claude-Desktop-v<version>.mcpb`.
2. ChatGPT / Codex: `codex plugin remove whatsapp-assistant@aiforbusiness` (or `chat-assistant@aiforbusiness`), then install as in step 3B.
3. Claude Code: `/plugin uninstall whatsapp-assistant@aiforbusiness` (or `chat-assistant@aiforbusiness`), then install as in step 3C.
4. Chrome extension: update it from the Chrome Web Store (or load the new `Chrome-Extension` zip as in step 1). No need to pair again.

## Disclaimer

- **Use at your own risk. We are not liable for any loss.** Provided "as is", without warranty (see the LICENSE file in the download). AI for Business is not responsible for any loss from using it, including lost data, missed or wrong replies, or any action WhatsApp takes on your account.
- **For research and study, not for commercial use.**
- **For business messaging, use the official WhatsApp Business Platform (WABA) or an authorised third-party WhatsApp API provider.**
- **Unofficial:** not affiliated with WhatsApp, Meta, Anthropic or OpenAI.
- Follow WhatsApp's terms and the law where you live, including privacy for other people's messages.

## Uninstall

1. `chrome://extensions` → remove the extension.
2. Claude Desktop: Settings → Extensions → remove. ChatGPT: Plugins page → remove (or `codex plugin remove aiforbusiness-chat-assistant@aiforbusiness`). Claude Code: `/plugin uninstall aiforbusiness-chat-assistant@aiforbusiness`.
3. Delete the pairing key folder: Mac `~/.whatsapp-readonly-mcp`, Windows `C:\Users\<your name>\.whatsapp-readonly-mcp`.
4. Delete the unzipped folder.
