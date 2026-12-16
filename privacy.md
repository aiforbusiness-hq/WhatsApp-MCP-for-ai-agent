---
title: Privacy policy
permalink: /privacy
---

# Privacy Policy – AI for Business Chat Assistant

Effective: 2 December 2026

AI for Business Chat Assistant ("the extension") is a Chrome extension with a small local program ("the plugin") for Claude and ChatGPT. It lets your own AI app read the WhatsApp Web page you already have open in Chrome and save reply drafts.

**Unofficial.** This product is not affiliated with, endorsed or sponsored by WhatsApp LLC or Meta Platforms, Inc. "WhatsApp" is a trademark of its owner and is used here only to say which website the extension works with.

## What the extension reads

- Only the page `https://web.whatsapp.com` in your own Chrome.
- Chat list, messages, and information about photos, videos and files in your chats, when your AI app asks for them through the local plugin, or to show the extension's own dashboard on that page.
- For messages WhatsApp Web has stored on your computer but not loaded yet (often in chats you have not opened), the text is read from WhatsApp Web's own database on your computer and decrypted there, using WhatsApp Web's own code. This does not open the chat or mark anything as read.

## Where your data is kept

Everything stays on your computer:

- In Chrome's storage for the extension: reply drafts, requests you make with the "AI reply" button (chat, your instruction, time), snippets you save, the record of what your AI read, the list of downloaded files, the chats you excluded, settings (including the project name your AI gave a chat, your Work focus words and instructions, and which chats are tagged work or personal), a temporary chat-list cache (in memory only), and the pairing key.
- Notifications about who is waiting for a reply are shown by Chrome on this computer only. You can turn them off in the dashboard under **AI replies**.
- The "Start in Claude" button opens your Claude app with a short instruction (and the project name, if any). It contains no chat content; your AI reads the chats itself through the local plugin, as with any other question.
- Older messages for search (on by default, switch in the dashboard under **Settings**): the extension reads the older messages WhatsApp Web already stored on this computer (last 180 days, up to 300 per chat) into the WhatsApp tab's memory, so your AI can search them. Nothing is written to disk, no chat is opened, and chats set to "Don't use AI here" are skipped.
- In the folder `~/.whatsapp-readonly-mcp` on your computer: the pairing key and small connection files used by the local plugin.
- Files you ask the AI to download are saved in your Downloads folder, under "AI for Business Chat Assistant".

The extension talks to the local plugin only through `127.0.0.1` (your own computer), protected by a pairing code.

## What we receive

Nothing. We (AI for Business) run no server for this product. The extension and plugin contain no analytics, no tracking, no ads and no remote code.

The only internet request the extension makes on its own is this: when your AI app asks to download one photo, video or file, the extension fetches that one file from WhatsApp's own media servers, the same place WhatsApp Web gets it from.

The WhatsApp card in your AI chat shows the profile pictures of the chats on it. It loads them from WhatsApp's own picture server (pps.whatsapp.net), the same place WhatsApp Web gets them from, using the picture links WhatsApp Web already has. The extension downloads nothing for this, and the links go only to the card, not to the AI.

## Your AI app

When you ask Claude or ChatGPT about your chats, that AI app sends what it reads to its provider (Anthropic or OpenAI) to answer you, as it does with anything else you ask. Their own privacy policies apply to that. The "AI reply" button in WhatsApp works the same way: it hands that chat's recent messages (up to 40) and your instruction to the AI app that is watching, and that app sends them to its provider. The same watch also sees who else is waiting for a reply, as it does without the button, and the name and first 80 characters of each snippet you saved, so do not put passwords or bank details in a snippet. Chats where you pressed "Don't use AI here" are never handed to any AI. When you ask your AI to sort chats for Work focus, it gets the names of chats not sorted yet and a short part of each one's last message (only names if you chose "names only"). The WhatsApp card in Claude or ChatGPT shows your chats on your screen; the AI itself gets only counts, plus the chats it is asked to draft for. You choose which AI app to connect and what to ask.

## What we never do

- Sell or share your data with anyone.
- Use your data for advertising, credit checks or lending.
- Let any person read your data.
- Send messages, mark messages as read, or change anything in your WhatsApp account. The product has no code that can do this.

The use of information received from Chrome APIs complies with the Chrome Web Store User Data Policy, including the Limited Use requirements.

## How long data is kept, and how to delete it

- The downloaded-files list keeps at most 40 items and 60 days.
- Other items stay until you clear them. Some lists, like the activity log, also drop their oldest entries on their own.
- To clear it: open the extension's dashboard, go to **Data on this computer**, and press **Clear** for one item or **Clear everything**. You are always asked to confirm.
- Removing the extension from Chrome deletes all of its stored data. To remove the pairing key too, delete the folder `~/.whatsapp-readonly-mcp`.
- Files already saved in your Downloads folder are yours; delete them yourself if you want.

## Changes and contact

If this policy changes, the new version will be published at the same address with a new date.

Questions: open an issue at https://github.com/aiforbusiness-hq/WhatsApp-MCP-for-ai-agent/issues
