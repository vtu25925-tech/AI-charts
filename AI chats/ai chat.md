---
title: "CIN checker upload"
date: 2026-12-26
createdAt: "2026-12-26 23:39:42"
updatedAt: "2026-12-26 23:41:06"
exportedAt: "2026-12-26 23:41:29"
messageCount: 4
projectName: ""
model: "claude-sonnet-5-6"
sourceId: "436d9457-4b58-3af2-a705-044f8ffca249"
tags:
  - "Claude"
  - "Obsidian"
url: "https://claude.ai/chat/436d9457-4b58-3af2-a705-044f8ffca249"
---

## You

`id:261226-2339` ^261226-233943

Attachment: [Attachment.txt](attachments/CIN-checker-upload/Attachment.txt) `attachments/CIN-checker-upload/Attachment.txt`

---

## Claude

`id:261226-2340` ^261226-234031

You have about 20 minutes, so I'm building the checker now as a single page you can upload straight to GitHub Pages. **Meanwhile, create a public GitHub repo named `cin-checker`.**

The checker is built: download `index.html` and `README.md`. I tested sample numbers and the layout at phone and laptop widths. It isn't online yet, and you have about 15 minutes.

1. **Upload (2 min):** in your `cin-checker` repo, choose Add file → Upload files, add both, and commit.
2. **Go live (2 min):** Settings → Pages → Deploy from a branch → `main`, `/ (root)` → Save. Open the link in a private window, on your phone too.
3. **Chat (3 min):** export this chat as Markdown with a chat-export extension and upload it to a folder named `ai-chats`. Include any other AI chats you used for this task, and copy this chat's share link.
4. **Video (5 min):** camera and screen on. Keep it unscripted.
5. **Send** from the "Send your work" tab by 11:59.

**Points to cover in the video**, in your own words:
- **Demo:** press "Try an example", then show the filters and CSV download.
- **Design choices:** each CIN is split into its parts, errors say which characters are wrong, and long lists show 100 at a time.
- **Limits:** it checks format only. I wrote the state and company type codes from memory and haven't checked them against an official MCA source.

For "how you steered it" and "what the AI got wrong", say only what really happened. So far you gave me the brief and I built it in one pass. If you have two minutes, try your own tricky numbers and ask me to change whatever looks wrong or unclear.

If you're going to miss the deadline, reply to the project email before 11:59 with whatever links you have and say what's still coming.

---

## You

`id:261226-2341` ^261226-234102

explain the prjoects

---

## Claude

`id:261226-2341` ^261226-234106

**What it is:** a web page where someone pastes CINs and LLPINs, one per line, and sees whether each is correctly formed and what it says. It's for CAs, lawyers and business owners.

**How to read a CIN**, using `L17110MH1973PLC019786`:

| Part | Meaning |
|---|---|
| `L` | Listed (`U` means unlisted) |
| `17110` | Industry code |
| `MH` | State: Maharashtra |
| `1973` | Year of incorporation |
| `PLC` | Public limited company |
| `019786` | Registration number |

An **LLPIN** like `AAA-1234` is 3 letters, a hyphen and 4 digits. It doesn't tell you the state or year.

**How the code works** (all in `index.html`):
1. It splits your text into separate numbers.
2. It cleans each one: capital letters, no spaces.
3. It decides whether it looks like an LLPIN or a CIN.
4. For a CIN, it checks each part and writes an error for any that's wrong.
5. It shows one card per number. You can filter them or download a CSV.

HTML is the structure, CSS is the design and JavaScript does the checking. It runs in the browser, so there's no server and your numbers aren't uploaded.

**One limit to mention:** "Valid format" doesn't mean the company exists.

Upload it to GitHub now if you haven't, because the deadline is close.
