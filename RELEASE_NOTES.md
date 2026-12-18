# Metta release notes

What changed in each build of Metta, newest first. Builds are named after the
Zen release they are based on. Downloads are on the
[releases page](https://github.com/seudio/metta/releases) and at
[seud.io/metta](https://seud.io/metta/).

Every release, and every new feature, gets an entry here. The same text goes in
the GitHub release and on [seud.io/metta/releases](https://seud.io/metta/releases/).

## Metta 1.27b

18 December 2026 · based on Zen 1.27b and Firefox 162.0.1

- **Security fix from Firefox 162.0.1.** Mozilla's advisory for this release
  (MFSA 2026-142) fixes one high-rated memory-safety bug in page layout
  (CVE-2026-151049). Mozilla does not report it being used in attacks. If
  Metta has been telling you a security fix is missing, this is the build
  that has it.
- **Tab previews for more sites.** Hovering a pinned Google Calendar, Gmail,
  Notion or Figma tab shows your upcoming events, recent mail, pages or
  files. Each can be turned off from the preview's menu.
- **Split views can go in Essentials**, and a new folder made from an
  Essential split view stays out of Essentials.
- **Pin to Folder** is in the command bar, and Rename Tab can be given a
  keyboard shortcut in Settings > Keyboard Shortcuts.
- Nested split panes can change orientation, and a new split from a tab that
  was split before makes a proper split group.
- Pane toolbars keep their page's tint after going back or forward, and with
  pages that use modern CSS colors.
- The Library shows folder names when the sidebar is collapsed and refreshes
  finished downloads when it opens.
- Pinned tab and folder order is kept when importing spaces, and pinning or
  unpinning a tab animates across an empty or collapsed section.
- Tooltips no longer hold the compact sidebar open, and the Bookmarks sidebar
  stays put when entering Split View.

## Metta 1.26b

10 December 2026 · based on Zen 1.26b and Firefox 162.0

- **Security fixes from Firefox 162.** Mozilla's advisory for this release
  (MFSA 2026-136) lists 114 fixes, 61 of them rated high. None is reported as
  being used in attacks. If Metta has been telling you a security fix is
  missing, this is the build that has it.
- **Split views have their own toolbars.** Each pane now shows its address and
  site information, with a layout menu to move panes, add a split on any side,
  separate a tab, or switch between stacked and side by side. The toolbars
  take the color of their page; you can turn that off in Settings.
- **Lock a space.** Right-click a space and choose Lock Space > Lock This
  Space to hide its tabs until you confirm it's you with Touch ID or your
  password. Locked spaces lock again when your Mac sleeps or after 5 minutes
  of inactivity, and Lock Now locks them at once. One unlock opens every
  locked space in every window.
- **Developer Mode.** Pages served from localhost show a toolbar with the full
  URL and buttons for the Inspector, Web Console and Network Monitor. Turn it
  off for a site from its site information panel.
- **Right-clicking text selects the word or link under the pointer**, like
  other Mac apps, and Use Selection for Find (Cmd+E) is in the Edit menu.
- Bookmark menus are no longer empty on macOS Tahoe.
- The floating search bar is no longer laggy.
- 1Password fills logins in Little Metta again.
- Little Metta no longer opens with the sidebar that is open in the main
  window, its address bar can be dragged to move the window, and tabs moved
  from it into a space are kept by session restore.
- Muted tabs show a slashed speaker icon.
- Live Folders no longer show outdated results, and the loading bar no longer
  reacts to tabs loading in the background.
- Address bar results no longer cover the address bar in full screen when the
  menu bar is shown.
- Everything else new in Zen 1.26b.

## Metta 1.25.1b

8 December 2026 · based on Zen 1.25.1b and Firefox 161.0.1

- **Security fix from Firefox 161.0.1.** Mozilla's advisory for this release
  (MFSA 2026-139) has one fix, CVE-2026-147141, an information leak rated
  high. It is not reported as being used in attacks. If Metta has been telling
  you a security fix is missing, this is the build that has it.
- **System menus and dialogs follow your Mac's language.** The parts of Metta
  that macOS draws now appear in your system language.
- **Cmd+T opens the floating address bar again** when an extension provides
  the new-tab page. Zen took back the change from 1.25b because it replaced
  the address bar with a new page.
- Little Metta's hidden helper window no longer shows up on every desktop
  space, which broke space switching with Stage Manager and tools like yabai.
- Clicking an email link in a PDF no longer opens Little Metta windows
  endlessly.
- Some sites' insecure requests were not being upgraded to HTTPS; they are
  again.
- Spaces you are not in are no longer visible to VoiceOver and other
  assistive technology.
- Everything else new in Zen 1.25.1b.

## Metta 1.25b

26 November 2026 · based on Zen 1.25b and Firefox 161.0

- **Security fixes from Firefox 161.** Mozilla's advisory for this release
  lists 110 fixes, more than half of them rated high. None is reported as being
  used in attacks. If Metta has been telling you a security fix is missing,
  this is the build that has it.
- **Links from other apps stay out of the way.** A link that opens in a Little
  Metta window no longer pulls your other Metta windows in front of the app
  you clicked it in. Little windows are also larger.
- **Import windows from Dia.** Zen's importer can now bring over open windows
  from the Dia browser.
- **Cmd+T opens an extension's new-tab page**, if you have an extension that
  provides one.
- **Cmd+1 to Cmd+9 skip Glance tabs**, so the shortcuts land on the tabs you
  see in the sidebar.
- **Session backups recover better** after a crash or a full disk.
- A space you have just created is no longer lost when you switch away from it
  with the sidebar on the right.
- The zoom notice shows only when you change zoom from the keyboard.
- Less work on tab, media and hover events, so the sidebar and space switching
  are lighter.
- Everything else new in Zen 1.25b.

## Metta 1.24.3b

20 November 2026 · based on Zen 1.24.3b and Firefox 160.0.1

- **Security fixes from Firefox 160.0.1.** The one that matters on a Mac is
  CVE-2026-130021, a memory error in audio and video playback rated high. It
  is not known to be used in attacks.
- **The security prompt tells you more.** When Metta is missing a security fix,
  the prompt now says whether a newer Metta with the fix is out, has only some
  of the fixes, or is still pending, and it offers a Get the Update button when
  there is one. If a fixed build comes out after you have dismissed the prompt,
  Metta tells you once.
- **The prompt says how risky browsing is.** It distinguishes fixes that nobody
  is known to be attacking, where care with unfamiliar sites is enough, from
  vulnerabilities being used in attacks now, where browsing is dangerous until
  you update.
- **Metta has its own pane in Settings.** Zen 1.24.3b replaces the settings page
  with a settings window. Auto Archive, Meetings and Security fixes moved from
  Tab Management to a new Metta pane in that window.
- **What's new opens Metta's release notes.** The page that opens the first
  time a new build starts, and the release notes links in the sidebar notice
  and the About window, now go to Metta's notes instead of Zen's.
- The green dot that Zen's test builds show under an Essential whose title
  starts with a count, such as "(1) Home / X", is off, as it is in released
  Zen. To turn it on, set `zen.theme.essentials-unread-dot` in `about:config`.
- While browsing is paused for an attacked vulnerability, the pages needed to
  download the newer build still load.
- Everything new in Zen 1.24.3b, including Little Zen windows, the settings
  window and copying the addresses of several selected tabs.

## Metta 1.24.2b

17 November 2026 · based on Zen 1.24.2b and Firefox 160.0

- **Security fix watch.** Metta does not update itself, so it checks Mozilla's
  security advisories a few times a day. A missing fix rated high or critical
  is asked about once. A missing fix for a vulnerability already used in
  attacks pauses web browsing until you approve.
- **Join button for meetings.** Add your calendars' private iCal addresses and a
  card with a Join button appears in the sidebar a few minutes before a video
  meeting.
- Auto Archive no longer double-counts overlapping sleep periods.
- Recurring meetings handle moved occurrences and weekday-only daily rules.
- The selected space is easier to see in the space selector.
- First build signed with a Developer ID certificate and notarized by Apple.

## Metta 1.24.1b

5 November 2026 · based on Zen 1.24.1b and Firefox 159.0.1

- First build. **Auto Archive**: tabs you have not used for a while are
  unloaded, then closed and kept in an archive in the Library. A tab opened
  from the archive returns to the space and container it came from.
