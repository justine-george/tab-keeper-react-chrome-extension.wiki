### v.1.9.0 (Latest)

#### Features

- Export a session as a page you can read, print or save as a PDF, and rename titles or hide rows before you share it
- Copy a session's links from its menu: they paste as links into documents and email, and as plain addresses anywhere else
- Export the windows you have open right now, without saving them first
- Load a backup by merging its sessions into yours, or by replacing yours after a confirmation, and a replace now holds on every device that syncs
- Delete your cloud data from Settings → Sync & Backup
- Open the popup with a keyboard shortcut, shown in Settings
- Fold every window in a session from one control in its header
- The extension asks before it first uploads anything to the cloud, on each device, and Settings shows when this device last synced
- A privacy policy, linked from Settings → About

#### Fixes

- A cloud read that fails, for example while offline, no longer replaces what your other devices saved with this device's sessions
- With Auto Sync off, restoring a backup no longer uploads it
- The sync icon now says it is syncing for the whole sync, not only while it uploads
- Icons and fonts now work offline, instead of showing their names as text
- A saved tab keeps the page's name without a site's unread count, such as "(3)"
- A tab can now be picked up by its icon to drag it
- While dragging, the preview shows exactly where a tab lands beside a tab group, and shows a group closing up when its last tab leaves
- The outline that marks where a dragged row will land is now visible in every theme
- The scrollbar is now visible in every theme
- The colored bar beside a tab group is easier to click

#### Improvements

- Settings is reorganized into Display, Language, Sync & Backup, Sessions and About, and each theme shows as a miniature of the popup
- The themes are renamed Paper, Parchment, Petal, Graphite and Ink
- Each language is named in its own language
- A session's Export and Delete now sit in its More actions menu
- The popup uses one type scale and one corner radius, and its buttons show when they are pressed

### v.1.8.0

#### Features

- Drag a tab to a new place in its window, into a Chrome tab group, or out of one
- Drag a whole tab group by its title row to a new place in its window
- Drag a tab or a whole tab group from one saved window into another
- Drag saved windows into a new order inside a session, and sessions into your own order in the list
- Sort the session list by date modified, date saved, name or tab count, with the active order ticked

#### Fixes

- Deleting a tab from a session no longer changes that session's creation date or moves it to the top of the list
- The rating prompt now waits until the extension has done something for you, instead of asking a day after you install it
- The extension now calls itself the same name in every language, and shares to X with the current mark

#### Improvements

- Each session now says whether its date is when it was last edited or when it was first saved

### v.1.7.0

#### Features

- Rename a saved Chrome tab group, and clear its name again, without opening the session
- Change a saved tab group's color from the colored bar beside it
- Click a saved tab group to open its tabs next to the current one, re-formed in Chrome as the group you saved
- Add the current tab to a saved tab group, ungroup it, or delete the group and its tabs

#### Fixes

- Renaming a session now has a visible tick to finish with, like renaming a window already did
- The window rename box now shows its tick without hovering, and runs to the edge of its row
- Settings sections now have even space on both sides instead of sitting off-center

### v.1.6.1

#### Fixes

- Search now finds Chrome tab groups by name, and narrows the session to that group's tabs

### v.1.6.0

#### Features

- Saved sessions now keep your Chrome tab groups, with their names and colors, and restore them the same way
- Tab group support asks for its extra permission only when you have tab groups to save, and works without it otherwise

#### Fixes

- Undoing a session you just created is no longer brought back by the next sync
- Undo no longer reports that changes arrived from another device when nothing did
- A session can no longer be saved or renamed to an empty title and left nameless
- Session dates now follow your own language and region instead of always being English and US-formatted
- Error messages and the empty-session text now appear in your own language, and a mistyped German label is corrected
- Clearing the search box no longer jumps you to a session you were not looking at
- A cloud copy the app cannot read is now explained instead of leaving the sync icon in an error state with no reason given
- The sync icon no longer offers to sync when your device and the cloud already agree
- Dialogs now keep keyboard focus inside them, so Tab can no longer reach the page behind
- The rating prompt can now be dismissed with the keyboard, and its button no longer wraps in most languages
- A session's title can now be renamed with the keyboard
- Buttons that show only an icon now show a pointer cursor
- Settings now marks which theme is active, and its switches say what they control
- Hovering a session no longer makes it look selected
- Hovering the selected settings category no longer makes it look unselected
- The second session in the list no longer flashes when a new session is created
- A session row's buttons and its highlight now appear together instead of one without the other
- A session row now fills evenly when you point at it, with no visible edge where the buttons begin
- The divider between saved sessions no longer disappears behind the action buttons
- The highlight on a session's action buttons no longer sits flush against the row's edge on some rows and not others

#### Improvements

- The app no longer makes failing cloud requests while it is still signing in

### v.1.5.0

#### Features

- Save just the current window as a session, instead of always saving every open window
- Every button, list row and menu item can now be reached with Tab and used with Enter or Space
- Screen readers now announce every control correctly, and in your own language rather than in English
- Disabled controls are no longer focusable, and are announced as disabled instead of as ordinary buttons

#### Fixes

- Renaming a session no longer loses what you have typed when a sync or an undo arrives while you are editing
- An undone rename no longer reappears on the next sync
- Redo now works on macOS, where the Cmd+Shift+Z shortcut previously did nothing at all
- Cmd+Z inside a text field now undoes your typing instead of the app's last action
- Typing in the search box no longer clears the redo history or floods the undo history
- Search results now report how many matches were found, instead of repeating the session's own window and tab counts
- Sessions are now ordered and dated by the instant they were created, so their order no longer depends on the device's clock
- The focus-mode confirmation no longer says your windows are "already saved" when there was nothing to save
- Focus mode no longer saves popup windows that it cannot reopen later
- A session too large to sync is now refused with an explanation, instead of leaving sync stuck for good
- Selecting or searching a session no longer changes when that session was last modified, which could let an older copy win a sync
- The message shown when a sync fails now appears in your own language
- The area around the app now follows your chosen theme instead of staying grey
- Icon spacing inside buttons now renders as intended

#### Improvements

- Selecting or searching a session no longer triggers a cloud sync

### v.1.4.1

#### Fixes

- Search results now show a window's own title when only its tabs match, instead of borrowing the title of one of those tabs
- Collapsing or renaming a window no longer affects the wrong row after a window or tab is added to a session
- Switching themes now applies the new colors immediately instead of fading through the old ones, and the scrollbar changes with them
- The Auto Sync button no longer flashes as you move between settings sections
- A backup too large to sync is now refused when you restore it, with an explanation, instead of being loaded and leaving sync stuck
- Restoring a backup now tells you when it could not be saved to the cloud, instead of always reporting success
- Restoring a backup saved by an older version no longer fails to sync on its first attempt

#### Improvements

- Dependent packages updated to latest versions

### v.1.4.0

#### Features

- A new Switch action on each saved session opens that session and clears your other windows out of the way. Whatever was open is saved as a session first, so nothing is lost — and if those windows were already saved, no duplicate is created

#### Improvements

- Sync no longer stops to ask which device is right. Changes made on different devices are merged automatically, and a session you delete on one device stays deleted on the others
- The session Restore button is now called Open, and both it and Switch say in their tooltip what will happen to the windows you already have

#### Fixes

- Lazy-loaded tabs now open the page they stand for as soon as you click them. Previously every tab after the first in a restored window stayed on a placeholder and had to be opened by hand
- If something goes wrong, the popup now shows an explanation and a reload button instead of appearing empty
- A page whose title contains unusual characters no longer breaks the placeholder shown for a lazy-loaded tab
- Damaged saved data is now spotted before syncing rather than surfacing later as a confusing error
- Restoring sessions repeatedly no longer leaves unused listeners behind

### v.1.3.3

#### Fixes

- Saving a suspended tab now stores the real page instead of the suspending extension's placeholder address. Sessions already saved this way are repaired automatically the next time they are restored
- Restoring a window now opens its first tab at the correct address
- The popup no longer overflows or shows scrollbars at browser zoom levels other than 100%

#### Improvements

- The extension is roughly a quarter smaller, so the popup opens faster
- A sync status message that always appeared in English is now translated
- Dependent packages updated to latest versions

### v.1.3.2

#### Improvements

- Cloud sync is now reliable for large sessions. Tab icons are resolved on demand instead of being stored with each saved session, cutting stored data roughly 4x and keeping sessions within the cloud document size limit
- A failed sync is now reflected in the toolbar sync icon, rather than the extension reporting success

### v.1.3.1

#### Improvements

- Search functionality now supports searching by tab group and window titles
- Bug fixes and stability improvements

### v.1.2.7

#### Improvements

- Timestamp shown in tab group cards now reflects the time of update
- Dependent packages updated to latest versions

### v.1.2.6

#### Improvements

- Newly created chrome tab now opens right next to the current tab
- Bug fixes and stability improvements (Sessions saved using multi-monitor setup now restorable)

### v.1.2.5

#### Improvements

- Improved iconography
- Updated translations
- Bug fixes and stability improvements

### v.1.2.2

#### New Features

- Added "Optimize Memory Usage While Restoring" toggle in Data Management settings to enable memory-optimized restore mode

#### Improvements

- Various bug fixes and stability improvements
- Updated translations

### v.1.2.0

#### New Features

- Mac Shortcut Support: Integrated Mac shortcut keys for enhanced undo/redo functionality

#### Improvements

- Various bug fixes and optimizations

### v.1.1.8

#### New Features

- Translation Support: The application now supports multiple languages including English, German, Chinese, Japanese, French, Portuguese, Russian, Spanish, Italian, and Hindi

#### Improvements

- Various bug fixes and optimizations

### v.1.1.6

#### Improvements

- Various bug fixes and optimizations

### v.1.1.5

#### New Features

- Window Management: The application now recalls window positions and sizes for a seamless restoration experience
- Tab Groups: Easily add the current window to an existing tab group
- Renaming: Capability to rename tab groups and window groups
- Themes: Expanded selection of customizable themes for enhanced user experience

#### Improvements

- Various bug fixes and optimizations

### v.1.1.2

#### Enhancements

- Settings UI: Overhauled settings categories for improved navigation
- User Experience: Multiple tweaks and adjustments for an enriched user experience

#### Improvements

- Addressed multiple bugs for better stability

### v.1.0.9

#### New Features

- Privacy Boost: Tab Keeper now utilizes the browser's inbuilt sync feature for enhanced privacy, thus eliminating the need for a separate user login or email

#### Improvements

- Syncing: Improved handling of sync collisions, ensuring smoother operation across multiple devices