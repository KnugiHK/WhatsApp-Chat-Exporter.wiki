# Adding a New Language for iOS Exported Chats

iOS WhatsApp chat exports wrap timestamps in square brackets (`[...]`), but the format inside those brackets varies by device language and region (date order, 12h vs. 24h clock, localized AM/PM markers, and special Unicode spaces). To handle this cleanly, `exported_handler.py` uses a pluggable list of timestamp parsers.

---

## How Parser Functions Work

When parsing an iOS line, `exported_handler.py` extracts the text between `[` and `] ` (stripping any leading `\u200e` left-to-right mark) and passes it to each function in `IOS_TIMESTAMP_PARSERS` in order.

A valid parser function must follow this contract:

* **Input:** `text` (`str`) — the raw timestamp string inside `[...]`.
* **On match:** return a Python `datetime` object.
* **On mismatch:** return `None` or raise `ValueError` (the handler will silently move on to the next parser).



---

## Step-by-Step: Contributing a New Language

### 1. Inspect Your Exported `.txt` File

Open a sample chat file and check the exact characters used in the timestamp. iOS frequently inserts invisible Unicode characters such as:

* `\u202f` (narrow no-break space) before AM/PM
* `\u00a0` (non-breaking space)
* `\u200e` (left-to-right mark) at the start of a line or system message



You can inspect the first few lines in Python to see exact character codes:

```python
with open("chat.txt", encoding="utf8") as f:
    for _ in range(5):
        print(repr(f.readline()))

```

### 2. Write the Parser Function

In `Whatsapp_Chat_Exporter/exported_handler.py`, add a new parser function. Use the built-in `_normalize_spaces(text)` helper to convert `\u202f` and `\u00a0` into regular spaces.

**Example (Japanese 24-hour & 12-hour formats):**

```python
def _parse_ios_ja_timestamp(text):
    normalized = _normalize_spaces(text)
    if "午前" in normalized:
        normalized = normalized.replace("午前", "AM", 1)
    elif "午後" in normalized:
        normalized = normalized.replace("午後", "PM", 1)

    for fmt in ("%Y/%m/%d %p%I:%M:%S", "%Y/%m/%d %H:%M:%S"):
        try:
            return datetime.strptime(normalized, fmt)
        except ValueError:
            continue
    return None

```

### 3. Register the Parser

Add your new function to `IOS_TIMESTAMP_PARSERS` in `Whatsapp_Chat_Exporter/exported_handler.py`:

```python
IOS_TIMESTAMP_PARSERS = [
    _parse_ios_en_timestamp,
    _parse_ios_zh_timestamp,
    _parse_ios_ja_timestamp,  # <-- add here
]

```

> **Tip on ordering:** Place more specific formats (such as those with localized AM/PM words) before ambiguous numeric-only formats if there is any chance of overlap (e.g., `DD/MM/YYYY` vs. `MM/DD/YYYY`).

### 4. Add Unit Tests

Add a test case in `test_exported_handler.py` verifying that both the timestamp and message content parse correctly:

```python
from datetime import datetime
from Whatsapp_Chat_Exporter import exported_handler
from Whatsapp_Chat_Exporter.data_model import ChatCollection


def test_ios_japanese_messages(tmp_path):
    chat_file = tmp_path / "chat.txt"
    chat_file.write_text(
        "[2026/05/30 午後9:51:49] Peter: こんにちは\n",
        encoding="utf8",
    )

    data = exported_handler.messages(
        str(chat_file), ChatCollection(), assume_first_as_me=True
    )

    messages = list(data.get_chat("ExportedChat").values())
    assert len(messages) == 1
    assert messages[0].time == "21:51"
    assert messages[0].timestamp == datetime(2026, 5, 30, 21, 51, 49).timestamp()
    assert messages[0].data.strip() == "こんにちは"

```

Run the test suite with:

```bash
pytest test_exported_handler.py

```

---

## Using a Custom Parser Without Modifying the Package

If you need a one-off parser for a local script, you can plug it in at runtime instead of editing `exported_handler.py`:

```python
from datetime import datetime
from Whatsapp_Chat_Exporter import exported_handler
from Whatsapp_Chat_Exporter.data_model import ChatCollection

def parse_custom_ios(text):
    return datetime.strptime(text, "%Y.%m.%d %H:%M:%S")

# Option A: Pass only for a single call
data = exported_handler.messages(
    "chat.txt",
    ChatCollection(),
    ios_timestamp_parsers=[*exported_handler.IOS_TIMESTAMP_PARSERS, parse_custom_ios],
)

# Option B: Register globally for the current process
exported_handler.IOS_TIMESTAMP_PARSERS.append(parse_custom_ios)

```

---

## Common Pitfalls

* **Narrow no-break spaces:** iOS 16+ often places `\u202f` before `AM`/`PM`. Always run `_normalize_spaces(text)` before calling `datetime.strptime`.


* **Locale-dependent `%p`:** Python's `datetime.strptime` `%p` directive only recognizes English `AM`/`PM` under the default C/POSIX locale. Replace localized markers (like `上午`/`下午` or `午前`/`午後`) with `"AM"`/`"PM"` before parsing.


* **12-hour vs. 24-hour clocks:** Devices in the same language can still use either 12-hour (`%I`) or 24-hour (`%H`) time depending on user settings—support both when possible.