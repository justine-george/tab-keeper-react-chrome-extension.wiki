### v.1.4.1 (Latest)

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