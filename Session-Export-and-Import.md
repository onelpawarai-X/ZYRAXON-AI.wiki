<div align="center">

# Session Export and Import

### Your conversations are now yours to carry.

</div>

---

## The problem

Think about **a year of working with an AI.**

Every question you asked. Every decision you made together. Every task you got
done. All of it lives in one place — and until now, that place was the database of
the machine that created it.

Then one day you have to travel, and the laptop cannot come with you.

**But you still need that conversation.**

---

## The solution

This release gives a session a way **out** — and a way **back in**.

### 📤 Export

Open **Settings → Sessions**, and press **Export** on any conversation.

ZYRAXON writes the whole session to a single portable file, named after the
conversation and ending in:

```
.zyraxon-session.json
```

**What the file holds:**

- the session title
- every message
- every part
- the cost
- the token counts

Stored exactly as the database holds them, so an import puts the conversation back
without a lossy round trip.

### 💾 Keep it anywhere

Google Drive, a USB stick, an email to yourself, a cloud folder, another machine.

It is **one JSON file**, and it does not need ZYRAXON to hold it.

### 📥 Import

On the new machine, open **Settings → Sessions**, and either:

- press **Import** and choose the file, or
- **drag the file onto the panel**

ZYRAXON creates a new session and restores its **entire history**.

The assistant remembers what you said — because the messages come back as **real
messages**, not as a summary or a transcript pasted into a prompt.

---

## How to use it

1. Open **Settings**.
2. Go to the **Sessions** panel.
3. Press **Export** next to any conversation — the file downloads.
4. Put the file somewhere safe.
5. On the other machine, press **Import** and choose the file — or drag it onto the panel.
6. The session comes back and opens immediately.

---

## It is built to be safe

- **Validated on the way in.** Anything that is not one of our bundles is refused
  with a plain reason instead of a stack trace.
- **Ids are remapped on import**, so references inside the conversation follow
  their rows and never point at messages that no longer exist.
- **Nothing is silently mangled.** The file is a faithful copy, not a paraphrase.

---

## It works from the CLI too

```bash
zyraxon export <sessionID>   # writes the session as JSON to stdout
zyraxon import <file>        # reads it back
```

The import command also accepts a **share URL**, so a session can be handed over as
a link as well as a file.

---

## Who this is for

**People who work across more than one computer.**

- You are travelling and the laptop stays home.
- You work on a desktop and a laptop, and want the same history on both.
- You are moving to a new machine and do not want to start over.
- You want a backup of the work you did with the AI — a real one, that you hold.

---

<div align="center">

[**← What ZYRAXON Is**](What-ZYRAXON-Is) · [**Home**](Home) · [**Roadmap →**](Roadmap)

</div>
