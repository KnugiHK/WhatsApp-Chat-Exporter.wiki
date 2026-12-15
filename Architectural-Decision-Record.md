This page documents specific design decisions and expected behaviors maintained across **WhatsApp Chat Exporter**.

---

## Media Paths & `<base href>` Resolution ([#260](https://github.com/KnugiHK/WhatsApp-Chat-Exporter/issues/260))



To ensure media links (`<img>`, `<video>`, `<audio>`, and file attachments) resolve reliably across Windows, macOS, and Linux—while supporting both portable exports and external media directories—the exporter separates the base directory (`<base href>`) from the relative file path (`src` / `href`).

### Core Rules
* **Relative `src` / `href` paths:** All media `src` and `href` attributes are stored as POSIX paths relative to the media folder (e.g., `Media/IMG.jpg`, `Message/photo.jpg`, or `separated/<chat>/photo.jpg`). They never use backslashes, absolute paths, or duplicate the root media folder name.
* **Default or relative `-m` / `--media` (e.g., `WhatsApp`):** Uses a relative `<base href="WhatsApp/">` in the exported HTML. Keep, copy, or move the media folder inside the output directory (`results/`) so the export remains portable across drives and computers.
* **Absolute `-m` / `--media` (e.g., `D:\WhatsAppMedia` or `/path/to/WhatsAppMedia`):** Uses a `file:///` `<base href>` (`file:///D:/WhatsAppMedia/`) pointing directly to that folder on disk so browsers resolve local media in place without copying files into the output directory.

### Expected Output Matrix

| Platform & CLI Mode | Media Folder Input | `<base href="...">` | `src` / `href` (`message.data`) | Browser Resolves To |
| :--- | :--- | :--- | :--- | :--- |
| **Android (`-a`)**<br>*without `-m` (default)* | `WhatsApp` *(relative)* | `WhatsApp/` | `Media/IMG.jpg`<br>*(or `separated/Alice/IMG.jpg`)* | `<output_dir>/WhatsApp/Media/IMG.jpg` |
| **Android (`-a`)**<br>*with absolute `-m`* | `D:\WhatsAppMedia` *(or `/path/to/WhatsAppMedia`)* | `file:///D:/WhatsAppMedia/`<br>*(or `file:///path/to/WhatsAppMedia/`)* | `Media/IMG.jpg`<br>*(or `separated/Alice/IMG.jpg`)* | `file:///D:/WhatsAppMedia/Media/IMG.jpg` |
| **iOS (`-i`)**<br>*without `-m` (default)* | `AppDomainGroup-group.net.whatsapp.WhatsApp.shared` *(relative)* | `AppDomainGroup-group.net.whatsapp.WhatsApp.shared/` | `Message/photo.jpg`<br>*(or `separated/Alice/photo.jpg`)* | `<output_dir>/AppDomainGroup-group.net.whatsapp.WhatsApp.shared/Message/photo.jpg` |
| **iOS (`-i`)**<br>*with absolute `-m`* | `D:\WhatsAppMedia` *(or `/path/to/WhatsAppMedia`)* | `file:///D:/WhatsAppMedia/`<br>*(or `file:///path/to/WhatsAppMedia/`)* | `Message/photo.jpg`<br>*(or `separated/Alice/photo.jpg`)* | `file:///D:/WhatsAppMedia/Message/photo.jpg` |

