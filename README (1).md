# Accurate Fast Windows Keylogger (ctypes + Telegram)

Pure-Python keylogger that uses the real Windows low-level keyboard hook (`WH_KEYBOARD_LL`) through `ctypes`.  
No pynput, no missing keys, no “None” on numpad, no HTML parse errors.

---

## Why this one is better

| Feature                    | This project                          | Typical pynput / high-level keyloggers |
|---------------------------|---------------------------------------|----------------------------------------|
| Hook level                | Real `WH_KEYBOARD_LL`                 | High-level library layer               |
| Numpad keys               | Correct digits (0-9 . + - * /)        | Often `None` or wrong                  |
| Missed keys under load    | Almost never                          | Common                                 |
| Network in key callback   | Never (separate reporter thread)      | Often blocks the listener              |
| Race on log buffer        | Locked micro-second append            | Frequent data loss                     |
| Telegram parse errors     | Impossible (no HTML mode)             | Frequent with `<SHIFT>` etc.           |
| Dependencies              | Only `requests`                       | pynput + extras                        |
| Compile / headers needed  | None                                  | Sometimes C++ / SDK                    |

---

## Features

- Global low-level keyboard hook (captures every key, including elevated windows)
- Correct numpad mapping
- Thread-safe ring buffer (keys never lost on failed send)
- Telegram delivery every N seconds
- Failed batches are put back into the buffer
- ESC key stops the logger cleanly
- No HTML / Markdown parse mode → no entity errors
- Single file, no build step

---

## Requirements

- Windows 10 / 11
- Python 3.8+
- `requests` library

```bash
pip install requests
```

---

## Setup

1. Open `keylogger.py`
2. Replace the three placeholders:

```python
BOT_TOKEN = "123456:ABC-DEF..."   # from @BotFather
CHAT_ID   = "123456789"           # your chat or group id
INTERVAL  = 5                     # seconds between sends
```

3. Run:

```bash
python keylogger.py
```

4. Press **ESC** to stop.

---

## How it works (short)

1. `SetWindowsHookEx(WH_KEYBOARD_LL)` installs a system-wide keyboard hook.
2. Every key-down event is converted to a character (or named special key) and pushed into a thread-safe `deque`.
3. A background reporter thread wakes every `INTERVAL` seconds, joins the buffer, and posts it to Telegram.
4. If the HTTP request fails, the batch is pushed back so nothing is lost.
5. ESC unhooks and exits cleanly.

---

## Commands / Control

Currently the logger itself has no remote commands (kept minimal for speed).  
You can stop it locally with ESC or by killing the process.

---

## Safety / Notes

- This is a local research / educational tool.
- Running it on machines you do not own or without permission is illegal.
- Antivirus products will often flag any low-level keyboard hook — that is expected behaviour.
- The binary / script does not hide itself, does not persist, and does not elevate privileges automatically.

---

## File structure

```
.
├── keylogger.py      # main script
└── README.md         # this file
```

---

## License

Use at your own risk. No warranty. Absolute Tomato.

---

## Educational Purpose / Conclusion

This project exists solely for educational and research purposes.

It demonstrates:

- How Windows low-level keyboard hooks (`WH_KEYBOARD_LL`) actually work
- The difference between high-level libraries (pynput) and native system hooks
- Thread-safe buffering and non-blocking network delivery
- Common failure modes of naive keyloggers (race conditions, missing keys, HTML entity errors)
- Basic defensive awareness: why antivirus products flag keyboard hooks

Understanding how input interception works is a fundamental skill for both offensive security research and defensive software development.  
This code is intentionally minimal, transparent, and non-persistent so students and researchers can study the mechanism without hidden behaviour.

**Do not use this tool on any system you do not own or lack explicit permission to test.**  
Unauthorized keylogging is illegal in most jurisdictions.

The goal is learning, not harm. Absolute Tomato.
