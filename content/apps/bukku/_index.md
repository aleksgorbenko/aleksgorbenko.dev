+++
title = "Bukku"
draft = false
weight = 1
status = "published"
tagline = "Instant search for your browser tabs, bookmarks and history"
description = "Find any open tab, bookmark or page from your history the moment you start typing. No plugins to install. Everything stays on your Mac."
promotional_text = "EARLY-BIRD PRICE: 43% OFF UNTIL 14 DECEMBER.\nFind any open tab, bookmark or page from your history the moment you start typing."
keywords = ["macOS", "launcher", "browser", "bookmarks", "tabs", "history", "productivity", "swift"]
icon = "images/icon_1024x1024.png"
hero = "images/website-hero_2400x1350.webp"
heroAlt = "The Bukku launcher showing tabs, bookmarks and history results for one search"
requirement = "Requires macOS 15 or later"
anchors = [
  { name = "Features", id = "unified-search" },
  { name = "Shortcuts", id = "shortcuts" },
  { name = "Tips", id = "tips" },
  { name = "FAQ", id = "faq" },
]
tips = [
  "Give each bookmark a short folder path, like `dev go`, and a few keystrokes find it. [Organise your bookmarks](/apps/bukku/organise-bookmarks/) with an AI agent in about 15 minutes.",
  "Bukku respects macOS sandboxing - grant browser access once in Settings › Permissions.",
]

[buy]
checkout = "https://www.creem.io/payment/prod_1qj0M4ytXkkMSUEEzn8I2m"
download = "https://aleksgorbenko.dev/apps/bukku/download/latest"
app_store = "https://apps.apple.com/app/id6821875606"
trial_days = 14
price = 6.99
offer_price = 3.99
offer_ends = 2026-12-01
devices = 3
macos = "15"
brew = { command = "brew install --cask aleksgorbenko/tap/bukku", show = true }

[open]
title = "Instant search for tabs, bookmarks and history"
body = '''
Bukku runs in the background and indexes all tabs, bookmarks and history from your browsers.\
Summon it from anywhere on your Mac.

Jump directly to a tab, close it, open a bookmark or any page you visited in the past, copy any link, all from the keyboard.

Local. No Account. No Cloud. No Telemetry.
'''
label = "Keyboard shortcut: Option B"
keys = [
  { glyph = "⌥", name = "option" },
  { glyph = "B" },
]

[audience]
title = "Made for How You Browse"
items = [
  { symbol = "rectangle.stack", title = "One browser, too many tabs", note = "Type to find any tab" },
  { symbol = "interface.window.on.rectangle", title = "Many windows", note = "No clicking through each one" },
  { symbol = "globe", title = "Multiple browsers", note = "One search across all of them" },
  { symbol = "keyboard", title = "Keyboard", note = "Never reach for the mouse" },
]

[[features]]
title = "Unified Search"
summary = "Type once to search every open tab, bookmark and history entry in all your browsers."
body = """
Results appear instantly as you type, even across thousands of entries.

> [!TIP]
> Messy bookmarks? [Organise them](/apps/bukku/organise-bookmarks/) into short folder paths and search finds them in a few keystrokes.
"""
image = "images/website-unified-search_1440x1080.webp"
alt = "One search showing open tabs, bookmarks and history together"

[[features]]
title = "Scoped Search"
summary = "Start with a letter and a space to search just one place."
body = """
- [[sf:bookmark]] [[b space]] Bookmarks only
- [[sf:rectangle.stack]] [[t space]] Tabs only
- [[sf:clock.arrow.circlepath]] [[h space]] History only
- [[sf:command]] [[/]] Commands

The icon in the search field always shows where you're searching. [[sf:magnifyingglass]] means everywhere. Press [[⌫]] in an empty field to go back to everywhere.
"""
image = "images/website-scoped-search_1440x1080.webp"
alt = "A history-only search, shown by the clock icon in the search field"

[[features]]
title = "Tab Management"
summary = "Switch to or close any open tab, in any browser, without leaving the keyboard."
body = """
- [[↩]] **Activate** - jump straight to the tab and bring its window forward.
- [[⌘ ⌫]] **Close** - close the tab without switching to it first.
"""
image = "images/website-tab-management_1440x1080.webp"
alt = "Bukku listing the same three tabs that are open in the Safari window behind it"

[[features]]
title = "Copy Links"
summary = "Copy the link of any tab, bookmark or history item without opening it."
body = """
Select a result and press [[⌘ C]].

<span class="footnote">Tabs need their browser open. Bookmarks and history copy even when it's closed.</span>
"""
image = "images/website-copy-links_1440x1080.webp"
alt = "Bookmarks with their folders, and the Copy shortcut in the footer"

[[features]]
title = "Browser Support"
summary = "Works with the browsers you already use, all at once."
body = "Firefox: history and bookmarks only. Firefox has no AppleScript support, so no app can switch or close its tabs."
browsers = [
  { id = "safari", name = "Safari" },
  { id = "safari-technology-preview", name = "Safari TP" },
  { id = "chrome", name = "Chrome" },
  { id = "chrome-canary", name = "Chrome Canary" },
  { id = "dia", name = "Dia" },
  { id = "brave", name = "Brave" },
  { id = "edge", name = "Edge" },
  { id = "vivaldi", name = "Vivaldi" },
  { id = "opera", name = "Opera" },
  { id = "firefox", name = "Firefox" },
]

[[features]]
title = "Privacy Focused"
summary = "Bukku only reads the browsers you allow, and nothing ever leaves your Mac."
body = """
- **You choose.** Grant access one browser at a time, and take it back whenever you like in Settings.
- **It stays local.** Bukku reads your browsers' own files on your Mac. No account, no cloud, no telemetry.
- **It works offline.** Search keeps working with no internet connection.
- **Optional:** turn on anonymous crash reports in Bukku Settings to help improve stability.
"""
image = "images/website-privacy_1440x1080.webp"
alt = "Browser access, granted one browser at a time"

[[features]]
title = "Shortcuts Integration"
summary = "Use your tabs, bookmarks and history in your own shortcuts, from Spotlight, or by voice."
body = """
Each action takes an optional query (required for Search Browsers) and an optional limit, and returns each item with its type, browser, title and URL.

- **Get Browser Tabs** - open tabs across every supported browser.
- **Get Browser Bookmarks** - bookmarks across every supported browser.
- **Get Browser History** - history, most recent first.
- **Search Browsers** - tabs, bookmarks and history in one search.
"""
image = "images/website-shortcuts_1440x1080.webp"
alt = "A shortcut in the Shortcuts app that searches browsers for swift and shows the first result"

[[more]]
id = "commands"
eyebrow = "Commands"
title = "Built-in Commands"
summary = "Type [[/]] in the launcher to run a command."
image = "images/website-commands_1440x1080.webp"
alt = "The command list, opened by typing a slash"
commands = [
  { token = "/settings", symbol = "gear", text = "Open Bukku Settings" },
  { token = "/settings-appearance", symbol = "paintpalette", text = "Open Appearance settings: theme and launcher position" },
  { token = "/settings-permissions", symbol = "lock.shield", text = "Open Permissions: grant or remove browser access" },
  { token = "/settings-advanced", symbol = "slider.horizontal.3", text = "Open Advanced settings: set up the command-line tool" },
  { token = "/about", symbol = "info.circle", text = "Show the version and links" },
  { token = "/onboarding", symbol = "hand.wave", text = "Show the welcome tour again" },
  { token = "/licence", symbol = "key", text = "Open Licence settings (direct download version)", direct = true },
  { token = "/check-updates", symbol = "arrow.triangle.2.circlepath", text = "Check for updates (direct download version)", direct = true },
  { token = "/quit", symbol = "power", text = "Quit Bukku" },
  { token = "/review", symbol = "star.bubble", text = "Write a review on the App Store (App Store version)" },
]

[[more]]
id = "cli"
eyebrow = "Command line"
title = "Command Line Interface"
summary = "Script Bukku from Terminal with the same four actions as Shortcuts, as JSON or CSV."
body = """
Copy the command from **Settings › Advanced**, run it once in Terminal, then:

```bash {linenos=false}
# Search tabs, bookmarks and history
bukku search swift

# Tabs, bookmarks or history, optionally filtered
bukku tabs
bukku bookmarks docs
bukku history swift --limit 20
```
"""
image = "images/website-cli_1440x1080.webp"
alt = "Bukku's command output in Terminal"

[stats]
title = "Small, native, private"

[stats.lead]
symbol = "arrow.down.circle"
value = "5"
unit = "MB"
label = "download"

[stats.side]
image = "images/swift_218x196.png"
title = "Built native in Swift"
note = "No Electron"

[[stats.items]]
symbol = "internaldrive"
value = "10"
unit = "MB"
label = "on disk"
note = "Installed size"

[[stats.items]]
symbol = "cpu"
value = "Universal"
label = "app"
note = "Apple silicon and Intel"

[[stats.items]]
symbol = "checkmark.shield"
value = "100"
unit = "%"
label = "local"
note = "No account, no telemetry"

[[shortcuts]]
group = "Anywhere"
keys = [
  { keys = "⌥ B", action = "Open or close Bukku. Change it in Settings." },
]

[[shortcuts]]
group = "In the launcher"
keys = [
  { keys = "↑ ↓", action = "Move through results. [[↑]] on the first result selects your search." },
  { keys = "↩", action = "Open the selected tab, bookmark or page, or run the command" },
  { keys = "⌘ C", action = "Copy the selected link" },
  { keys = "⌘ ⌫", action = "Close the selected tab" },
  { keys = "⌫", action = "In an empty field, go back to searching everywhere" },
  { keys = "⎋", action = "Hide Bukku" },
]

[[shortcuts]]
group = "Scopes"
keys = [
  { keys = "b space", action = "[[sf:bookmark]] Search bookmarks" },
  { keys = "t space", action = "[[sf:rectangle.stack]] Search tabs" },
  { keys = "h space", action = "[[sf:clock.arrow.circlepath]] Search history" },
  { keys = "/", action = "[[sf:command]] Show commands" },
]

[[faq]]
question = "How does Bukku read browser data?"
answer = '''
- **Tabs.** Bukku asks each open browser for its tabs through AppleScript, the automation built into macOS. macOS asks your permission once per browser. Tabs are kept in memory only.
- **Bookmarks.** Bukku reads each browser's bookmarks file and keeps the bookmarks in memory only.
- **History.** Bukku copies each browser's history into its own folder on your Mac and builds a search index from it, so results stay fast across years of browsing.

Bukku only reads. It never changes your browsers' files, and nothing leaves your Mac.
'''

[[faq]]
question = "Do I need to install a browser extension or plugin?"
answer = "No. Bukku reads your browsers directly, so there's nothing to add to them. Grant access once per browser in Settings."

[[faq]]
question = "Does Bukku send my browsing data anywhere?"
answer = "No. Everything is read locally on your Mac. No account, no cloud, no telemetry."

[[faq]]
question = "Why can't I switch or close Firefox tabs?"
answer = "Firefox doesn't implement AppleScript, so no app can automate its tabs. Bukku still searches your Firefox history and bookmarks."

[[faq]]
question = "Does it show a Dock icon?"
answer = "Only while one of its windows, such as Settings, is open. The rest of the time Bukku lives in the menu bar and opens with your shortcut, with no heavy background service."

[[faq]]
question = "Can I automate it?"
answer = "Yes - via Apple Shortcuts (App Intents) and the command-line interface."

[[faq]]
question = "How do I change the keyboard shortcut?"
answer = "You can change it in the main Settings menu. Press [[⌘ ,]] or type `/settings` to open Settings."
+++
