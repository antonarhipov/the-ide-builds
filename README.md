# The IDE: builds

Installers of The IDE for the private preview. Download them from [Releases](../../releases): the newest release is at
the top.

| File | For |
|---|---|
| `The-IDE-<version>-arm64.dmg` | macOS 13 or later on Apple Silicon |
| `the-ide_<version>_amd64.deb` | Linux x86_64: Debian 12+, Ubuntu 22.10+ and relatives (experimental) |
| `the-ide_<version>_arm64.deb` | Linux ARM: Debian 12+, Ubuntu 22.10+ and relatives (experimental) |

## macOS

1. Open the `.dmg` and drag **The IDE** onto **Applications**.
2. Start The IDE from Applications. The app is not notarized by Apple yet, so the first start is refused with
   *"The IDE" Not Opened: Apple could not verify...*. Let it through once, either way:
   - **Terminal:** run
     ```
     xattr -dr com.apple.quarantine "/Applications/The IDE.app"
     ```
     then start The IDE as usual.
   - **System Settings:** click **Done** in the dialog, open **System Settings > Privacy & Security**, scroll to
     **Security**, click **Open Anyway** next to *"The IDE" was blocked*, and confirm with your password.

   (Right-click > Open no longer gets past this on macOS 15 and later.)
3. After that it starts like any other app. Each new version needs step 2 once again.

**Update:** quit The IDE, then install the new `.dmg` the same way, replacing the old app.

**Uninstall:** move The IDE from Applications to the Bin. Its settings and workspaces stay in
`~/Library/Application Support/The IDE`; delete that folder to remove them too.

## Linux (experimental)

```
sudo apt install ./the-ide_<version>_amd64.deb     # or _arm64.deb on ARM
```

Use `apt install` with the `./` path, not `dpkg -i`: apt installs the libraries the package needs. Then start
**The IDE** from the applications menu, or run `the-ide`.

Experimental means: the packages install and the app starts, but it has not been tried on a real Linux desktop yet.
What to expect:
- A Vulkan driver is needed; `mesa-vulkan-drivers` covers Intel, AMD and most others.
- Keyboard shortcuts use the **Super** key where macOS uses ⌘.
- There is no menu bar.

**Update:** install the new `.deb` the same way. **Uninstall:** `sudo apt remove the-ide`. Settings and workspaces
stay in `~/.local/share/The IDE`.

## Reporting problems

Tell us what you did, what you expected and what happened, with a screenshot where it helps. Say which version you
run: the release name, or **The IDE > About The IDE** on macOS.

For a problem with starting or drawing, run The IDE from a terminal with its log on and attach the output:

```
TIDE_LOG=info "/Applications/The IDE.app/Contents/MacOS/the-ide"     # macOS
TIDE_LOG=info the-ide                                                 # Linux
```
