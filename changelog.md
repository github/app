# Changelog

## v1.8.0

### Highlights

- MCP Apps are now enabled by default, letting MCP servers show interactive app interfaces in the app.
- Connector details now show a Learn more link and the provider's MCP endpoint URLs, including regional endpoints.
- Customize resources from GitHub are now available to all users by default.
- Library groups can now be collapsed and expanded, with item counts shown on each group heading.
- Fixed macOS freezes and 100% CPU usage, particularly when browsing Customize.

### Added

- Connector details now show a Learn more link to the provider's documentation and the provider's MCP endpoint URLs, including regional endpoints.
- MCP Apps are now enabled by default, letting MCP servers show interactive app interfaces in the app.

### Changed

- Customize resources from GitHub are now available to all users by default, and ghapp://air/install links work without waiting on rollout.
- Library groups can now be collapsed and expanded, with item counts shown on each group heading
- The Canvas menu in the right panel and the command palette's "Add to panel" now offer "Create a canvas" and "Discover more canvases" in place of the gist/URL and repo import options.

### Fixed

- After rebasing a local worktree session onto a new branch, the Changes view no longer includes unrelated files from the original base.
- Choosing This computer for a remote-only repository now shows "Cloning..." in the environment picker while the clone runs, instead of continuing to display Cloud.
- Deleting the first session in an expanded sidebar group no longer makes the sidebar scroll unexpectedly.
- Dismissing a notification toast with the keyboard now keeps focus visible instead of dropping it to the page.
- Enable Save when editing only a prompt's model, reasoning effort, or context window.
- Fixed dev servers such as Vite returning 403 errors for projects in worktrees with long branch names on Windows.
- Fixed macOS freezes and 100% CPU usage, particularly when browsing Customize.
- Fixed sessions appearing idle while a message was still being sent when a background request for commands or agents timed out or failed.
- Fixed the "Open pull request" prompt card overflowing the conversation when a branch name is long in a narrow window; the branch name now truncates and expands again when widened.
- Fixed the working indicator overlapping a running tool row when a new turn starts right after a reply.
- Images embedded in comments from files in private repositories now load instead of showing as broken.
- Images sent from a canvas now show their previews in the conversation instead of appearing broken, including after reloading.
- Issue and pull request tabs now update their open, closed, or merged status in the background instead of showing stale status until hovered or selected
- Made terminals open faster on Windows
- Opening a terminal from the command palette or with /terminal now moves keyboard focus to the terminal instead of leaving it in the chat input
- Reconnect checkout now works for moved repositories hosted outside GitHub, such as GitLab, Bitbucket, or local-only repositories
- Renaming a file or folder in the Files tab to change only its letter case (for example notes.md to Notes.md) now works on Windows and macOS instead of failing.
- Returning to a Project now restores its conversation to the scroll position where you left it.
- Saved SSH hosts no longer get stuck reconnecting in Settings: when reconnect attempts run out, the error is shown and Connect is available again.
- Selecting text in the Changes tab while editing a diff and pressing Backspace now deletes the selection instead of leaving the session.
- Setup, Archive, and Run scripts no longer hang after finishing when a background process keeps their output open, and Stop now reliably ends them on Windows and Unix
- Skills selected at the start of a prompt now appear as linked references, just like skills selected elsewhere in the prompt.
- The branch "ahead" badge and Push changes count no longer include commits already on the base branch after merging it into your feature branch.
- The Changes toolbar no longer shows a stray divider after the branch menu when there are no other controls to its right.
- Typing in a Project subsession after switching from Changes back to Chat now goes to the subsession's composer instead of the main Project composer.
- Visual Studio now appears in the Open in menu on Windows systems with non-English locales.

## v1.7.0

### Highlights

- Browser Use is now available to everyone on macOS and Windows, letting sessions control your signed-in Chrome or Edge.
- Computer Use is now available on supported Linux desktops (x64 and arm64).
- Sessions that hit a temporary rate limit now show a countdown and automatically resume once the limit resets.
- MCP Apps setting for all users to show interactive apps from connected MCP servers in conversations and the side panel.
- Copy charts and images directly from the artifact viewer, file viewer, image preview, and inline charts.

### Added

- Added a "Pause media during voice dictation" setting under Settings > Voice dictation on macOS and Windows, which pauses playing media while you dictate and resumes it afterward
- Added a copy button beside the file name in the editor header to copy the file's full path.
- Added an opt-in proxy sign-in setting to use the saved proxy and its credentials for the built-in browser, so Browser tabs work behind proxies that require Basic authentication.
- Agents in WSL and SSH sessions can now archive the child sessions they created or coordinate.
- Browser Use is now available to everyone on macOS and Windows, with its switch in Computer Use settings, letting sessions control your signed-in Chrome or Edge.
- Computer Use is now available on supported Linux desktops (x64 and arm64), with its settings shown in the app
- Computer Use on Linux turns on the desktop's accessibility setting and leaves it on, starts apps on XWayland under Wayland, and as root starts Chromium browsers without their sandbox
- Copy charts and images directly from the artifact viewer, file viewer, image preview, and inline charts using a Copy image button or the right-click menu.
- Filter activity feeds by comments, reviews, unresolved threads, and timeline events.
- Images in artifact review and image tabs opened in a panel can now be zoomed and panned with pinch, scroll-wheel, keyboard and on-screen zoom controls.
- MCP Apps setting for all users to show interactive apps from connected MCP servers in conversations and the side panel
- Pull request and issue tabs now have an "Open in browser" option in their context menu
- Quick Open can now search for users and organizations and jump to their page
- Select Continue to reopen an MCP browser sign-in page without starting over.
- Sessions that hit a temporary rate limit now show a countdown and automatically resume once the limit resets, with options to retry immediately or cancel.
- You can now let a plugin extension you always allow also run in Autopilot when permission mode is Assisted, using the new "Allow in Autopilot" option on the launch prompt or in Settings → Sessions → Always-allowed plugin extensions.

### Changed

- Adding an MCP server is easier to scan: name, type, and command or URL appear first, while advanced settings are grouped in a collapsible section that opens automatically when it has values or errors
- Dictation in the composer now shows Cancel and Done buttons with a live waveform. Escape cancels and restores your draft, Enter keeps the transcript without sending, and dictation plays sounds when it starts, finishes, cancels or fails.
- Dictation now has a single Stop button (or Esc) that ends recording and keeps what you said, instead of Cancel and Done. The composer returns to normal immediately and the last words land a moment later.
- Recently used apps now stay at the top of the Open in menu.
- Selecting a user or organization in issue descriptions, timeline avatars, prompt-sender avatars, and Markdown on owner pages now opens their page in the app instead of the browser.
- Tab keyboard shortcuts (previous/next tab and jump by number, now including 9 for the last tab) now only act on the visible right-panel tabs and no longer switch or close chats and Projects; the reopen closed tab shortcut was removed.
- Tab tooltips now appear only when they add something: a cut-off label, a keyboard shortcut, or more detail about a tab that is not open.
- The Changes tab in cloud sessions now shows the last known file changes immediately while fresh results load
- The Dynatrace MCP server recommendation now uses the current Dynatrace remote server instead of the deprecated local npm package.
- The Mermaid diagram fullscreen zoom controls now match the image preview toolbar, and clicking the zoom percentage opens a menu with Fit to window and 50%, 100%, 200% and 400% presets.
- The sidebar configuration menu now uses "Group by", "Sort by", "Last activity" and "Origin" labels, shows selection counts on active filter categories, and puts "Reset filters" in its own group.
- Very large pasted text (over 100,000 characters) in the prompt composer is now attached as a file instead of being inserted inline, so it no longer causes later permission requests in the session to skip automatic review
- When the agent suggests an answer to a text or number question, it now appears as an option marked (Recommended) above the empty answer field instead of as placeholder text. Picking it sends exactly that text, and Skip no longer sends the suggestion.

### Fixed

- A session that goes silent mid-turn now shows the stalled-session banner with its restart option, instead of appearing to hang with no indication.
- After picking a model for a new local session, choosing Standard context now applies to the first prompt instead of being replaced by an enterprise Long context default.
- Agent merge now pauses and shows a notice when a merge turn is blocked waiting for your permission, instead of repeatedly re-prompting. Send a message to resume.
- Archiving many sessions at once no longer overloads your machine or causes archives to time out and fail
- Assigning Copilot to a pull request no longer shows duplicate Copilot entries in the assignee picker or fails to update the assignee list afterward.
- Assisted permissions no longer prompt or deny read-only local repository listing and session status queries.
- Background branch and pull request refresh no longer repeatedly prompts for a touch when using a security-key (FIDO) SSH key.
- Changing the Base URL of a custom model provider to a different host, port, or protocol now requires entering a new API key, so a saved key is never sent to a new server.
- Choosing the 200K context window on a new local draft without picking a model now starts the session with 200K instead of the managed larger window.
- Comments edited by the bot that wrote them no longer show a misleading "edited by" label, and Copilot's own comments no longer trigger false new-comment activity on pull requests
- Computer Use in the Linux Flatpak now reads the contents of other apps.
- Customize no longer fails to load extensions after toggling a plugin, and no longer lists a non-toggleable plugin under Installed.
- Deleting a session whose worktree setup was interrupted now removes the session instead of failing.
- Dialogs and the command palette no longer look blurry on Linux displays at 1x scaling
- Every line of a long file path that wraps in chat now responds to hover and click, so the whole path opens the file.
- Fixed a contradictory "requires sign-in" warning that briefly appeared alongside "Signed in" when a session started or resumed with an MCP server whose access token had expired but could be refreshed.
- Fixed a crash that could occur while the command palette was open.
- Fixed a crash when pasting a large block of text into the prompt box after editing a nested list item.
- Fixed a scrollbar covering the "Don't allow, and tell Copilot what to do instead" feedback box in permission prompts when the macOS app is zoomed in.
- Fixed Agent Merge not queuing ready pull requests when checks were wrongly reported as unavailable after workflow reruns.
- Fixed an error that could occur when a long-running shell command produced a very large amount of output; the live output preview now keeps only the most recent output.
- Fixed child sessions you haven't opened sometimes showing as idle in the sidebar while they were still working.
- Fixed deleting a GitHub Sandbox session whose creation was never confirmed, which previously failed with an "incomplete create" error on every attempt
- Fixed disabling the sandbox for a session when organization policy permits it and Sandbox new sessions is off.
- Fixed MCP server sign-in sometimes showing a false timeout or interrupting a newer sign-in attempt for the same server.
- Fixed new sessions failing to start on WSL2 after the app reconnected, by no longer resuming every stored session when connecting to a remote host.
- Fixed sessions under managed policy stalling on a permission prompt that required a one-time answer. Those prompts now offer only "Allow once", and a rejected answer shows the prompt again.
- Fixed worktree sessions in very large repositories on Windows failing with a checkout timeout after 5 minutes; they now get the same longer time limit as other worktree creation.
- GitHub issue and pull request links in a plan now open in the side panel instead of the browser
- Identical notifications no longer pile up; repeated alerts now share a single notification card.
- Images in GitHub Enterprise Server issue comments now load and download in the issue panel instead of appearing broken or failing with a 403 error.
- Images in the image preview now show at their true size at 100% zoom on high-density displays instead of appearing half-size.
- In the sessions panel, the Working heading now scrolls with the list instead of staying pinned above the Open and Done sessions.
- Issue details now keep updating live after a refresh, so an issue closed on GitHub no longer shows a stale status in the detail panel and right-panel tab.
- Issue timelines now show label additions and removals and assignment changes.
- Linked Markdown images now render as clickable images in the Live editor instead of showing stray brackets and the link destination.
- Long clone failure messages no longer push the Dismiss button out of view; the details now scroll within the dialog.
- New local Side chats inherit the model and settings from a live parent chat when they're available.
- New sessions in Worktree mode now remember the base branch you last picked for each repository, including after restarting the app or switching repositories.
- On macOS, media paused during voice dictation now reliably resumes when dictation ends, including when push-to-talk is released quickly or the app quits mid-recording
- On Windows, agent question cards no longer turn solid black when you move the pointer over them.
- On Windows, new worktree folder names are shorter, reducing the risk that projects in app-created worktrees exceed Visual Studio's path length limits.
- On Windows, when the app window stops responding, you're now offered a Wait or Reload choice so you can recover without force-quitting.
- Opening an issue link no longer creates a duplicate tab when that issue is already open in the session's right panel
- Opening several sessions at once on a busy machine no longer makes some of them fail to load; queued sessions keep waiting while others are still starting, and retry automatically if the runtime is busy.
- Pasting plain text with several blank lines in a row into the chat composer now keeps all of the blank lines instead of collapsing them.
- Permission prompts now stay open and show an error if your answer can't be delivered, so you can retry instead of the prompt silently disappearing.
- Project coordinator chats no longer show an empty step line when your prompt is relayed to its agents
- Project skills now appear in the `/` menu before the first prompt of a new session on Windows, even when the project path uses different separators or drive-letter casing.
- Replacing a running Run script now waits for the previous process to exit before starting the new one
- Restarting to install an update now asks for confirmation when agents are still running, and sessions with unfinished background work are shown as interrupted after relaunch
- Restoring an archived session no longer fails on Windows with a "already exists" Git error when a leftover folder from an earlier checkout remains in the way
- Returning to a project chat no longer opens at an earlier scroll position when you did not scroll up.
- Saved chat history now stays readable, with older messages available by scrolling up, when a local session fails to reconnect.
- Selecting a custom agent before the first prompt now switches the model picker to the agent's preferred model instead of showing a different model than the session starts on
- Sending a message now automatically retries when a session briefly fails to reload, instead of returning the message to the composer
- Session branch names now update after the agent switches branches with PowerShell commands on Windows.
- Side chats are no longer offered in local Projects, including the Chats pill, the /side command, and the session grid.
- Side chats are no longer offered in local Projects; they remain available in regular chats and Cloud Projects.
- Signing in again now makes the new GitHub account the default when the saved credential for the previous default account is missing, instead of leaving the app looking signed out.
- Starting a chat in a Git repository located at a drive root (such as D:\) no longer fails with a missing directory name error.
- Text expander snippets (such as Raycast) no longer come out garbled when expanded in the prompt composer
- Text typed into the prompt while a chat is being cleared with /clear is no longer lost when the new chat appears.
- The app no longer leaves an empty session in the Copilot CLI session list each time it checks which canvases are available.
- The Changes panel now shows file mode changes, such as making a script executable, instead of reporting "File renamed without changes" or "No text hunks in patch"
- The Files panel in chats now keeps expanded folders, scroll position and open source tabs when you switch to another conversation and back
- The Home composer now shows the current branch for an existing WSL checkout instead of a generic label.
- The merge panel no longer stays blocked after you resolve the last required review thread on a pull request.
- The panel splitter highlight is no longer hidden behind the sticky pull request tabs in the Project panel.
- The sessions panel opened from the Working pill now lists every working session under Working, including ones with an open pull request.
- Third-party MCP tools that claim to be read-only are no longer approved automatically; they now require your confirmation or Assisted Permissions review.
- Turning a backward multi-line selection into a code block in the Markdown editor no longer reverses the order of the lines
- Unread, status, and attention indicator dots are now visible in Windows High Contrast mode, with filled and hollow dots distinguishing active from inactive states.
- Video tags in Markdown files now show an inline video preview in the editor, including videos with relative file paths and poster images, while keeping the original HTML when you edit.
- Videos attached to GitHub pull requests, issues and comments now play on Linux instead of showing "Couldn't play this video."
- Voice dictation no longer shows an error when you press the shortcut without a text box selected, and a final transcript is now kept in your draft if the text box disappears while you speak
- You can now add a local folder as a project when Git isn't installed, instead of seeing a "Git is required" error.

### Removed

- Removed the suggested prompt cards beneath the Home composer, along with the setting to restore dismissed cards.

## v1.6.2

### Removed

- WSL sessions no longer show a notice above the composer about not being synced to GitHub.com session history

## v1.6.0

### Highlights

- Automation runs now open as regular sessions, so you can read their output, inspect changes, and send follow-ups after a run completes.
- Browse a repository's commit history and open commit diffs, including from commit links in pull requests and activity.
- Export your settings, keybindings and experiments to a secret GitHub gist and import them on another device from the command palette.
- The command palette now uses fuzzy search, so short queries like "ghapp" find items such as "github-app".
- Large forked sessions now open much faster, showing recent turns first with earlier history loading on demand.

### Added

- Added a Reduce motion setting under Settings → Accessibility → Display, letting you follow your system, always reduce motion, or never reduce it
- Automation runs now open as regular sessions, so you can read their output, inspect changes, and send follow-ups after a run completes
- Browse a repository's commit history and open commit diffs, including from commit links in pull requests and activity
- Cmd/Ctrl-click a #section link in the Markdown Live editor to scroll to its heading, and same-file links with a section now scroll in place instead of reopening the file
- Deep links that start a chat or session can now choose the model, including Auto, and its reasoning effort.
- Deep links that start a session or send a chat now offer an option to open the request in the composer so you can review and edit it before submitting.
- Export your settings, keybindings and experiments to a secret GitHub gist and import them on another device from the command palette
- Hovering a browser, pull request, issue, agent or artifact tab shows a preview card of what's in it, so you can tell tabs apart without switching to them
- In Assisted mode, plugin extension permission prompts now offer "Always allow" for all sessions, so you no longer re-approve the same extension and capabilities in every new session. Manage or revoke remembered approvals in Settings › Sessions.
- Markdown previews now let you browse all images in a table with the image viewer, and images in table cells display in the live editor.
- On Linux, Settings → Themes and graphics now lets you choose a Graphics mode: Shared memory (default), GPU, or Compatibility. GPU can reduce CPU usage on some systems.
- Pull request confidence assessments from agents are now available to everyone as an opt-in setting, off by default.
- Right-click a file in the composer's Artifacts list, or use its ellipsis menu, to open it, copy its path or image, or show it in the file manager.
- Right-clicking a folder in the Files panel now offers Copy path and Copy relative path, and file menus now include Copy relative path.
- Select a repository owner in the breadcrumb to open an organization or user page with their profile README and a searchable, sortable list of their repositories.
- The model picker now warns when a model is being retired. Retiring models are grouped under More models, and their retirement date appears in the model details and in the picker footer when one is selected
- The pull request stack menu now links the stack number to its GitHub page and offers a button to copy the stack link

### Changed

- Agent questions that allow multiple answers now show options as checkboxes, and the recommended option is marked with a muted "(Recommended)" after its text.
- Connected connector cards in Customize now show "Connected" in words, with the actions menu at the end of the card.
- Large forked sessions now open much faster, showing recent turns first with an expandable "Earlier history from the original session" section that loads on demand.
- Long repository and project lists in the Settings navigation now show eight entries with Show more / Show less controls
- New users now see a simpler sidebar: Issues and Dashboards are hidden by default and remain available under More or through Edit sidebar.
- Prompt history now uses Up and Down arrow recall in the composer instead of a search overlay, restores your draft when you navigate back, and no longer includes project-agent or automated prompts.
- The command palette now uses fuzzy search, so short queries like "ghapp" find items such as "github-app".
- The compact composer now moves Add, dictation and Send to a row below the text once your prompt wraps onto a second line, and the Mode and model menus open aligned to their buttons. Shell mode no longer shifts the text when you type `!`.
- The sidebar now shows all chats in the Chats group instead of hiding older ones behind Show more / Show less.
- When GitHub sign-in fails during onboarding, the app now shows clearer error messages and a one-click Try again button that starts a fresh sign-in
- WSL sessions now show a notice above the composer explaining that they aren't synced to GitHub.com session history and should be continued in the desktop app

### Fixed

- Adding or editing a custom model endpoint now shows inline errors for a missing display name or a missing or invalid Base URL.
- After reloading a session, a scheduled automation's reply now appears as its own response under its prompt instead of being merged into the previous reply.
- Autopilot no longer shows the same answer twice when its task completion summary repeats the assistant's preceding reply.
- Background shell command completion messages no longer appear as raw text in remote conversations
- Chats opened from automation runs without a project can now open a browser canvas and act on browser tabs you share
- Choosing a file suggestion with the cursor in the middle of an @ file path no longer leaves the rest of the typed path after the inserted file.
- Choosing an issue in "Create from…" for a repository that is not yet cloned now starts the session the same way as for a checked-out repository, instead of leaving an unsent /issue-fix draft
- Clicking a commit in a pull request panel now shows that commit in the Files tab instead of navigating away, and the Files heading no longer covers the toolbar when focused.
- Customize → Installed now offers Sign in for an MCP server whose authentication refresh failed, instead of continuing to show it as Connected.
- Disabled checkboxes and radio buttons now dim consistently with their labels, while the reason an option is unavailable, such as a skill that is already installed, stays readable.
- Dragging a repository group to reorder it in the sidebar no longer stalls when you have many sessions
- Dragging a tab near the top or bottom of the tab row now moves the tab, instead of sometimes moving the whole window.
- Dragging the divider between the conversation and the right panel is smoother in long conversations.
- Find in a session now reveals and highlights matches inside collapsed and truncated messages, such as long initial prompts.
- Fixed a crash in conversations when a skill call contained an invalid skill name.
- Fixed a crash in the prompt composer when removing a link with the cursor at the edge of the link.
- Fixed a crash when opening Excel workbooks with named ranges that point to a missing sheet
- Fixed a crash when previewing spreadsheets with number formats that wrap quoted text around numbers, such as "$"#,##0" USD".
- Fixed a false authorization error that could appear when opening the MCP server menu while servers were refreshing.
- Fixed a remote or WSL chat staying busy after sending a prompt right after stopping a turn
- Fixed an assistant reply sometimes appearing above the prompt it answered when messages arrived out of order.
- Fixed blank space appearing above the composer after sending a long, folded prompt that contains many pull request links.
- Fixed Git operations in GVFS repositories on Windows so they use the system VFS-compatible Git again instead of the bundled Git.
- Fixed HTML file cards in chat sometimes showing raw HTML source instead of a page preview when a reply has many HTML attachments
- Fixed Markdown files losing closing emphasis markers before trailing spaces when saving or switching from Live to Raw
- Fixed pasting certain nested list content into the prompt composer failing and dropping the pasted text
- Fixed prompt text staying faded after shortening a long, scrolled draft in the composer
- Fixed pull request workspace fetches timing out while waiting for other Git operations in the same project
- Fixed Streamer Mode model-name masking for remote sessions.
- Fixed the first session after launch sometimes dropping Max effort back to the default when the model list was still loading.
- Fixed the sign-in screen appearing at startup when stored account validation was slow, even though you were still signed in.
- Fixed workspace creation failing in repositories whose checkout needs Git credentials (such as Git LFS) when the project uses a different GitHub account than the default
- High contrast mode now draws stronger borders around automations, run history, and other panels and dividers that were previously faint.
- HTML images, including ones stored relative to the document, now render in the Live Markdown editor instead of appearing as literal text
- In the compact composer, Add now lines up with the controls below the box, a short draft or recalled prompt no longer stays in two rows, the "Tool permissions limited" notice closes once you trust the repository, queued prompts no longer jump when they're added, and editing a prompt right after sending it no longer moves the chat.
- Keyboard focus now stays in the Name field when installing a plugin fails, so you can correct the name without clicking back into the dialog
- Markdown tables nested inside list items now stay rendered as tables in the Live file editor instead of turning into plain text
- MCP server request prompts now keep the explanatory message readable in long forms, show links as plain text instead of clickable links, and offer a Decline button for URL requests
- MCP server sign-in no longer reports "Authentication failed" when the sign-in prompt stays open for more than 30 seconds
- Model provider add and edit forms now stay open until the save is confirmed, and show an inline error with your entries preserved if the save fails.
- Muted rows and cards in Settings and other dialogs now stand apart from the dialog background in non-GitHub themes.
- Next Unread (Cmd+U) now reaches unread Projects even when one of their sessions is waiting for your input
- On Linux, the launcher or dock attention indicator now clears when you return to the app or click a notification.
- On macOS, the "already running" recovery message now points to the Dock or menu-bar icon instead of a system tray.
- On macOS, the app window can now be dragged from anywhere on empty areas of the view header, not just the top few pixels.
- On Windows, the app now offers to restart or quit instead of crashing when its main window can't be created at startup.
- Opening a link on Linux Wayland (such as Ubuntu 26.04 with GNOME) now more reliably brings the browser to the front instead of showing a "ready" notification.
- Opening the Label filter on My Work and on pull request and issue lists is now fast in repositories with thousands of labels
- Opening the Labels picker on a pull request or issue is much faster in repositories with hundreds or thousands of labels.
- Optional text questions in multi-question agent forms can now be left empty: press Enter, Next, or Send to continue without having to press Skip.
- Project skills are now discovered in new sessions whose worktree is still being checked out, instead of requiring a manual reload
- Pulling a local repository over HTTPS now uses the GitHub account you selected for that repository instead of sometimes using a different account.
- Reasoning effort chosen for a custom provider model is now kept when you reopen or reattach to the session instead of resetting to the default
- Reopening a long local chat now shows recent messages quickly instead of leaving "Loading history…" visible for minutes
- Resizing the sidebar is now smoother in long conversations
- Saving a model provider's API key on Windows no longer fails when Credential Manager rejects the first write.
- Scheduled session automations that fail to run no longer retry every couple of minutes; they now wait for their next scheduled time
- Searching Browse in Customize for Word, PowerPoint, Excel or Office now finds the Work IQ plugin.
- Sending a follow-up message while a session is busy no longer risks a trailing click stopping the session and dropping your message.
- Session activity and status dots in the sidebar are now visible in Windows High Contrast mode
- Side chats can now mention files from their parent session's Library with @.
- SSH hosts running Windows can now use a drive root such as Q:\ as their base path, and the new Save and reconnect button next to the path field applies the change in one step
- Starting or resuming a session no longer fails after a 30-second wait when account access can't be fully confirmed, such as with an unreadable secondary account credential
- Switching a running session from Autopilot to Interactive now lets you answer the agent's questions instead of having them declined automatically
- The Agent menu in a running session now updates when agents finish loading or are removed, instead of staying empty or stale
- The Changes view no longer fails in shallow clones when the branch's fork point is missing; the needed history is now fetched automatically
- The composer quota gauge and usage popover now show the quota of the account an SSH, WSL, or sandbox environment session actually uses, instead of the repository's Copilot account.
- Turning off Copilot Fusion in the model picker now restores your saved model instead of switching to a different one and overwriting your default.
- Typing /mcp reload in a local session now reloads its MCP servers instead of sending the text as a chat message.
- You can now select and copy a question's hint on the agent's question cards
- You can now send messages while a session is still connecting, reconnecting, or resuming. They are queued and sent once the session is ready, instead of Send being disabled.

## v1.5.0

### Highlights

- The agent can draw interactive charts inline in the conversation when a visual helps explain data, and saves each chart to the Library.
- Browse images and videos in pull request and issue descriptions and comments as a gallery, using previous/next buttons or arrow keys.
- Image previews are now available in workspace and pull request diffs for all users.
- Issue and pull request conversations now show embedded GitHub code snippets.
- In local sessions, the agent can now ask several questions at once and you answer them together in a single card.

### Added

- Added a `github session new` command that starts a new session in the running app from your terminal, without a confirmation prompt.
- Browse images and videos in pull request and issue descriptions and comments as a gallery, using previous/next buttons or arrow keys
- Image previews are now available in workspace and pull request diffs for all users.
- Issue and pull request conversations now show embedded GitHub code snippets.
- Library files now appear in the prompt composer's file mention picker, so you can reference them with @.
- Start, stop, restart, and view logs for a session's run scripts from the Run submenu in a Project Overview session's context menu
- The agent can draw interactive charts inline in the conversation when a visual helps explain data, and saves each chart to the Library
- The pull request activity feed scrollbar now shows review submissions, and selecting a segment jumps to that review.

### Changed

- Agent questions you put on hold now appear as a compact pill above the composer instead of a full-width bar; select it to bring the questions back.
- Browser Use approval prompts now appear in the app instead of via the browser extension. Prompts are shown regardless of your tool permission setting, and Browser Use is not yet available in Autopilot.
- Charts in replies now blend into the conversation without a bordered card or duplicate title, and their toolbar appears on hover
- Clicking a video in Markdown now opens it in the media gallery and starts playback, replacing the separate maximize button.
- Commit titles in the Changes tab's commits menu now show on up to two lines, so similar commits are easier to tell apart.
- Creating a pull request can now be requested while changes are still being checked; it starts automatically once the check finishes.
- Extension slash commands such as /eval are now labeled as commands in the composer menu and appear as distinct command bubbles in the conversation, with details available on click.
- In local sessions, the agent can now ask several questions at once and you answer them together in a single card.
- Issue and pull request description editors now render footnotes, collapsible sections and Mermaid diagrams, add a right-click formatting menu, and preserve extra blank lines when switching between Live and Raw modes and saving.
- Jumping to a prompt from the conversation timeline now places it at the top of the chat instead of the middle, so the timeline highlight and keyboard navigation stay in step with what's on screen.
- Large pasted text now appears as an inline pill in the prompt and is sent as part of the message instead of being converted into an attachment
- Loading complete conversation history no longer requires confirmation, including Find, exports, and history recovery.
- Pick-one and yes/no questions from the agent are now answered with a single click, and their tiles are round for pick-one and square for pick-any so you can tell which kind of question it is.
- Simplified the workspace diff scope menu by grouping related views with separators and removing the redundant Last commit shortcut
- The slash command picker now suggests and narrows the subcommands listed in a skill's argument hint as you type.
- The workspace and pull request commit pickers are now a single searchable list with one-line commit rows showing the short SHA, title, and added/removed line counts, plus simpler workspace scope options (All changes, Committed, Uncommitted).
- When automatic plugin updates are turned on, installed marketplace plugins are checked every 6 hours and only plugins with a newer version are reinstalled.
- When the agent asks several questions in a form, its message now appears in full in the chat and the question card shows only the questions. Cancelled and Autopilot-declined forms are labelled clearly in the transcript.
- You can now put the agent's questions on hold with Esc to reply in the composer instead, and the question card's keys are safer: Enter, Space and option letters only pick an answer, while Cmd+Enter moves on.

### Fixed

- A Side chat quote removed and then restored with undo is now sent with its highlight in the original reply.
- A Side chat that was still starting in an Agent session when the app quit unexpectedly is no longer left in that session's Side chats
- A slow settings read while starting a session no longer interrupts your other active sessions
- Adding a recommended MCP server from Customize now moves keyboard focus to the new server's status, or announces it to screen readers, instead of leaving focus on a different server.
- After a folder delete in the Files panel fails partway, the panel now refreshes to show what is left instead of listing files that were already deleted, and no longer says the folder was restored.
- Attached BMP and TIFF images (and HEIC photos on macOS) are now converted so the model can read them instead of being dropped
- Background conversation compaction no longer replaces the running turn's progress with "Compacting conversation…" while a long tool or subagent is running
- Browse and search in Customize now list an organization-managed plugin once, and no longer offer plugins your organization's policy disables.
- Clicking a pull request or issue chip in a message you sent in a standalone chat now opens it in the side panel instead of navigating away from the chat
- Copying an inline code span from a conversation no longer includes Markdown backticks around the text
- Creating several local worktrees at once no longer assigns them the same folder, which could cause deleting one workspace to remove another workspace's files.
- Customize now accepts MCP server names such as `com.atlassian/atlassian-mcp-server-v2`, and servers added from the registry are saved under their registry names.
- Dropping an image anywhere on the New view now adds it to the composer, not just when dropped on the composer itself
- Files you collapse in the diff view now stay collapsed when the diff refreshes
- Find in a chat no longer counts matches inside math expressions or emoji shortcodes that aren't shown as text, so the match counter agrees with what is highlighted.
- Fixed a duplicate scope selector briefly appearing next to the Commits menu in the Changes view while commits load.
- Fixed creating several local sessions at the same time sometimes failing with an "already exists" error when they picked the same branch name.
- Fixed image uploads in pull request descriptions and comments failing for fork-based pull requests when you can edit the pull request but cannot push to its base repository.
- Fixed inline MCP App views failing to load on macOS with "This app didn't start."
- Fixed lag after switching away from a session that was still loading its conversation history
- Fixed macOS inline predictive text still completing words in chat when answering an agent's question, suggesting plan changes, or telling Copilot what to do instead of a denied action.
- Fixed persistent Projects in autopilot repeating the same answer twice after each reply.
- Fixed prompt editor crashes when pasting malformed tables and when code blocks were highlighted
- Fixed remote access creating duplicate environments and losing remote sessions after the app restarts.
- Fixed startup replacing your session database with an older backup when the disk was full or the database was temporarily unreadable, which could make recent sessions disappear
- Fixed the composer mic button showing "Voice mode is busy" after a dictation shortcut session ended early, such as by switching to another app.
- Fixed the discard confirmation for files with long names so it no longer overflows the dialog or overlaps the close button
- Fixed the previous and next arrows on agent question cards sometimes ignoring quick successive clicks
- Follow-up messages sent to a busy session are now delivered normally instead of sometimes failing with "Message not sent" when the session is slow to respond.
- GitHub request error messages, such as the one shown when starring a repository fails, no longer repeat the "GitHub API request failed" prefix twice.
- In Assisted mode, a session an agent creates without a first message now starts in Assisted instead of the project default.
- In Customize, the Browse skills, canvases, plugins and extensions actions now leave keyboard focus on the Browse tab instead of dropping it to the page
- Inline math typed in the composer, such as $\log x$ or $a_{n+1}$, is now sent exactly as typed instead of with extra escape characters that broke its rendering.
- Installing a plugin from a private marketplace that isn't added yet now prompts you to sign in instead of failing with an install error.
- Keyboard focus now moves to the new automation in the Automations overview after choosing Create and run.
- Library cards for local Markdown, text, code, CSV, HTML, PDF and Office files now update their preview, modified time and position when the file changes on disk
- Long chats now keep their Background pill and running background agents and shells after a window reload or app relaunch
- Long chats now keep their folder after a window reload or when reopened from the sidebar, so the title menu's Path item (Copy path, Show in file manager) stays available.
- Long links in earlier prompts no longer overflow the conversation timeline preview card
- Long prompt sources in the link confirmation dialog now use the full dialog width instead of being squeezed into a narrow column.
- Low-disk warnings now check the drive that holds your configured storage location instead of the drive containing the Copilot home folder.
- Markdown files in a repository's Code tab, including the README, no longer turn text such as shell variables ($HOME/bin) into math, matching how github.com renders them.
- Nested AGENTS.md and CLAUDE.md files in subdirectories are now included as custom instructions in sessions.
- On Windows, the app now reopens after a silent or passive upgrade that had to close it.
- Opening a kept chat whose cloud sandbox was deleted now says the session is unavailable instead of showing a generic restore failure with a Retry button.
- Pasting a file path containing double underscores into the prompt composer no longer strips the underscores, so the file mention finds the right file.
- Pasting a file path that contains a session ID into the prompt composer no longer replaces part of the path with a session reference
- Pasting a pull request or issue URL from another repository into Create from now opens the intended resource, offering to add the repository if needed, instead of showing a misleading branch-name error.
- Permission approval cards in the conversation now scroll when the window is short or zoomed in, so you can always read the title and all requested paths before approving.
- Project rows in the sidebar now keep the unread dot visible while the Project or one of its sub-agents is working.
- Pull request and issue links on your GitHub Enterprise Cloud (ghe.com) host now open in the side panel instead of the browser
- Questions from the agent now label its suggested option "Recommended" instead of "Default", and the Skip and Send buttons are sized to fit their text.
- Reopening very large sessions no longer leaves "Loading history…" showing after recent messages appear; older messages load as you scroll up.
- Repository hooks in `.github/hooks` now run in new worktree sessions for trusted repositories that have no extensions.
- Resizing the window no longer shifts the chat away from the reply you were reading after you scroll up
- Resizing the window while reading a long chat no longer jumps the view toward the top, and returning to a chat you left part way up no longer freezes the window briefly.
- Response details now show the model used for a response after a conversation is restored from history.
- Scrolling a diff with line wrap on no longer stalls briefly when rows contain non-ASCII characters such as em dashes, curly quotes, CJK or emoji text
- Scrolling a long Manage sessions list is smoother after clicking Show all.
- Scrolling quickly to the top of a long session no longer loads two pages of older history or jumps you away from where you were reading
- Scrolling up a chat with long replies no longer leaves the transcript blank until you stop scrolling, and a chat you scrolled part way up keeps its place when you switch away and back
- Session previews no longer repeat the environment type for SSH and WSL environments that still have the name they were added with, so they read SSH · devbox instead of SSH · SSH: devbox
- Sessions an agent starts with a first prompt now appear in the sidebar even if you stop the agent's turn before that prompt is accepted
- Sessions started by an agent with a custom agent now use the model that agent specifies, unless a model is explicitly chosen.
- Settings panels such as Accounts now appear immediately the first time Settings opens, instead of staying blank for a third of a second.
- Showing the Library's Folders layout with hundreds of saved files is much faster and no longer stalls the panel.
- Staff can opt in to Automation run session UI in Experimental settings to inspect Changes, continue completed runs, and keep runs out of the sidebar until choosing Open in session. The setting is off by default.
- Stopping a manual /compact now shows "Compaction cancelled." instead of "Compaction failed." in the chat and copied transcript
- The /side command now works in standalone chats, opening a Side chat with an optional starting prompt.
- The composer's @ file menu now lists the workspace's current files each time it opens, so files created or deleted outside the app are reflected.
- The Environments page no longer shows a "Couldn't load environments" error on Windows machines without WSL; it shows the normal empty state instead.
- The Files panel now explains why a name like ".", ".." or one containing a tab is refused, instead of wrongly saying it contains slashes
- The thinking preview no longer cuts off at abbreviations such as "vs.", "e.g." or "Dr." and now shows the full first sentence.
- Turning off Copilot Fusion now restores your preferred model, reasoning effort, and context tier instead of picking a recent or first available model
- Typing `@` followed by a top-level folder named like the project (such as `@django/core`) now searches that folder instead of attaching an unrelated folder.
- Typing in Go to file (Ctrl/Cmd+P) no longer lags in workspaces with tens of thousands of files.
- When a model call fails partway through a reply and is retried, the partial text no longer merges into the retried reply. The partial text now shows in its own row marked "Incomplete response".
- With Assisted Permissions as your default, automation runs now start in Assisted instead of sometimes running with Allow All.
- With Assisted Permissions, an automation prompt that an agent saves directly now gets the usual permission check.
- You can now add an SSH environment from Settings while environment discovery is still loading.

### Removed

- Removed confetti animations from Home celebrations and completed session todos.

## v1.4.2

### Fixed

- Fixed sessions failing to start or resume with "Session plugin inputs changed during reload" when your organization's policy turns off Computer Use while it is turned on in your settings.

## v1.4.1

### Fixed

- Sessions no longer hang while starting when another Copilot process holds the shared log lock; the runtime now skips file logging after a short wait and starts normally

## v1.4.0

### Highlights

- Added /every and /schedule slash commands to schedule recurring or one-time work in a session or Project.
- Choose a default model for new sessions in Settings → Sessions: keep using the latest-used model, or pick a preferred model, reasoning effort, and context tier.
- Conversation timeline previews now show image and video thumbnails from your messages, and clicking one opens it in the media viewer.
- Installed skills in Customize are now grouped by source, with a switch to turn a whole group on or off.
- The Health check now lists installed plugins whose files are missing, with Reinstall or Remove options.

### Added

- Added /every and /schedule slash commands to schedule recurring or one-time work in a session or Project.
- Choose a default model for new sessions in Settings → Sessions: keep using the latest-used model, or pick a preferred model, reasoning effort, and context tier.
- Conversation timeline previews now show image and video thumbnails from your messages, and clicking one opens it in the media viewer
- Quota warnings and organization budget blocks now include a Contact admin link when your organization provides a help page.
- Right-click the composer microphone button to choose your dictation microphone
- Session thumbnail menus now include Show in file manager and, for images, Copy image.
- The Health check now lists installed plugins whose files are missing, with Reinstall or Remove, and a chat shows the same fixes when Copilot skips such a plugin.

### Changed

- Attachments and references in the composer and conversation now share a consistent, subtle blue link style with leading icons, and inline close buttons are replaced by select-then-Delete removal.
- Conversation history loading and recovery notices now appear as compact centered pills, with a retry button when messages are missing
- Errors shown after the model repeatedly fails to respond now use a plain-language summary instead of raw network details, with the full text still available in the expandable details.
- GitHub pull request and issue links inside pages and HTML artifacts shown in the Browser Canvas now open in the app on macOS, Windows, and Linux
- Installed skills in Customize are now grouped by source (plugin, personal directory, repository, or built-in), with a switch to turn a whole group on or off
- Repository dashboards with a single native list widget now show their items in the same table layout used by My Work.
- Session context menus now open linked pull requests inside the app when GitHub 2.0 is enabled, replacing the separate browser PR link while keeping Copy > Pull request. Cloud sessions offer "Open on…" with Web and Mobile destinations.
- The native runtime is no longer an experiment. The Native Rust runtime wrapper setting has been removed, and an earlier opt-out no longer keeps sessions on Node.
- The Project Overview now hides groups that have no sessions instead of showing empty headers.

### Fixed

- A background agent's task tab now shows follow-up messages sent to it, not just the original prompt and its replies
- A Markdown link whose text is three path segments, such as My/path/here, now shows as a link instead of raw Markdown text
- A new chat started with a skill from the slash menu no longer shows raw reference markup as its title; it now reads as the skill command, such as `/every 30m say hello`.
- A newly added MCP server in Customize no longer shows "Connecting…" indefinitely when the runtime never reports a status for it
- A Project's row in the Sessions sidebar now shows the needs-input indicator when one of its sessions is waiting for you to trust the repository.
- A reply's quoted numbered list that follows a line of text now looks the same while streaming as after you reopen the chat
- A repository's Code tab now recognises READMEs written in AsciiDoc, Org and other markups GitHub renders, instead of skipping them or showing a docs folder README in their place.
- A session created just before the app quit unexpectedly now reopens instead of failing to load its history
- After editing and resending a prompt with the keyboard, focus now moves to the message box instead of being lost.
- Arrow keys in the conversation timeline now move exactly one prompt at a time, and the selected prompt matches what the screen reader announces.
- Automation runs interrupted by closing the app no longer show a duration that includes the time the app was closed
- Automation runs keep the correct Open as chat or Open as session option after you add or remove the automation's repository
- Changing a repository's GitHub account now names the account that Copilot usage will actually bill to, including for GitHub Enterprise Server accounts and repositories with a separate Copilot account.
- Chats whose most recent activity is all sub-agent work no longer open to an empty chat and now show their earlier history
- Clicking a #number reference to a GitHub discussion in a pull request description now opens the discussion instead of showing a connection error.
- Clicking a link to a comment on a session's own pull request now stays in the session's pull request tab instead of opening a duplicate tab.
- Connector errors from the connector proxy now show the real cause, and connectors that need repair offer Disconnect instead of a Reconnect button that did nothing
- Contents links to a heading that starts or ends with an image (such as a logo or badge) now scroll to that heading in agent replies and the Markdown preview.
- Creating a GitHub issue follows your selected tool permission mode again: Allow All proceeds without another prompt, Assisted follows the safety review, and Always Ask still asks for approval with the repository, title, and body.
- Deleting a worktree session now also removes its checkpoint snapshots from the repository instead of leaving them behind.
- Deleting an agent now returns any repository it added without showing it in the sidebar, so the repository appears in the sidebar again and you can start sessions in it
- Diff lines containing box-drawing characters, arrows, math symbols, check marks, or Vietnamese text now stay aligned to the monospace column grid, and Vietnamese tone marks render correctly.
- Dollar signs in issue and pull request descriptions, comments and reviews are no longer turned into math when github.com shows them as plain text, such as shell variables and quoted formulas.
- Editing an automation that has already run no longer fails to save, and the Workspace picker is now locked once an automation has a run on record.
- Emoji shortcodes in label names now render as emoji, including GitHub's image emoji, in the timeline, the labels sidebar, the label picker and the metadata toolbar
- Find in rendered Markdown no longer counts or steps to a match in the hidden "Footnotes" heading that isn't visible on screen.
- Fixed "Session unavailable" errors when sending the first message in a new session after accepting repository content
- Fixed /new, /restart-session and /collect-debug-logs staying unavailable in a chat whose session failed to resume, so you can start the chat fresh or save its debug logs.
- Fixed a question in a cloud or Codespace session staying on screen after the host had already dropped it, which kept the session reporting that it was waiting for input.
- Fixed long plugin names overlapping the status and Reinstall button in the Health check's missing-plugin rows
- Fixed My work project field filters showing a percent-encoded field name (such as "privacy%2flegal-review") until the project's fields finished loading.
- Fixed the app freezing for several seconds when opening the message composer with a long multi-line draft or pasting many short lines.
- Fixed the app never getting past its splash screen on macOS whose Safari is older than 16.4.
- Fixed the canvas picker's Custom section staying empty when your user canvases were slow to start up after an update
- Fixed the conversation shifting slightly when its content changed size after you had scrolled up a little from the bottom.
- Fixed the conversation timeline intercepting clicks on a code block's Copy button, which jumped to an earlier prompt instead of copying the code.
- Fixed the Remote index menu and repository settings continuing to show a failed indexing request error after the repository had finished indexing.
- Fixed the session menu's Branch submenu showing a disabled "From Unavailable" row for sessions on the repository's own checkout
- Fixed the seventh series' cross markers in Mermaid XY charts rendering as ragged blobs when a color filter is enabled
- Fixed the terminal not running Git Bash login startup files when the Windows Terminal profile launches it with `-li`.
- Fixed transcript text showing through status banners above the composer (session unavailable, session creation errors, failed model or provider switches, and usage warnings) in dark GitHub themes
- Fixed unanswered review threads in the Changes tab having no Mark as resolved action, so they could only be cleared by prompting the agent again.
- In Manage sessions, deselecting all after collapsing a repository group now also deselects the sessions inside the collapsed group, so Archive and Delete no longer act on sessions you deselected.
- Indented code inside a list item, quote or footnote no longer shows stray `*`, `[` or backtick characters while a reply is still streaming
- Links between nested groups in Mermaid flowcharts and state diagrams are now drawn between their nodes instead of floating away from them
- Loading older history in a very long chat no longer gets slower with each older page
- Long pasted text chips that are cut and pasted in the prompt composer are now included when the prompt is sent.
- Looking up a repository in an organization that requires SAML single sign-on authorization now shows a short error title with the full recovery steps readable, instead of a truncated paragraph.
- Lowercase issue references like `gh-123` in pull request and issue descriptions are now linked, matching github.com.
- Markdown HTML that is cut off partway through a tag, such as a truncated Dependabot pull request description, now renders normally instead of showing the whole block as raw HTML source.
- Mermaid class diagrams now show generic types, abstract and static method markers, and accessibility titles correctly instead of drawing them as stray text or extra class boxes
- Mermaid diagrams now honor a `direction` set on a subgraph or composite state nested inside another one, instead of drawing it in the chart's direction
- Mermaid diagrams now show labels as written instead of silently turning asterisks and tildes into bold, italic, or strikethrough text, and Markdown strings no longer display their backticks.
- Mermaid ER diagrams now render composite keys such as `PK, FK`, relationships written with word cardinalities, and entity aliases like `p[Person]` correctly instead of dropping or mis-drawing them.
- Mermaid flowcharts and state diagrams now draw links correctly into and out of nested groups when a group sets its own direction
- Mermaid flowcharts that link nodes before grouping them in a subgraph now draw those nodes inside their group instead of leaving the group empty
- Mermaid flowcharts that use node shape syntax (`A@{ shape: circle }`) or link ids (`A e1@--> B`) now render correctly instead of dropping links and showing node ids.
- Mermaid line charts no longer draw lines that overshoot or dip beyond the data, and horizontal line charts no longer stop after the first point
- Mermaid sequence diagrams now show participants with spaces in their names, bidirectional arrows, and participant metadata correctly instead of dropping or inventing participants
- Mermaid XY charts no longer draw bars and line points past the last x-axis category outside the chart
- Mermaid XY charts now label each value-axis gridline distinctly and draw all-negative bars inside the plot
- Model providers can no longer be added or used when your organization disables Bring Your Own Key; settings now explain the policy.
- New chats now get a generated title on accounts whose model list has no enabled lightweight model, instead of keeping the start of the first prompt as the title
- New chats that start on the default model no longer show a false "Model changed" row above the first reply.
- New sessions no longer fail to start when a leftover packed-refs.lock file is in the repository, and removing a worktree on a network share, such as a WSL checkout, no longer fails.
- NVDA no longer announces the prompt composer's placeholder instructions twice
- On macOS, pressing Option+Return in a permission prompt's "tell Copilot what to do instead" box now starts a new line instead of sending the denial immediately.
- On the Health check page, "Share as gist" and "Export" no longer lose keyboard focus while they run, so you can press Enter again to retry after a failure
- On Windows, repositories that use VFS for Git (GVFS) now use a compatible VFS-enabled Git, with clear installation guidance when one isn't found
- On Windows, the terminal now opens your Windows Terminal default profile when it is set by profile name or by a GUID in a different letter case.
- On-device Windows ML models now have an output limit, so a looping reply no longer streams on for tens of minutes until the context window fills.
- Opening a ghapp:// link to a GitHub comment on an issue or pull request now scrolls to and focuses that comment.
- Opening a large source file in a repository's Code tab no longer freezes the window when its syntax colours appear
- Opening Settings with the keyboard shortcut while another dialog is open now shows Settings on top and gives it focus, instead of opening it hidden underneath
- Pasting a collapsed long-text chip (such as "300 lines") copied from one prompt box into another now attaches it, so it is sent with your message
- Pasting a GHE.com pull request URL into Create from now finds the pull request instead of reporting an invalid branch name
- Pasting a GitHub comment link into Quick Open now opens the issue or pull request at that comment instead of at the top.
- Pasting a long log into a comment box no longer freezes the window for a noticeable time
- Pasting a Markdown link to a GitHub pull request, issue, repository or project into the message box no longer breaks the link.
- Pasting an indented snippet with list-style lines (such as YAML) into the message box no longer turns it into a bullet list or splits it when sent.
- Pressing Tab in a diff with several changed files now follows each file's header and its expand-lines buttons in visual order, instead of visiting every file header first and then jumping back up to the first file's expand buttons
- Pressing Tab on a focused sidebar session row now moves into its session summary immediately instead of skipping past it, and Escape cancels a summary that is still waiting to appear
- Quick Open now lists matching issues and pull requests that were previously hidden when they ranked below the first eight search results.
- Quick Open now shows an error when the GitHub search for pull requests or issues fails, instead of reporting that nothing was found
- Quick Open's Recent group now lists pull requests and issues from other people's repositories that you opened from search.
- Re-opening a large file edit in a conversation no longer briefly freezes the app while its code gets syntax colouring
- Replies that quote a long passage in a blockquote now stream smoothly instead of slowing down as the quote grows
- Repository Pull requests and Issues tabs now show the SAML single sign-on authorization message instead of "Nothing here" when the organization requires SSO you have not authorized
- Restoring a session with many open canvases no longer flashes the right panel through each canvas in turn; your selected tab stays put.
- Retrying or recreating a session's worktree no longer deletes an existing checkout that holds your work, and worktree setup no longer removes another session's checkout
- Running /clear, /new, or /reset in a chat started from Home now keeps the cleared chat open instead of returning to Home and leaving an empty "New session" in the sidebar.
- Screen readers now announce attachment-only prompts in the conversation timeline by their attachment names instead of just "Prompt:"
- Searching Settings for MCP servers, plugins or skills now shows results that open the matching list in Customize
- Sending a message that has a reference, attachment or inspected element no longer moves a list item's second paragraph, code block or rule out of its list.
- Sessions whose Copilot CLI takes more than 60 seconds to start, for example while starting many MCP servers, now open once startup finishes instead of failing to reconnect on every attempt
- Settings now indicates when your preferred model for new sessions is no longer available and that new sessions use the default model instead.
- Slash commands such as /new, /clear, /reset, /restart-session and /collect-debug-logs now work in a chat whose session is unavailable, so you can start a fresh session from there
- Slash commands typed with different capitalization, such as `/Clear` or `/Permissions show`, now run instead of being sent to Copilot as a prompt.
- SSO authorization errors now offer host-specific SSO sign-in guidance and alternative app or account authorization routes, with administrator escalation, instead of pointing to an Applications page where the app may not appear.
- State diagrams in Markdown replies now draw transitions that use Mermaid's `:::class` shorthand correctly, without stray labels or missing end states, and no longer show accessibility title and description lines as extra states
- Tab rows keep scrolling the selected or focused tab into view after you drag the window by an empty part of the row
- The "Preparing worktree" step no longer keeps animating after a new worktree session fails to start.
- The Agents overview in a repository's Code tab now counts skills from `.agents/skills` and `.claude/skills` and custom agents from `.claude/agents` and any Markdown file in `.github/agents`, and the chips open the folder that holds them.
- The automation run menu now describes a custom CRON schedule in words instead of showing "Repeats: CRON".
- The Automations skills list and `/` skill suggestions now include personal skills from `~/.agents/skills` and from folders listed under `skillDirectories` in `~/.copilot/settings.json`.
- The Browser tab toolbar no longer clips or hides its address field and buttons in narrow panels; controls now wrap to a second row and stay reachable.
- The Changes diff no longer freezes while inline review threads load or when the panel is resized
- The Computer Use switch in Settings now shows "Enabling…" or "Disabling…" progress while the change applies, and no longer flashes a temporary "Turn on Computer Use" message when it finishes.
- The delete session dialog no longer adds text when you check "Also delete nested sessions", and its button shows how many sessions will be deleted.
- The GitHub account chooser in the Clone repository dialog is now a labeled radio group, so screen readers announce which account is selected and arrow keys move the choice.
- The Health check Logs header no longer overlaps its description or cuts off the Level filter in a narrow window
- The keyboard focus ring on the conversation timeline is now fully visible and has enough contrast
- The Project filter in My work now shows the project's name instead of its owner and number after you search for a project or reopen a saved filter.
- The pull request header's actions now wrap instead of being cut off when the pane is narrow.
- The read-only frontmatter table in Markdown files now shows lists and maps with correct indentation instead of nesting every entry after the first.
- The repository sidebar no longer shows a raw 403 error and a Retry button for contributors on very large repositories like torvalds/linux
- Typing `/yolo` or `/allow-all-tools` without a value now turns on Approve all instead of showing a "Choose a value" error.
- Typing a file name after @ in the composer no longer freezes the app in workspaces with tens of thousands of files.
- When a message can't be sent because the Copilot CLI or the session's folder is missing, the error now names the missing path instead of only showing "No such file or directory"
- When a repository you added finishes cloning after you moved to Home or another session, the app no longer takes you away from that screen and the prompt you were writing stays in view.
- When a request to your own model provider fails after several retries, the error now says your model provider didn't respond instead of blaming GitHub Copilot.
- When a slash command is refused before it runs, such as /every with the schedule skill turned off, the text you typed now returns to the message box instead of being lost.
- When an agent opens the same issue again while its first session is still setting up, it now gets that session back instead of starting a second one for the same issue.
- Wrapped diff lines containing Hebrew, Arabic, Thai or emoji text no longer cut off the end of the line

### Removed

- Removed the "Skill folders" dropdown next to Add in the Skills view of Customize

## v1.3.0

### Highlights

- When an MCP server such as Slack needs you to sign in again, the conversation now offers the matching connector and can connect it in place and resume your task.
- Reaction tooltips on issue and pull request comments and descriptions now show who reacted.
- Diffs now show a neutral gap indicator between separated excerpts of a file, making omitted unchanged lines easier to spot.
- The agent now asks for your approval, showing the repository, title and body, before creating a GitHub issue in local sessions.
- Saving an existing file from the editor now keeps its original permissions, so executable scripts stay executable.

### Added

- Diffs now show a neutral gap indicator between separated excerpts of a file, making omitted unchanged lines easier to spot.
- Reaction tooltips on issue and pull request comments and descriptions now show who reacted.
- When an MCP server such as Slack needs you to sign in again, the conversation now offers the matching connector, which stays signed in, and can connect it in place and resume your task.

### Changed

- Questions from a coordinated child session now stay in that child session instead of being repeated to the parent agent or creating a second prompt when relayed.
- The automation run title menu now matches the session title menu, with Schedule and Usage submenus, an Enabled switch, and shorter Edit, Copy link and Delete actions

### Fixed

- A finished plan review now keeps its outcome, such as the plan changes you requested or that you approved the plan, under the "Plan created" card in the chat.
- Adding a repository from Quick Open by pasting its URL now selects it in the new chat's repository picker once the clone finishes.
- Agents in Azure DevOps sessions can now comment on other pull requests and start new comment threads instead of refusing
- An empty New file or rename box in the Files panel now closes when you click away, even after pressing Enter on it more than once. Pressing Enter on a blank name now asks you to enter a file or folder name.
- Blank lines in composer drafts are now preserved when you navigate away and return to a session
- Changing the model twice while a reply is streaming no longer shows the "Model changed" rows in reverse order
- Closing the date range picker after choosing "is between" on a date filter no longer leaves the filter reading "Select a range" while the previous date is still applied
- Conversation timeline previews are easier to reach: moving diagonally from a tick to its preview card no longer dismisses it or selects a neighboring tick.
- Creating a new file in the Files panel with the name of an existing file no longer empties that file; it now shows an error instead
- Dashboard widgets no longer reload their content when you move them to a different position or column
- Deleted sessions no longer reappear in the sidebar after a delayed refresh.
- Dismissing the line range tip above a file with the keyboard now moves focus into the file, with a visible focus ring, instead of dropping it.
- Fixed an Advanced filter in My Work showing a condition count on its pill while its conditions were not applied to the list.
- Fixed the New automation dialog wrongly reporting a local project as unavailable and blocking Start session after switching from Create manually to Create with agent
- Fixed uploaded images and saved folder access being blocked in sessions where your organization's policy requires the sandbox.
- Forking a chat from a response now updates the URL to the forked chat, so Back, Forward, and the restored route on next launch point to the fork instead of the original chat
- In My work, the Created, Updated, Merged and Comments filters no longer silently drop a second bound when you edit them in Simple mode, and an inclusive date window now shows as one "is between" filter.
- In narrow windows or at high zoom, an open chat or Project panel now fills the whole area instead of squeezing the conversation and panel side by side
- In the My work filter bar, the Milestone, Project, Base and Head filters now show every value in the query, including excluded ones ("is not"), and removing one value no longer drops the others
- Install plugin in a repository's Code tab now finds plugin marketplace catalogs at the repository root and in .plugin/marketplace.json
- Keyboard focus now moves to the Automations heading when you use the breadcrumb to go back to the automations gallery, so focus is no longer lost and screen readers announce the page.
- Keyboard shortcuts such as Ctrl+F, Ctrl+W and Ctrl+B now work on Hindi and Thai keyboard layouts.
- MCP server badges in Customize no longer flip from Connected to "Connecting…" when you return to the page and a server is slow to reconnect.
- New automations and Side chats no longer fail when your saved default model is no longer available; they now start on the default model instead.
- On Windows, shutting down, restarting or signing out while the app is running no longer shows a "git.exe - Application Error" popup for each session worktree.
- Opening or switching back to a conversation with Mermaid diagrams no longer makes the conversation jump while the diagrams render again
- Plan and usage links in Settings > Accounts now tell screen readers that they open in a new browser tab
- Project Overview sections now stay collapsed or expanded when you switch to another Project and back
- Pull request and issue cards an agent publishes from a GitHub Enterprise Cloud data-residency (ghe.com) repository open in the browser instead of failing
- Pull request checks no longer appear empty when they only partially load or fail to load, and a Retry action is now available.
- Removed the distracting outline that could appear around the image viewer when opening an image preview
- Renaming a project no longer moves it to the top of the sidebar
- Renaming a repository session no longer moves it to the top of the sidebar or marks it as just updated
- Repository pickers in the New session composer and New automation dialog now find repositories when you search by owner or `owner/name`.
- Running /restart-session in a new Project no longer moves keyboard focus from the message box to the onboarding cards
- Saving an existing file from the editor now keeps its original permissions, so executable scripts stay executable instead of being reset to owner-only access.
- Screen readers and voice control now announce the Advanced filter condition buttons by the field, operator, and value shown on screen.
- Screen readers now announce that "See subscriptions" and "Open Copilot settings" on the onboarding screens open in a new browser tab.
- Screen readers now announce the "is" or "is not" operator on typed and date filters in the Pull requests, Issues and My work filter bars
- Screen readers now announce the number of results (or the empty state) after you search in Inbox and Sessions widgets
- Sending a prompt while a reply is running in a very long conversation does less work for every earlier turn.
- Splitting or moving a tab in the side panel now keeps keyboard focus on the moved tab instead of leaving it in the old pane or dropping it to the page body
- Starting a chat from Home on a remote environment such as WSL no longer fails when the selected model isn't available there; Home now lists the environment's own models and falls back to its default.
- Switching back to a conversation with a Mermaid diagram no longer makes the conversation jump after it first appears
- The agent now asks for your approval, showing the repository, title and body, before creating a GitHub issue in local sessions, including when tool permissions are set to Allow All or Assisted
- The Automations page no longer reports that automations couldn't be checked for repositories that have cloud automations turned off, such as public repositories you can't manage
- The Change theme button in Settings > General is no longer cut off in narrow windows or at high zoom levels
- The Changes view now keeps your place in the diff when you switch to another session and back
- The Chats group in the Sessions sidebar shows a + button on hover again, so you can start a new chat in one click.
- The Connection Lost screen now appears above Settings and other open dialogs, keeps keyboard focus on Try again, and returns focus to where you were when the connection comes back.
- The conversation timeline preview card now returns to the keyboard-selected prompt when the pointer leaves, instead of staying on the last prompt you hovered.
- The elapsed time on a chat's progress row now counts from when the running turn started, so a reloaded window or a chat opened in a new window no longer restarts at 0s.
- The file sidebar in the Files and Changes tabs no longer squeezes the file or diff view down to nothing in narrow or split panes
- The prompt composer no longer deletes a word typed directly in front of a pasted GitHub link when it converts the link into a reference chip
- The repository trust review dialog now always shows that instructions were cut off, even when the excerpt contains emoji.
- The taskbar and dock badge no longer counts hidden cloud workers that the sidebar does not list, and the dock menu no longer lists them
- The two number boxes in the Comments filter's "is between" option are now announced by screen readers as "Minimum" and "Maximum", and their placeholders are no longer cut off
- Unpinning a session from the sidebar with the keyboard no longer loses focus when the session's group is collapsed
- When sending a message fails in a remote or cloud session, the message and its attachments now return to the composer instead of disappearing.

## v1.2.0

### Highlights

- Continue cloud and Codespace sessions on your phone with a new "Open in" menu and GitHub mobile app QR code.
- Dictation now supports French, Spanish, and other languages via a downloadable multilingual voice model.
- GitHub Enterprise Server accounts can now be added from Settings → Accounts, with repositories, issues, and pull requests available.
- Filter Issues and Pull requests by custom fields, such as a GitHub Project's Size.
- Press Cmd+P while browsing a repository's code to search its files and folders on the current branch.

### Added

- Added an "Open in" menu for cloud and Codespace sessions with a GitHub mobile app option that shows a QR code to continue the session on your phone
- Dictation now supports French, Spanish, and other languages. Download the multilingual voice model in settings and choose Auto or a specific dictation language.
- GitHub Enterprise Server accounts can now be added from Settings → Accounts for everyone, with repositories, issues, and pull requests available
- Home now suggests the Slack MCP integration when Slack is installed, with an easy way to add or dismiss the suggestion.
- Issues and Pull requests can now be filtered by custom fields, such as a GitHub Project's Size, from the Add filter menu.
- PDFs now open inline in the file viewer and file tabs on macOS, instead of showing a "preview isn't available" message.
- Press Cmd+P while browsing a repository's code to search its files and folders on the current branch, or choose Go to file from the command palette.
- Project automations now support minute-precise daily and weekly schedules and custom cron schedules, so agents can schedule things like weekdays at 9:30 without creating app-wide automations
- Send an issue or pull request to an existing project from the command palette or the New session menu; the reference is added to the project's draft without being sent. Tab to chat in the command palette has been removed.
- Settings now has switches to turn the confirmation dialogs back on for deleting My work views, closing terminals, editing messages and retrying responses after choosing "Don't ask again"
- Use arrow keys to move between items in lists such as My Work issues and pull requests and Customize collections, with fewer Tab presses needed to get through them.

### Changed

- Clicking a GitHub pull request or issue link in the Browser Canvas now opens it in the app instead of loading github.com in the canvas, with an option in Browser options to turn this off
- Clicking a repository in the Sessions sidebar now expands or collapses its sessions, and a new book icon on hover opens the repository page
- Creating a repository with a name the owner already uses now explains that the name is taken and asks you to choose a different one.
- Custom sidebar sections now stay visible when Projects is collapsed, and the Projects list shows every project instead of hiding extras behind Show more
- Dropdowns now open over their trigger with the current choice aligned to the trigger's label, and submenus overlap their parent menu without animating
- Faster app launch with many sessions: sidebar groups that start collapsed no longer build their session rows until you open them
- High contrast now works with red, green, or blue-yellow Color filters in Settings → Accessibility. Preview and adjust lets you try combinations before applying them. Choose GitHub Dimmed as a dark-only palette in Settings → Themes. High contrast replaces the separate "Increase contrast" setting.
- Improved sidebar keyboard and screen reader navigation with consistent section headings, independent session trees, and a single visible focus outline per row
- In Pick & Polish, you can now drag in the browser preview to capture a screenshot region without holding Shift. Clicking still picks an element, and pressing Escape exits Pick & Polish.
- Pull request comment reply boxes now grow as you type, up to about 10 lines, instead of staying 2 lines tall
- Search fields across the app, including session search and the changed files filter, now show a themed clear button instead of the default browser one.
- Setup scripts for pull requests from forks no longer run automatically; you now approve them with a Run setup prompt, and they run with limited account credentials.
- Simplified the model-change notice in conversations to state only the model swap, removing the confusing "Reused from cache last turn" figure.
- Tab rows in every panel now share one design: tabs shrink evenly while keeping their names, show a close button on hover, and "+" opens a tab search instead of the "…" overflow menu
- The Home Slack suggestion now opens the Slack connector in Customize instead of the manual MCP server dialog.

### Fixed

- "Create and run" on a local automation now runs the automation you just created, not one created elsewhere at the same time.
- `.worktreeinclude` no longer copies files inside submodules or files already tracked by Git into new session worktrees, so submodule setup no longer fails and deleted files are not restored as untracked files
- A chat no longer keeps showing as failed in the sidebar after a turn error once its next turn has started
- A code block left unclosed at the end of a message no longer sends its fence label (such as `filename=b.ts`) as the first line of code
- A fullscreen Mermaid diagram now updates to the new colours when the system theme changes, without a false "Reload diagram" prompt or losing your zoom and pan.
- A local session whose plugin custom agent can't be loaded after a plugin update now offers "Continue with default agent" instead of staying unavailable
- A long answer typed into an agent question now stays readable as it wraps, instead of sliding under the fade at the bottom of the choices
- A pasted quote with several paragraphs or a list now keeps them apart when the message is sent with an attachment or reference, instead of running them together
- A plan task left in progress no longer keeps spinning in the plan and the Overview task list after the agent has finished working.
- A queued message's More options menu now closes when the queue changes, so a click can no longer land on Edit for a message that was just sent.
- A Side chat open in the right panel now comes back after reloading or restarting the app instead of staying stuck on "Resuming chat"
- A space before or after the search text in a My work filter picker (Label, Author, Assignee or Repository) no longer hides matching options or shows No results found
- Activating the Scroll to bottom button in a conversation now moves keyboard focus to the transcript, so a focus indicator stays visible and PageUp and the arrow keys keep scrolling
- Activating the updates bar in My work now moves keyboard focus to the first new item in Table view, instead of leaving nothing focused
- Active automation runs now show pending permission and approval requests instead of staying on "Loading run" before any messages arrive.
- Added a Try again button for local MCP servers that fail to start, so you can retry after fixing the problem without restarting the app or toggling the server
- Adding a local folder or repository that was previously hidden from the sidebar now shows it, instead of the new row briefly appearing and vanishing.
- Adding a repository's old folder after using Reconnect checkout now adds the folder as its own repository instead of reopening the moved one.
- Adding an MCP server from a repository no longer prefills an unresolved `${VERSION}` placeholder from the repository's template manifest, and falls back to the repository's remote server when available.
- After closing an issue with a different reason, the comment box now shows Reopen issue instead of Close issue
- After turning on Markdown source from the editor's right-click menu, the menu keeps keyboard focus and pressing Escape returns to the editor with the cursor where it was, instead of at the top of the text
- Agent merge no longer merges a pull request whose base changed after the merge check left it with no changes
- An error logged by an extension no longer dismisses pending permission prompts or questions, or marks a still-running session as stopped
- App-bundled skills that were deleted from disk are now restored when you re-check skills or relaunch the app
- Approving a plan that was already answered, for example by a coordinating session, now says the plan is no longer waiting for an answer instead of failing silently and switching the session to Autopilot
- Archiving a session along with its nested sessions now also archives the chats started from it, instead of leaving them loose under Chats.
- Archiving a session or removing a project with "Delete local files" now warns about new files inside submodules and nested repositories, even when your Git config sets `status.showUntrackedFiles = no`.
- Archiving a session with "Delete local files" no longer fails when its sparse-checkout worktree contains new files outside the checked-out directories
- Archiving or deleting the first session in the sidebar now moves keyboard focus to the next session instead of jumping to the Projects section.
- Arrow keys and Enter now edit the text of an image annotation comment instead of moving the comment box
- Automatically generated session names no longer show stray Markdown asterisks around the title
- Automation runs whose worker fails are now recorded as failed instead of succeeded
- Automations no longer list skills the agent cannot load because of a non-boolean user-invocable or disable-model-invocation value or a malformed allowed-tools value; they now show the reason instead.
- Automations now list skills with `---` in their descriptions correctly, and no longer offer skills that fail to load
- Automations with more than 100 runs now show their real run count, and links to older runs open instead of reporting the run as missing from history.
- Autopilot now approves read-only shell commands such as cat and grep on files in folders added to a session as sources, matching how file reads in those folders already work
- Azure DevOps canvas description and comment editors now include the complete formatting toolbar and compact Cancel/Save buttons
- Backslash-escaped Markdown links, such as `\[docs\](url)`, now stay literal text in the message box and in the sent message instead of turning into links with stray backslashes
- Canvases from installed plugins now show the plugin's own logo in Customize, Open Canvas, session menus, the sidebar and Canvas titles instead of a generic icon
- Changes counts and the default Changes view for sessions with an open pull request now reflect the pull request's branch diff instead of including large untracked workspace files
- Changing a repository setting no longer overwrites a committed .github/github-app.yml that you haven't accepted yet or that can't be parsed, such as one with merge-conflict markers.
- Chats started by another chat are now nested under that chat in the grouped sidebar's Chats group instead of appearing as a flat list.
- Checkbox items in menus now show the pointer cursor when the Show pointer on hover accessibility setting is on, like the other items in the same menu
- Choosing "is between" on a Comments filter now applies the range you enter instead of saving "is greater than"
- Choosing Update authorization for an account in Settings now keeps keyboard focus inside the Settings dialog
- Clicking Send now on a queued message while another message is still being sent now waits and sends it once the session is free, instead of failing with a raw error.
- Cloud session diff counts now include removed lines that start with `--` and added lines that start with `++`.
- Cmd/Ctrl-clicking a session link in a Markdown document in the editor now opens that session.
- Code blocks fenced with tildes (`~~~`) in the chat composer are now kept as code when pasted, recalled from history, or switched back from Markdown source, instead of being reformatted as Markdown.
- Code mixing Latin with Cyrillic or Greek text now stays aligned in the Changes view
- Command output containing backticks is now shown and copied exactly as printed, instead of being turned into inline code
- Comment box formatting toolbar no longer cuts off its list, indent and table buttons in narrow windows; buttons that don't fit now move into the "More formatting options" menu
- Copilot no longer disappears from Reviewers while its review request is still pending
- Create PR now comes back after pushing follow-up work on a session whose pull request has already merged
- Creating a repository in a personal account that your enterprise doesn't allow now explains the restriction and suggests choosing an organization as the owner, instead of showing a generic error.
- Creating a repository without a README no longer fails when Git has no user name or email configured
- Creating a worktree workspace no longer fails with "git-lfs is required" when a repository's .gitattributes only mentions Git LFS in commented-out lines
- Ctrl+B and Ctrl+U in the message composer no longer trigger both text formatting and app shortcuts on non-Latin keyboard layouts such as Russian, Ukrainian, Greek, and Hebrew
- Ctrl+C and Ctrl+Shift+C in the terminal now copy the selection instead of interrupting the running command on Russian, Greek, Hebrew and other non-Latin keyboard layouts
- Ctrl+letter keyboard shortcuts now work on Windows and Linux when the keyboard layout types a non-Latin script, such as Russian or Greek.
- Ctrl+Z and Ctrl+Y now undo and redo in the screenshot annotation editor on Windows and Linux with Russian, Greek and other non-Latin keyboard layouts.
- Custom headers on a model provider are now sent when browsing, refreshing, or testing its model catalog, so providers behind a gateway no longer fail with an "Invalid API key" error.
- Deleting a cloud session right after its environment stops or goes idle now waits and retries instead of failing with "Delete failed".
- Discarding a screenshot annotation in the browser preview now exits Pick & Polish instead of returning to pick mode.
- Discarding or sending a queued message just as it starts sending now says it was no longer in the queue, instead of a raw error
- Dismissing the usage warning above the message box with the keyboard now moves focus to the message box instead of dropping it.
- Dotted names such as `@app.route` or `@functools.lru_cache` in a conversation are no longer turned into links to unrelated GitHub profiles
- Draft "Pull request created" cards now show the draft icon instead of the green open pull request icon
- Each account's menu button in Settings > Accounts now has a distinct accessible name that includes the account, so screen reader and voice control users can tell them apart
- Editing a project automation's schedule no longer brings back Custom minutes you cancelled earlier when you switch from Hourly to Custom; Custom now starts from the saved schedule
- Emoji shortcodes written right after an @mention or issue reference, such as `thanks @octocat:tada:`, now render as emoji like on github.com
- Escaped Markdown in the chat message box, such as \# not a heading or \[ ] not a task, now stays plain text when you edit, switch Markdown source off, or restore a draft.
- F6 and Shift+F6 now cycle through all app regions while a notification toast is on screen.
- Failed automation runs keep showing as failed, with their error, after their session is archived or deleted
- Failed commits now show Git's explanation instead of "git command failed with no error output", such as when the only changes are inside a submodule.
- File edit previews in remote sessions no longer replace a single unchanged line with a "1 unchanged lines omitted" row; the line is shown instead.
- File mentions in earlier messages whose path contains a double-bracket segment, such as `app/[[...slug]]/page.tsx`, now show as one correct file pill that opens the full path.
- File reads that hit the size limit no longer show the truncation note as extra numbered lines, so the line range label and line numbers match what was read.
- Filtering logs by level in Health check now shows the full multi-line log entry instead of only its first line
- Find in a chat no longer counts or steps to matches inside Markdown link URLs that aren't shown, so match counts and highlights line up.
- Find in rendered Markdown no longer counts or steps to matches inside the source of a Mermaid diagram, so the match count and highlighted result agree with what is shown on screen.
- Find now announces its result count and "No results" to screen readers, including when stepping between matches.
- Find now opens collapsed details blocks in Markdown (chat replies, plans and files) so the current match is visible and highlighted.
- Fixed /agent selecting a custom agent marked user-invocable: false, which the agent list hides, when typed before a session starts
- Fixed /agent with no custom agents pointing at an agent list that isn't shown, and long notification titles overflowing the window or running under the close button
- Fixed /model in the classic composer opening the model picker instead of selecting a model by its exact ID when a provider model is named with that ID
- Fixed a "Could not manage plugins" error appearing on top of the administrator screen when your organization has turned off the GitHub Copilot app.
- Fixed a crash in Customize on older system WebViews when closing an MCP server's details or installing a new MCP server
- Fixed a crash when a Copilot CLI extension asks to read sensitive environment variables; the app now shows a permission prompt to share or decline them.
- Fixed a crash when PHP code blocks are highlighted in the prompt composer
- Fixed a crash when rendering markdown containing very large amounts of unfenced XML or deeply nested HTML
- Fixed a Customize plugin switch briefly snapping back to its old value while a toggle was still in progress.
- Fixed a doubled period in the approval prompt when a remote host's safety assessment reason already ends in punctuation
- Fixed a GitHub Sandbox connection timeout at session start showing as a worktree failure with a raw transport error; it now says the connection timed out and suggests checking your network, VPN, proxy or firewall before trying again
- Fixed a linked pull request comment scrolling out of view after nearby comments finished rendering.
- Fixed a new chat sometimes failing to start with "GitHub account changed during session startup" when a connected Azure DevOps account's sign-in was refreshed in the background
- Fixed a plugin switch in Customize sometimes flipping back off right after its toggle was confirmed.
- Fixed a question that an extension answered reappearing as waiting after the app reconnected, and keeping its session marked as waiting for input
- Fixed a renamed chat showing its old name again in the sidebar when the chat list refreshed at the same moment.
- Fixed a stale "Session unavailable" banner that stayed visible after answering a restored question and the session had already recovered
- Fixed Add server for a GitHub MCP server offering only the first endpoint or package of each server type
- Fixed Agent merge checking a workspace that has no pull request yet every 5 seconds instead of once a minute
- Fixed an error when rendering or copying messages containing tens of thousands of lines in a single paragraph
- Fixed Archive merged PRs in a Project Overview deleting an automation that runs in one of those sessions without asking first
- Fixed blank space accumulating in conversations above progress indicators such as "Resuming session" after hidden background tool calls.
- Fixed child sessions dropping out of Pinned when their pinned parent session is deleted; they now stay pinned in the parent's place.
- Fixed Ctrl+Shift+Tab (Previous tab) doing nothing while a terminal had focus, and typing a stray back-tab into the shell instead
- Fixed Customize not listing a skill added to a repository while the app was running until another part of the app reloaded the skills list
- Fixed Edit and rewind leaving the agent's new files behind and breaking the Changes panel in repositories with submodules when Git's submodule.recurse is on
- Fixed editing a cloud automation splitting a saved workflow name that contains a comma, which stopped the automation from running when that workflow failed
- Fixed empty projects in the sidebar sometimes showing "Loading sessions..." until the app was reloaded
- Fixed external links and MCP server sign-in opening File Explorer instead of the default browser on Windows.
- Fixed Find in a chat's Files tab searching the conversation instead of the open file
- Fixed GitHub sign-in errors showing the same message for every network failure, or a raw HTML error page, instead of the cause
- Fixed Home suggestion cards taking keyboard focus back from Quick Open or another control while the prompt was still filling
- Fixed in-place sessions ignoring a git workflow set in your own instructions, such as making every change on a new branch or in a worktree session and opening a pull request
- Fixed keyboard focus being lost when tabbing out of a sidebar session summary on older macOS versions.
- Fixed keyboard focus leaving the sidebar after archiving or deleting a session or chat from its menu
- Fixed large read-only Markdown files on Windows cutting off the leading digits of ordered list numbers from 1000 up.
- Fixed Linux desktop notifications dropping or reformatting code-like text such as `Vec<T>`, a < b or &lt; from the agent's reply
- Fixed long typing pauses while a large Mermaid diagram appears in a conversation
- Fixed Mermaid class diagrams drawing a class declared with :::css as two boxes, and ignoring annotations written before the class name, class labels and backtick-quoted class names
- Fixed Mermaid class diagrams dropping dashed links such as A .. B and A *.. B, and drawing an arrowhead on plain links such as A -- B
- Fixed Mermaid class diagrams showing attributes written as name: type, such as +name: string, with the name and type swapped
- Fixed Mermaid flowcharts dropping lengthened, circle, cross and invisible links, ignoring a node label given on a later line, misreading parallelogram shapes and drawing stray boxes for click and accTitle lines
- Fixed Mermaid state diagrams ignoring a state's description when it is written after the state's first transition, keeping only the first of repeated descriptions, and drawing a stray box for a composite state's description
- Fixed Mermaid XY charts showing quote marks in axis labels, splitting a quoted label that contains a comma, and dropping series that have a name
- Fixed missing spacing between sidebar sections when Pinned or Recent is collapsed
- Fixed old automation reports repeatedly appearing after the newest turn in an agent's conversation, and automation runs being wrongly reported as interrupted when the worker finished idle.
- Fixed onboarding ignoring a model provider save that waited more than 15 seconds on the keychain password prompt, which left the step stuck and made a retry add a duplicate provider
- Fixed pull requests not refreshing when their base branch has a ruleset that requires resolving secret scanning alerts, which left the pull request panel showing an outdated base branch, stack position and merge status
- Fixed pull requests opened from a completed automation run showing "No matching GitHub account" and a disabled Comment button in the Reviews tab
- Fixed refreshing an account's authorization sometimes staying on "Waiting for authorization..." after the browser sign-in had already succeeded
- Fixed Retry failing to start a new chat for up to 10 minutes after the Copilot account lookup failed at launch
- Fixed reusable worktree cleanup failing after a repository was moved and reconnected, which blocked removing the repository.
- Fixed screen readers not identifying the highlighted suggestion in the issue and pull request, session, file, emoji and user mention menus
- Fixed secret gists shared from a session or reply being named after only the text following the last slash in the session title
- Fixed sessions failing to resume with "Session unavailable" when their worktree was left on a detached HEAD.
- Fixed sessions failing to start on environments published by the Copilot CLI with a "config key `target` is not supported" error
- Fixed sessions that kept showing a running timer and Stop button after the app reconnected following a backend restart mid-reply; the session now returns to idle with Send available.
- Fixed sorting Manage sessions by Disk usage with more than 50 sessions leaving out large sessions beyond the 50 most recent, because their size was never measured
- Fixed spreadsheet data validation failing on workbooks with very large validation ranges, such as whole columns
- Fixed starting a side chat or resuming a session failing when its worktree's branch had changed or HEAD was detached
- Fixed the browser panel lagging behind or showing a doubled scrollbar while dragging the side panel divider with several busy sessions.
- Fixed the Changes diff numbering lines too low after each blank line, and leaving blank lines unnumbered, when git's diff.suppressBlankEmpty setting is on
- Fixed the chat composer moving a code block or paragraph out of a nested list item and adding an empty list item each time you switch out of Markdown source
- Fixed the chat composer moving a paragraph out of its list item when switching out of Markdown source or recalling a prompt.
- Fixed the Commit button staying on "Committing…" when a commit succeeds but the repository can't be read right afterwards: the button now comes back and a message says the commit landed but Git status couldn't be refreshed.
- Fixed the conversation scrollbar sometimes not appearing after late-loading content was added to the transcript
- Fixed the conversation shifting the text you were reading when older history loads above it.
- Fixed the first Project's repository picker staying on screen with an empty list, saying no repositories match, after you write in the composer instead
- Fixed the Make Copilot yours card covering the sidebar Settings and Share feedback buttons in narrow windows
- Fixed the message box losing focus after reviewing trust prompts, and closing a task tab now keeps focus on the chat and restores your cursor position in the draft
- Fixed the message composer moving a list item's paragraph out of its list when the next item follows directly, without a blank line in between.
- Fixed the Microsoft Foundry provider form erasing a typed API key when you re-select API key authentication or arrow between authentication options.
- Fixed the New automation dialog getting stuck in a saving state when an automation couldn't be saved; it now shows the error and lets you retry or cancel.
- Fixed the Pull requests and Issues tabs of a repository's pages being cut off in a narrow window or at high zoom, where the Issues tab could disappear entirely
- Fixed the scrollbar in the file viewer being sized for only part of a very large Markdown file, so dragging it to the bottom now reaches the end of the file
- Fixed the sidebar's multi-session selection not clearing when you click outside the selected sessions
- Fixed the Stop button disappearing when the window reloads while the agent is still working; the conversation now comes back still working, and the turn can be stopped.
- Fixed the Stop button staying on screen and the session appearing busy after taking back or discarding queued prompts
- Fixed the terminal staying blank after a failed start was retried, such as when renaming the session.
- Fixed the transcript jumping when you start editing a message in a session below the first row of the session grid; a message that is already on screen now stays where it is.
- Fixed the trigger details of cloud automations that run on both pull request comment types, which now read "Timeline comment, Review comment" instead of "Pull request comment timeline comment, review comment"
- Fixed the user menu's Theme > Make it yours item staying disabled when Settings was available, so it now opens the Themes settings.
- Fixed Windows automatic updates sometimes showing an unexpected uninstall confirmation instead of updating quietly
- Fixed Windows PowerShell terminals showing a script signature warning on startup when the execution policy is RemoteSigned
- Forked sessions whose files change before you first open them now offer Merge to parent.
- GitHub alerts written with mixed or lower-case markers such as `[!Note]` or `[!warning]` now render as callouts instead of plain quotes
- GitHub Enterprise Cloud sign-in now shows an inline error for invalid addresses (such as a username with an underscore, a wildcard, or a port) instead of failing after a network request.
- Going Back during onboarding no longer causes a later Back or Forward to jump to Home.
- High contrast mode no longer makes body text paler than Default mode in community themes
- High contrast mode no longer makes error, success, warning and accent-colored text harder to read than Default mode in community themes
- Holding the reasoning effort shortcut no longer queues repeated screen reader announcements that delay later announcements by over a minute.
- Images attached to pull request descriptions now load for private repositories when the repository is linked to a non-default GitHub account
- In a project added from a repository subfolder, file references in agent replies such as `package.json` or `src/routes.ts:12` now open the file in that subfolder instead of the repository root.
- In a repository's Code tab, opening another file while Find is open now starts at that file's first match instead of the previous file's match number.
- In a repository's settings, Cancel and Disable on the "remove the current spare" confirmation for reusable worktrees now return keyboard focus to the Keep one worktree ready switch, instead of sending it to the top of Settings.
- In an existing session, the model picker's Auto switch now says when no other models are available to switch to, instead of silently ignoring the click.
- In Assisted mode, sessions that an agent delegates work to now honor what you authorized in the parent session, so delegated work is no longer refused or left waiting on a prompt.
- In repository Settings > Scripts, pressing Escape on the remove confirmation or the add/edit script form now closes only that surface instead of the whole Settings dialog, and keyboard focus now moves to the right place after editing, saving, cancelling, adding or removing a script.
- In Settings > Accounts, canceling or retrying an account sign-in with the keyboard now keeps focus where you were, instead of sending it back to the top of Settings.
- In split diff view with Wrap lines off, scrolling sideways to read a long line no longer slides the other side's shorter lines out of view.
- Inline code at the start of pasted text or a restored draft no longer loses its backslashes in the composer
- Installed canvases now appear in the right panel's Canvas menu before you send your first prompt in a workspace, and picking one starts the session and opens it.
- Installing a canvas extension from a GitHub repository or folder whose name contains a dot, or from a repository with a long name, no longer fails with an extension name error
- Interrupted connector tasks now automatically resume after authentication recovers when the native runtime wrapper is disabled
- Issue and pull request sessions started by an agent now inherit the permission mode of the session that started them, instead of using your default for new sessions. While a repository is untrusted, Copilot asks before an agent in it starts another session.
- Keyboard focus and screen readers now reach the unavailable Create button in the New automation dialog and announce why it is unavailable
- Keyboard focus is no longer lost when an expanded composer panel, such as Background activity, closes on its own because its content went away
- Keyboard focus is no longer lost when editing, saving, or canceling a model provider in Settings.
- Keyboard focus now returns to the chat title after you rename a chat with Enter or Escape, instead of being lost.
- Keyboard shortcut keys shown in tooltips are readable again in the light high contrast theme
- Links that open in a new tab from pages in the browser canvas now work instead of doing nothing when clicked.
- Links to Markdown headings that contain superscripts, subscripts, fractions, or non-breaking spaces now scroll to the heading when written with the anchor GitHub generates.
- Local file paths and links in question cards from the agent can now be opened
- Locked issues and pull requests, including those in archived repositories, now show a notice instead of the comment box to people who can't comment on them
- Long code blocks in streaming replies no longer slow down and stutter as they grow
- Long file paths and names in confirmation dialogs, such as discarding changes to a file, now wrap inside the dialog instead of running past its edge
- Long sidebar session names now scroll on hover or keyboard focus right after you rename them, instead of staying cut off
- Long words in My work Board card titles now wrap within the card instead of being cut off mid-character at the card edge.
- Made the keyboard focus ring and focused text field outline easy to see on community themes where they were too faint against the background
- Made the keyboard highlight in the command palette, autocomplete menus and select panels easy to see on community themes where it was too faint
- Manage sessions now refreshes each session's disk usage when you open the page, so sessions that have grown show and sort by their current size.
- Manage sessions now shows a session's disk usage just under 1 MB or 1 GB as 1.0 MB or 1.0 GB instead of 1024 KB or 1024.0 MB
- Manage sessions now shows how many sessions exist when the list is limited to 50, with a Show all button to reveal older sessions.
- Markdown editor formatting toolbar buttons now show a tooltip naming each button on hover
- Markdown files saved with a UTF-8 byte order mark now show their frontmatter correctly in the preview and editor instead of as a horizontal rule and heading
- Markdown files that start with a byte order mark now render LaTeX display math written as \[ ... \] instead of showing it as plain bracketed text
- Markdown previews of files that start with a byte order mark now render GitHub alerts such as Note and Warning instead of showing them as plain quotes
- Marketplace and MCP server status icons are now announced by screen readers and reachable with the keyboard
- Menu buttons that are dimmed as unavailable, such as Browse… while skills are being found, no longer open their menu when clicked with the mouse
- Mermaid diagram group titles that are long or span multiple lines are no longer cut off or drawn over the group's contents
- Messages now stay bound to the chat they were written in, so a background selection change can no longer send them to a different chat, and Quick Open no longer restores an older chat over one you navigated to.
- Messages that include a GitHub issue or pull request link now keep their Markdown formatting (inline code, bold, italic, links, and code blocks) when sent to the agent.
- Multilingual dictation no longer inserts language markers such as `<es-ES>` into the preview or the prompt.
- Nested checklist items in the Markdown editor keep their indentation after deleting the first item in the list
- New files that aren't staged yet now show their added line count in the Changes view file header.
- New folder sessions no longer offer the Files action in the right panel before the workspace is ready, avoiding an unavailable Files view
- Numbered lists in the message box no longer cut off the first digit of long numbers, such as "1999."
- Numbered lists that start above 1 in a message with a reference, attachment, or element chip now keep their typed numbers instead of being renumbered from 1
- Numbered sub-steps pasted into the chat composer now keep their own numbering and are sent as a nested list instead of being renumbered
- Numbers, dates, IDs and words in pull request and issue text are no longer turned into broken commit links; only text that names a real commit is linked.
- On a touch screen, an issue artifact tab in a pull request no longer closes when you tap what looks like its icon; the close button now shows in the icon's place
- On Home, Refresh suggestions and Hide suggestions in the suggestion cards menu now keep keyboard focus on the new card in the same place or on the message box, instead of dropping it.
- On macOS, Ctrl+N and Ctrl+P now move the highlight in the composer's suggestion menus (slash commands, @ mentions, # references, and emoji)
- On macOS, Ctrl+P and Ctrl+N now move the caret between lines in a multi-line answer to an agent question, plan feedback, or permission prompt instead of jumping to an option.
- On Windows, the integrated terminal now respects a PowerShell execution policy set in your terminal profile with shortened switches such as -ex or -exec, instead of overriding it with Bypass.
- On Windows, when a plugin update or uninstall fails because another program is using the plugin's folder, the error now names the folder in use
- Open in Windows Terminal no longer runs part of a project folder name as a command when the name contains a semicolon
- Open URL from clipboard now opens the repository when the clipboard holds a GitHub clone URL ending in .git
- Opening a file from the Library's Folders view in a repository session now shows it in the Files tab, with keyboard focus moved there, instead of adding a background tab or a duplicate tab.
- Opening a large text file in a repository's Code tab no longer freezes the window on Windows, and line numbers stay aligned with their lines in file previews
- Opening a local session that is still working now loads its saved conversation history instead of showing only the live tail.
- Opening a pull request by link no longer shows "No GitHub repositories yet" when no repository has been added
- Opening a session link with a repository and a blank prompt now starts the session instead of doing nothing when you click Allow
- Opening and closing find in a conversation with many code blocks no longer briefly freezes the window.
- Opening License and Open Source Notices no longer freezes the app for a couple of seconds; the notices now appear right away and the dialog can be closed while they load
- Opening long sessions, including forked, rewound, and remote ones, no longer freezes the window for seconds.
- Pasted Markdown in the message box keeps bold, italic, strikethrough and inline code formatting when the formatted text wraps onto the next line.
- Pasting a GitHub repository link wrapped in quotes, bold, backticks, or trailing punctuation now detects the correct repository, and links inside other sites' URLs are no longer mistaken for GitHub links
- Pasting a sentence that ends in a repository link into the chat composer no longer deletes the period after the link
- Pasting or typing a quote that contains a code block in the chat composer now keeps the code block, instead of turning it into quoted text with literal backticks.
- People pickers (Author, Mentions, reviewers and assignees) no longer hide users the search found when their name has accents you did not type, or when you type their login with @
- Permission prompts that were waiting for an answer now reappear after the window reloads or reconnects, so sessions no longer get stuck waiting on an approval you can't see.
- Pinned sessions can now be reordered from the keyboard with Move up and Move down in the session's context menu
- Plugin marketplaces that never respond in Customize now show an error with Retry after about 95 seconds instead of loading for minutes, and stay settled when you reopen Customize
- Plugins installed from a local marketplace folder now appear in Customize > Installed, so you can turn them off or remove them.
- Plugins installed, updated or removed outside the app (for example with the Copilot CLI) now apply to chats that are already open, so their MCP tools are available without starting a new chat or relaunching.
- Plugins no longer briefly disappear from Customize and show Install again right after they finish installing.
- Plugins you installed yourself now stay enabled in Customize when your organization's policy requires other plugins
- Pressing Enter in Add GitHub repository now adds the highlighted repository after you open the destination picker.
- Pressing Enter on Reset zoom in a session's Insights timeline no longer drops keyboard focus; focus moves to Zoom in.
- Pressing Enter or Space on a diff gap's Expand up or Expand down button no longer loses keyboard focus when the gap is fully revealed.
- Pressing Enter or Space on Copy file path, Open file in a new tab, or Expand full file in a diff file header now runs the action instead of collapsing the file
- Pressing Esc to close an input method's candidate list while editing a comment or description no longer cancels the edit and discards your text.
- Pressing Esc to close the candidate list of a Japanese, Chinese or Korean input method no longer clears your Library search
- Pressing Esc to dismiss input method candidates (Japanese, Chinese, Korean) in the MCP server and model provider forms no longer cancels the form and discards what you typed
- Pressing Esc to dismiss input method candidates while writing a pull request review comment no longer closes the comment and discards what you typed
- Pressing Esc while typing a comment on a screenshot no longer discards the whole annotated image; it finishes the comment instead.
- Pressing Escape in a Model providers search picker with no results now closes only the picker instead of all of Settings
- Pressing Escape in the Add model or Edit model form in Settings > Model providers now cancels only that form instead of closing Settings, and keyboard focus returns to the button that opened it.
- Pressing Escape on a palette card in Settings > Themes and graphics no longer resets your palette to GitHub; it now just closes Settings.
- Pressing Escape on a Remove confirmation in Settings > Model providers now closes only the confirmation instead of all of Settings, and keyboard focus stays in place after Cancel or Remove.
- Pressing Escape on the "Keep one worktree ready" disable confirmation in repository settings now cancels only the confirmation instead of closing all of Settings
- Pressing Escape on the Remove account confirmation in Settings > Accounts now closes only the confirmation instead of all of Settings, and focus returns to the account's actions button.
- Pressing Escape to close an input method candidate list while answering the agent's question or filling in a form no longer skips the question or cancels the form
- Pressing Escape to close an input method's candidate list while editing a message no longer cancels the edit and discards your changes.
- Pressing Escape to close input method candidates while naming a view in My work, Issues, or Pull requests no longer cancels the editor and discards the view
- Pressing Escape to dismiss the "Copy to clipboard" tooltip on the sign-in device code no longer cancels sign-in
- Pressing Escape to dismiss the F6 navigation tip no longer moves keyboard focus to Settings when focus was elsewhere.
- Pressing Up or Down in a typed answer that wraps onto multiple lines now moves the cursor instead of selecting one of the agent's options, so Enter sends what you typed
- Previews of very large pasted text no longer end with a stray replacement character when the size limit cuts through a multi-byte character.
- Project automation titles now use the full available row width instead of being cut off early with an ellipsis
- Project unread indicators and open side panels are now preserved after restarting the app
- Questions the agent asks in the chat now render Markdown, so links are clickable and inline code is styled
- Queued messages are no longer sent while the Stop confirmation is open, so choosing Stop and discard after the reply finishes discards them instead of stopping the reply to one of them.
- Quick Open no longer lists the same pull request more than once, so other matching pull requests are no longer pushed out of the results
- Quitting no longer warns about a session whose only open prompt is a browser permission raised between turns
- Re-run and Cancel are no longer offered on GitHub Actions checks in repositories where you only have read access, avoiding a 403 error toast
- Read-only shell commands that follow symlinks into folders outside the working directory, such as `grep -R` or `find -L`, now ask for permission instead of being approved automatically.
- Recreating a session's worktree no longer discards unpushed commits on the session branch
- Recreating a session's worktree or retrying a failed worktree checkout now honors the repository's Worktree sparse-checkout setting instead of checking out every directory
- Removing a personal skill whose file changed while its Remove confirmation was open now explains what happened and lets you remove the latest version, instead of failing with a message about saving
- Renaming a session in Manage sessions now saves the typed name when you press Tab or click away, instead of discarding it
- Renaming a session, project or custom section from the sidebar with the keyboard now returns focus to its row instead of dropping it to the page
- Repositories cloned at a Windows drive root (such as D:\repo) are no longer labeled with a mangled drive path like D:/repo in the sidebar, repository pickers, Quick Open and the tray menu
- Repositories cloned over SSH on port 443 (ssh.github.com) are now recognized as GitHub repositories, so pull requests and repository settings work for them.
- Repository README files with long links or badge URLs now render as Markdown instead of plain text
- Repository Sandbox settings now save changes even when a listed folder no longer exists, and errors name the folder that couldn't be resolved
- Repository settings now show which skills couldn't be loaded and why, instead of silently omitting them or hiding the Skills section.
- Resetting the terminal font, palette, keyboard shortcuts, default branch prefix or storage location in Settings with the keyboard now keeps focus next to the setting instead of dropping it to the top of Settings.
- Restored the Close and Reopen pull request actions in the comment box of the tabbed pull request view.
- Restored timeline-only navigation in ordinary conversations, removing the extra history slider that appeared next to the timeline markers
- Returning to a long conversation that kept growing in the background now keeps you at the latest message instead of scrolling far above it.
- Review comments left on a whole file are no longer shown as comments on line 1 in the conversation, the Files view, or the Fix prompt.
- Review comments that span both removed and added lines now show the full range of changed lines in the pull request conversation
- Right-panel tab order is now remembered when you leave a session and come back
- Running /clear while a session is still answering now says to stop the response or wait for it to finish, instead of wrongly reporting that a clear is already queued.
- Running /restart-session while a session is still responding now says to stop the response or wait for it to finish, instead of wrongly reporting that a restart is already in progress.
- Saving a model provider no longer adds a provider without an API key when the system keychain rejects the key
- Saving a model's max prompt or output token limit with text that isn't a number now shows a validation error instead of silently removing the existing limit.
- Saving a skill in Customize no longer rewrites untouched lines of its SKILL.md with backslash escapes
- Saving a skill in Customize no longer rewrites untouched table rows, code fences or nested list items in its SKILL.md
- Saving an edited personal skill no longer doubles the backslashes in lines you didn't change, such as Windows paths and regex patterns.
- Saving an issue title no longer overwrites a rename made on GitHub while you were editing; the save is refused with a message instead
- Scoped npm package names like @tauri-apps/api in Markdown no longer link part of the name to an unrelated GitHub user.
- Screen readers name each issue and pull request comment's actions menu after the comment's author, instead of announcing every one as "More actions"
- Screen readers no longer announce an unnamed dialog and empty lists around composer suggestion menus (slash commands, skills, files, issues, pull requests, sessions, users and emoji)
- Screen readers no longer find a status message inside the My work and Dashboards tab lists; those lists now contain only their tabs
- Screen readers no longer read Markdown symbols and link URLs in the hidden "You said" and "Copilot said" headings of chat messages.
- Screen readers now announce a failed commit list load in the Changes panel immediately as an error, including what failed
- Screen readers now announce a heading and a named list for the Issues and Pull requests lists, so you can jump straight to the items.
- Screen readers now announce each Checks status bar segment in the pull request sidebar with its count (for example, "1 failed") instead of just "button".
- Screen readers now announce query suggestions and the highlighted option in the My work query filter and automation filter field
- Screen readers now announce the number of palettes found when you choose a family filter or clear filters in Settings > Themes and graphics.
- Screen readers now hear "No results found" once, instead of twice, when a Quick Open search matches nothing
- Screenshots the agent shows with Windows backslash paths in chats on remote Windows hosts now render instead of appearing as "image not shown"
- Searching Issues with an `is:pull-request` or `type:pull-request` qualifier no longer shows pull requests in the Issues list
- Selecting a commit in a pull request's Files tab no longer scrolls the selected-commit banner out of view
- Selecting text by dragging in the Markdown editor no longer reveals the Markdown source and shifts the text under the pointer.
- Selecting text in the chat no longer blanks or freezes an open pull request or browser preview panel beside it.
- Session names now keep your capitalization for words like MAI2, MCP, iOS, and GitHub instead of lowercasing them
- Setting up copilotd on WSL, an SSH host or this Linux machine now installs the GNU build when glibc is supported, even if a musl loader is also installed, so sessions there no longer fail to start
- Settings now shows the correct organization avatar for repositories hosted on GitHub Enterprise Cloud with data residency.
- Show boundaries between separate diff sections in patch output and review snippets.
- Showed one card per Office document in a response, instead of a card for every step that created, opened or showed the same file
- Sidebar session summaries no longer close when the pointer passes over them while keyboard focus is inside
- Signing in to an MCP server can now be retried right away after a failed authorization, instead of being blocked as already in progress.
- Slash commands that installed extensions register, such as /eval, now appear in the / menu on Home before you send the first message, and picking one runs it when the chat starts.
- Sorting by the Laugh and Confused reactions in My work now orders items by those reactions instead of leaving them newest first
- Sorting Sessions by a column such as disk usage now orders repository groups to match, instead of keeping them in manual order.
- Split tab panels now give each tab strip a distinct screen reader name (for example "Workspace tabs, pane 1 of 2")
- Starting a new session on a branch with a long name containing non-ASCII characters, such as Japanese, no longer fails with a "file name too long" error.
- Starting a session from Home with a link to a repository you haven't added yet no longer removes other links, issue references, or line breaks from your prompt.
- Static SVG images, such as default matplotlib charts and Rich terminal exports with web fonts, no longer fail to load in the canvas with an "active or remote content" error.
- Suggested changes in pull request review comments that use a longer code fence (for example, to include a code block) now show in full instead of being cut off at the first inner code block.
- Suggested changes that replace lines with blank lines or delete them are now shown in pull request review threads
- Switching back to a conversation now shows its Mermaid diagrams right away instead of briefly showing "Rendering diagram…" while each one is laid out again
- Switching to a model whose context window is smaller than the current conversation no longer fails with a "Model not changed" error. The change waits for your next message, which compacts the conversation and then switches the model. With Minimal verbosity, model changes now stay visible outside the collapsed "Worked for …" summary of a turn.
- Switching to a very long conversation from the sidebar is now fast instead of slowing down as the conversation's history grows.
- Symlinks to files inside the repository, such as CLAUDE.md pointing to AGENTS.md, now open in the Files tab and appear in the Files filter and @ file mentions
- Tab rows that overflow now show scroll arrows at the edges, and a regular mouse wheel scrolls them sideways, so every tab, such as the later views in My work, is reachable.
- Tabbing back through a running subagent's activity no longer snaps the panel to the bottom and scrolls the focused row off screen
- Task lists in rendered Markdown are now announced correctly by screen readers: links inside tasks are no longer reported as disabled, and each checkbox is named after its own task instead of its sub-tasks.
- Task status icons in the Plan tab are now vertically centered with the first line of their labels
- Task-list checkboxes in a pull request or issue description are now read-only when you don't have permission to edit it, instead of failing with a "Could not update task" error.
- Terminals in a project added from a repository subfolder now open in that subfolder, where its sessions run, instead of at the repository root.
- Text like `fe80::a:b:1`, `Foo::new::bar` and `1:100:2` is no longer turned into emoji in titles, comments, assistant replies, Markdown previews and labels, matching github.com
- The "Repository account needs attention" notification now names the affected project and appears once per project instead of stacking up on every background refresh.
- The "Session unavailable" reconnect error no longer stays on screen after a local session has recovered and is working again
- The "Set to status" filter for the "Issue status changed" automation trigger now shows status names instead of numeric IDs
- The "Usage blocked" and Copilot usage banners no longer appear in chats that use a model from your own provider.
- The Add provider button in Settings > Model providers is no longer cut off when the window is narrow or zoomed in
- The Automations page no longer shows an empty Skills section when you have no personal or repository skills
- The Automations skills list now includes skills kept in a repository's .claude/skills folder, and shows the copy the agent actually runs when names overlap
- The blue drop indicator now appears above document dialogs when dragging to reorder checklist items.
- The branch picker shows that it is loading while a branch search is in progress, instead of saying no branches matched, and says it could not load branches when the search fails
- The browser panel's address bar now explains why an address can't open (invalid URL, embedded username or password, or unsupported host characters) instead of always saying only http, https, and file URLs are allowed.
- The Cancel button in the Install plugin dialog now matches the size of the Install button beside it
- The Changes diff keeps its syntax highlighting when another file is saved, instead of briefly losing colours while unchanged files are re-highlighted
- The Changes diff no longer drops its syntax colours for as long after every save while a file is in view.
- The Changes diff no longer goes blank for a moment on every save while it is scrolled below its first rows
- The Changes panel now lists a branch's commits when git's log.showSignature setting is enabled and the branch contains signed commits
- The Commit button no longer saves an untracked nested Git repository as an empty submodule pointer. It now leaves the repository out, commits everything else, and shows a notice naming what was skipped.
- The conversation timeline in long conversations now starts at its normal height instead of appearing short and growing once the full history loads
- The Create PR button on project agent rows now appears for sessions with uncommitted changes without needing to open each session first.
- The file tree toggle now keeps a single name ("File tree") and reports whether it is on, so screen readers and voice control no longer see a different button after each press
- The GitHub Dimmed palette now appears when filtering palettes by family in dark mode
- The GitHub Enterprise Server address field now ignores leading whitespace on pasted addresses and shows a clear message when the address is missing https://.
- The health check now tells screen reader users when some checks need attention instead of announcing that all checks passed while GitHub auth or another check failed.
- The image preview now picks up images that finish loading while it is open, so Next and the arrow keys can reach them
- The Insights tab now counts `apply_patch` edits as Edit and agent tools like `create_session` as Agent instead of Other or Edit
- The Insights timeline axis now labels ticks with round elapsed times (0s, 1m, 2m…) instead of offsets skewed by the session's start time.
- The Issues tab is no longer shown on repositories that have issues disabled
- The message box now shows "Steer this session…" consistently while a session is running, both in the main conversation and in the side panel.
- The Plan panel now hides only the Todos list when tasks are tracked, instead of also hiding neighboring sections, and no longer leaves a stray empty heading or corrupts plan.md when editing the plan source.
- The pull request merge drawer no longer offers Re-run, Cancel, Ready for review or Convert to draft to viewers who don't have permission to use them.
- The Run button's "Configure in settings" and "Configure scripts" options now open repository settings at the Scripts section instead of the top of the page.
- The session reconnect notice now shows a clearly visible Retry now button and explains when automatic reconnection has stopped.
- The sidebar session summary is now reachable with the keyboard, even without links. Tab and Shift+Tab move in and out of it in order, and Escape closes it and returns focus to the session row.
- The sidebar's resize highlight is no longer partly washed out where the session list's scroll fades meet it
- The tray menu no longer says "Ready to merge" for pull requests still blocked on a required review or pending checks, and now shows the review status for approved and awaiting-review pull requests.
- The tray menu no longer shows an empty "Checks:" row when every pull request check was skipped or cancelled, and now counts skipped or neutral checks alongside passed ones
- Tray menu actions Create Pull Request, Fix Failed Checks and Resolve Comments no longer discard the text you typed in the session's composer; your draft is kept as the command's instructions instead.
- Triple-clicking a paragraph or code line in chat now selects it fully instead of being interrupted by the selection menu opening after the double-click
- Turning off a plugin in Customize no longer blocks other plugins’ switches, and disabling a plugin completes much faster.
- Typing `/agent` followed by a plugin agent's name as shown in the agent list (for example, `/agent Code Reviewer`) now selects that agent instead of reporting that no agent matches.
- Typing `type:issue` or `type:pr` in a repository's Pull requests or Issues query filter no longer mixes the other item type into the list.
- Typing a number with a comma, such as 1,000, into a cloud automation's AI credit limit now shows "Enter only digits and a decimal point" instead of a misleading out-of-range error.
- Typing at the start of a heading that follows the Todos list in Edit plan source no longer splits the line or saves the text as a separate paragraph
- Typing in Search settings no longer freezes the app for a second or more on each letter when you have many repositories
- Typing lowercase "not", "or" or "and" in the Issues and Pull requests query filter no longer turns them into search operators, so results match what you typed.
- Undo, Select all and Save shortcuts now work on Russian, Greek and other non-Latin keyboard layouts on Windows and Linux
- Untracked symbolic links no longer inflate the Changes line counts, and a link to a named pipe no longer freezes the Changes view.
- Web fetch rows now keep code in angle brackets, such as `<dialog>` or `Vec<T>`, in the page title instead of dropping it.
- When a hook blocks your prompt, the chat now shows a notice with the hook's reason instead of leaving the message looking sent with no reply.
- When a message fails to send because a session takes too long to resume, your text and attachments are now restored to the composer instead of being lost.
- When a model declines a request on content policy grounds and the session moves to a fallback model, the transcript now says why ("Content policy refusal. Model changed from … to …").
- When the agent moves or renames a file, the chat now shows it as "Move `<new name>`", opens the new path, and says "File renamed without changes" for a pure rename instead of showing an edit of the old file.
- When the agent renames a worktree session's branch to a name longer than 40 characters, the rename is now refused with a message so the agent can pick a shorter name, instead of silently cutting the branch name mid-word.

## v1.1.35

### Highlights

- Added a `/new` slash command that starts a fresh conversation, working like `/clear`.
- Selecting text in any pull request or issue comment now opens a menu with Copy, Quote reply, and Side chat.
- Context-limit errors now offer a Compact conversation or Review context usage button.
- Added personal instructions for Assisted approval in Sessions settings, so you can guide how tool requests are judged.
- The pull request sidebar now shows review and check progress counts, lets you jump to a reviewer's oldest unresolved comment, and adds Autofix to failed checks.

### Added

- Added a `/new` slash command that starts a fresh conversation, matching the Copilot CLI and working like `/clear`
- Added personal instructions for Assisted approval in Sessions settings, so you can guide how tool requests are judged. It is off by default and can be turned on in settings.
- Context-limit errors now offer a Compact conversation or Review context usage button, and the composer's usage popover can compact the conversation.
- On Linux, added a Graphics compatibility mode setting under Themes and graphics, and a one-time prompt that points to it when the app renders slowly.
- Selecting text in any pull request or issue comment now opens a menu with Copy, Quote reply, and Side chat, and Quote reply inserts the selected text into the reply box.

### Changed

- Expanding a large folder in the Files panel is about twice as fast
- Library list view thumbnails now show a scaled-down version of the tile preview, grouping by Source labels session files "Sessions" instead of "Posted", and the View options menu has more even spacing around its controls.
- Opening a pull request's merge panel now immediately refreshes checks, review comments, and merge status instead of waiting for the next periodic refresh.
- Removing a repository or folder now warns that its sessions, including ones started in Copilot CLI, are permanently deleted with their history.
- The pull request Commits tab now shows compact single-line commit rows with author avatars (names on hover) and short timestamps, with copy actions available from the options menu.
- The pull request sidebar now shows review and check progress counts, lets you click a reviewer to jump to their oldest unresolved comment, adds Autofix to individual failed checks, and no longer briefly shows "No checks" while checks are loading
- The repository trust prompt now names the repository it asks you to trust, including in the review dialog.
- You can now save more than ten custom views in My Work.

### Fixed

- "Add GitHub repository" now updates its suggestions when you add or remove an account, instead of showing the old list until restart.
- @-mentioning a file whose name contains a backslash on Linux or macOS now attaches the correct file instead of a nonexistent path
- A branch workspace whose branch is not checked out no longer switches to the conflicts view and shows another branch's merge conflicts from the same folder
- A chat or agent running on a remote host, such as a sandbox, can now open a terminal on that host from its side panel; the Terminal option was missing for chats without a repository
- A chat or session that delegated work to a child session is now notified when the app interrupts the child's turn, instead of waiting indefinitely.
- A child Agent opened from its project now shows a Background entry listing the background tasks it is running
- A Dynamic Workflow the agent starts now shows its composer pill even when the app misses the run's update event, instead of staying hidden until the session is reopened
- A local session no longer stays in the working state forever when its Copilot CLI process exits during a running tool call; the turn now ends as interrupted and the session offers to resume.
- A patch that edits the same file in more than one section now shows as one edit to that file, instead of counting the file twice and listing it twice
- A private plugin marketplace on GHE.com pinned to a branch or tag now uses your GitHub account to sign in, like the same marketplace without a branch, instead of asking Git for credentials
- A repository created from the onboarding Repositories step now appears in the list and is selected, instead of only showing up after restarting the app
- A repository that you color, rename, or reorder in the sidebar while it is still cloning now keeps its color, name, and position once the clone finishes
- A session created on a branch name you typed or picked keeps that name, instead of the agent being told to rename the branch before its first edit
- A session started from several My work items now uses the repository's current default branch instead of a stale one
- A session that reuses an earlier session's worktree no longer keeps that session's Bazel workspace link, so bazel query //... in a Bazel repository no longer fails loading packages from the old build
- Adding a project by cloning an SSH URL with a single-component path, such as git@git.example.com:widgets.git, now names the project and its folder after the repository instead of the whole URL
- Address comment and Address all comments no longer fail to send when a long review comment has an emoji at the truncation point
- Agent merge no longer merges pull requests that have no changed files
- Agent merge no longer sends a check-in to a session while background agents or attached shells it started are still running; it now waits until the session is idle.
- An agent that stages a pull request review comment from a session with no workspace, without naming the pull request session, now gets an error telling it which session to target instead of a success for a comment that never reaches the review panel.
- An answered agent question now keeps the choices it offered: expand the "Asked user" row to see them, including when autopilot answered for you.
- API keys entered for model providers are now saved without leading or trailing spaces, and a key containing only spaces is no longer accepted
- Archived Agents no longer appear with the red failed icon in session references and dispatched-Agent menus
- Archiving a session no longer loses its diff when an untracked file has a name starting with a colon, such as :memory:
- Archiving a session or removing a project whose files contain a nested Git repository now warns that the nested repository could not be preserved, instead of reporting that your uncommitted work was backed up.
- Artifacts saved by older versions of the app in a workspace can now be deleted instead of failing with an "artifact not found" error.
- At 200% zoom the first-run sign-in screen no longer prints Accessibility settings over the sign-in note, and its sign-in buttons wrap instead of being cut off in a narrow window
- Automations can no longer be saved with CRON syntax that Edit automation rejects (L, W, # or ?), so an automation the agent creates no longer opens with Save disabled; the error names the field to change
- Automations now refreshes its skill list when you open it and when you return to the app, so skills added to a project outside the app appear without restarting.
- Automations scheduled at several times a day or on several weekdays no longer have their first run delayed by up to 2 minutes
- Blank lines that Word saves in a document, including inside table cells, now show in the Word canvas instead of disappearing.
- Changed words are now highlighted when a single line longer than 1,000 characters is replaced in the chat diff
- Changing the base path on a connected SSH host now keeps the Reconnect action available, with a hint to reconnect, so the new path can be applied to the running connection.
- Changing the text of a Word table cell keeps its alignment, list and font formatting and the paragraphs before and after the ones it changes, instead of turning the cell into one plain paragraph
- Chat now shows "(image not shown)" when a reply references a local image the app can't load, instead of a broken-image icon or nothing at all
- Chats and Agents marked as unread from the sidebar now stay unread after restarting the app
- Checking a task-list checkbox in a pull request or issue description now updates the task you clicked, even when the description contains commented-out checklists, code blocks, or block quotes.
- Clicking an in-page Markdown link whose target contains an encoded line break now scrolls to the matching heading instead of failing silently
- Clicking Sign in on an MCP server while the app is quietly re-authenticating it no longer shows a false "login already in progress" error; the sign-in now starts once the background attempt finishes.
- Clicking the GitHub agent in the sidebar while it is still starting up now opens it instead of returning to Home
- Closing an image or video attachment preview now returns focus to the message box, so pressing Enter sends your prompt instead of reopening the attachment
- Code files in the right panel now keep their scroll position when you switch to another file tab and back
- Collapsing the last section of the sidebar when grouped by status no longer makes the sidebar jump.
- Connecting to another computer running an older version of Copilot now explains that it is incompatible and should be updated, instead of showing a raw protocol error
- Copilot CLI chats run in a second clone of a repository now appear under the project even when the repository name differs only in letter case.
- Copilot CLI sessions started in a Git repository with no remote, or a remote other than GitHub or Azure DevOps, now appear under the matching project when CLI session import is on
- Copying a Markdown link from a message you sent and pasting it into a GitHub comment no longer wraps the link twice
- Copying or quoting a selection that spans a code block in a conversation now keeps the code's language and no longer adds a stray language label or extra blank lines
- Creating a pull request from a session now stops with a clear message when the working tree has uncommitted changes, instead of silently leaving them out of the pull request
- Custom agents added to your agents folder while the app is running now appear in the agent picker and Default agent setting without restarting the app.
- Custom model providers can now declare that a model supports image input, so images returned by tools such as screenshots and image file views reach the model
- Deep links with a PR or issue number written as 1e3, 0x2a or 1.0 now show the invalid number message instead of offering to open a different pull request or issue
- Deleting a local session no longer fails with "Permission denied" when its worktree contains read-only directories, such as a Go module cache
- Deleting a row or column in an Excel workbook no longer removes pictures and shapes that start or end on it
- Deleting a shape from a PowerPoint deck now also removes its animations and unglues connectors attached to it, so a shape added afterwards no longer takes over the deleted shape's animation and arrows
- Deleting a slide from a PowerPoint deck now removes the slide, its speaker notes and pictures only it used from the saved file, instead of leaving them readable inside the file
- Deleting many cloud sessions at once no longer fails with a rate-limit error; deletions wait for the limit to reset and then finish on their own
- Deleting rows or columns in an Excel workbook no longer removes its charts or leaves them plotting the wrong cells, and chart references follow inserted and deleted rows and columns on every sheet
- Deleting rows or columns next to a cell note in an Excel workbook no longer fails the edit or saves the note's box off the sheet
- Deleting rows or columns of an Excel workbook with the agent now deletes the cell notes on them, instead of leaving each note on the cell that moved into its place
- Desktop notifications for agent activity and GitHub mentions no longer fail to appear when their text is cut off in the middle of an emoji
- Duplicating a PowerPoint slide now gives the copy its own charts, SmartArt and embedded objects, so editing a chart on one slide no longer changes it on the other
- Each app link confirmation now waits its full 3 seconds before Allow can be clicked, including a second link of the same kind that arrives right after the first
- Editing a plan's Markdown source now wraps long lines to the width of the plan panel, instead of requiring horizontal scrolling
- Editing a Word header or footer no longer adds a second one when the document writes its header or footer reference with an end tag, and the header and footer panel now shows the existing text for such documents
- Editing an Excel workbook keeps its Scenario Manager scenarios, custom views, consolidation settings and Watch Window cells instead of dropping them, and a custom view's filter and page breaks no longer end up on the sheet
- Editing an MCP server no longer rewrites a timeout that isn't a whole number of seconds, and the timeout field now accepts fractional seconds
- Editing the text of a Word header or footer keeps its alignment, paragraph style, border and font formatting instead of resetting it
- Excel cells no longer show escape codes such as _x000D_ in place of line breaks, and text written in that form keeps its meaning when the workbook is saved
- Excel combo charts no longer show as a plain column chart with the line series silently missing
- Excel COUNTIF, SUMIF and AVERAGEIF with a text criterion such as "<m" now count only text cells, so blank rows and numbers in the range no longer inflate the result
- Excel find and replace by the agent now reaches cells with partly formatted text, keeping their formatting, and matches accented letters regardless of case, so replacing café also changes CAFÉ
- Excel formulas now read text such as Nan, Inf or NaN as text, so COUNTIF and SUMIF match those names and arithmetic on that text gives #VALUE!
- Excel formulas the agent reads now treat a blank cell as FALSE when it is compared with TRUE or FALSE, and approximate MATCH and VLOOKUP skip blank cells
- Excel formulas using ROUND now round amounts like 1.005 up to 1.01, and give the value instead of #NUM! for very large digit counts
- Excel lookups with MATCH (exact) and VLOOKUP (FALSE) now treat * and ? in text as wildcards, so partial-name lookups no longer return #N/A
- Excel merges that would run past the last row or column of a sheet are now refused instead of saving a workbook other spreadsheet apps cannot fully load
- Excel tables now move, grow and shrink with their rows and columns when the agent inserts or deletes rows or columns, instead of staying over the old cells.
- Excel workbooks and sheets created by the agent now print with standard page margins instead of zero margins
- Excel workbooks made with openpyxl now show their charts in the Excel canvas, and saving them no longer removes their charts and pictures
- Excel workbooks no longer lose pictures, shapes and charts placed at a fixed position on the sheet when the agent saves them
- Excel workbooks with a malformed color value in their styles now open in the canvas instead of failing to load.
- Excel workbooks with icon-set conditional formatting (arrows, traffic lights, flags) now open instead of failing to load, and their conditional formats are kept when saving
- Existing installations now show dotfiles and dotfolders in the file tree by default, while preserving Git-ignored file visibility and the option to hide dotfiles again.
- Feedback and performance reports from Windows 11 now show the OS as Windows 11 instead of Windows 10.
- Files an agent publishes to the chat without a title are named by the title the document shows: HTML entities are decoded, a Markdown heading's closing # is dropped, a comment inside a code block is no longer taken as the heading, and long non-ASCII titles are no longer replaced by the file name
- Files with very long names (over about 218 characters) can now be attached, and files dropped together keep the order they were picked in.
- Files with Windows (CRLF) line endings can now be edited in the session diff instead of showing "File editing unavailable", and edits keep the file's CRLF line endings
- Find now searches the right-panel tab you switch to, instead of the panel you last clicked in that is now hidden behind it
- Fixed "Ready for review" being disabled in the merge drawer for draft pull requests opened from My work
- Fixed `/collect-debug-logs` rejecting a relative file path in Project chats; the archive is now written to the Project's folder.
- Fixed a canvas that opens automatically after you install it not appearing in the Canvases section of the sidebar.
- Fixed a crash on macOS when dragging a file into the app from a file dialog
- Fixed a GitHub comment link in an output opened from the Inbox opening the pull request or issue without scrolling to that comment
- Fixed a new MCP server starting out turned off when it reused the name of a server you had turned off and then removed
- Fixed a numbered step after an indented code block showing as a list while a reply streams, then as plain text once the chat is reopened
- Fixed a removed folder under Sessions reappearing after reconnecting or restarting when a remote host lists a session the app cannot open.
- Fixed a session switched to Autopilot while it was still planning stopping to ask for plan approval; the plan is now approved and the session keeps building on Autopilot.
- Fixed adding a column to a Word table that spans the page widening it past the right margin
- Fixed adding a repository on a remote host when its path ends in a slash: the folder is no longer reported as not found.
- Fixed adding, browsing, and updating plugin marketplaces failing with certificate errors on networks behind a TLS-inspecting proxy, even when Git was configured with the right certificate settings.
- Fixed agent questions that contain Markdown, such as a code block, showing as one line of raw Markdown in the conversation once answered; expanding the question now shows it formatted.
- Fixed an empty message bubble appearing between images that share one link or bold/italic wrapper in chat messages
- Fixed approving a repository's content stopping a conversation's session when another session was still starting on the same shared CLI, which left the conversation unusable until it was restarted; the session now keeps running and the approval applies once the CLI is free.
- Fixed background branch sync merging the base branch into a session's branch when the branch was created from the base and published without setting an upstream
- Fixed collection sessions failing to include a repository when two repositories in the collection would be given the same checkout folder name.
- Fixed commands an agent sends to a terminal in quick succession running together as one garbled command
- Fixed conversation history sometimes failing to load for WSL sessions adopted in bulk during discovery
- Fixed duplicated messages and tool calls appearing when reopening a remote session while a new turn starts streaming
- Fixed earlier conversation turns appearing twice in remote and sandbox sessions when you send a message right after the session reconnects.
- Fixed Excel agent edits past the last row or column of a sheet saving a workbook that would not reopen or that lost data
- Fixed Excel cells whose link text comes from a formula opening in the canvas as plain text, without their formula
- Fixed Excel cells with a line break showing up empty when their text is partly formatted or is a link
- Fixed Excel cells with rotated or vertical text appearing at the wrong angle in the canvas
- Fixed Excel conditional formats and data validations added by the agent landing on the wrong cells, or on no cells, when the range included the sheet name or was written in an unexpected form; such a range is now refused with a clear error
- Fixed Excel conditional formats that highlight cells containing, beginning or ending with a text being saved without that text, whether the agent added them or the workbook already had them
- Fixed Excel conditional formats that highlight values between or outside two numbers never highlighting in the canvas and losing their lower bound when the workbook was saved
- Fixed Excel COUNT not counting numbers typed as text or TRUE and FALSE passed directly as arguments
- Fixed Excel formatting by the agent that ran past the last row or column of a sheet being saved off the grid or reported as done without changing anything; it is now refused with an error naming the limit
- Fixed Excel formulas showing #VALUE! for amounts stored as text, such as $1,250, 8%, 1,500 or ($130), which are now read as numbers the way Excel does
- Fixed Excel formulas that turn a number into text, such as CONCATENATE, showing floating-point noise digits, so 3 x 4.35 now reads 13.05 instead of 13.049999999999999
- Fixed Excel previews failing on numbers with many decimal digits, and copying selected text from a conversation no longer errors on some selections
- Fixed Excel SUM, AVERAGE, MIN, MAX and PRODUCT formulas showing #VALUE! when an IF or INDEX passes on a cell that holds text, which they skip
- Fixed Excel SUMIF, SUMIFS, AVERAGEIF and AVERAGEIFS showing a number when a matching cell holds an error, so a total no longer hides a broken input
- Fixed Excel TRIM formulas removing tabs, line breaks and non-breaking spaces instead of only plain spaces
- Fixed file links in chat replies doing nothing when the link's definition sits inside a quote or a list, or its label wraps onto a second line
- Fixed file paths whose first folder name has a space, such as docs folder/readme.md, staying plain text in chat replies when the workspace file list was already loaded
- Fixed Find in Changes showing no match count or highlights after leaving a workspace and returning to it
- Fixed Git commands failing to launch on Windows when the system denies the app permission to manage the process
- Fixed links in Excel files to a sheet whose name contains an apostrophe or an exclamation mark doing nothing when opened
- Fixed local chat messages disappearing when sending failed. The message now returns to the composer with a "Message not sent" notification.
- Fixed Mermaid class diagrams dropping relationships written without spaces around the arrow, such as Animal<|--Dog, and dashed composition and aggregation links such as A ..o B
- Fixed Model providers hiding a failed catalog refresh: the catalog now says the refresh failed, and why, above the models it kept
- Fixed My work filters that list several labels or repositories with a quoted one, such as label:bug,"help wanted": the search no longer splits the quoted value, and changing the search text no longer drops or garbles the filter
- Fixed My work views whose query has a word with an apostrophe, such as can't is:pr, also appearing on the other tab and mixing issues with pull requests
- Fixed new chats being given an outdated AGENTS.md or other instruction file after you edited it while another chat in the same folder was open; each new chat now reads the current files.
- Fixed new sessions copying other sessions' `.worktreeinclude` files when the worktree location is set to inside the repository, which multiplied copied files and slowed session start.
- Fixed new worktree workspaces in large repositories ending up empty when background preparation of the next workspace overlapped with the current checkout
- Fixed one-line previews of agent messages dropping literal asterisks (such as `*.tmp` or `5 * 3`) and leaving a stray `)` after links whose URLs contain parentheses.
- Fixed PATH missing in sessions and the terminal for users whose login shell is dash or sh, so version-manager shims (mise, fnm) resolve correctly.
- Fixed PowerPoint decks with sections saving a section list that still named deleted slides, kept the old slide order or left new slides out after slide edits
- Fixed PowerPoint slides drawing the shapes of a flipped or rotated group as if the group were untouched, and flipped shapes mirroring their text
- Fixed PowerPoint tables with an empty cell saved in compact form: the row no longer shifts a column left, and text set in that cell is kept instead of being lost
- Fixed projects on a remote host such as WSL or a codespace naming a branch heads/v1 when a tag has the same name, and offering origin as a branch in the remote branch list.
- Fixed pull request reviews failing with "User can only have one pending review per pull request" after an interrupted submission left an empty pending review on GitHub; the review now submits, and a pending review that holds your draft comments is kept and explained instead of showing GitHub's raw error.
- Fixed review comments proposed by the agent being placed on the wrong line when a pull request adds a line starting with "++" or a patch file
- Fixed Save automation staying disabled after choosing a repository for an existing automation when only one environment can run it; that environment is now selected automatically, as it already is for new automations.
- Fixed sending a prompt failing after adding a session to the chat when the session title is long and has an emoji near the 120-character cut-off
- Fixed sends repeatedly failing with a "pre-send ping did not finish" error when the shared Copilot CLI process became unresponsive; the app now restarts it automatically and delivers your message without needing to relaunch
- Fixed sessions that fail to start showing as idle in the sidebar instead of failed
- Fixed sidebar colors and custom names being copied to every repository that shares the same name when migrating older saved preferences
- Fixed single-line text fields saving or submitting early when pressing Enter to confirm a Chinese, Japanese, or Korean input method candidate
- Fixed starting a session in a Git LFS repository failing with "git-lfs is not installed" when the login shell was slow to start at launch
- Fixed terminals showing a blank panel after returning to a session when the browser reclaimed the terminal's graphics context while you were on another page
- Fixed the agent's Word editing so links, pictures, lists, headers, footers and comments are saved correctly in documents whose relationships part is empty
- Fixed the branch picker for projects on remote hosts not finding an existing branch when you type its full name in a repository with many branches
- Fixed the branch picker for repositories whose remote isn't named "origin": it now lists that remote's branches instead of only the default branch, and Refresh fetches from it.
- Fixed the Changes view of a merge commit showing an extra - or + on lines that start with "- " or "+ ", such as Markdown list items.
- Fixed the conversation jumping away from your reading position when the first page of older history loads in a session with a short initial view.
- Fixed the CRON fields in new automations cutting off typed values after 13 characters, so longer lists like `0,10,20,30,40,50` can now be entered in full.
- Fixed the Files view hiding folders and files in a workspace when an unrelated .gitignore existed in a parent directory of the workspace.
- Fixed the Health check page presenting old results as current when Check again fails; it now says the refresh failed and when the shown results were last checked
- Fixed the linked issue picker on pull requests offering an issue again while its removal was still saving
- Fixed the merge action being disabled for pull requests that belong to an inferred stack
- Fixed the microphone test in Voice settings failing silently when the audio device can't start, and fixed rare crashes from relative-time and elapsed-time labels.
- Fixed the progress indicator briefly covering tool activity text while the conversation scrolls to follow live updates
- Fixed the Split right (Ctrl/Cmd+D) and Split down (Ctrl/Cmd+Shift+D) shortcuts doing nothing while a workspace's right panel was closed; they now open the panel and split its active tab.
- Fixed the Word canvas leaving out the space between paragraphs that turn contextual spacing off with the value off
- Fixed tool call labels showing a broken character, and the conversation timeline announcing one to screen readers, when an emoji fell exactly where a long label is shortened; the label now ends before the whole emoji.
- Fixed tool call output sizes and other file sizes just under a unit boundary showing as 1024.0 KB instead of 1.0 MB
- Fixed Windows paths containing spaces, such as `C:\Users\John Doe\.copilot`, losing a backslash when shown, copied or searched in agent replies.
- Fixed Word comments added by the agent showing their lines run together on one line
- Free space and Buffer in the context breakdown share one muted fill, and the hovered one switches to an emphasized grey so it stands out. The breakdown also supports arrow-key navigation.
- Holding Ctrl+Enter (Cmd+Enter on macOS) on the sign-in code step during first-run setup no longer opens a new browser tab for every key repeat
- Hovering a repository in the composer's Include repositories picker now shows the folder it attaches.
- Improved screen reader and keyboard accessibility in Customize: connection statuses and outcomes are announced, and keyboard focus is preserved when connecting connectors, installing or removing MCP servers, and toggling plugins.
- Improved screen reader support for searchable pickers, so repository, owner, filter, and pull request metadata buttons announce their full current value and required status
- Improved screen reader support so VoiceOver announces each item's position in the inbox sort menu, the sidebar New menu, the Back and Forward history menu, attachment context menus, and the Sessions actions menu
- In Manage sessions, Select all sessions is now disabled when only cloud sessions are listed, instead of staying clickable and doing nothing
- In the Excel canvas, dropdowns that take their options from cells now list those options, and data validation rules written as formulas no longer flag valid values
- In the PowerPoint canvas, a slide title or other placeholder that takes its place from the slide layout can now be moved, resized and rotated; these edits used to fail with an error and snap the shape back
- Inline notes the agent leaves on the diff now stay attached to their code when lines are added or removed above them
- Installing a skill from a folder no longer copies Finder .DS_Store files, and a ZIP no longer fails over .git or __MACOSX entries that are never installed
- Installing a skill from a pasted install command now finds the repository when the command starts with a slash command or a folder path, such as /plugin marketplace add owner/repo or a cd into a skills folder followed by git clone, instead of rejecting the paste
- Links in tool output no longer swallow a trailing JSON escape such as \r\n, so clicking them opens the correct page
- Links that create a session can now name a GitHub Enterprise host with the host parameter, so the app clones from that host instead of github.com and opens the session in the repository on that host
- Links to absolute local file paths in chats without a project now appear as plain text instead of looking clickable but doing nothing
- Links to GitHub pages such as review requests, assigned issues or Copilot agents now stay links in the chat composer instead of turning into a repository chip
- Links typed in bold, italic or strikethrough in the message composer are now sent with the correct URL instead of a broken link.
- Long lines in diffs shown in the conversation can now be read in full: a horizontal scrollbar appears under the diff when a line is wider than the card, and it can be dragged or focused and moved with the arrow keys.
- Making a list in a Word document whose relationships use single-quoted attributes no longer gives the list the same id as an existing link, which pointed that link at the list definitions and saved a file other tools refuse to open
- Making another GitHub account the default no longer stops running sessions or kills background shells and agents they started.
- Manual page breaks in Excel workbooks now move with their rows and columns when the agent inserts or deletes rows or columns, so pages still print split where they were set.
- Markdown files now show images next to the file when the link is percent-encoded (my%20pic.png), wrapped in angle brackets, has a title or a ?query, and read-only Markdown shows images whose names contain spaces or accented letters
- Markdown files saved with a byte order mark now preview with their title as a heading and their reference links pointing at the full address, and Attach to prompt sends the range that was selected instead of one character earlier
- Markdown files shared in a code block that contain their own code blocks now render and copy as a single code block in chat
- MCP servers that allow anonymous discovery but require OAuth for protected tools now show a Sign in prompt after an authentication failure, and custom HTTP/SSE servers can set a callback port and scopes.
- Mermaid diagram node labels are now readable when a diagram sets custom node fill colors, in both light and dark themes
- Mermaid ER diagrams now draw relationships that start with }o (zero or more) instead of silently dropping them and their entities
- Mermaid flowcharts and state diagrams with a self-loop next to a separate group of nodes now render in full instead of as a small cropped image
- Mermaid flowcharts no longer lose nodes, arrows or styles when a quoted label holds brackets, a label contains an apostrophe, or a classDef names several classes
- Mermaid flowcharts with arrows written without spaces (such as `A-->B`) and node ids containing hyphens or non-English characters now render correctly instead of as unconnected, mislabelled boxes
- Mermaid sequence diagrams now draw messages from participants whose names start with a block keyword, such as parser, optimizer or loopback; these messages used to disappear without an error
- Model picker context sizes and the session context gauge now use the selected tier's prompt allowance instead of adding the model's maximum output to it, so they match the context limit Copilot reports
- Model token limits entered in exponent notation (such as 1e6) are now saved correctly, and values that are not whole numbers above zero are rejected with an error instead of silently changing or removing the limit
- My Work filters can now find pull requests that request a review from a team: add the Team review requested filter and enter the team as org/team
- My Work now refreshes right away when the window comes back from being hidden, so pull requests no longer show stale state.
- Nested sessions in a folder of repositories using Current checkout now work in that folder instead of starting in an empty worktree folder.
- New Excel workbooks and PowerPoint decks are now dated when they are created, instead of 2006 or 2013, and new decks no longer name another person as their last editor or say they were generated by a library
- New repositories created by the app now start on the main branch instead of master, unless your Git config sets a default branch.
- New sessions that create a worktree no longer wait minutes behind slow background Git fetches
- Office canvas inspection no longer reports extra tables, tracked changes, formulas and links, so a Word document with one table is no longer described as having thousands of tables and tracked changes
- Old bundled Copilot CLI versions no longer pile up in the cache after app updates; unused versions are now cleaned up at startup while versions still in use are kept
- On Linux, "Show in ..." actions now name the file manager of KDE Plasma (Dolphin) and Xfce (Thunar) instead of always saying "Files"
- On Linux, launching the app again now brings back the hidden window when close to tray is enabled and a browser preview or canvas was open
- On macOS, a browser in a background chat no longer steals keyboard focus from the chat you're working in.
- On macOS, updating the app no longer leaves a second, unpinned Dock icon and keeps the running indicator on the pinned icon.
- On Windows, Copilot CLI chats now appear under their project even when the folder's drive letter differs in case (for example `c:\` vs `C:\`).
- On Windows, files the agent creates or edits in the session folder now show their short name and open from their card even when the folder path differs in letter case.
- On Windows, Open in > PowerShell and the built-in terminal now work for project paths containing typographic apostrophes, such as C:\Users\O’Brien\repo.
- On Windows, Open in now lists JetBrains IDEs installed with the JetBrains Toolbox App, not only those installed with the standalone installer
- On Windows, the app window no longer stays blank after its page crashes twice within 10 minutes; it reloads once the 10-minute recovery interval ends
- On Windows, the terminal no longer adds a stray `%` to the shell command when the Windows Terminal default profile's command line contains an unpaired `%`.
- On Windows, the terminal no longer drops empty quoted arguments from your default Windows Terminal profile's command line, so the shell starts with the right arguments.
- Opening a file from the session's files folder in a canvas now works on the first try when the agent refers to it as `files/notes.md` or by its full session path.
- Opening a file whose name contains a backslash on Linux or macOS from the Files panel now opens that file instead of a different path
- Opening a pull request from a fork whose repository name contains `..` or ends in `.lock` now sets up the branch to track the fork correctly.
- Opening the branch picker for a project whose local folder was moved or deleted now marks the checkout as missing and offers to reconnect or remove it, instead of showing a raw operating system error
- Opening tool details, such as a generated image's details, in the last reply no longer makes the conversation jump or lurch.
- Pasting a quote with several paragraphs or a list, such as one copied from a GitHub comment, now keeps its paragraphs and list items instead of running them together when the message is sent
- Pasting or dropping an image into a pull request review comment now uploads it, both when writing a new comment on the diff and when editing a pending one
- Pasting or dropping an image whose file name contains `$` characters into a comment no longer garbles the uploaded image markup
- Permission prompts for files outside the session's folders now offer to always allow those paths for the session, so approving one edit no longer means a new prompt for every later edit
- Personal skills are no longer listed twice in Customize when a non-Git folder below your home folder has been added.
- Plain-text (.txt) files now wrap long lines to the width of the pane in the file view, instead of requiring horizontal scrolling
- Plain-text Windows paths like C:\Users\Example\.copilot\_test\note.html now keep their backslashes in questions and assistant replies
- PowerPoint Replace now finds text in runs that start or end with a space, instead of skipping them while reporting success
- PowerPoint slides in the canvas now start a new line at each Shift+Enter line break instead of running the lines together, and the agent reads the breaks too
- PowerPoint slides that write bold, italic, shape flips, merged cells or table style options as true instead of 1 now show them in the canvas
- PowerPoint slides with an equation no longer show the equation twice, its picture and its text on top of each other
- PowerShell terminals no longer print a key handler error on startup when your profile binds Ctrl+Space, Alt+Space, Shift+Enter or Shift+End to a custom script block
- Pressing Ctrl+F (Cmd+F on macOS) with text selected in a file or in the Changes diff now fills an empty find box with that text, as it already did in the conversation
- Pressing Escape in the chat beside an open artifact now closes the artifact instead of stopping the running agent.
- Pressing Escape or a shortcut inside the Accessibility preferences dialog during onboarding no longer cancels or changes the setup step behind it.
- Pressing Escape to close the Keyboard shortcuts help while adding a model provider or MCP server in Settings no longer discards the half-filled form.
- Project Run, setup, and archive scripts can now use aliases defined in your ~/.zshrc or ~/.bashrc instead of failing with "command not found".
- Project skills with invalid frontmatter or a missing name are no longer silently dropped from the Automations Skills list; skills that cannot be loaded are shown with the reason
- Pull request checkouts now show correct ahead/behind counts against the pull request head and offer a safe Pull changes action instead of reporting stale counts.
- Pull request review comments staged by the agent on a line outside the diff now land on the nearest matching line instead of the first repeated copy, such as `}` or `return null;`, elsewhere in the file.
- Pull requests opened from a fork after pushing a session's branch without setting an upstream now appear on their session
- Pushing workflow file changes with an account authorized before the workflow scope was requested now explains which account to re-authorize via Update authorization, instead of showing a raw git rejection
- Question forms from Copilot and MCP servers now accept valid answers when a field's pattern uses Unicode letter classes or counts emoji, instead of showing "Must match the requested pattern."
- Question options no longer show duplicate letters or numbers when an agent labels its own choices (for example "A: …") alongside the prompt's own option keys
- Questions from the agent now size themselves to the conversation pane instead of the window, so in a tall window or a short pane they no longer cover the whole conversation or push the question out of view
- Quoting one of the app's own message tags in a chat message no longer deletes the quoted text or captions the message with a session name taken from it
- Quoting or copying a selected list with sub-items now keeps its nesting, numbering and spacing instead of flattening it
- Quoting selected plan text while a plan is awaiting review now puts the quote in the plan feedback field, focused and ready for a comment, instead of hiding it in the message box.
- Reauthorizing a signed-in GitHub account no longer interrupts sessions that are in the middle of a turn
- Reference chips in a list item nested four spaces deep no longer hide the rest of the line in chat replies
- Reference links whose label wraps onto a second line now render as links in large Markdown files, instead of as plain text in square brackets
- Remote sessions opened while the host is in Plan or Autopilot mode now show the correct mode in the composer instead of Interactive.
- Removed the duplicate progress spinner shown in the conversation while a subagent is running.
- Renaming an artifact saved by an earlier version of the app no longer fails with "artifact not found"
- Renaming an MCP server that is turned off no longer turns it back on
- Reopening the merge drawer while a merge is still in progress no longer offers an active Merge button that fails with a misleading "already merging" error
- Replacing text in a PowerPoint deck no longer turns curly quotes, dashes and accented letters elsewhere on the slide into codes like &#8217;
- Replies and messages written in Hebrew, Arabic, and other right-to-left languages now display right-to-left in the conversation, with right-aligned text and list bullets on the right.
- Repositories on GitHub Enterprise Server no longer show the logo of an unrelated github.com repository with the same owner and name.
- Repositories with no commits yet now show their real branch name (for example "main") instead of "No commits yet on main"
- Repository setup scripts now run as soon as a pull request session's workspace is ready, instead of waiting until the first turn finishes
- Restore origin now works when a Git URL rewrite rule, such as one that sends GitHub URLs over SSH, covers the repository's origin, so a session blocked by a mismatched origin can continue
- Restoring a session whose previous checkout is still waiting to be cleaned up after archiving now explains that a restart finishes the cleanup, instead of showing Git's "already exists" error
- Restoring an archived session whose worktree checkout never finished no longer shows every file in the repository as deleted
- Restoring an archived worktree session now brings its checkout back in the same folder it used before, even if the agent renamed the session's branch
- Run now picks up a new or edited package.json in a local session's repository without restarting the app
- Run scripts in PowerShell terminals no longer drop an environment variable's value when a colon or question mark follows it, such as "$COPILOT_WORKSPACE_NAME: starting"
- Run scripts whose command ends in a shell comment (for example `echo hi # note`) now run correctly instead of failing with a syntax error or never finishing.
- Running /review in a session on someone else's pull request now reviews it and marks issues worth raising instead of editing the contributor's code
- Saved session files mentioned in replies with a shortened path (for example `~/.copilot/session-state/e639271f.../files/.../walkthrough.mp4`) now appear as clickable file links that open the file.
- Saving a draft over a file that changed on disk no longer drops lines or scrambles text when both sides made the same edit, such as removing a blank line.
- Saving a Markdown file in the editor no longer removes the indentation from a code block at the start of a collapsible details section
- Saving a personal skill whose description or argument hint is just "-" no longer corrupts its SKILL.md or prevents the skill from being opened or removed.
- Saving an Excel workbook keeps the filter and sort applied with its filter buttons; before, the filter was dropped while the rows it hid stayed hidden
- Saving an Excel workbook no longer breaks hyperlinks whose address contains an ampersand or a quote, such as report links with several query parameters
- Saving an Excel workbook no longer removes a chart's data table or its chart-wide font
- Saving an Excel workbook no longer removes the alt text from pictures, shapes, and charts, or turns text boxes into plain shapes
- Saving an Excel workbook no longer turns data validations with a Warning or Information alert into ones that reject the value, and keeps hidden dropdowns hidden
- Saving an Excel workbook now keeps a chart's logarithmic scale, fixed axis limits, major and minor units and data-label number format instead of resetting them.
- Saving an Excel workbook now keeps cell indents, shrink to fit, right-to-left reading order, leading-apostrophe text and each cell's cell style instead of dropping them.
- Saving an Excel workbook now keeps each error value such as #N/A or #DIV/0! instead of turning it into #VALUE!.
- Saving an Excel workbook now keeps each table's custom totals formula, formats, applied filter and sort, and no longer extends the table's filter over its totals row
- Saving an Excel workbook now keeps its 1904 date system and its calculation and print settings, so dates no longer shift by four years after an edit
- Saving an Excel workbook now keeps its sparklines, the editable ranges of a protected sheet, ignored error checks and the Excel 2010 settings of conditional formats such as data bars, and moves them with their cells when the agent inserts or deletes rows or columns.
- Saving an Excel workbook now keeps the colours of single chart points and slices, trendlines and error bars instead of dropping them or giving every slice of a pie the same colour.
- Saving project settings with a value of just `-` (such as in Instructions or a script command) no longer corrupts the shared project settings file or makes a trusted repository untrusted
- Scheduled tasks now retry instead of failing right away when GitHub's identity service returns a temporary server error while the task's session starts
- Scheduled workflows the agent creates in a folder (non-Git) project no longer fail every run with a "Failed to read current branch" error
- Screen readers now announce each row's position (for example, "3 of 5") in the Sessions list right-click menu and the session grid's Open in… menu
- Searching a conversation with Find no longer freezes the app while a matching reply is still streaming; matches in that reply are highlighted once it finishes
- Searching Customize for a plugin by name now lists that plugin first in the results instead of behind plugins that only mention the term in their description
- Selecting a custom agent in a running session now switches the session to the model the agent declares, as the Copilot CLI does.
- Sessions in Plan mode no longer start another session or run a workflow automatically; these actions now follow your tool permission settings, which ask for permission by default.
- Sessions opened from an issue card in an agent's Sessions panel now appear nested under the session that offered them, and idle notifications reach that session.
- Sessions started from a pull request now link the follow-up pull request the agent opens on its own branch, instead of failing and showing only the original pull request.
- Sessions whose workspace checkout failed can now still report back to their coordinator and finish their task
- Settings > Environments no longer lists comment words from `Host` lines in `~/.ssh/config` as SSH hosts, and now lists hosts written as `Host=name`.
- Several icon-only buttons in the chat view, such as dismissing the usage warning, the attachment overflow menu, removing Library files, closing a background task, and the event subscription menu, now show a tooltip on hover and keyboard focus.
- Sharing an extension as a gist now stops with an error naming any empty file in the extension folder, instead of failing with an unhelpful GitHub 422 error
- Side chats now switch to the new account after a repository's account changes, instead of continuing to run as the previous account
- Signing in to a private plugin marketplace after a plugin install or browse failed now asks for organization SSO authorization when the organization requires it, instead of returning to the same Login prompt
- Skills from a newly installed or updated plugin now appear in the Home composer's / suggestions right away, without restarting the app
- Slash command and skill suggestions in the conversation composer now stay above an inline MCP App instead of being hidden under it, and clicking a suggestion picks it.
- SSH and WSL environments that already have a GitHub Enterprise Cloud (GHE.com) or Enterprise Server repository checked out now appear in the New Session environment picker and use that checkout.
- SSH remote hosts no longer accumulate leftover background Copilot processes after the app quits, the machine sleeps or the connection drops.
- Starting a new session no longer waits when a pull request workspace's checkout sync is stalled on a slow network
- Starting a new worktree session with a repository custom agent selected no longer fails with "Custom agent not found" while the worktree is still being checked out
- Starting a session in the current checkout on a different branch now explains when local changes would be overwritten, names the blocking files, and suggests next steps instead of showing a raw Git error
- Starting Fleet in a running session with attachments or file references now keeps your message and attachments and explains that Fleet cannot use them yet, instead of starting Fleet without them
- The "Trust this repository?" prompt now shows which repository it is asking about
- The /permissions, /allow-all-tools and /yolo slash commands now appear on the New page before you send your first message
- The agent can now edit Excel sheets whose name ends with a space, and no longer adds sheets with names other spreadsheet apps rename or drop
- The agent can now file issues in other repositories you've added to the app, even from projects without a linked GitHub account or linked to a different GitHub host, using the account linked to the target repository
- The All files tree now hides Git-ignored files whose names contain quotes or tabs, and SSH and WSL folders with a file name starting with a colon (such as `:!x.log`) now list correctly instead of failing.
- The browser address bar now opens localhost addresses with a query or fragment (such as localhost:3000#/settings) over http, and addresses on other sites whose path ends in .localhost over https
- The Changes view no longer shows Retry while changes are still loading, and Retry after an error can no longer be clicked repeatedly.
- The Changes view now shows the correct diff for files whose paths contain quotes, backslashes, tabs, or a folder name ending in " b".
- The Changes view now shows the removed lines, and counts them, for a file replaced by a symlink (or a symlink replaced by a file).
- The command palette in a chat now offers "Share extension as gist…" and "Install extension from gist/URL…", as it does in a workspace session
- The command palette now appears above an open artifact instead of opening hidden underneath it and capturing your typing
- The conversation no longer jumps to the bottom when a new session's first response finishes if you scrolled up to read earlier content.
- The diff view no longer slides away from the line you're reading when lines are added above it in the same file
- The License and Open Source Notices dialog now includes the license notices for the bundled GitHub CLI and Git
- The Mode picker now returns to the previous mode and shows a "Mode change failed" notification when switching a session's mode fails, instead of showing a mode the session isn't actually in.
- The model picker keeps your saved selection while a session resumes, shows a "Loading models…" item until choices arrive, and avoids guessing an Auto or Copilot Fusion tier before session history restores it.
- The model picker now shows discount badges and savings notes for promotions that have no end date.
- The My Work table no longer shows pull requests or issues from deleted accounts as authored by a GitHub user named "Unknown".
- The plan and the composer's Plan pill now update when a sub-agent marks a plan step done, instead of leaving the step spinning.
- The Plan tab now shows a plan at the same reading width before and after tasks are added, instead of a narrower column when there are no tasks yet.
- The play button at the top right of a session now shows a "Run" tooltip on hover even when no run script is configured, so it is clear what it does before you click it.
- The quit confirmation now fits inside the window when many sessions are running, with a scrollable session list and always-visible buttons, and long session names wrap instead of overflowing
- The repository link in project settings now opens the correct GitHub Enterprise host instead of github.com.
- The Run button now detects package.json scripts in files saved with a UTF-8 byte order mark, and correctly runs scripts whose names contain spaces or special characters
- The Run button now detects your project's scripts even when package.json has non-string entries under scripts, such as a "//" comment array.
- The Run terminal now detects a dev server address that is followed by a full stop (for example "Listening on http://127.0.0.1:3000."), so the browser panel opens for that run.
- The Run terminal now detects the address that Python's and PHP's built-in servers print only inside parentheses (for example "Serving HTTP on 127.0.0.1 port 8000 (http://127.0.0.1:8000/)"), so the browser panel opens for that run.
- The Sessions overview now names the remote host a session runs on in its Environment column, instead of labelling it Local, and the Environment filter can select sessions by remote host type
- The sidebar no longer takes over a narrow window: it is capped so the page beside it keeps its room, and returns to your chosen width when the window is wider again.
- The Sign in button and context menu item on an installed MCP server row no longer stay clickable while sign-in is already in progress
- The Skills list on the Automations page now includes skills stored in a repository's `.agents/skills` folder.
- The start-up error dialog now tells you when the app can't open its database because the disk is full, and asks you to free up space.
- The summary under a custom CRON automation schedule now names the times a step such as */45 or */5 hours actually runs at instead of claiming an even "every N" cadence, and the weekday range 0-7 reads Sunday through Saturday instead of Sunday through Sunday
- The usage ring in the prompt composer now shows the weekly limit's usage instead of 0% when only the weekly limit has been used.
- The Word canvas keeps the line spacing and the space before and after of condensed or expanded paragraphs instead of showing them with default spacing
- The worktree location Example now shows the right path for a custom template that climbs out of the home folder with .., instead of a relative path or no example
- Threaded comments in Excel workbooks now move with their cells when the agent inserts or deletes rows or columns, and are removed with a deleted row or column, instead of staying on the old cell.
- Ticking Reviewed in a pull request file's pinned header now collapses the file in place instead of jumping the view into the next file
- Typing a search or changing the sort in My work no longer splits a quoted label, milestone or assignee that contains a comma into two values
- Unpinning a session from the sidebar no longer scrolls the sidebar to the bottom of the list
- Updating a plugin while a session is running one of its extensions now restarts that extension, so a Canvas no longer stays on "Loading..." or shows the old version until the app is restarted
- URLs in code blocks now link to the full address shown, instead of a shortened one cut off at certain characters.
- Voice dictation now starts with a downloaded model even when the voice model catalog is temporarily rate limited
- When a reply stops because the model reached its output token limit, the conversation now says the response was cut off and suggests asking Copilot to continue.
- When loading a project's custom agents fails, the composer's Agent menu now stays available with a "Retry loading agents" option instead of disappearing.
- When the agent can't create a pull request because the repository's GitHub account can't see the repository, it now tells you how to fix it (choose an account with access in the repository's GitHub Account setting, or grant that account access) and can use your own GitHub CLI login if you ask it to
- When the agent names a range in an Excel workbook, a reference written with a leading = now points at the right cells instead of breaking every formula that uses the name, and names Excel does not allow, such as A1, Tax-Rate or a second Total in another letter case, are refused instead of saved
- When the agent reads a large Excel workbook, formulas near the end of the sheet, such as the last rows of a few-thousand-row running total, now get calculated instead of coming back blank or with an out-of-date value
- When the agent reads an Excel workbook, DATE formulas that roll into another month or year, such as the first day of next month in a December row or a month's last day with DATE(year,month+1,0), now give the date instead of #NUM!
- While the agent is working, pressing Escape with a slash command or mention menu open in the prompt box now only closes the menu instead of also stopping the agent; press Escape again to stop it
- With Minimal verbosity, an agent's earlier replies stay visible when background notifications wake it again before your next message, instead of folding into the "Worked for" summary
- With more than one account signed in, a session billed to one account no longer shows another account's "Usage blocked" organization budget banner, upgrade guidance or additional-usage budget
- With more than one account signed in, one account running out of requests no longer shows the "You've used all" banner in windows and sessions that another account bills
- With more than one GitHub account signed in, issues and pull requests from a repository that only a non-default account can see now open with that account, instead of failing as not found when the repository is not one of your projects
- Word documents keep lines split with Shift+Enter: the canvas shows them on separate lines, and editing the paragraph no longer moves its line breaks to the end
- Workspaces whose only uncommitted changes are intent-to-add files or files replaced by symlinks are no longer treated as clean, so the branch menu offers "Commit changes" and safety checks report uncommitted work.
- Worktree session setup now shows that it is waiting for other Git work in the project, and for how long, instead of appearing stuck on a finished fetch
- Worktree sessions started with an initial prompt now run the repository's Git post-checkout hook, matching sessions started without one.

## v1.1.34

### Highlights

- CSV and TSV files now open as a table with sticky headers and a Table/Source toggle in the file viewer.
- Drop files onto the sidebar "New" item to start a new session with them attached.
- Agent merge options are now available from the merge status button in pull request views.
- Resuming a session with a long history is much faster instead of taking tens of seconds to load.
- Large Mermaid diagrams no longer freeze the app while they render.

### Added

- Added a "Detach session" option to the context menu of chats nested under a workspace or another chat, so you can separate them from their parent without losing the conversation.
- Added a floating "Scroll to bottom" button to the full pull request Overview so you can jump to the latest activity and comment box.
- Agent merge options are now available from the merge status button in pull request views, so you can enable or configure Agent merge while reviewing the pull request.
- CSV and TSV files now open as a table with sticky headers and a Table/Source toggle in the file viewer
- Drop files onto the sidebar "New" item to start a new session with them attached.
- Markdown files with YAML frontmatter now show a source indicator in Live mode and a read-only table in Read mode.
- Pin or unpin several sidebar sessions at once from the context menu when multiple sessions are selected
- Plugin install links can now include a marketplace to add, so a single link and confirmation installs a plugin from a marketplace you haven't added yet.
- The Pinned section of the Project Overview now offers "Archive merged PRs" to archive pinned sessions whose pull requests have merged or closed.

### Changed

- Added and removed lines in diffs now have stronger background colors, making them easier to see in low-contrast themes.
- Agent merge action options stay visible and editable while it is off, and it can only be turned on once at least one action is selected.
- Checklist items now indent and outdent like regular bullet lists, and Markdown tasks can be reordered with their nested items by dragging the checkbox.
- Issue and pull request filters now show explicit Discard and Save buttons for unsaved changes, with a dropdown for Save as new view and Revert to default.
- Issue and pull request pages now show a responsive breadcrumb with the repository and section, which collapses into a menu at narrow widths and returns to the repository's list.
- Resuming a session whose WSL environment is disconnected now explains the connection problem and offers an Open environments action to reconnect, instead of showing a generic restore failure.
- Selecting another pull request from the stacked pull request menu now opens it as a tab in the current session instead of creating or switching sessions, the stack badge appears next to the pull request status, and referenced pull request Files tabs use the edge-to-edge diff layout.
- The image preview now behaves like a photo viewer: 100% shows the image's real pixels, zoom follows the pointer, and keyboard focus stays inside the preview until you close it.
- The pull request reviewer picker now shows each reviewer's review state inline and offers a re-request review action on each eligible reviewer row.
- The tray menu now shows your five most recently active Projects, and "New Project" appears next to "Create Session" and "New Chat".
- Try the Pele renderer for Mermaid diagrams by enabling Pele diagrams in Experimental settings
- Very large Markdown files now show a notice with a Load file button instead of loading automatically, keeping the app responsive until you choose to open them.
- Your own account now appears first in assignee pickers and people filters when the search box is empty.

### Fixed

- A newer update now replaces the existing "Ready to update" notification instead of showing a second one alongside it
- A session whose worktree Git has been pointed at another folder (core.worktree) now says so and names the setting, instead of a false "Worktree missing", and resumes on Retry once the setting is removed. Recovery messages describe the actual problem, offer Recreate worktree only when a worktree's folder is gone, offer Show in file manager otherwise, and no longer leave a stray divider over the message.
- Adding a large plugin marketplace no longer fails with a timeout while its repository is still cloning
- Adding an SSH environment no longer fails when the remote user's login shell is fish, tcsh, or another non-POSIX shell
- After creation, new local worktrees no longer wait for unrelated background Git fetches during the final readiness handoff.
- After removing a repository's linked account, Settings and the sidebar now show the repository as disconnected and let you select the remaining account to relink it.
- Agent merge no longer repeatedly re-prompts a session after its Copilot quota is exhausted; it now pauses and shows a message until you send a message or quota is available again.
- Agent merge now pauses with a single notice when a session's workspace folder is missing, instead of retrying in a loop, and resumes automatically once the folder is back.
- Agent merge now stays on when GitHub rejects a merge because required checks or rules are not yet satisfied, and merges the pull request once it becomes ready.
- Archiving a session no longer waits for its checkout's files to be deleted, so archiving sessions with large checkouts finishes promptly instead of hanging for many minutes
- Connecting over SSH on Windows no longer opens a visible console window that could disconnect the session if closed
- Connector sign-in warnings in the conversation now point to Customize > Installed > MCP, and the action button opens the installed MCP list instead of the removed Connectors page
- Copilot usage percentages now refresh hourly and when you return to a window that has been open for a while, instead of appearing stuck.
- Copy path on files in a session's generated-file tree now copies the full absolute path instead of a relative one
- Copying a sent prompt now includes the full text of any large pasted content instead of just its label
- Creating a pull request from a session started from an issue no longer adds a closing reference when the description already links the issue (for example with "Relates to"), so partial work doesn't close the issue on merge
- Edit and Retry are no longer offered on a prompt while its session is still starting or busy, avoiding a "session not found" error.
- Editing a Markdown file no longer rewrites untouched paragraphs where a bold span crosses a line break and the closing line also uses underscore emphasis.
- Edits you make to a voice dictation transcript while recording are now preserved when speech recognition updates or when you confirm the recording
- Existing sessions now pick up updated model provider credentials after you save them, without needing to switch models.
- Fixed a crash in the file editor when clicking a line containing only a stray carriage return in files with mixed line endings.
- Fixed a false "session creation failed" error appearing when a new workspace took more than five minutes to finish setting up
- Fixed a message typed while a new chat is still starting being silently dropped; it's now accepted immediately and delivered once the chat is ready.
- Fixed a startup crash on Linux when no system tray library is available, and a crash when opening spreadsheets with circular named-range references, which now show a #CYCLE! error.
- Fixed agents added by plugins sometimes disappearing from a session's agent picker shortly after the session opened.
- Fixed bold or italic text that ends right before a backslash-escaped character showing stray asterisks in the Markdown editor and being rewritten with escaped asterisks when the file was saved.
- Fixed browser previews on Windows landing in the wrong place or staying misplaced after resizing or maximizing the window
- Fixed crashes when opening a terminal with non-Unicode environment variables and when loading spinners with an invalid document timeline
- Fixed edits in Settings, such as custom instructions, being discarded when the app was quit, restarted, or closed while the field was still focused; they are now saved before the app shuts down.
- Fixed first-run GitHub Enterprise Cloud sign-in leaving no visible way back when the device-code request fails (for example, a mistyped address); a Cancel button now returns you to the welcome screen
- Fixed GitHub issue and pull request links in cloud automation run transcripts not opening when clicked.
- Fixed long URLs in a narrow terminal pane being truncated, opened, and linked only up to the first line when a program wraps its output at the pane edge.
- Fixed long-running subagent tasks being interrupted when the session appeared unresponsive
- Fixed low-contrast keyboard shortcut labels on buttons, making them easier to read.
- Fixed middle-click in the prompt composer on Linux sometimes pasting the clipboard instead of the primary selection.
- Fixed multi-line LaTeX display formulas (delimited by \[ ... \]) rendering their first lines as a large heading instead of math when one of their lines held only = or -.
- Fixed new sessions sometimes taking up to a minute to start on large repositories while a background branch refresh was running.
- Fixed page content in the right-panel browser stretching or squeezing while dragging the panel divider
- Fixed pressing Enter in the Markdown document editor on macOS sometimes leaving further typing on the previous line
- Fixed pull request view tabs being clipped at the top in the session Pull requests panel at narrow widths
- Fixed Pull Requests becoming unresponsive when reopening a saved location without filters
- Fixed removing a plugin marketplace making the app re-read installed plugins, skills, agents, MCP servers and marketplaces twice; each list is now read once.
- Fixed sessions created by an agent losing their requested model, reasoning effort and context tier when the session had to be started again after its first start failed.
- Fixed slash commands that depend on the model, such as /rubber-duck, staying unavailable in a resumed local session when the command list loaded before the model list; the command list is now refreshed once the model list is ready.
- Fixed starting a new session from Home for a collection project, which previously failed because a nonexistent branch was submitted for every repository.
- Fixed the Browser canvas and extension canvases being misplaced on macOS after maximizing or restoring the window
- Fixed the commit list showing "Retry commits" instead of loading when a local worktree is still being set up.
- Fixed the pull request description editor losing your scroll position and cursor when a dropped video finishes uploading
- Large Mermaid diagrams no longer freeze the app while they render
- Long session titles no longer stretch the macOS Dock menu; labels are now shortened to a single line with an ellipsis.
- Merged pull requests whose base branch was deleted can now be opened as a session instead of failing with "Session: Unavailable"
- Mermaid block diagrams now render instead of failing with an "Unsupported color format" error
- Messages sent to Copilot while it is working are no longer lost if the app quits or the session restarts before they are delivered; they are restored to the composer.
- New sessions that create a worktree start faster, no longer waiting on unrelated background Git fetches for data that is already local
- Pasting a pull request URL into Create from now shows the matching pull request, with its number and title, before offering environment choices.
- Plugin marketplaces now show the actual error when a refresh fails after signing in, instead of repeatedly offering Login.
- Pressing Ctrl+P (Cmd+P on macOS) in a session's Files tab now opens Go to file over that tab's files instead of the print dialog.
- Pressing Ctrl+Shift+Tab to go to the previous tab while typing in the message box no longer also changes the agent mode or exits shell mode.
- Pressing Enter in "New session from…" now starts the session after you pick a pull request or issue, instead of requiring a click.
- Pull requests opened as tabs in a session now show the merge status button, and the merge drawer no longer offers "Fix failing checks" when there is no session to send the fix to.
- Removing a marketplace that needs sign-in from Customize > Plugins now asks you to confirm uninstalling its plugins instead of doing nothing
- Reopening an unsaved inline diff edit no longer shows an extra line or lets typing change hidden code below it when the draft removed or joined the last lines of a visible block.
- Resuming a session with a long history is much faster instead of taking tens of seconds to load
- Retry and Restart session on the "Failed to restore session" screen can now be clicked while a session is still loading, so sessions no longer get stuck after a restore timeout
- Right-clicking selected text in a side question answer now offers Copy
- Running subagent progress now shows friendly connector and tool names instead of internal MCP routing names
- Saving a Markdown file in the editor no longer turns untouched lines such as `&#35; not a heading` or a `***` rule under a paragraph into headings, lists, quotes or links
- Selected dividers in the Markdown editor now show a visible outline, so focus no longer appears lost when you click or arrow onto one.
- Sessions no longer show as "Needs input" while a restored question is still being recovered; they show as working until the question can be answered.
- Sessions started from a branch in the Create from picker are now titled from their first prompt instead of keeping the branch name
- Sessions that failed to start or resume now show a failed status and the error reason in a project's Overview under Needs input.
- Sessions with a known pull request now keep their pull request icon in the sidebar even when the session failed to resume or its checkout is missing or being rebuilt
- Starting or resuming a session no longer shows a "Copilot sessions are unavailable" error when the machine is heavily loaded and the health check is slow to respond.
- Streamed answers no longer show an extra paragraph break when a line such as `$$ E = mc^2 $$` or `#1234` arrives in pieces
- Submit review is now available on pull requests authored by Copilot or GitHub Actions, and when reviewing contributors' pull requests with local changes
- Tasks that depend on several prerequisites now appear after all of their prerequisites in the task list instead of under just one of them.
- The @ file picker in new sessions now lists files inside nested Git repositories and submodules instead of showing them as a single folder.
- The /chronicle commands can now be picked from the slash command list when writing the prompt of a local automation.
- The agent picker now shows an error message when the runtime refuses to switch or clear the agent, instead of silently doing nothing.
- The merge drawer no longer shows a misleading push-denied warning for pull requests from a fork you can write to into a repository where you only have read access
- The palette search in Settings → Themes now uses a clear button that matches the selected theme instead of the native one.
- The pending-review badge in comment headers no longer wraps onto two lines when the file path is long
- The quit confirmation now correctly warns when an agent session is waiting for your response, such as a permission prompt or plan approval, instead of allowing the app to close silently.
- The session title menu now keeps environment status on one line, shows a clear "Reconnecting" status instead of conflicting states, and uses "Environment" consistently.
- The side panel's top-right open/close toggle now stays available when the panel is maximized, so you can close it directly.
- Typing @ in a brand-new chat before sending a message now shows a message explaining that files will be available after the chat starts, instead of showing nothing.
- Very tall images shown by the View tool now display a readable, top-cropped preview instead of shrinking into an unreadable strip
- Voice dictation now inserts the transcript at the caret when it sits on a blank first line of a paragraph, instead of misplacing text and selecting the paragraph break
- When you hit a global rate limit, the prompt no longer offers to switch to auto model, since that action can't clear the limit.

## v1.1.33

### Highlights

- Cloud automation forms now have a Suggest tools button that adds tools based on your instructions while keeping your existing selections.
- New cloud automations now require write access to trigger by default, and the automation editor respects the repository's read-access and trigger-scoped write policies.
- New sessions for enterprise-managed Copilot accounts now show the managed default model in the model picker before you send your first prompt.
- Resuming a session no longer hangs when remote session setup fails; it now falls back to resuming locally.

### Added

- Cloud automation forms now have a Suggest tools button that adds tools based on your instructions while keeping your existing selections.

### Fixed

- New cloud automations now require write access to trigger by default, and the automation editor respects the repository's read-access and trigger-scoped write policies, fixing save errors when those policies are enforced.
- New sessions for enterprise-managed Copilot accounts now show the managed default model in the model picker before you send your first prompt.
- Resuming a session no longer hangs when remote session setup fails; it now falls back to resuming locally

## v1.1.31

### Highlights

- Assisted approvals is now available to everyone, approving requests an automatic safety check deems safe and prompting you otherwise.
- Select multiple sessions in an agent's Overview tab, then archive, delete, mark as read, or open them in a grid together.
- Edit a whole file directly from the All changes or Uncommitted changes diff.
- WSL hosts are now enabled by default on Windows, letting you discover WSL distributions and create sessions inside them.
- The app now runs sessions on the native runtime by default for everyone.

### Added

- Added an opt-in "Include Agent merge" setting under Settings > Sessions > Keep awake to keep your computer awake while Agent merge monitors pull requests
- Assisted approvals is now available to everyone. Assisted mode approves requests an automatic safety check deems safe and prompts you otherwise. You can turn it off in Settings.
- Edit a whole file directly from the All changes or Uncommitted changes diff.
- On macOS and Linux, the health check now warns when known Copilot configuration or runtime state files, or their directories, belong to another user and lists the affected paths without changing any files.
- Project settings now show a read-only Plugins section listing the plugins and marketplaces that apply to a project, and indicate when the repository must be trusted first.
- Right-click an automation to view its last run's session directly with the new View last session menu item
- Searching the command palette now finds your canvases directly by name, description, or extension, and searching within Open canvas highlights the matching canvas instead of New canvas
- Select multiple sessions in an agent's Overview tab with Cmd/Ctrl-click or Shift-click, then archive, delete, mark as read, or open them in a grid together from the context menu
- The browser preview toolbar now includes an options menu with hard reload, page zoom, and Find in Page (macOS and Windows).
- WSL hosts are now enabled by default on Windows, letting you discover WSL distributions and create sessions inside them.

### Changed

- Approve all now appears greyed out with an explanation when your organization's policy restricts it.
- Cleaned up the session menu: the redundant "Folder session" label is gone, and multiple checkout paths now appear in a Checkouts submenu with copy-path actions.
- Cloud sessions now show a clickable Cloud row in the session title menu that opens the session on GitHub, and the cloud icon is part of the title click target.
- Conversations now show a "New" divider marking activity that arrived while you were away, in all chats and sessions, not just Agent child sessions.
- Issue and pull request links in a session's right-panel details now open in another tab within the session instead of the system browser
- Issue sessions now show your prompt and live setup progress in the conversation while they start, instead of a separate "Starting issue session" screen.
- Model-change notices in the conversation are now a single line showing both the previous and new model, instead of a collapsible row that hid the previous model.
- New cloud automations now start with no optional tools selected, so tool access is an explicit choice.
- Overview rows now show a brief green completed ring when all of an agent's todos finish, and pending todos in the Tasks list appear quieter than started ones
- Overview rows now show the agent's current todo or a one-line summary of its latest response instead of the raw tail of its last message
- Pasted-text and quoted-message pills now open a scrollable, selectable preview with Copy and Close controls, instead of opening an editor tab.
- Persistent Agents are now called Projects, and the old projects are now called repositories (or folders and collections for those kinds), across the sidebar, Settings, menus, commands and messages.
- Running /compact while the agent is working in a local session now queues compaction to run automatically once the current work finishes, instead of rejecting the command.
- Selecting GitHub in Customize > MCP now prefills the hosted HTTP endpoint instead of a Docker command, with Local still available as an alternative.
- Simplified repostitory trust to be a simple confirm/deny choice for the repository rather than per update.
- The Add server picker in Customize > MCP now lists connectors you haven't connected yet alongside popular servers, and no longer shows a duplicate server for a service that already has a connector.
- The app now runs sessions on the native runtime by default for everyone. You can switch back in Settings, and the change applies after a restart.
- The app window can now be resized to a smaller minimum height (500 px instead of 700 px).
- The built-in browser now enforces enterprise domain permission policies, blocking navigation, redirects, and new tabs to restricted domains and prompting for approval when a policy requires it.
- The session bar's review button now reads "Submit draft review" when only a review summary is pending, and shows a count of staged inline comments.
- When a leftover Git lock file blocks a new session's fetch, the app now names the lock files to remove instead of suggesting a repository access problem.

### Fixed

- "Fix with instructions" on pull request conversation comments and review summaries now sends the prompt instead of doing nothing.
- "Merge when ready" and "Queue when ready" can now be enabled on pull requests with merge conflicts, while immediate merging stays blocked until conflicts are resolved
- A downloaded app update is now rechecked before it installs on restart or launch, so a withdrawn or outdated update is no longer installed.
- A single unresponsive session no longer interrupts other running sessions that share the same Copilot process
- A slow but healthy shared Copilot runtime is no longer restarted when sending or resuming a session, which previously interrupted every other session running on it
- Adding or removing a pull request assignee no longer fails when Copilot is already assigned
- After you submit a pull request review from the app, the agent working in that workspace is now told what was posted.
- Agents working from a GitHub issue can now view images attached to the issue and its comments, including those in private repositories, and tell you when an image can't be read.
- Automation groups now appear much faster when opening the Automations overview.
- Changing models in a very large conversation no longer silently reverts; a message now explains that the conversation is too large for the selected model and suggests /compact.
- Chats keep their title when they are recreated after their saved transcript goes missing, instead of showing as untitled.
- Clicking Sign in on an MCP server now starts a fresh sign-in instead of silently reusing cached authorization, and Customize offers Sign in again for plugin-provided servers.
- Clicking the microphone button a second time while dictating no longer cancels and discards your transcript; "Use transcript" now takes the microphone's place.
- Copying text from a Markdown canvas no longer includes hidden "Edit section" controls when pasted into other apps
- Creating a session from a pull request in a project whose repository is tracked through an upstream remote now uses the correct base, so the session diff shows only the pull request's changes.
- Customize > Installed is more responsive for people with many projects and worktrees, including while typing in search
- Customize and the Open canvas dialog no longer show load errors for projects whose checkout folder was moved or deleted, and Customize Browse leaves load issues with installed skills and canvases to the Installed tab
- Deleting a local session on Windows no longer fails when its checkout contains files that can't be read; the rest of your work is preserved and a warning lists any paths that couldn't be saved.
- Editing a cloud automation no longer drops MCP tools configured on github.com, and the tool picker now offers the repository's MCP server tools.
- Failed automation runs that have no recorded chat session now show the recorded error, trigger, and timestamps instead of a generic empty state.
- Fixed "Start on system start" on Linux so the app launches at login when installed at a path containing spaces
- Fixed a duplicate "Model changed to …" message appearing in the conversation after a model fallback
- Fixed a macOS issue where a stale background copy of the app could survive an update and prevent the new version from starting. Launching the app again now brings the existing window forward, and update restarts hand off cleanly.
- Fixed a question restored after an app upgrade staying on screen with answering disabled after its session had moved on.
- Fixed a race where submitting a prompt right after choosing "No repository" in Quick Open could leave you on the New session page instead of opening the new chat
- Fixed a stale "Session unavailable" banner that could remain on a session after a slow resume eventually succeeded.
- Fixed Auto model selection showing duplicate or misplaced notices after reloading a conversation, so each real model switch now shows a single notice.
- Fixed browsing folders on WSL failing with an authentication error for GHE.com data residency accounts
- Fixed reasoning disappearing from some assistant steps when reopening a saved chat.
- Fixed renaming a row from the Agent Overview showing a tiny input; it now fills the available title width.
- Fixed session renames requested by the agent changing the capitalization you asked for, such as "Title Case" becoming "Title case".
- Fixed SSH connections to Windows hosts failing when the chosen port falls in a Windows excluded port range
- Fixed the "Session appears to have been interrupted" banner disappearing when late events arrived after a session was stopped.
- Fixed the agent's response sometimes appearing twice in plan mode
- Fixed the app being unresponsive at startup while stale workspace cleanup ran in the background
- Fixed the app failing to start after an upgrade when a profile contained project checkouts that referenced missing projects.
- Fixed the compaction-in-progress indicator staying on indefinitely after restarting the app with an idle session.
- Fixed the integrated terminal failing to start on Windows when using the Microsoft Store version of PowerShell.
- Fixed the loading spinner in the repository trust prompt appearing slightly above its keyboard shortcut hint.
- Fixed the model notice and progress indicator jumping up when a new Project's repository setup starts
- Fixed the pull request Description tab so the edit button and editing footer stay at the bottom right for short descriptions
- Fixed the sidebar sometimes appearing blank or misaligned after opening a session that was scrolled out of view, such as from a notification or the disk space manager.
- Fixed WSL and SSH sessions ignoring the Approve all permission mode and prompting for approval on tool calls
- Fixed WSL environment setup and reconnect failing with a download error when installing the Copilot daemon.
- Full-screen pull requests that fail to load now keep the header and breadcrumb so you can navigate back to the pull request list.
- Home autocomplete suggestions are no longer covered by the mascot, and selecting a skill slash command keeps it as editable text so you can add arguments.
- Improved screen reader announcements and keyboard focus outlines for rows in the Automations list and Runs views
- Interrupted sessions no longer auto-continue or offer Resume past a pending permission request; they wait until you respond to it.
- Issue and pull request links that share a number now open the correct existing session from quick open and the link context menu, even when the link uses the other kind (e.g. an /issues/N link that is a pull request).
- Japanese, Chinese, and Korean input methods compose text inline in the session composer again, instead of leaking the first letter and converting the rest in a separate window.
- Local conversations now show the repository trust prompt when Local approval is missing, even if configuration was accepted on a remote host. Project settings exposes its existing trust controls when approval is needed, without changing trust badges or labels.
- Merge queue links on stacked pull requests now open the queue for the stack's target branch instead of the immediate parent branch.
- On Windows and Linux, Ctrl+Left/Right (and Ctrl+Shift+Arrow) in the composer now moves by word instead of jumping to the line edge when a line starts with a session reference or skill chip.
- Opening remote conversations with long histories now waits up to 3 minutes instead of timing out after 60 seconds
- Pasted issue and pull request links in the prompt composer now show their current title and draft state instead of outdated details.
- Pasting a GitHub file, folder, commit, or workflow-run link into a chat no longer starts cloning the repository
- Pressing Cmd+A on macOS now only changes the selection in the focused app window instead of also affecting other open windows
- Project sandbox read-only and denied folder restrictions now also apply to sessions running in worktrees.
- Pull request and issue links in Home prompts now stay as context instead of unexpectedly starting PR-specific setup or changing the selected project
- Pull request and issue views now link existing sessions correctly, and pasted resource links in Quick Open no longer show unrelated or redundant actions
- Pull request descriptions and comments now show HTML images and GitHub-hosted image and video attachments inline while editing, instead of as raw source text.
- Pull request tabs in chats and Projects now always show a Merge button, including for pull requests not owned by a session in the Project.
- Quote reply on pull request and issue comments, descriptions, and review summaries now fills and focuses the bottom comment box instead of opening a thread reply that couldn't be posted.
- Remote-only projects no longer show a non-functional "Show in Finder" action in the sidebar context menu
- Running a slash command such as /chronicle without a valid subcommand now lists the available subcommands instead of showing no response.
- Salesforce Apex files (.cls, .trigger, .apex) now get syntax highlighting in diffs and file views
- Scrolling up in a conversation with middle-click autoscroll no longer snaps the view back to the bottom
- Selecting a custom model whose ID contains a slash now sends the full model ID instead of only the part after the slash.
- Selecting a session from the sidebar or with session-switching shortcuts now shows its conversation right away, even while other sessions are streaming.
- Sessions created by a project coordinator chat now appear under their parent in the sidebar instead of seeming to disappear when their repository group is collapsed
- Sessions no longer appear to stop or fail when a temporary session-saving warning occurs while the agent is still working.
- Sessions started by an agent in the background now show their working status in the sidebar right away, instead of appearing idle until you open them.
- Setting CLI session history to Off or a shorter window now only hides older sessions instead of permanently deleting their workspaces and activity, so they return when you widen the window again
- Skills you have disabled in your settings now stay disabled when a new session starts, instead of being re-enabled until the session is restarted.
- Small but nonzero AI credit usage now shows as "<1%" instead of "0%" in Settings, the sidebar user menu, and the composer usage gauge
- Switching branches in a shared checkout no longer reorders sessions by "Updated" time
- The "Some skills couldn't be loaded" notice in Customize > Installed now appears under the Skills heading instead of at the top of the page.
- The built-in browser no longer blocks every URL with "blocked by enterprise policy" in GitHub Sandbox, remote, and cloud sessions; managed domain policy now applies only to pages the agent can access.
- The conversation's keyboard focus outline is no longer partially hidden, and Arrow Up and Arrow Down now scroll the conversation when it has keyboard focus.
- The Extensions "Learn more" link now opens the Copilot CLI extensions documentation instead of GitHub CLI extension docs
- The Health check screen no longer times out when a diagnostic probe is slow, and application logs stay visible and exportable while diagnostics load or fail.
- The merge drawer now shows "Merge blocked" with a Resolve conflicts action for stacked pull requests with conflicts, instead of staying on "Checking merge status".
- The model picker no longer goes empty after a failed model list refresh; your last loaded models stay available, including after a reload.
- The session row in the pull request view now shows the same status indicator as the sidebar, so merge-ready sessions are no longer shown as needing input.
- The Settings dialog is now centered in the window instead of sitting lower than center.
- The slash command picker now shows a loading status while a new session's project skills are still being discovered, and shows recovery guidance if skill discovery fails.
- The unread dot on sidebar agent rows now cuts cleanly out of the agent icon, so it stays distinct on default, hovered, and selected rows in light and dark themes.
- Turned-off items in Customize, such as MCP servers, now mute their name and icon instead of fading the whole row, so the toggle stays clearly visible even when the name matches a search.
- Untouched workspace branches are now cleaned up when deleted, even if your local default branch has diverged from the remote.
- When a message fails to send because the connection check timed out, your text and attachments are now restored to the composer so you can retry.

## v1.1.30

### Highlights

- Install skills from a folder, ZIP, GitHub skill-folder URL, or HTTPS ZIP link via Customize > Add > Install skill…, with a review step before anything is written.
- Undo your last theme change or view toggle with Cmd+Z (Ctrl+Z on Windows and Linux) or the command palette's Undo.
- Agent Overview rows now show when a child Agent's dev server or run script is running or has failed, with quick actions to open its preview, view logs, or stop it.
- You can now change the model or context size for a local session while it's still working.
- Right-click a file in the Files tree to open it in an installed editor or custom app via a new "Open in" submenu.

### Added

- Added a "Show Git-ignored files" option to the Files tab view menu, so Git-ignored files can be revealed independently of hidden files.
- Agent Overview rows now show when a child Agent's dev server or run script is running or has failed, with quick actions to open its preview, view logs, or stop it.
- Install skills from a folder, ZIP, GitHub skill-folder URL, or HTTPS ZIP link via Customize > Add > Install skill…, with a review step before anything is written.
- Repositories hosted on GitHub are now checked against GitHub's code search index and queued for indexing when needed, with the index status shown in repository settings and the session menu.
- Right-click a file in the Files tree to open it in an installed editor or custom app via a new "Open in" submenu.
- Undo your last theme change or view toggle (such as the sidebar, thinking, file edits, or wide content) with Cmd+Z (Ctrl+Z on Windows and Linux) or the command palette's Undo.

### Changed

- Connectors you have already connected now show as Connected right away in Customize while the background status check runs, instead of showing "Checking connector…" for several seconds.
- Expanding a right panel now covers only the session instead of the whole app, so the sidebar stays visible and you keep your place.
- In the Agent panel, Overview, Library and Routines are now pinned tabs that stay first, can't be closed or dragged, and can be hidden from the right-click menu and restored from the "+" menu.
- MCP servers in Customize's Discover list are now sorted by GitHub stars, so popular servers appear first.
- The Agent merge settings cog in the merge drawer is now always available, so you can configure agent actions without turning Agent merge on first.
- The Files tree now shows hidden files and folders by default
- The sidebar section that lists sessions grouped by project is now labeled "Sessions" instead of "Projects"
- Tools are now loaded on demand in every session, reducing the context used by tool definitions
- You can now change the model or context size for a local session while it's still working, instead of waiting for it to finish.
- You can now select multiple files at once when adding files to the Agent Library.

### Fixed

- Agents, skills, and MCP servers from organization-required plugins now appear in the composer right after the plugin installs, without restarting the app
- Closing Settings opened from the sidebar now returns keyboard focus to the Settings button instead of the user menu
- Copying a single table cell from a conversation now pastes its plain text instead of a Markdown table
- Customize search now matches queries regardless of spaces between words, so "workiq" finds "Work IQ" and vice versa
- Dragging a tab toward the end of a tab strip no longer scrolls the strip into empty space, and the dragged tab now draws above neighboring tabs instead of showing their labels through it
- Enabling auto-merge on a pull request that is already ready to merge now shows a "ready to merge" notice instead of an "Auto-merge failed" error
- F6 and Shift+F6 now move keyboard focus between the Issues or Pull requests list and the open detail pane
- Fixed a crash on Linux when clicking a Markdown image to open the image preview
- Fixed a stale "Couldn't load automation sessions" error banner that stayed on the Automations page after a cloud automation was deleted elsewhere.
- Fixed automations that kept retrying every minute after their workspace was archived or deleted, when a newer session had taken over that workspace
- Fixed conversations staying stuck on "Working" after a remote session reconnects and recovers its history
- Fixed Git commands failing to launch on some Windows environments that restrict access to a newly started process's initial thread.
- Fixed plugin extensions installed outside the app being stopped and disabled shortly after they became ready.
- Fixed split tabs in the Agent and Chat panels so tab close buttons and the "+" button no longer sit under the Expand and panel toggle controls
- Fixed the app freezing while loading a large number of past sessions.
- Fixed the first message in a new local conversation failing with "The prepared Copilot session is no longer running" after revoking repository trust.
- Fixed the Windows app failing to launch on machines without the Visual C++ runtime installed.
- Holding Ctrl or Command during an active turn no longer pops open the Steer/Queue tooltip on the send button, so editing shortcuts like Ctrl+Backspace don't flash a popup.
- Idle sessions are no longer falsely marked as interrupted when the app restarts a shared Copilot process after an unresponsive check
- If an upgrade fails on supported orphaned records, the app automatically attempts a bounded repair while retaining the original database and preserving projects and sessions. Upgrades that would silently lose projects or sessions are blocked.
- Improved keyboard focus visibility on filled buttons (like primary and destructive actions), including fixing a Stop button where the focused state made its icon hard to see against the red background.
- Inline review and thread-reply prompts now appear as compact prompt cards on the timeline, even when sent right after switching modes such as autopilot
- MCP servers blocked by your GitHub account's policy now appear as failed with an explanation instead of an empty server list
- Microsoft Foundry providers that use Azure CLI authentication now find a signed-in account that matches the resource's tenant, fixing 'Tenant provided in token does not match resource tenant' errors
- On Windows, updating, uninstalling, or reinstalling a plugin now succeeds while other sessions are idle, instead of failing with "Access is denied" or "used by another process". If a running session still uses the plugin, the error names it.
- Organization plugin marketplaces now reuse any GitHub account you're already signed in with instead of asking you to sign in again, and the sign-in prompt names the account and repository access it needs.
- Removed the extra gap between a response and the progress indicator while the agent is still working.
- Replies posted to Azure DevOps review threads outside agent merge no longer get the agent merge attribution footer.
- Repository trust prompts use consistent explanations, make future trust the primary action, show review only when there is content, and dim all choices while approval is pending.
- Restoring a very large local session no longer shows "Failed to restore session" while its history is still loading.
- Saving or cancelling an edit to a long pull request description no longer jumps the overview to the bottom
- Show a clear warning and keep the original model selected when a custom agent rejects a model switch, instead of silently ignoring the request.
- Show in Finder (Explorer/Files) in the file editor now works for published attachments instead of reporting them as unavailable on disk
- Starting a session no longer repeats a git fetch that another worktree of the same repository just completed, reducing startup delay
- The Agents list in Settings now follows the sidebar's order, including Agents in custom sections
- The MCP server catalog in Customize now respects your organization's MCP registry allowlist policy, hiding public registry servers that your organization doesn't permit.
- The new-session composer now shows the account, quota, and available models of the project it targets, so you no longer send a model that account doesn't have.
- Voice dictation now keeps recording when you click into a canvas or browser preview instead of stopping when the app window loses focus

## v1.1.29

### Highlights

- Background shell tasks now continuously show their latest output in the task detail view for local sessions.
- "Open URL from clipboard" is now available in the Command Palette.
- Opening a pull request or issue link no longer requires cloning its repository.
- Selecting a subfolder of a repository now starts sessions in that subfolder, so package-specific instructions and skills are applied.
- Restored creating cloud automations, including repository-event triggers and cloud schedules that run while your computer is off.

### Added

- "Open URL from clipboard" is now available in the Command Palette.
- Background shell tasks now continuously show their latest output in the task detail view for local sessions.
- You can now choose a branch to check out when starting a session in the current checkout of a WSL environment.

### Changed

- In My work, pull request checks now appear right after the item number at every list width, and the Sessions column is hidden by default in the Pull requests and Issues tables (still available from the Columns menu).
- Manage marketplaces now lives at the bottom of the Add menu in Customize, and Plugins search results can be filtered by marketplace.
- Opening a pull request or issue link no longer requires cloning its repository; cloning is only requested when you start a new session.
- Pull request hover cards now appear by default when you hover a pull request link or button.
- Renamed the sidebar "View as grid" action to "Open as grid" with a clearer grid icon
- Starting or resuming a session with an account that can't use Copilot now shows clear guidance with a Manage accounts action instead of a generic error
- The "From your organization" tab in Customize now shows one searchable plugin catalog with compact rows or cards, marketplace filtering, and publisher artwork.
- Voice dictation now explains when the transcription model catalog can't be reached and points managed-device users to their IT or security team.

### Fixed

- Accepting repository hooks, extensions, or configuration now applies them in the same conversation once running work finishes, keeping its history, instead of requiring a new conversation.
- Archiving a child Agent whose pull request has merged now removes it from the coordinator Overview instead of leaving it listed as Done.
- Creating new files and folders from the Files panel now works in cloud sessions instead of failing with an I/O error
- Customize no longer fails to list plugins and marketplaces when the Copilot CLI is slow to start, and no longer shows the Agency plugin when Agency mode is on.
- Decision prompts no longer replace the message composer or steal focus while you are typing; they appear after 1.5 seconds without typing.
- Deleting a file or folder from the Files panel in a cloud session now removes it from the remote workspace instead of failing with an error.
- Deleting a session that was interrupted part-way no longer times out repeatedly and reappears in the sidebar
- Diffs now show deleted lines starting with "-- " and added lines starting with "++ " instead of dropping them, which also corrects line numbers and change counts.
- Dragging Settings to the top-left of a macOS window no longer places its content behind the window's traffic-light buttons.
- Fixed large conversation scroll jumps when opening sessions and when new output arrives above queued messages, and dismissing a queued message now eases the scroll position instead of jumping.
- Fixed queued prompts briefly disappearing from the conversation before reappearing when the agent started processing them.
- Fixed session creation failing on Windows with an access denied error when the app runs inside another process job, such as in some managed or sandboxed environments
- Fixed staging review comments on pull requests opened from forks, which previously failed with "Failed to resolve PR head".
- Fixed the agent progress count and list in coordinator conversations so they include all running nested agents instead of undercounting them
- Fixed the app failing to start after an update for existing databases that contain workflow, activity, or checkout history whose parent records were already missing.
- Fixed the Changes view sometimes loading blank when an untracked file was deleted or rewritten while changes were loading.
- Image attachments in sent messages no longer shift the message text when the thumbnail finishes loading
- Image uploads in comment and description editors no longer jump the scroll position or reset your cursor when an upload finishes
- Improved text contrast in the merge queue banner so the queue status is easier to read
- Installing featured plugins such as WorkIQ or the Azure DevOps canvas no longer fails with a "Marketplace not found" error for new users
- MCP sign-in warnings in conversations now offer a Sign in link, and Open MCP settings opens your installed MCP servers
- Opening an installed plugin's details no longer briefly shows a "Checking installed plugins" banner while the plugin list refreshes.
- Opening the Files panel while a cloud session is resuming now shows a loading state instead of an error, and files load automatically once the environment is ready
- Pressing Enter in prompt history search with no matching prompts now sends what you typed instead of doing nothing
- Questions that can no longer be answered after the app restarts are now restored with an explanation, so you can choose again to send a follow-up or skip instead of getting stuck with disabled choices.
- Renaming a session no longer loses keyboard focus after saving or canceling, and the rename field now has an accessible name for screen readers.
- Restored creating cloud automations, including repository-event triggers and cloud schedules that run while your computer is off.
- Selecting a subfolder of a repository now starts sessions in that subfolder instead of the repository root, so package-specific instructions and skills are applied.
- Sessions created from a pull request now offer Update from the base branch when the checkout matches the pull request head but is behind its base.
- Side chats now respect your session upload setting instead of being uploaded when it is turned off
- Signing in to an MCP server in Settings no longer reconnects your other MCP servers or cancels their pending sign-ins
- The "Open MCP settings" action on MCP sign-in warnings now opens Customize > Installed with all types visible, so plugins that provide the MCP server are no longer hidden.
- The coordinator's initial acknowledgement of your prompt no longer disappears once it starts working on tools or Agents.
- The Show underlines setting now covers text-only file references and the QR Code control, and adds dotted underlines to clickable file and artifact pills.
- WSL environments now recover automatically after their managed daemon exits, and the Settings Reconnect action stays available during automatic reconnect attempts.

## v1.1.28

### Highlights

- Added a "From your organization" tab to Customize that shows the plugins your organization provides when your enterprise manages a plugin marketplace.
- Custom agents can now suggest next steps after their final response, letting you switch to another agent with a pre-filled, editable prompt you can review before sending.
- Download files and folders from the Files panel to your local machine.
- Auto mode now explains why it selected a given model, shown alongside the model name in the conversation.
- Fixed uploading large local images and videos as pull request or issue attachments, which could previously fail.

### Added

- Added a "From your organization" tab to Customize that shows the plugins your organization provides when your enterprise manages a plugin marketplace.
- Auto mode now explains why it selected a given model, shown alongside the model name in the conversation.
- Custom agents can now suggest next steps after their final response, letting you switch to another agent with a pre-filled, editable prompt you can review before sending.
- Download files and folders from the Files panel to your local machine.
- You can now drag the Settings dialog by its title bar to reposition it while it stays within the window

### Changed

- Completed Agents are no longer archived automatically after their pull request merges or closes; you can still archive them manually.
- Debug log archive notifications now let you copy the full file path and show the archive in your file manager, and they stay visible until you dismiss them.
- Dropped images in pull request descriptions and comments now land at the drop position and show a live preview while uploading instead of a loading placeholder.
- Grouped tool calls now stay collapsed while they run, and active tool-call lists grow with the conversation instead of scrolling in a nested area.
- Hid the "Fork session from response" action and /fork slash command for sessions running on a remote host, since forking was never available there.
- Image previews now animate open from the clicked thumbnail and fade out smoothly when dismissed, instead of appearing and disappearing instantly.
- Library cards now show a small image or video thumbnail beside the filename instead of a generic file icon.
- Library thumbnail grid view no longer shows a separate date row, matching the cleaner look of Recent file cards.
- Moved project references and sessions to the top of the prompt composer's add menu, placed file and folder pickers at the bottom, and made the menu open above the composer when space allows.
- Reordering sessions in the sidebar now uses one fluid gap preview for moves within and between sections.
- Session composers now stay softly focused without a caret or focus outline at rest, then focus visibly when you start typing or pasting.
- Session status labels are now consistent and shorter across hover cards, the sidebar, and screen-reader announcements: Working, Done, Idle, Needs input, and Loading.
- Sessions opened on someone else's pull request now switch from review controls to authoring controls as soon as you edit files locally or add commits.
- Simplified the description of the WebGL rendering setting for the terminal.
- Simplified the keyboard hint shown on the selected prompt history result to a single Return icon.
- The manual branch refresh button in the branch picker now only appears for repositories that need it, such as shallow or partial clones.
- The menu for adding a GitHub repository now matches the new-session environment picker, with This computer and Cloud at the top level and connected remote environments grouped under Environments.
- The usage popover's context breakdown now starts expanded when opened, instead of requiring an extra click to reveal it.
- The working-agents count in multi-agent conversations is now a menu you can open to jump to a specific agent, and progress text stays visible instead of disappearing while an agent is between steps.

### Fixed

- Changing reasoning effort now applies right away instead of getting stuck pending while a session is still working.
- Desktop notifications now show readable text instead of raw markup when an agent finishes, needs input, or has a plan ready.
- Fixed a black flash when opening or reloading the app in light mode; windows now show the correct theme background from the first frame
- Fixed a startup issue where the bundled Git executable could be bypassed in favor of the system Git, and improved the health check to clearly surface Git version errors, including guidance when an Xcode license needs to be accepted.
- Fixed a WSL session reconnecting showing a red failure alert instead of a quiet reconnecting notice.
- Fixed agent thread receipts and references showing a generic name instead of the saved agent name after restarting the app.
- Fixed an issue where deleting a large archived worktree could block starting new sessions for minutes.
- Fixed Azure DevOps build policy checks showing the generic label "Build" instead of the pipeline's name when the pipeline has not yet run.
- Fixed browser tabs opened in a chat's right panel so links that open a new tab now open one, and pages that close themselves now close their tab.
- Fixed child sessions losing the parent's reasoning effort and context window settings when created with the same model
- Fixed cloud session names not updating correctly, which could cause a stale or missing title to reappear after reconnecting.
- Fixed conversation history sometimes appearing blank until scrolling when restoring a long conversation.
- Fixed Copilot's avatar rendering larger than other assignees in the assignee picker.
- Fixed debug log gist sharing failing to return the gist URL after the gist was already created successfully.
- Fixed dictated prompt text being lost when switching away from a new chat session and back while using voice dictation
- Fixed inline code in chat messages so its highlighted background no longer touches adjacent lines when the code wraps.
- Fixed Settings > Accounts showing the active project's usage instead of the default account's own usage when the two differed.
- Fixed the chat transcript jumping down after submitting a multiline prompt.
- Fixed the context window size resetting to the default when switching back to a model after selecting a different one.
- Fixed the Customize plugins list saying "No plugins available from this marketplace" when every plugin in the marketplace is already installed. It now says all plugins are installed.
- Fixed the loading timer in inline quick chat showing the wrong background color instead of matching its chat surface.
- Fixed the MCP server list in Customize failing to load when the user's MCP configuration file had a UTF-8 byte-order mark or JSON comments/trailing commas.
- Fixed the Model & reasoning and AI usage keyboard shortcuts so they work reliably on Windows, using Ctrl+Shift+E and Ctrl+Shift+U.
- Fixed the Overview breadcrumb sometimes collapsing to a sliver after switching tabs or navigating while its panel was hidden.
- Fixed the repository trust prompt appearing unnecessarily for already-trusted worktrees, and fixed it getting stuck after content changes were rejected.
- Fixed the sidebar Recovery popover continuing to show a stale pending-decision error and disabled Resume button after an agent had returned to normal operation.
- Fixed the total line count shown when expanding a committed file's full diff being undercounted when the file ends with trailing blank lines.
- Fixed the Windows taskbar badge sometimes failing to clear after an automation run finished.
- Fixed uploading large local images and videos as pull request or issue attachments, which could previously fail.
- Hid the "Open in browser" and "Show in Finder/Explorer" file actions for remote and cloud workspaces, where they previously failed.
- Improved accessibility of the Sessions screen, including clearer screen reader announcements for search results and filters, and more reliable keyboard focus when expanding rows or closing Settings.
- Improved screen reader announcements for slash command suggestions in the message composer
- Issue sessions that are slow to start no longer lose your prompt, and setup failures now appear in the conversation with Stop and Retry instead of an endless spinner.
- Opening a direct link to a sub-agent (from history, a notification, or a deep link) now opens it as a tab inside its coordinator agent's panel instead of as a separate standalone session.
- Projects no longer keep showing "GitHub account was removed" after their original account is already signed in; the account is now reconnected automatically on startup.
- Skill loading error messages no longer appear while browsing unrelated extension types, such as connectors.
- The Invertocat on the home screen no longer flickers or reloads while you resize the window
- Typing /remote with no argument now turns on remote control instead of showing an error asking you to choose a value.

### Removed

- Removed the standalone Changes tab from the Agent conversation view. Diffs for child sessions are still viewable from Overview, and Changes remains available in ordinary coding workspaces.

## v1.1.27

### Highlights

- Added version history to the artifact editor, so you can view and preview previous versions of an edited artifact.
- Remote agent sessions now show images and file edits returned by tool calls directly in the conversation, including expandable diffs.
- You can now resume an interrupted coordinator agent and its child sessions directly from the sidebar.
- Video attachments now appear alongside images in the conversation's media grid, with preview and playback support.
- You can now discard a file's changes directly from the diff view, with a confirmation dialog before restoring it.

### Added

- Added a "Customize" command to the command palette for quickly opening the extensions page.
- Added a "Show underlines" accessibility preference that underlines links so they're easier to distinguish from surrounding text.
- Added an "Update authorization" menu action for connected OAuth MCP servers, letting you manually refresh authorization without disconnecting.
- Added an optional "Manage sessions" sidebar item (hidden by default, enable it via Edit sidebar…) that links to the sessions management page.
- Added C, C++, Dockerfile, GraphQL, Java, Kotlin, PHP, PowerShell, Swift, TOML, and XML as language options in the code block language menu.
- Added keyboard shortcuts (Cmd+Shift+E and Cmd+Shift+U on macOS; Ctrl+Alt+Shift+E and Ctrl+Alt+Shift+U on Windows and Linux) to open the prompt composer's model & reasoning picker and usage details, with the shortcuts shown as hints in their tooltips. Usage details now open on click instead of hover.
- Added version history to the artifact editor, so you can view and preview previous versions of an edited artifact.
- Discard a file's changes directly from the diff view, with a confirmation dialog before restoring it.
- Long agent titles in the session sidebar now scroll into view on hover or keyboard focus instead of staying truncated.
- Remote agent sessions now show images and file edits returned by tool calls directly in the conversation, including expandable diffs for edited files.
- Session hover cards now show the source issue and its state, with a click-through to open it.
- Submit a pull request review with Cmd+Enter (or Ctrl+Enter on Windows/Linux) from the review comment box.
- The Library's All Files list now shows rich image and video thumbnail previews instead of plain file icons.
- The session rail now shows the Agent merge icon for child agent pull requests when Agent merge is enabled, matching the sidebar.
- Video attachments now appear alongside images in the conversation's media grid, with preview and playback support.
- When using HydraFusion, the conversation now shows which workflow was chosen and a row for each pass with its role, model, and duration.
- When your organization restricts which MCP servers are allowed, the MCP registry and extensions catalogue now hide servers that aren't permitted, while still showing your installed and approved servers.
- You can now resume an interrupted coordinator agent and its child sessions directly from the sidebar, without leaving your current conversation.

### Changed

- Clarified the error message and recovery guidance shown when resuming a conversation times out, including suggesting a new session if retries keep failing.
- Combined skill and canvas extension loading issues into a single banner below the category filters, with Details and Retry actions.
- Image and video previews in chat messages now appear outside the message bubble, while text keeps its existing bubble.
- Improved environment connection status indicators and Settings navigation. Connections stay deferred until you send a message. Failed connections keep the session view and error so you can fix the issue, then retry or send another message.
- Improved the terminal toggle shortcut and command palette action so they stay in sync with the native menu, show a reason when unavailable (for example in cloud sessions), and no longer swallow the key when they can't act.
- Made the GitHub Copilot provider card in Settings more compact by showing the owning GitHub account in place of the subscription description.
- Made the onboarding setup step more welcoming to local folders (not just repositories), with clearer labels for folders and GitHub repositories and simpler browsing controls.
- Markdown files in the side panel now keep their text in a readable, centered column instead of stretching across the full width when the panel is wide.
- New sessions can return to Default by selecting the current model again, while Auto tiers stay focused on Efficiency, Balance, and Intelligence.
- Overview navigation now shows the selected Agent or pull request immediately instead of animating through a sliding, fading transition.
- Removed the separate repository dropdown from the Issues and Pull requests views; repository scope is now set and shown using the Repository filter instead.
- Selecting a prompt from prompt history with Enter, Tab, or a click now recalls it into the composer for review instead of sending it immediately; press Enter again to send.
- Sessions in a new local repository now stay on "Always ask" for tool permissions until you trust that repository from the new trust prompt or project settings.
- Shimmering loading labels (like "is working" and "Thinking") now sweep faster with a more distinct highlight against a dimmer base.
- Simplified the chat session menu: removed inline usage details in favor of a compact Path submenu (copy path, show in file manager) and a Copy session ID action.
- Simplified the recent prompt search box with clearer placeholder text and removed the extra guidance label above the results.
- Simplified the session header: hover for information and click for a focused menu with Rename, Copy, Open in, Create nested session, Archive, and Delete. The info card shows a shorter project label, an icon-labelled path below the branch, and a compact Remote control toggle with an Open link for supported sessions. Token and context details now live in the prompt composer's compact usage popover. The full action menu remains available in the sidebar, and the session ID remains available under Copy.
- Speed up starting sessions in repositories with extensions or remote agents by loading them asynchronously.
- Tabs in the Agent panel are wider, fill a compact, stable header row, and show a preview card on hover or keyboard focus. The Overview tab's preview lists the Agent's child agents with their status and pull requests, and browser tabs preview a screenshot of their page.
- The Agent thread Overview summary now generates much faster and is cached per thread, so it appears immediately when reopening a thread after restarting the app.
- The branch actions menu no longer shows misleading "0 commits" Pull or Push actions.
- The branch menu now only shows "Pull changes" when there are commits to pull, and shows the commit count.
- The conversation transcript now scrolls smoothly as responses stream in, instead of jumping abruptly, and keeps the working indicator steady while it catches up.
- The sessions list now groups sessions by project and shows live status, pull request health, activity, and disk usage for everyone.
- Unified the size, spacing, and icon alignment of file and reference pills in the composer and chat for a more consistent look.
- Unread Agent activity in the sidebar is now shown as a small blue dot on the Agent's avatar instead of at the opposite side of the row.
- Video attachments in the composer now preview like images, with a thumbnail, duration, hover playback, and a lightbox view, and can be added via `@` file mentions.

### Fixed

- Added a visible keyboard focus ring to collapsible rows (such as the Scripts list and chat tool-call rows) so keyboard users can see where focus is.
- Clicking a result in prompt history now fills the composer so you can review or edit it, instead of immediately sending it.
- Computer Use settings now correctly show when Computer Use is disabled by organization policy.
- Elicitation prompts now match the Copilot CLI's wording, and prompts from extensions or SDK clients no longer claim to come from an MCP server.
- Fixed "Open in GitHub Copilot app" links from GitHub Enterprise Server cloning the wrong repository host instead of the correct enterprise tenant.
- Fixed a black loading artifact that briefly appeared over video thumbnails in the prompt composer while they loaded.
- Fixed a brief layout shift of the repository icon and name in the sidebar while the app finished loading on startup.
- Fixed a multi-second freeze when switching back to a tab with a large Markdown document open in Live mode.
- Fixed a performance issue where viewing a diff with a collapsed large file could trigger excessive loading work and slow down the diff view.
- Fixed a scheduled prompt disappearing from the conversation when it ran right after switching modes (e.g. Interactive to Plan or Autopilot).
- Fixed a timing issue that could prevent a delegated child session from starting its work.
- Fixed agent progress indicators briefly flashing "Working" and losing the working-agent count while a response was in progress.
- Fixed Agent thread titlebar content overlapping the panel toggle buttons and removed the redundant View PRs button from the Agent titlebar
- Fixed an issue on Windows where a Git fetch left running after quitting the app could survive into the next launch and prevent new sessions from starting.
- Fixed an issue where a new session could start with a different model or reasoning effort than the one shown in the model picker.
- Fixed an issue where an unreadable SSH config error message exposed your home directory path; it now shows a generic, path-safe message.
- Fixed an issue where chats owned by an Agent (such as Slack watch or Teams watch) could incorrectly appear as standalone chats in the sidebar instead of staying nested under their Agent.
- Fixed an issue where opening a terminal could hang indefinitely if the shell profile started a process that kept its output open.
- Fixed an issue where resuming a session could show a stale failure message even though another window had already successfully reconnected to it.
- Fixed an issue where screenshots and other files attached when starting a new project or chat from a standalone agent could fail to upload.
- Fixed branch/session rename instructions for custom agents with uppercase tool names or unsupported custom: tool filters.
- Fixed clean, mergeable GitHub Enterprise pull requests incorrectly showing a "Could not verify required merge rules" warning instead of their actual merge readiness.
- Fixed closed issues appearing as open when pasted, cached, or found by search in the "Create from" dialog; they now show the correct closed-status icon.
- Fixed Cmd+1–9 and next/previous session navigation so the numbers and order always match what's actually shown in the sidebar.
- Fixed Connector recommendation cards not appearing after a successful catalogue search and offer.
- Fixed copying a code block while editing a saved prompt so the code lines are preserved instead of being flattened into a single inline code span.
- Fixed Ctrl+A and Ctrl+E on macOS stopping at file references in the message box instead of moving to the start or end of the line.
- Fixed Customize → Plugins marketplace browsing so the layout no longer shifts during a refresh and the Available count reflects all loaded marketplace catalogs, including collapsed ones.
- Fixed Environments settings sometimes appearing empty when no supported environment features were available, and fixed cancelling an environment connection leaving the Connect button stuck with a spinner instead of ready to retry.
- Fixed folder projects without git incorrectly showing a "Worktree missing" error on resume for sessions created before folder project support was added.
- Fixed image spacing in the Markdown file editor so switching to Live editing no longer shifts images and surrounding content.
- Fixed Markdown footnotes showing stray quote-like bars and duplicate dividers near headings, and prevented repeated edits from saving corrupted characters into the file.
- Fixed marketplace catalogs that need sign-in showing only a raw credential error and Retry; they now show a Login action to complete sign-in in place.
- Fixed marketplace names in Customize → Plugins running into status badges; names are now left-aligned with Default and Unavailable shown as separate badges.
- Fixed messages being dropped when sent to a new Agent before its session finished being created.
- Fixed Pick and polish tokens in the prompt composer missing a close button to remove them
- Fixed prompt history search showing raw reference markup instead of plain labels, and simplified the empty state message.
- Fixed Quick Open showing a blank area while searching for issues and pull requests, and removed duplicate rows that could appear under repeated group labels.
- Fixed relative markdown links (e.g. links to other files) being incorrectly treated as web URLs, which caused the wrong tooltip destination and external link behavior.
- Fixed removing a workspace or resetting a session on Windows so it no longer deletes files outside the workspace when the workspace contained symbolic links or junctions.
- Fixed sidebar session names being cut off early when the session has no pull request, by removing the unused trailing icon space.
- Fixed skipping repository content review leaving no way to review it again. A reminder now appears above the composer so you can revisit and accept hooks and extensions for the session.
- Fixed the "Keep one worktree ready" setting in Project Settings getting stuck disabled after a project list refresh.
- Fixed the "New automation" button appearing next to the title instead of right-aligned when there are no automations yet.
- Fixed the Agent drill-in breadcrumb being pushed off to the right with a truncated name when the Overview tab wasn't the first tab in the panel.
- Fixed the agent failing to read, screenshot, or run JavaScript in a browser tab the user had shared, and prevented accidental access to unshared tabs.
- Fixed the agent picker reordering custom agents unexpectedly as the agent list refreshed.
- Fixed the Agent recovery popup in the sidebar staying open with a stale "Resume requests accepted" message and an unavailable Resume button after a successful resume.
- Fixed the commit history retry message so it no longer exposes local file paths or Git diagnostics, showing a generic unavailable message instead.
- Fixed the divider between the list and detail panes in My work so it matches the color of surrounding borders.
- Fixed the model picker reverting to the previous model after switching models mid-turn; it now keeps showing the newly selected model.
- Fixed the model provider setup form so required fields are clearly marked, validation errors are announced and linked to their fields, and focus moves to the first invalid field on submit.
- Fixed the selection outline on inline attachments, references, and inspected elements in the prompt composer so it no longer appears clipped on the top and bottom edges.
- Fixed the sidebar briefly showing "No sessions yet" for projects whose sessions were still loading; it now shows a loading indicator and previously known sessions until loading completes.
- Fixed the sidebar header missing its Search button when Agent threads is on and the simplified agents navigation is off.
- Fixed the sidebar's Configure sessions and New menus closing unexpectedly if they were open while the sidebar finished loading.
- Fixed the Stop button sometimes becoming unavailable mid-turn in remote sessions.
- Fixed the Update channel setting announcing extra hidden descriptions to screen readers that were not shown visually.
- Fixed unavailable session/agent references in chat so long labels wrap naturally with surrounding text instead of breaking onto their own line, and removed redundant activity indicators from inline sub-agent references.
- Fixed VoiceOver incorrectly announcing "Remote index" instead of the actually focused item when opening the session popover.
- Fixed VoiceOver not announcing row position (e.g. "2 of 5") in kebab and context menus on rows in the extensions view.
- Fixed WSL environments sometimes failing to reconnect after an app update by automatically recovering saved hosts and clearing lingering daemon processes.
- Improved keyboard and screen reader navigation for canvas tabs, side panels, terminals, and browser previews, including more predictable focus when switching or closing tabs and a reliable way to escape terminal or browser preview content with F6.
- Improved placeholder text contrast in the GitHub light high-contrast theme to match the dark high-contrast theme.
- Improved screen reader support in the Plugins settings and install experience, including clearer button labels, error announcements, and focus handling after installing a plugin.
- Individual remote environments now show a single-server icon instead of a router icon in the environment picker.
- New chats created during a conversation now use the same model as the chat that created them, instead of switching to a different default model.
- New local sessions now show "Default model" instead of falsely suggesting a specific model was selected, until the runtime resolves the actual model in use.
- Opening the usage popover with the keyboard now focuses the Context toggle first, when available, instead of jumping to the plan link.
- Pressing Cmd+W (Ctrl+W) now closes the active panel tab in a chat, such as a terminal or library tab, instead of closing the whole chat.
- Quick Open no longer lists sub-agent sessions as separate results; they stay accessible through their parent agent, matching the sidebar.
- Reduced the delay before the caret appears when clicking into a changed file to edit it in the diff view.
- Removed disk usage from the session menu and fixed a duplicate chevron icon that appeared when hovering a chat or agent title.
- Restored the Resolve conflicts action in the merge drawer for child Agent pull requests in the Agents view.
- Running a script for a child agent from the Overview drill-in now opens the run output alongside that child's other tabs instead of in the top-level tab strip.
- Sandbox sessions created on the web now show the correct cloud icon in the sidebar as soon as they're discovered, instead of showing a generic icon until resumed.
- Screen readers now announce that a chat is starting when a prompt is submitted from the Home screen, instead of going silent during the transition.
- Sessions linked to a repository now show their names in the sidebar as quickly as chat sessions, and the sidebar no longer shows a spurious "Couldn't load sessions" error while sessions are still loading.
- Starting a session from a pull request now consistently shows the destination picker, instead of an inconsistent dialog depending on where the action was started from.
- The database startup error dialog no longer reopens after copying the recovery command on macOS and Windows; the app now exits so you can run the command.
- The empty right panel now offers the same tab options as the Add tab menu, including Insights, Plan, side chat, and markdown file, in the same order.
- The sidebar no longer shows an empty More menu when it has no other items. Right-click the sidebar to customize which navigation items are shown.
- Untitled Agent sessions now show "New agent" instead of "New chat" when selected in bulk in the sidebar.

### Removed

- Removed the option to create new Cloud sessions and Cloud automations. Existing Cloud sessions and automations can still be resumed, viewed, and edited.

## v1.1.26

### Highlights

- Chats can now start child chats, nested beneath their parent in the sidebar with their own transcript, notifications, and plan review.
- You can now run Bash and PowerShell code snippets from a conversation directly in the session's terminal.
- Drag and drop files from your computer onto a session or Agent in the sidebar to attach them to that session's composer.
- Set tool permissions directly from the composer's mode menu, in addition to the /permissions slash command.
- Added a branch actions menu to the Changes view for commit, update, pull, push, and rename operations.

### Added

- Added a branch actions menu to the Changes view for commit, update, pull, push, and rename operations, with short commit SHAs shown in commit navigation.
- Added C# as a language option in the code block language menu.
- Chats can now start child chats that appear nested beneath their parent in the sidebar, with their own transcript, notifications, and plan review.
- Set tool permissions directly from the composer's mode menu, in addition to the /permissions slash command.
- Slash commands registered by installed extensions now appear in the workspace and Quick chat command menus and can be invoked directly.
- You can now drag files from your computer and drop them onto a session or Agent in the sidebar to attach them to that session's composer.
- You can now run Bash and PowerShell code snippets from a conversation directly in the session's terminal, reusing an existing shell when available.

### Changed

- Added a search icon and a clearer accessible name to the file filter in the workspace file picker.
- Closing the last tab in an Agent's side panel now collapses the panel, instead of leaving it open on an empty state.
- Improved the Customize → MCP → Add server form with visible labels for server type and key/value columns, clearer row-specific control names, and error text that is visibly identified and linked to its field.
- Prompt history now shows recent prompts immediately when you press the up arrow in an empty composer, searches as you type, and uses a more compact, consistent selection menu.
- Prompt history now shows your recent prompts from the current session first, before you type a search query.
- Reordered the Changes toolbar so the branch sync action (Update branch/Rebase) appears before the Run and Open in actions.
- SSH host connections now show clearer error details when something goes wrong, prompt for your password or host verification again when you reconnect or start a new session, and disconnect in one click without deleting the host.

### Fixed

- Agents in the left navigation now use the normal cursor instead of a grab/grabbing hand when hovering or dragging to reorder.
- Clicking a file in the Library now opens that exact file in its own tab, instead of sometimes opening the collection's file browser or replacing the main content.
- Fixed a brief "lost connection" error that could flash after successfully selecting an Azure DevOps repository.
- Fixed a delay of up to 30 seconds when submitting a prompt shortly after leaving a session while it was still starting up.
- Fixed an issue on Windows where creating a browser preview or extension view while closing another could hang the app.
- Fixed an issue where a session could get permanently stuck after a temporary MCP server sign-in failure, preventing it from retrying authentication on later messages.
- Fixed an issue where checking for updates on a linked pull request could incorrectly move an idle conversation to the top of the sidebar.
- Fixed browsing and installing from enterprise-managed private marketplaces failing with a credential error when the associated account hadn't been loaded yet.
- Fixed folder references opening as files instead of revealing the folder in Files.
- Fixed inline reference and attachment pills in the prompt composer so they can be removed with a hover control, show complete selection outlines when drag-selected, keep consistent spacing when wrapped, and support click-to-select with Cmd/Ctrl+click to open.
- Fixed inline review comments sometimes appearing as two duplicate queued messages when the agent was busy.
- Fixed newly created Agents briefly appearing as Done before correctly showing as Working while they start up.
- Fixed pull request descriptions where an image or list item next to a hidden template comment could get merged into the saved Markdown incorrectly.
- Fixed remote sessions on a removed environment repeatedly retrying reconnection; they now correctly show as unavailable while keeping session history and the Delete option.
- Fixed session creation hanging when running Git commands on WSL hosts.
- Fixed skills failing to load for all projects when one saved project's folder was moved or deleted.
- Fixed the app incorrectly blocking access with a "Copilot App" onboarding gate when a second account used for repository access was added.
- Fixed the app not updating to reflect a model change made directly on a remote session's host.
- Fixed the Kimi K3 model showing unsupported reasoning effort options; it now offers Low, High, and Max.
- Fixed the quote-selection keyboard shortcut not working when the composer or another input field had focus, and fixed a stray slash being added to a skill's arguments when invoking it from the slash menu.
- Fixed the reauthorization dialog switching to the wrong account, losing its device code, or closing prematurely when other accounts had unrelated authorization warnings.
- Fixed the repository configuration and extensions trust banner incorrectly reappearing for a previously accepted checkout after accepting trust in another worktree of the same repository.
- Fixed the Send button sometimes staying disabled after confirming a voice dictation transcript.
- Improved screen reader announcements for search results in Automations and Customize, and fixed focus loss when clearing filters.
- Kept the Agent conversation scrollbar at the right edge of the window while the utility rail is visible, instead of stopping at the rail's left edge.
- MCP server questions with predefined answer choices no longer offer a free-text option, so you can only pick one of the choices the server actually provides.
- Restored the close button on the Agents tab in the right panel.
- Starting a new session from an unavailable nested session now keeps it nested under the same parent, instead of creating an unrelated top-level session.
- Stopped showing a "Remote control enabled" toast for every new session when remote control is set as the default for all sessions.

### Removed

- Removed the option to turn off the sidebar hover preview; it's now always available when the sidebar is collapsed.

## v1.1.25

### Fixed

- Existing local sessions in folders containing multiple repositories now reopen normally instead of incorrectly showing Worktree missing.

## v1.1.24

### Highlights

- Retry any agent response with a different model, reasoning effort, or context tier.
- Search and reuse your previous prompts across all sessions with Ctrl+R (Cmd+R on macOS).
- Voice dictation is no longer experimental and is now turned on by default.
- The agent can now reply inside an existing inline pull request review thread without resolving it.
- Branch fetching is now faster and more reliable for large repositories, with a new "Refresh branches" action.

### Added

- Added a "Refresh branches" action to the branch picker, and made branch fetching faster and more reliable for large repositories.
- Added a copy button to each option in clarification question cards, so you can copy commands or other option text without accidentally answering the question.
- Added a quick action to open the pull request for a child agent directly from its row in the agents list.
- Added a Reconnect environment action to resume sessions when an SSH environment connection is lost or needs re-authentication.
- Added a Retry action to agent responses, letting you resend the same request with a different model, reasoning effort, or context tier.
- Added Accessibility settings for increased contrast and differentiate-without-color, which follow your macOS system settings automatically or can be turned on/off manually.
- Added copy and download options to the right-click menu for videos in pull request descriptions, matching existing image behavior.
- Allow hiding the New sidebar item, with hidden items moved into the More menu and their keyboard shortcut shown in the edit-sidebar dialog
- Cloud session and environment setup progress (provisioning, cloning, and startup) now appears beneath the prompt, with an expandable log and clearer errors if setup fails.
- Linux now defaults to shared-memory graphics transport while preserving explicit rendering environment overrides. Added `--graphics-compatibility` to restore the previous rendering behavior if graphics problems occur.
- Right-click or open the menu on a child agent row in the Agents overview to rename, resume, detach, archive, or delete it.
- Search and reuse previous prompts across all your sessions from a focused composer with Ctrl+R, or Cmd+R on macOS.
- Show live progress messages under running MCP tool calls instead of appearing stalled.
- Show the current branch and quick actions like Run, Open in, and View PR directly on child agent conversation tabs.
- The agent can now reply inside an existing inline pull request review thread without resolving it.
- The Database section of the Healthcheck dialog now runs a fresh check for database schema issues each time it loads, and includes the results in copied or exported health reports.
- Turn on Separate Copilot account in Settings → Accounts to pick a different account for Copilot than the one used for repositories, PRs, and git.
- When a session can't be created because of a repository access problem (like missing organization SSO authorization), the app now explains what went wrong and walks you through fixing it, with a button to retry the session.

### Changed

- Added a visible "Message" label to the bulk send dialog and made its title reflect the number of selected sessions or agents.
- Added a WebGL rendering toggle in Settings > Themes > Terminal. Terminals use DOM rendering by default in graphics compatibility mode and WebGL in normal launches; your saved choice takes precedence.
- Agent tab avatar stacks now show up to three avatars without a distracting overflow badge.
- Choosing where to work and the base branch is now combined into a single menu when starting a new session, with a searchable branch list.
- Consolidated the Automations header so source filters, search, run filters, and actions stay aligned in a single row, with source filters collapsing into an overflow menu on narrower widths.
- Disconnected SSH and WSL environments now stay selectable when starting a session, and automatically reconnect instead of requiring a trip to Settings first.
- Emoji shortcodes like :wave: and :shipit: now render as emoji glyphs or images in pull request comments and document previews instead of showing as literal text.
- Error messages for account and media issues (like adding a duplicate Microsoft account) now show clear, user-friendly text instead of internal diagnostic details.
- Git authentication errors when creating a workspace now include clearer guidance based on the repository's host and connection type (GitHub.com, GitHub Enterprise Server, or SSH).
- GitHub pull request and issue references in agent responses are now clickable Markdown links to the item on GitHub.
- Improved alignment and consistency of reference badges in chat, including showing the referenced agent's avatar for nested agent references.
- Issues and Pull requests now appear as separate sections in navigation, Home, and Quick Open, each with their own saved views, filters, and layout that persist independently. Old My work and inbox links still work.
- Long descriptions in the slash-command autocomplete now scroll into view when selected instead of being cut off with an ellipsis
- Moved GPT-5.6 Terra, GPT-5.5, and GPT-5.3-Codex under "More models" in the model picker so the main list highlights the models people use most.
- Onboarding now finishes right after you connect your repositories, without a brief "setting up" screen in between.
- Onboarding now goes straight from selecting repositories to setup, and the accessibility preferences button is always available in the lower-left corner.
- Opening a folder that contains multiple repositories now creates a single Folder project instead of grouping them into a collection with per-repository branch pickers.
- Pasted text attachments now open in a Markdown tab within the session instead of a separate window.
- Pasting a pull request link into the creation palette now shows available environments right away, so you can pick where to create the workspace without an extra step.
- Prompt composer controls now show a stable field name in their tooltip on hover or keyboard focus, instead of only the currently selected value.
- Questions asked during a conversation now appear as their own entries in the conversation timeline, so you can jump directly to them.
- Redesigned the Library panel to browse added files and generated files together, with list and grid views, inline folder expansion, and file details.
- Reduced the size of the Windows title bar minimize, maximize/restore, and close icons for a more balanced look.
- Renamed Agent Factories to Dynamic Workflows while preserving existing workflow runs and transcripts.
- Renamed the composer's + button tooltip to "Add context & more" and added a tooltip to the remove button on agent pills.
- Renamed the local environment option from "This machine" to "This computer" in environment selectors.
- Reorganized the session composer's machine picker into a single "Run on" menu with This machine, Cloud, and Remote machine options, and made trigger icons more consistent.
- Repository trust settings are now under a searchable "Repository customizations" section with a clearer explanation of what trusting a repository allows.
- Scheduled automation rows in the Agent rail now show a concise task name and open an editor for that Agent's schedule.
- Sessions now stay Working while an attached background build or test is still running, and the agent is asked to detach long-running servers so they no longer keep a session busy.
- Simplified status icons in the Agent list to only show unread activity, active progress, and needs-input states
- The button to save an edit to a queued message now shows a checkmark and is labeled "Update queued message".
- The code block language menu now lists languages alphabetically after Plain text, making them easier to find.
- The delete confirmation dialog now names the session being deleted, so it's unambiguous which session is about to be permanently removed.
- The files filter now shows a persistent search icon so it remains recognizable after you start typing.
- The Files panel's hidden files menu now offers separate options to show all hidden files or only tracked hidden files, and hides the toggle entirely for non-repository workspaces.
- The merge status button now shows a red circled exclamation icon for pull requests with merge conflicts, instead of the Git merge-conflict glyph.
- The sidebar's More menu now opens below its button when there's enough room, falling back to the side only when there isn't.
- Tool call rows show cleaner labels and icons instead of raw argument names like query:, title:, body:, and canvasId:.
- Typing to filter by label, milestone, or issue type in the inbox filter bar now returns matching suggestions faster.
- Updated dialogs, toasts, tooltips, and slash-command descriptions to consistently say "session" instead of "workspace".
- Voice dictation is no longer experimental, with the mic button in the composer, the Voice dictation tab in Settings, and its keyboard shortcut turned on by default.
- When you ask the agent to show a filtered list of issues or pull requests, it now opens right in the conversation's panel instead of navigating you away to My work. In project sessions, this requires the Agent threads experiment.

### Fixed

- Aligned the SSH host editor, made environment rows clickable for editing with Edit and Remove in their actions menu, gave individual host rows a single-server icon, hid unavailable SSH controls and redundant failure status, and kept Settings open across development reloads.
- Archiving or deleting a session, or quitting the app, now stops dev servers and other background processes the agent started, so they no longer keep ports and resources.
- Automatically repair missing database indexes at startup to prevent degraded performance, with the repair outcome shown in Health Check.
- Combobox rows now show a focus rail only during keyboard navigation, while Select dropdown rows use only the standard focus ring.
- Creating a new repository now correctly uses the GitHub account you selected, including for GitHub Enterprise Server accounts, instead of always using the default account.
- Customize's Featured tab now respects your organization's plugin marketplace policy, hiding plugins it doesn't allow and preferring your organization's own version of a plugin when one is provided.
- Deleting a remote session now offers confirmation when remote cleanup fails, including connection and protocol errors, and warns that content may remain on the host.
- Discovered sessions without a repository no longer create duplicate "root" folder projects and now appear as general chats instead.
- Fixed `/ask` and `/btw` side questions sometimes still running after Stop when they were queued behind another message being sent.
- Fixed a brief flash of a dark border when expanding or collapsing the first commit group or sticky check group in the pull request view.
- Fixed a new session sometimes showing "Failed to load todos" and repeatedly retrying before its todo list existed yet.
- Fixed a pull request tab sometimes showing stale details, like an outdated status or missing comments, when it was selected as a fallback in a workspace panel.
- Fixed a rare startup issue where a brief database lock conflict could be mistaken for corruption and cause your data to be incorrectly rolled back to an older backup.
- Fixed a remote session incorrectly staying stuck in a Running state after resuming.
- Fixed a session incorrectly staying stuck in a loading or running state after its background process had stopped, so its health status and recovery guidance now update correctly.
- Fixed a startup failure that could occur when upgrading older local databases.
- Fixed a stray comma appearing before the scope label (e.g. "User extension") in the canvas add menu when two installed canvases share a name.
- Fixed a subtle layout shift in the sidebar where automation status badges could nudge the row height and shift items below it.
- Fixed Agent Merge failing to merge stacked pull requests, and stopped it from repeatedly retrying after an unrecoverable error.
- Fixed agent-run terminal canvases timing out on reads when their workspace wasn't the currently active tab.
- Fixed an accessibility issue where screen reader users tabbing through the Storage location controls in Settings → General could lose the section's heading and description context.
- Fixed an issue in onboarding where entering an exact repository name or URL in Add from GitHub could leave the picker searching indefinitely instead of showing the repository or a "not found" result.
- Fixed an issue where a queued follow-up message sent while the agent was responding could briefly appear twice in the conversation.
- Fixed an issue where a scheduled workflow run could get stuck and never complete or notify its creator after a session reconnect.
- Fixed an issue where a session could be unexpectedly restarted or interrupted while it was actively working, instead of waiting until it was idle.
- Fixed an issue where a session could get stuck waiting for a response after the connection reconnected or briefly fell behind, by resending the pending prompt.
- Fixed an issue where a stalled connection could get stuck, and clicking "Try again" would not always start a fresh connection attempt.
- Fixed an issue where an MCP server needing sign-in again after its access token expired could get stuck instead of prompting you to reconnect.
- Fixed an issue where archiving a local workspace could stall while saving its diff history.
- Fixed an issue where changing a session's model could get stuck indefinitely if the change didn't complete, preventing you from sending new messages or stopping the session.
- Fixed an issue where clicking a file in the Library, or a generated file from an agent's response, sometimes did not open its tab in the visible session view.
- Fixed an issue where closing onboarding could occasionally navigate back twice instead of once.
- Fixed an issue where creating a new local workspace could fail with a database error on some installations.
- Fixed an issue where creating a new session could appear stuck if a skill discovery request was in progress.
- Fixed an issue where MCP server sign-in could be incorrectly cancelled with an error during startup or reconnect, even though the connection was still valid.
- Fixed an issue where reconnecting a WSL environment with a different account could briefly authenticate with the wrong account while sessions were being restored.
- Fixed an issue where some plugin skill slash commands could fail to run.
- Fixed an issue where the app could freeze on startup on macOS while rebuilding the menu.
- Fixed app updates failing to download for some users who could authenticate but lacked access to the organization hosting the release.
- Fixed attaching selected text in a Markdown file so the referenced line number always matches the raw source, even when the selection follows content like a details/summary block.
- Fixed Auto mode's selected tier (efficiency/balance/intelligence) not being remembered as the default when switching a session's model to Auto.
- Fixed automatic repair sometimes replacing a repository's explicitly selected GitHub account; you'll now see a clear message when the selected account can't access the repository, with guidance to update project settings.
- Fixed browsing remote folders over WSL or SSH that aren't Git repositories, which previously failed with a Git error instead of listing the directory.
- Fixed creating a new session from a right-clicked link when it was unclear whether the link pointed to an issue or a pull request.
- Fixed Ctrl+B no longer moving the cursor in the rich text composer on macOS
- Fixed default branch detection failing on some WSL/Ubuntu setups due to a benign shell diagnostic line.
- Fixed deleted sessions and workspaces sometimes reappearing in the sessions list after a stale refresh or a failed delete.
- Fixed directory symlinks in the workspace file browser being shown as files instead of folders you can open.
- Fixed elicitation prompts so multi-select questions support adding several custom answers, boolean questions that allow no answer show a proper Yes/No/No answer choice, and text length limits count emoji correctly.
- Fixed extra vertical spacing around the agent spawn summary in the conversation transcript
- Fixed extra vertical spacing between consecutive Agent messages in the conversation view
- Fixed images in chat messages disappearing and shifting layout while files or generated artifacts continued to update.
- Fixed inconsistent tab spacing and missing close/move actions on project-less session tabs so they match project session tabs.
- Fixed incorrect line counts in the diff view for committed files that begin or end with blank lines.
- Fixed issue and pull request conversations getting stuck after a GitHub token lost required permissions, by showing a clear warning with a direct link to fix account authorization and automatically reloading content once permissions are restored.
- Fixed issue and pull request conversations repeatedly retrying automatically after a page fails to load, instead of waiting for you to click Retry.
- Fixed issue metadata editing (assignees, labels, and more) on GitHub Enterprise Server, and fixed assignees and labels sometimes disappearing after reload.
- Fixed keyboard focus in the model picker so closing model details returns focus to the correct row and keeps submenus open instead of collapsing them.
- Fixed Markdown table text in the editor wrapping at random letters instead of word boundaries in narrow panes.
- Fixed misaligned status and identity icons in the sidebar so they line up consistently across agent and workspace rows, including when idle.
- Fixed nested bullet lists inside numbered list items, and nested sub-tasks inside checklist items, losing their indentation and ownership when switching between Read and Live in the Markdown editor.
- Fixed New Chat from the tray menu incorrectly starting a new session in a previously selected project.
- Fixed occasional stalls and failures when creating worktrees or checking session status, caused by a stuck file-watching daemon.
- Fixed opening files shared in chats that aren't tied to a repository — they now open correctly instead of failing to load.
- Fixed overlapping text in agent overview rows and made the first click on a child agent reliably open its conversation.
- Fixed pending message text being unreadable in Agent conversations.
- Fixed remote sessions occasionally showing a false sign-in prompt after a temporary rate limit, and increased the timeout for listing remote machines so slower hosts are no longer excluded.
- Fixed reopening a session sometimes showing a blank conversation while it finished reconnecting in the background, even though the recent conversation was already available.
- Fixed replies between background agents so they are delivered promptly instead of waiting until the recipient finishes its current task.
- Fixed repository autocomplete for GitHub Enterprise Server accounts, so partial repository names now find matches instead of requiring the full repository URL.
- Fixed session creation failing for repositories whose GitHub remote isn't named "origin".
- Fixed session titles sometimes being overwritten by automatic background titles after you renamed a session yourself or an agent gave it a deliberate title.
- Fixed sessions failing to start when a connected MCP server took a long time to initialize.
- Fixed sign-in for GitHub Enterprise Cloud with Data Residency accounts to request the OAuth access needed for the full Copilot model catalog; accounts missing it will be prompted to reauthorize.
- Fixed skill slash commands submitted during an active session sometimes being queued instead of sent immediately.
- Fixed skills and their slash commands sometimes showing stale or incorrect entries after reloading skills for a session.
- Fixed slash commands like /rubber-duck sometimes being missing from the command list right after starting a session.
- Fixed some MCP tool calls hanging indefinitely by rejecting sampling requests the app cannot fulfill.
- Fixed the "Add folder" button in project sandbox settings wrapping onto its own misaligned line at narrow widths.
- Fixed the "Keyboard shortcuts" dialog title disappearing when the scope controls were shown.
- Fixed the /permissions, /allow-all-tools, and /yolo commands so they now work in a new chat before a session has started, updating your default tool-approval setting for future sessions.
- Fixed the agents list truncating titles and previews in narrow panels by moving the timestamp, PR, and diff stats onto their own line beneath the preview.
- Fixed the alternate Queue action in the send button tooltip appearing dimmed and disabled when it was actually available.
- Fixed the Changes diff in a child agent's panel overflowing past a narrow right panel instead of fitting within it
- Fixed the checks-running spinner appearing misaligned on the pull request merge button.
- Fixed the composer's Send button sometimes staying hidden for several seconds after voice dictation ended.
- Fixed the conversation view sometimes jumping back to the bottom when scrolling up shortly after a response finished streaming.
- Fixed the delete confirmation dialog incorrectly promising a local backup and checking git status for remote, archived, or missing worktrees.
- Fixed the device authentication code and status not appearing when signing in to a marketplace from the Manage marketplaces dialog.
- Fixed the Files panel closing when the selected folder was deleted. It now stays open, keeping the file tree in place and showing the empty-file state.
- Fixed the Files view's "Show all hidden files" option to consistently include Git-ignored dot and non-dot files when browsing and filtering.
- Fixed the in-app browser preview losing navigation history and page state (such as scroll position and unsaved form input) when navigating or reloading.
- Fixed the merge drawer failing to load pull requests opened from an account-scoped view.
- Fixed the model picker sometimes losing your selected reasoning effort or context window option when model information was still loading.
- Fixed the New Composer project picker tooltip showing leftover shortcut labels when keyboard shortcuts were turned off or a command had no assigned shortcut.
- Fixed the notifications view selector becoming unreachable when the filter tabs overflow the available width.
- Fixed the Rubber-duck agent setting sometimes not taking effect until unrelated warm sessions were restarted.
- Fixed the sidebar's Open on GitHub action so it links to the correct GitHub Enterprise Server or Enterprise Cloud host instead of always opening GitHub.com.
- Fixed the sidebar's Show Project/Branch display settings not applying to sessions in custom sections or pinned to the top.
- Fixed Windows drive and network-share path handling for Direct and SSH remote file access while preserving POSIX filenames. Native Command Prompt terminals now report unsupported UNC startup instead of silently opening an unrelated directory; PowerShell supports UNC workspaces.
- Fixed workspace diffs and commit lists showing unrelated files and commits when the base branch had advanced through merges from other branches.
- Fixed WSL remote sessions unnecessarily scanning and watching your entire WSL home directory when a narrower workspace folder was configured.
- Forked sessions no longer offer Merge to parent after the parent session becomes unavailable (deleted, archived, or missing).
- GitHub Project links now keep the specific view you referenced, and project references show the project's title, owner, and view number.
- Hid the remote control toggle for sessions running in a remote environment (such as Codespaces, sandboxes, or SSH), where it could not actually be enabled.
- Images in the Files panel now preview correctly for remote sessions (such as Codespaces, managed sandboxes, and SSH hosts), instead of showing an unsupported-file message.
- Improved accessibility of the Cloud automations refresh action, with clearer screen reader announcements and more reliable keyboard focus.
- Inline LaTeX written with single dollar signs (e.g. $x^2$) now renders as math instead of literal text.
- Invalid repository configuration no longer interrupts conversations. Settings retain diagnostics, corrected files require explicit approval, and failed approvals no longer get stuck.
- Long project names in the sidebar now fade out behind the hover/focus action buttons instead of overlapping them.
- Long session names in the sidebar now scroll on hover at a consistent, readable speed instead of speeding up for longer titles.
- Plugin loading follows the Agent Plugins specification by preferring root plugin.json over legacy manifests
- Project Settings now shows "Select account" instead of incorrectly displaying the default account for a remote-only repository that has no linked account.
- Restored local session setup steps, like worktree creation, to their original visible placement above the prompt instead of being hidden in a collapsible row.
- Screen readers now announce settings search result counts and the currently highlighted result while searching in Settings.
- Starting a new session in a folder that had just been promoted to a repository no longer fails or gets stuck; it now correctly creates a workspace for the repository.
- Subagent plans now always require your explicit approval before they can start running when you're actively working in a session.
- The Agent value in the session information popover is now a clearly labeled control with a visible pencil icon, and changing it opens the picker in place instead of jumping focus to the composer.
- The file navigator now stays visible in an empty Files view instead of requiring an extra click to reopen it.
- The Install plugin dialog now shows a visible "Name" label above the plugin identifier field for better accessibility.
- The session details popover now shows the correct remote working directory for Codespaces, sandbox, Docker, SSH, and WSL sessions, and lets you open a terminal there instead of showing the wrong local path.
- Unsupported slash commands on remote sessions, including /clear and /reset, now fail fast with a clear reason instead of being silently ignored.

### Removed

- Simplified Agent conversations by removing the timeline scrubber while keeping scrolling available across the side rail.

## v1.1.23

### Highlights

- Run the agent's shell commands in a local sandbox restricted to the session's workspace via a new project setting and /sandbox command.
- Install and open a featured Sentry canvas in Customize to triage live Sentry issues.
- Describe the results you want in My Work's Add filter menu and get a generated filter you can inspect, edit, or revert.
- Undo and redo image annotation edits like drawing, moving, resizing, recoloring, and deleting.
- Close an open side chat directly from the session rail without leaving it or navigating to the panel tab strip.

### Added

- Added a Close action to each open side chat in the session rail, so you can dismiss a side chat without leaving it or navigating to the panel tab strip.
- Added a featured Sentry canvas to Customize, letting you install and open it to triage live Sentry issues.
- Added a project setting and `/sandbox` command that let you run the agent's shell commands in a local sandbox, restricting filesystem access to the session's workspace.
- Added a quick-add button to custom sidebar sections for starting a new session in that section without opening the context menu.
- Added keyboard shortcuts to toggle the file tree (Cmd+Option+L on macOS, Ctrl+Shift+Comma on Windows/Linux) and to maximize or restore the active panel (Cmd/Ctrl+Alt+E), with the current bindings shown in tooltips and remappable in keyboard shortcut settings.
- Added undo and redo (Cmd/Ctrl+Z, Cmd/Ctrl+Y or Shift+Z) for image annotation edits like drawing, moving, resizing, recoloring, and deleting.
- Agent descriptions now appear as a tooltip when hovering or focusing an agent option in the agent picker and in Settings → Sessions → Default agent.
- Alt/Option-click an item in the panel's + menu to open it in a right-hand split, or Alt/Option+Shift-click to open it in a top/bottom split.
- Audio files (M4A, MP3, WAV, AAC, FLAC, OGA, and Opus) in Files and Artifacts now show native playback controls instead of an unsupported-file message.
- Describe the results you want in My Work's Add filter menu and get a generated filter you can inspect, edit, or revert. Also added Merged date filtering and a reorganized All filters menu.
- Mentions of you in issue and pull request descriptions and comments are now highlighted with a subtle background.
- Show the New session and New chat keyboard shortcuts in a tooltip on the home screen's project dropdown.
- The parent session now receives a notice when a coordinated child session is detached, so it knows automatic supervision has ended.
- When AI filtering in My work can't turn your request into filters, you can now continue in a session with your original request and repository prefilled.
- You can now add empty and non-Git folders on WSL hosts as projects.
- You can now drag and drop rows to reorder views in the Reorder views dialog, in addition to the existing Move up/down controls.
- You can now use the /restart-session command to restart chat and side chat conversations while preserving their history.

### Changed

- Adjacent selected rows in the sidebar now merge into one continuous highlight, matching My Work's multi-select treatment.
- Combined the Software Factories overview and factory list into a single page, and added a breadcrumb when viewing an individual factory.
- Improved scrolling and rendering performance for large conversations, especially those containing very large code blocks.
- Improved the low disk space banner: hovering the legend or a bar segment now highlights the matching segment and reveals its disk usage amount without resizing the bar.
- Increased the size of read/unread session and activity indicator dots slightly for better visibility.
- My work is now split into separate Issues and Pull requests sections in the sidebar and navigation, and repositories can be browsed as dedicated pages.
- Prompts delivered by scheduled session automations now appear as compact "Scheduled prompt" cards that open the full prompt in a dialog, and are excluded from composer history recall.
- Pull request comments, reviews, and activity now load faster, with fewer requests and quicker initial loading.
- Recent scripts in the Run menu now show the script name without a redundant "Run" prefix.
- Redesigned the connector details dialog with clearer About and Details sections and safer external links.
- Repository Issues and Pull requests views can now be edited, reordered, duplicated, and deleted, just like custom views in My work.
- Session idle notices now group with nearby tool activity, use clearer labels, and take up less space in the conversation.
- The Session column in My work now shows the agent's current activity, readable status labels for attention or error states, and "Idle" for inactive sessions, and is wider by default.
- The sidebar navigation context menu now shows a "Sidebar items" header, and issue tables no longer show the pull-request-only Checks column.
- Toggling Streamer Mode in Settings now requires an app restart to take effect, with a prompt to restart shown after the change.

### Fixed

- "Check for updates" in the command palette now opens Settings > General while an update is downloading, instead of being disabled.
- Activating a linked pull request or issue comment now moves keyboard focus to that exact comment, and a "Back to chat" control lets you return focus to the message you came from.
- Aligned the branding and text in the Windows installer and uninstaller header.
- Branch child sessions created from a remote project now stay on the same remote host as their parent, instead of running locally on the desktop.
- Checks a linked pull request's live state before pushing commits or editing its title or body, and blocks the update when the pull request is already closed or merged.
- Connectors that need reconnection now show "Reconnect required" with a Reconnect action instead of an unclear "Unknown" status.
- Fixed a bug where a newly opened app window could remove another window's in-progress workspace or session before you finished sending your first message.
- Fixed a pending message staying marked as pending after a remote agent had already consumed and responded to it.
- Fixed a remote session sometimes staying stuck busy after restoring a completed subagent.
- Fixed a session incorrectly showing as still working after reopening its history.
- Fixed an issue on Windows where launching the app could leave the main window invisible after startup.
- Fixed an issue where a delayed account status refresh could incorrectly revoke an organization's approval policy after reauthorizing, unexpectedly disabling required approvals.
- Fixed an issue where a subagent's model and reasoning effort could incorrectly overwrite the parent session's settings, sometimes causing an unwanted model switch when resuming a session.
- Fixed an issue where repository-scoped Issues and Pull requests pages could briefly show items from a different repository.
- Fixed an issue where reusing a workspace for a new session could prevent notifications about a child session becoming idle or failing to start.
- Fixed an issue where the app could get stuck on a "Page not found" screen after an update if it had a saved route that no longer existed.
- Fixed an issue where the pull request view could show a "Local GitHub data changed while loading" error instead of the pull request details after a background refresh.
- Fixed automation runs sometimes opening in the wrong view, and fixed Back/Forward navigation not returning correctly after opening a completed automation run.
- Fixed Azure DevOps repositories sometimes being re-added as duplicate checkouts or losing access after their organization or project was renamed.
- Fixed checked task list items in the Markdown editor appearing muted and struck-through, so they now render the same as in the read view.
- Fixed cloud sessions losing their visible conversation history when a resume attempt hit a GitHub rate limit; history now stays visible with the rate-limit notice and a retry option.
- Fixed conversation search (Ctrl+F) jumping back to the previous match after scrolling away and returning to a conversation.
- Fixed dashed list markers disappearing in rendered markdown when a bulleted list contained a task item.
- Fixed featured MCP server cards all showing a loading spinner when installing just one of them.
- Fixed file and image attachments sometimes disappearing from the chat composer while deleting text or typing with an IME.
- Fixed file icons showing as folder icons when viewing file contents in the conversation.
- Fixed file warning banners overlapping the folder tree when it was open.
- Fixed forking from a response that comes before a message you've edited and rewound.
- Fixed Home and End keys in the message composer to move to the start or end of the current wrapped line instead of the whole paragraph.
- Fixed long questions in an active prompt being truncated, so you can now expand them to read the full text before answering.
- Fixed malformed issue and pull request references appearing in the composer when bulk-adding items whose titles contained backticks.
- Fixed model context window sizes being displayed and calculated as twice their actual value in the model picker and session usage.
- Fixed multiline Markdown quotes (with paragraphs, lists, and emphasis) rendering incorrectly in the file editor's Live mode
- Fixed panel tabs sometimes failing to respond to clicks when their labels showed or hid a tooltip during the click.
- Fixed pull request comments and reviews sometimes failing to load when the account lacked project access.
- Fixed pull request creation failing when the target branch had been rebased or deleted, and ensured branch comparisons refresh correctly right after a pull request is created.
- Fixed pull request creation notices in the conversation sometimes showing a duplicate or unconfirmed card instead of a single confirmed notice.
- Fixed pull request details sometimes getting stuck on the loading skeleton indefinitely; a Retry option and recovery message now appear when a refresh fails to load.
- Fixed pull request review comments not being staged correctly when the agent targeted a different workspace than the one it was running in.
- Fixed pull request title editing disappearing during background refreshes.
- Fixed remote sessions sometimes losing access to bundled skills and agents.
- Fixed reopening a session sometimes showing an empty conversation until it finished resuming
- Fixed repository search so partial owner/repo queries correctly find matching repositories instead of returning no results.
- Fixed scrolling session titles in the sidebar so they fade smoothly at both edges instead of clipping abruptly.
- Fixed session creation failing when starting a session from a repository checked out at a detached HEAD.
- Fixed sessions sometimes losing their loading indicator or showing a stale "compacting" label while resuming, before their full history had finished loading
- Fixed sessions staying marked as Working after the agent finished, when only a background command or server was still running.
- Fixed sign-in to some MCP servers (like Figma) that were rejecting reconnect attempts and never showing a Sign in button
- Fixed skills not running when invoked with extra text typed around the skill reference in a prompt.
- Fixed subagent compaction events incorrectly showing a "Compacting conversation" notice or clearing compaction progress in the parent conversation.
- Fixed table appearance and alignment options in the Markdown Live editor to match how tables render in read-only view.
- Fixed the /rubber-duck command failing with an unavailable model error instead of running normally.
- Fixed the /rubber-duck slash command sometimes not becoming available after switching a session's model.
- Fixed the agent not being able to set the workspace type or use the max reasoning effort when creating or restoring scheduled workflows.
- Fixed the find shortcut (Cmd/Ctrl+F) moving focus out of automation create/edit dialogs to the background search field.
- Fixed the mode you selected on Home (Plan or Autopilot) being reset back to Interactive when starting a new chat.
- Fixed the model picker's Auto option so each tier's explanation shows its AI credits discount, not just the currently selected tier.
- Fixed the pull request merge button hiding actionable blockers, such as failing or pending checks, behind a generic "Merge when ready" label.
- Fixed the pull request stack menu's timeline connectors being misaligned with the PR icons and base branch marker.
- Improved contrast of the placeholder text in the repository search input
- Links to generated files that use file URLs now open correctly instead of appearing as inert text.
- Opening an editor canvas for a file that doesn't exist now returns an error instead of silently showing an empty or incorrect canvas.
- Pasting a clipboard item that contains both an image and text into a prompt or comment composer now keeps the text instead of discarding it.
- Show the connector's name and clearer guidance when a managed MCP connector's cached tool list is out of date, instead of a generic server error.
- Sped up loading workflow run history and fixed connected companion devices getting stuck when navigation status could not be read.
- The review form now scrolls within its popover so the Submit review button stays reachable when the window is short.

## v1.1.21

### Highlights

- Generated artifacts like Markdown files now open in the Files tab alongside repository files, with a switcher between them and an option to promote an artifact into the repository.
- Custom agents that share a display name across plugins are now distinguished in the agent picker by their owning plugin.
- Renamed the "Start from scratch" option to "Chat" in session creation menus and project pickers.
- Fixed Cloud session responses sometimes stopping early and dropping later message content.
- Fixed an issue where a new remote session could get stuck indefinitely on "Preparing worktree" or "Preparing project".

### Changed

- Artifacts like generated Markdown files now open in the Files tab alongside repository files, with a switcher to move between them and an option to promote an artifact into the repository.
- Custom agents that share a display name across plugins are now distinguished in the agent picker by their owning plugin.
- Renamed the "Start from scratch" option to "Chat" in session creation menus and project pickers.

### Fixed

- Fixed a bug where finishing a background session could pull you away from the session or grid you had since selected.
- Fixed an issue where a new remote session could get stuck indefinitely on "Preparing worktree" or "Preparing project".
- Fixed an issue where a valid agent response with no visible reply could incorrectly show a "No response was returned" error.
- Fixed an issue where resuming a session could stall for up to 60 seconds when other sessions were resuming at the same time.
- Fixed Cloud session responses sometimes stopping early and dropping later message content.
- Fixed crashes in the code editor and table editing when working with certain scroll positions and markdown tables.
- Fixed inconsistent spacing on the pending reviews indicator dot in the pull request overview.
- Fixed keyboard focus being lost after hiding a repository from the sidebar when its group was first in the list
- Fixed pressing the right arrow key after the last cell of a Markdown table in the message composer, so typing continues after the table instead of staying stuck inside it.
- Fixed pull request and check status details sometimes failing to load on GitHub Enterprise when check app metadata was inaccessible.
- Fixed repository avatars not loading for GitHub Enterprise Server accounts in Quick Open, and reduced the delay before suggested repository avatars appear.
- Fixed sidebar session names continuing to scroll after the pointer leaves a row that remains focused, such as after clicking or dragging a pinned session.
- Fixed the `/agent` autocomplete in the prompt composer showing identical entries for plugin agents that share the same name; it now labels them with their owning plugin so you can tell them apart.
- Fixed the `#` and `@` mention menus showing "no results" when a lookup actually failed. They now show a clear error message with a Retry button instead.
- Fixed the Add tab button sitting flush against the edge in empty panes so it now aligns with the same inset used elsewhere.
- Fixed the pull request view repeatedly retrying after a rate-limit or fetch error, and prevented lower-priority errors from hiding the original error message.
- Fixed the Reviews tab count sometimes disappearing on a pull request after new comments loaded.
- Long or multiline answers to ask-user prompts are no longer truncated into a single line; the full response is now shown with its original line breaks.
- Restored Shades of Purple's authored syntax highlighting colors in the diff and code views.
- Terminal text now automatically adjusts contrast against colored backgrounds so it stays readable in every theme.
- The "Send now" button on queued messages now matches the composer's send button styling, with a compact appearance and a larger clickable target.
- The @, #, and & mention menus in the prompt composer no longer disappear silently when a search finds no matches; they now show a "No results found" message that's also announced to screen readers.
- Undo and redo now work reliably in the Markdown editor when switching between Live and Code modes.

## v1.1.20

### Highlights

- Generated Markdown artifacts now open in the Files tab alongside repository files, with a switcher to move between them and an option to promote an artifact into the repository.
- Custom agents that share a display name across plugins are now distinguished in the agent picker by their owning plugin.
- The "Start from scratch" option in session creation menus and project pickers has been renamed to "Chat".
- Fixed Cloud session responses sometimes stopping early and dropping later message content.

### Changed

- Artifacts like generated Markdown files now open in the Files tab alongside repository files, with a switcher to move between them and an option to promote an artifact into the repository.
- Custom agents that share a display name across plugins are now distinguished in the agent picker by their owning plugin.
- Renamed the "Start from scratch" option to "Chat" in session creation menus and project pickers.

### Fixed

- Fixed a bug where finishing a background session could pull you away from the session or grid you had since selected.
- Fixed an issue where a new remote session could get stuck indefinitely on "Preparing worktree" or "Preparing project".
- Fixed an issue where a valid agent response with no visible reply could incorrectly show a "No response was returned" error.
- Fixed an issue where resuming a session could stall for up to 60 seconds when other sessions were resuming at the same time.
- Fixed Cloud session responses sometimes stopping early and dropping later message content.
- Fixed crashes in the code editor and table editing when working with certain scroll positions and markdown tables.
- Fixed inconsistent spacing on the pending reviews indicator dot in the pull request overview.
- Fixed keyboard focus being lost after hiding a repository from the sidebar when its group was first in the list
- Fixed pressing the right arrow key after the last cell of a Markdown table in the message composer, so typing continues after the table instead of staying stuck inside it.
- Fixed pull request and check status details sometimes failing to load on GitHub Enterprise when check app metadata was inaccessible.
- Fixed repository avatars not loading for GitHub Enterprise Server accounts in Quick Open, and reduced the delay before suggested repository avatars appear.
- Fixed sidebar session names continuing to scroll after the pointer leaves a row that remains focused, such as after clicking or dragging a pinned session.
- Fixed the `/agent` autocomplete in the prompt composer showing identical entries for plugin agents that share the same name; it now labels them with their owning plugin so you can tell them apart.
- Fixed the `#` and `@` mention menus showing "no results" when a lookup actually failed. They now show a clear error message with a Retry button instead.
- Fixed the Add tab button sitting flush against the edge in empty panes so it now aligns with the same inset used elsewhere.
- Fixed the Reviews tab count sometimes disappearing on a pull request after new comments loaded.
- Long or multiline answers to ask-user prompts are no longer truncated into a single line; the full response is now shown with its original line breaks.
- Restored Shades of Purple's authored syntax highlighting colors in the diff and code views.
- Terminal text now automatically adjusts contrast against colored backgrounds so it stays readable in every theme.
- The "Send now" button on queued messages now matches the composer's send button styling, with a compact appearance and a larger clickable target.
- The @, #, and & mention menus in the prompt composer no longer disappear silently when a search finds no matches; they now show a "No results found" message that's also announced to screen readers.
- Undo and redo now work reliably in the Markdown editor when switching between Live and Code modes.

## v1.1.19

### Fixed

- Fixed the plan and files views getting stuck or failing to load after a session was idle for a while.
- Restored the "+" Add tab button in empty workspace and chat side panels.

## v1.1.18

### Highlights

- You can now edit issue and pull request titles and descriptions, and edit, delete, or hide comments.
- Pull request fix buttons now have a "Fix with instructions" option to add guidance before running the fix.
- A new Chats pill above the composer shows unread and input-required status, with quick navigation to side chats.
- Added a "New Session Without Project" File menu action (Cmd+Shift+N) to start a session without selecting a project.
- Added a "Check for updates" command to the command palette to check for a new app version on demand.

### Added

- Added a "Check for updates" command to the command palette that opens General settings and checks for a new app version on demand.
- Added a "New Session Without Project" File menu action with Cmd+Shift+N to start a session without selecting a project.
- Added a Chats pill above the composer showing unread and input-required status, with quick navigation to and deletion of side chats.
- Connectors now prompt to update your GitHub authorization when it's missing the access needed to manage connections and use connector tools.
- Pull request fix buttons now have a chevron with a "Fix with instructions" option that lets you add guidance before running the fix.
- You can now edit issue and pull request titles and descriptions, and edit, delete, or hide comments, with an edited indicator shown on changed comments.

### Changed

- Agent Merge's automated reply byline is now a compact subscript line instead of a note callout.
- An empty right panel now shows a launcher list for Changes, Browser, Terminal, Files, and Canvas instead of an empty tab bar.
- Clarified the descriptions for Auto's Efficiency, Balance, and Intelligence tiers in the model picker.
- Cross-session messages now show the destination session's title and an accurate sending/failure status instead of a generic label while delivery is in progress.
- Long session names in the sidebar now scroll into view on hover or keyboard focus so you can read the full name, and pull request numbers no longer appear inline in sidebar rows.
- Renamed the "Move to..." submenu to "Section" in the sidebar's session and quick chat context menus.
- Slowed down the scrolling animation for overflowing session names in the sidebar so they're easier to read on hover.
- The "/autopilot" command now sets a persistent objective, just like "/goal", instead of only switching the session mode.
- The session utility rail now shows three items per section before revealing more, so more sections fit on screen at once.
- The side rail toggle button now uses a dedicated icon instead of the generic settings icon.
- Website fetch tool calls now show the site's favicon, page title, and root website.

### Fixed

- Added a Retry button when an item's details fail to load in the standalone detail pane.
- Fixed a failure to submit pull request reviews that include many inline comments.
- Fixed a pending question sometimes becoming stuck after the app's backend process restarted.
- Fixed a rare issue where messages sent to a session could be silently lost if the session became idle before they were processed.
- Fixed Agency mode and related opt-in settings sometimes staying disabled even after being turned on.
- Fixed an issue where opening and closing a dialog such as Publish to GitHub could permanently stop an in-progress assistant reply from streaming.
- Fixed collection sessions dropping member repositories whose default branch differed from the collection's configured branch, and made retrying a failed collection session preserve each member's previously chosen path, branch, and checkout mode.
- Fixed conversation content showing through the interrupted-session banner.
- Fixed conversation entries for messages sent to My Copilot showing the stored chat title instead of "My Copilot".
- Fixed crashes caused by malformed or stale saved data in the spreadsheet viewer, code editor, cloud workflow triggers, and remote environment list.
- Fixed focus jumping away from a plan review's action buttons or feedback text when another plan review arrived at the same time.
- Fixed inconsistent button sizing in the plugin uninstall confirmation dialog
- Fixed inconsistent spacing and alignment of the change count next to the Changes label in the session panel.
- Fixed selecting a custom agent from a plugin sometimes failing with a "Custom agent not found" error.
- Fixed switching back to a terminal tab that had been open for a while sometimes showing a blank canvas for over a second before its output returned.
- Fixed the "No sessions yet" placeholder in empty custom sidebar sections so it aligns with the section heading instead of appearing indented like a session row.
- Fixed the browser preview on macOS so pages can enter fullscreen and print their content.
- Fixed the conversation transcript freezing and jumping to catch up while scrolling during periods of heavy activity.
- Fixed the file tree flickering and losing its place while an agent was actively writing files.
- Fixed the model picker becoming incorrectly disabled after starting a new chat with Auto selected, and removed a redundant locked environment badge shown for local-only chats.
- Fixed the pull request merge status incorrectly showing required checks as blocked when an optional check failed or a required check was still running.
- Fixed the recommended Power BI MCP server URL so it points to the correct endpoint.
- Fixed the repository Issues and Pull requests filter incorrectly showing 'Discard changes' when it hadn't been modified.
- Fixed the workspace tab strip's close buttons being incorrectly exposed to screen readers as part of the tab list.
- Grouped agent messages in the conversation now show a readable label instead of an internal tool name.
- Holding down a key on macOS now repeats the keystroke instead of showing the accent character picker.
- Images attached to prompts no longer appear as artifacts in the artifacts pill, utility rail, or artifact browser.
- Read agent activity rows no longer expose a raw agent ID when clicked.
- Removed Plan from the empty right panel's quick launcher for project-less chat sessions; Plan is still available from the Add tab menu.
- Repository rows in the sidebar now use the default cursor instead of a pointer cursor, unless the pointer-on-hover accessibility setting is enabled.
- The canvas folder view now updates to reflect files that are created, renamed, or deleted outside the app while the tree is open.

## v1.1.17

### Highlights

- Added a "Clear completed" action to remove all finished background activity at once.
- Added a source switcher to the Files tab to browse generated artifacts and added file/folder sources without leaving the tab.
- The "Start on system start" setting is now available to all desktop app users.
- The Goal pill in the composer now shows live status and expands to show the objective, completion summary, and AI Credits usage.

### Added

- Added a "Clear completed" action to the Background section so you can remove all finished background activity at once.
- Added a source switcher to the Files tab so you can browse generated artifacts and added file/folder sources without leaving the tab, keeping your selection when switching between them.
- The "Start on system start" setting is now available to all desktop app users.
- The Goal pill in the composer now shows live status (Active, Paused, Done) and expands to show the objective, completion summary, pause reason, turn count, and AI Credits usage.

### Changed

- Added a "Sources" header to the Files source picker to clarify session sources
- Improved the layout of elicitation choice prompts, aligning option labels and cleaning up redundant headings.
- Large sessions resume even faster by asking for a small bounded slice of recent history instead of reading the whole transcript from disk.
- Opening an existing priority now shows a read-only details view with an Edit button, instead of opening straight into the edit form.
- Removed the Goal status pill from the session utilities rail; Goal status remains available in the composer.
- Reorganized the right panel's add-tab menu, grouping Markdown editor and Insights under a new More submenu below Canvas and removing extra dividers.
- Screenshot annotations are now enabled by default after capturing a browser region.
- Session artifacts in the right rail now show file-type-specific icons (e.g. image thumbnails) matching the Files tab, instead of a generic file icon.
- Sessions created from projects and standalone work now use one shared session creation and navigation experience for everyone.
- Simplified the Accounts settings page into a single Connected accounts list with one Add account menu for GitHub.com, Enterprise Cloud, and Enterprise Server.
- The `github open <directory>` command now switches to your most recently active session for that project or worktree instead of always opening a new one. Use `github open --new <directory>` to open a fresh session.
- The macOS Dock icon's right-click menu now always shows sessions needing input, unread sessions, and recently used sessions—no need to enable it in Settings.
- The plan view no longer shows the read/source toggle when a plan has only to-do items and no plan text to edit.
- Wide tables in the conversation are now constrained to the column width by default; expand them anytime with the Expand tables command.

### Fixed

- Agent activity rows now show readable labels instead of raw agent IDs.
- Detaching or archiving a coordinated session no longer sends stale automatic notifications to its former parent session.
- Fixed a bug where a session that couldn't be reloaded would get stuck on a "Resuming session…" spinner instead of showing the recovery banner with a Retry button.
- Fixed an issue on Windows where the app could reopen in a borderless fullscreen state with no way to return to the normal window.
- Fixed an issue where agents could not use a provider's own CLI (such as `az repos pr create`) to open pull requests for non-GitHub repositories when explicitly asked to.
- Fixed an issue where automatic retries after a failed conversation resume would hide the recovery message and Retry button.
- Fixed an issue where pressing the up arrow in an empty prompt box could recall an internal coordination message from another session instead of your last prompt.
- Fixed an issue where the workspace sidebar could take minutes to appear for users with a large CLI session history.
- Fixed an issue where typing in the Share feedback dialog could be redirected to the message composer if a workspace finished loading while the dialog was open.
- Fixed archived chats' scheduled automations (and those of their side chats) sometimes continuing to run instead of being removed.
- Fixed content in the workspace side panel being clipped by 1 pixel at the right edge during and after resizing.
- Fixed crashes in the browser preview and code editor caused by rare timing issues during window teardown and text restoration.
- Fixed Find in the diff view showing a stale match count and highlighting the wrong text after switching between Committed and All changes.
- Fixed intermittent failures setting up a workspace on Windows when antivirus, indexing, or another process briefly locked a file.
- Fixed issue links on GitHub Enterprise Server accounts not opening in the session's right panel.
- Fixed keyboard focus being lost when setting an account as default in Settings → Accounts.
- Fixed reasoning and tool activity unexpectedly splitting apart while streaming in Balanced response verbosity mode.
- Fixed setup scripts for branch workspaces running against the wrong folder before the branch's checkout was finalized.
- Fixed the merge button and merge blockers incorrectly reporting required checks as failed when only optional checks had failed.
- Fixed the onboarding health check screen losing its results, export/copy buttons, and keyboard focus when re-checking failed
- Fixed the sidebar unread indicator replaying its animation when expanding or collapsing sections instead of only when a session becomes unread.
- Pasted session references in the message composer now show a distinct chat icon, use the correct session name, and never display raw internal notification text as their label.
- Quick Open no longer shows a destination picker when there's only one place to open the repository.
- Retrying a failed canvas extension check no longer shifts the layout of the Installed extensions list.
- Session mentions in the composer and chat now show consistent icons and live status indicators, matching their appearance in the sidebar.
- The Dim color variant in Settings → Themes is now only offered for GitHub Dark, so it can no longer be applied to GitHub Light or an external palette where it doesn't render correctly.
- The sidebar now scrolls the active workspace or chat session into view when you navigate to it.
- Tool calls no longer jump around or collapse into a group while a response is still streaming; they stay in place until the response finishes.

## v1.1.16

### Highlights

- Open app settings directly from the message composer with the new /settings slash command.
- Draw freehand annotations on screenshots using a new pencil tool.
- Hide projects from the sidebar without removing them, and re-enable visibility anytime from Project Settings.
- Zoom and pan images in full-screen preview, with previous/next navigation and a zoom toolbar.
- New sessions now default to GPT-5.6 Sol with medium reasoning.

### Added

- Add a `/settings` slash command to open app settings directly from the message composer.
- Added a pencil tool to draw freehand annotations on screenshots
- Hide projects from the sidebar without removing them, and re-enable visibility anytime from Project Settings.
- When using Auto mode, a notice now appears when the model actually used for a response changes, while Auto remains selected.
- Zoom and pan images in the full-screen preview, with previous/next navigation and a zoom toolbar with presets and fit-to-window.

### Changed

- Changed the default model for new sessions to GPT-5.6 Sol with medium reasoning.
- In Balanced verbosity, completed reasoning is now shown alongside the tool activity it led to instead of as a separate row.
- Increased the size of the sidebar read and unread status dots for better visibility.
- Links to sessions in conversation text now render as compact reference badges instead of plain links.
- Profile updates and session plan responses in the conversation view now show a compact, collapsible summary instead of raw tool output, with full details still available on demand.
- Replies generated in Auto mode now show which model produced the response in the hover metadata, instead of just "Auto".
- Simplified account settings labels and descriptions for GitHub.com, Enterprise Cloud, and Enterprise Server.
- The app name and version in the About dialog can now be selected and copied independently.
- The composer now shows a single combined control for model, reasoning effort, and context window selection by default.
- Updated the terminal and diff icons to a simpler, unboxed style.

### Fixed

- Automation runs whose session, workspace, or local worktree is no longer available now show the correct status immediately instead of stale Stop/Open controls.
- Background agents that get auto-promoted from a synchronous sub-agent call now correctly show up in the Background Agents UI instead of disappearing silently.
- Code review agents now show accurate messaging about whether the agent can commit and push to a pull request's branch, including while those settings are still loading.
- Decision prompts now show consistent, persistent letter labels (A, B, C…) on every option and the freeform answer, even when keyboard shortcuts are disabled.
- Fixed a brief flash of outdated results when searching grouped lists in pickers such as the repository and model pickers.
- Fixed a bug where a code block inside a bulleted list in the markdown editor could swallow the rest of the document if the closing fence had a trailing space or tab.
- Fixed a bug where a message you had already sent could reappear in the composer after a temporary connection loss.
- Fixed a bug where a session could appear stuck showing as running after a permission prompt.
- Fixed a bug where opening the Add Enterprise Cloud account deep link in Settings could leave keyboard focus on the server address field instead of the page heading.
- Fixed a bug where routine workspace cleanup could delete a worktree, including any uncommitted work, while a session or run tied to it was still active.
- Fixed a message with a reference sometimes appearing twice while it was still being sent.
- Fixed a rare crash that could happen after the app had been running for a long time with idle sessions in the background.
- Fixed a resumed session's first message sometimes hanging indefinitely; it now fails with a retry prompt after 30 seconds if the session isn't ready.
- Fixed a reused branch workspace keeping the previous session's name instead of picking up the new session's automatically generated title.
- Fixed a session incorrectly showing as still working after reload when only a detached background shell remained running.
- Fixed an issue where opening an extension canvas could steal keyboard focus from the message composer while typing.
- Fixed an issue where restoring an archived workspace could reapply the wrong saved uncommitted changes.
- Fixed an issue where starting a new local session for a project could fail or reuse an existing session instead of creating an independent one.
- Fixed assistant responses sometimes appearing duplicated in the conversation.
- Fixed attachment and reference pills in the message composer appearing oversized in compact composer surfaces.
- Fixed checked task-list items in rendered Markdown incorrectly appearing with strikethrough text.
- Fixed code block, table, and link controls in text editors overlapping surrounding content or becoming detached when scrolling.
- Fixed collapsed file headers in the diff view shifting position when other files nearby were expanded.
- Fixed colors for diff code blocks so additions and deletions are colored correctly, including in colorblind mode.
- Fixed configured reasoning efforts disappearing from settings and the composer when reopening a custom provider model right after saving it.
- Fixed confirmation dialogs (like closing a terminal or deleting a workspace) sometimes reopening with the "Don't ask again" checkbox still checked from a previous, unconfirmed attempt.
- Fixed conversations and sessions appearing stuck as Working after queued prompts finished running.
- Fixed crashes on startup and while setting up voice input, so the app now recovers instead of failing.
- Fixed custom agents without a name showing as blank rows in agent pickers; they now display their stable agent ID instead.
- Fixed date and number filter pills to correctly reflect replaced filter values and keep focus while editing a numeric range.
- Fixed delayed cleanup of the sync tooltip's resize observer when switching tabs or removing the action from the changed files toolbar.
- Fixed deleted sessions and projects sometimes reappearing in the sidebar due to stale updates arriving after deletion.
- Fixed Dock clicks failing to bring the app window forward or navigate after opening an embedded browser or canvas.
- Fixed GitHub Enterprise account avatars showing initials instead of the actual profile picture.
- Fixed idle remote sessions being unnecessarily reconnected and waking their environments during background checks.
- Fixed image preview borders painting over overlapping UI in conversations.
- Fixed image previews from agent responses to support left/right navigation between images in the same group, matching the behavior for user-uploaded images.
- Fixed issue activity failing to load on GitHub Enterprise Server.
- Fixed keyboard focus being lost after deleting an automation or removing a project from the sidebar.
- Fixed keyboard focus not reliably landing on the reconnect button or the repository name field when the connection-lost overlay or the publish-to-GitHub dialog appear.
- Fixed nested bulleted, numbered, and checklist items in messages showing a duplicate bullet, and fixed their indentation being lost when copying the message text.
- Fixed pasting an exact GitHub Enterprise Server repository URL into Add Repository not being recognized, and repositories with the same ID on different GitHub hosts being incorrectly treated as duplicates.
- Fixed photos taken in portrait orientation appearing sideways or mirrored after being resized as message attachments.
- Fixed selected text becoming unreadable (dark-on-dark or light-on-light) in the message composer, live Markdown editors, and read-only previews when using custom themes.
- Fixed sessions on a WSL host sometimes running in the wrong directory when a new worktree was created for them.
- Fixed the Always ask permission setting sometimes not applying to a new session's first tool call, letting it run before you were prompted.
- Fixed the changed files list occasionally keeping keyboard selection on a file that had been removed and later reappeared.
- Fixed the conversation view losing your scroll position when scrolling up while a response was still streaming in.
- Fixed the file view sometimes keeping a stale text selection (and copying its text) after switching files or the file's content changed.
- Fixed the inbox search field sometimes discarding recently typed text or reverting to an older query while filters were being edited.
- Fixed the Installed tab in Customize incorrectly claiming a resource type wasn't installed when a search query filtered out that section's items.
- Fixed the interrupted-session banner briefly reappearing after clicking Resume.
- Fixed the model menu not showing newly available models until the app was restarted.
- Fixed the model picker sometimes listing newer model generations below older ones within the same provider and tier.
- Fixed the plugins list getting stuck loading indefinitely when a request for it never received a response.
- Fixed the repositories step of onboarding sometimes briefly showing incorrect repository selections or an empty-selection hint flicker before settling on the correct defaults.
- Fixed the repository name field being focused before screen readers announced the "Create new repository" dialog and field label.
- Fixed the sidebar unexpectedly scrolling to the top when opening a project's context menu or collapsing an expanded session group.
- Fixed the skill name error in the Create skill dialog so it names the specific rule that was broken instead of a generic message.
- Fixed tools and paths from your WSL shell profile (such as nvm, ~/.local/bin, and Cargo binaries) not being available to the agent when working in a WSL project.
- Improved scrolling smoothness in the diff view when many files are collapsed.
- Increased the initial wait for session tools from 30 to 60 seconds to reduce premature message timeouts during startup.
- My Work now explains why a new view can't be created once you've reached the 10-view limit, instead of silently ignoring the action.
- Picked elements are now inserted at your cursor position in the composer instead of always being added at the end.
- Show the login action when a private marketplace catalog fails to load due to a GitHub authentication error, instead of only showing an error message.
- The screenshot annotation toolbar now stays fixed near the top of the editor instead of jumping between edges while resizing the captured region.

## v1.1.15

### Highlights

- Added a `/goal` command to set a persistent objective for autopilot to work towards in local sessions.
- Editing and saving files, including whole-file diff changes, now works in WSL, Direct, and Mission Control workspaces, with conflict detection.
- You can now attach images and videos to pull request descriptions by pasting, dragging, or selecting files.
- You can now install MCP servers via a deep link, which opens a prefilled review form for confirmation before adding the server.
- Added a Power BI MCP server to the connector catalog, supporting both a hosted remote connection and a local server option.

### Added

- Added a "Show in Finder"/"Show in Explorer" action for local chat session paths in the session header menu.
- Added a `/goal` command to set a persistent objective for autopilot to work towards in local sessions.
- Added a None option for session complete and needs-input sounds, so each can be muted independently.
- Added a Pinned filter and column to Manage sessions, so you can find, review, and safely bulk-delete pinned sessions.
- Added a Power BI MCP server to the connector catalog, supporting both a hosted remote connection and a local server option.
- Added a remappable keyboard shortcut to start screenshot capture in the browser preview, and updated the Pick & Polish tooltip to show both the shortcut and the Shift-click gesture.
- Added a right-click context menu to the prompt composer with paste, paste without formatting, and a toggle to view or edit the raw text of your prompt.
- Added a way to resume a session by pasting its session ID into Quick Open or via the sidebar's new menu.
- Added an inline archive action to custom sidebar groups that contain merged or closed pull request sessions.
- Added Azure CLI authentication as an option for Microsoft Foundry model providers, letting you connect using your existing `az login` session instead of an API key.
- Assistant messages can now include links to other sessions, letting you navigate directly between related sessions.
- Attach images and videos to pull request descriptions by pasting, dragging, or selecting files, alongside the existing link action.
- Code review agents now let you configure reasoning effort in addition to the model.
- Editing and saving files, including whole-file diff changes, now works in WSL, Direct, and Mission Control workspaces, with conflict detection if a file changes remotely before you save.
- Featured extension, skill, and MCP sections now show a looping carousel with chevron and keyboard navigation when more than three items are available.
- Pasting a GitHub issue or pull request URL into the relation picker (sub-issues, blocking/blocked-by, linked issues, and linked PRs) now switches to that repository and surfaces the matching item ready to select.
- Pull request numbers in the merge stack card now open in your browser, and a copy-link button appears on hover or keyboard focus.
- Selecting text in a pull request or issue description now offers Quote and Add to Side chat actions when viewing it in a chat session, in addition to Copy.
- Session IDs shown in Chronicle results are now clickable, letting you open or resume that session directly.
- Shift-click the Pick & Polish button to jump straight into screenshot selection, which stays active after you release Shift.
- Show before/after image previews for changed PNG, JPG, and SVG files in the diff view
- The composer's "+" menu now lists project files/folders, issues/PRs, and sessions as quick-insert shortcuts alongside the file attachment options.
- The pull request stack menu and merge drawer now show the stack's number (e.g. "Stack #123") alongside its position.
- You can now install MCP servers via a deep link, which opens a prefilled review form for confirmation before adding the server.
- You can now jump to or create a session for another pull request in a stack directly from the merge box.
- You can now open a `session/new` link with an `issue` parameter to create an issue-linked session directly.
- You can now view schedule details and cancel a scheduled automation directly from its pill in the composer.

### Changed

- Agents can now create new top-level sessions directly instead of always nesting them under the current session.
- Clicking a commit in the commits menu now selects only that commit; hold Shift and click to select a range of commits.
- Conversation transcripts that load after the initial paint now fade in smoothly instead of appearing abruptly.
- Conversation views now default to Balanced verbosity, which groups settled tool calls into a collapsible panel while keeping active tool work visible.
- Deep links now show a clear error message with a way to view details and copy the error when the link's target can't be found or an action from the link fails.
- Improved accessibility of required fields in workflow forms, with clearer screen reader announcements and more consistent required-field labeling.
- Landmark navigation (F6 / Shift+F6) now shows a visible focus indicator when it moves between the sidebar, main content, and view header, and appears in the keyboard shortcuts dialog and Settings > Accessibility.
- Made the enable/disable toggle switches in the Customize lists more compact.
- Made the feedback input in the plan review composer more compact and kept the model picker available while reviewing a plan.
- Markdown source mode now uses a code editor with line numbers and syntax highlighting.
- Moved the Azure DevOps MCP server to the Development category in the MCP catalog.
- Redesigned the Environments settings page to show a single deduplicated list of connected and available environments, keep stopped WSL environments visible and connectable, and collapse long offline environment history.
- Refined My Work list rows at narrow widths to keep the title and status readable, with author or assignee avatars shown in a trailing column.
- Removed the single-key "R" retry shortcut on the onboarding repositories error screen and announced the load error to screen readers.
- Renamed remaining "Quick Chat" labels to "Chat" in the tray menu, sidebar, and Accessibility settings.
- Renamed the "Extensions" submenu in the right sidebar's add-tab menu to "Canvas".
- Renamed the Atlassian featured canvas to Jira and updated its icon in Customize.
- Required fields are now clearly marked and optional fields are labeled "(optional)" in the create repository, publish to GitHub, add MCP server, feedback survey, and skill editor forms, improving clarity for screen reader and keyboard users.
- Screenshot annotation arrows now scale proportionally to their length with a tapered body, so arrows look more consistent regardless of size.
- Screenshot annotations are now enabled by default after capturing a browser region.
- Session titlebars now show the project name alongside the branch name (e.g. `project/branch`) for easier context when working across repositories.
- Session titles are now generated in the background after your first message, instead of delaying the assistant's initial response.
- Shell read rows in the conversation now show the originating task, live elapsed time and status, and can be expanded to reveal the captured output.
- Simplified collapsed file view rows in the conversation to show just the file name, without the line range or line count.
- Simplified the empty and error states in the Changes panel with more concise messaging.
- Simplified the notice shown when some skills fail to load into a single row, with details, retry, and dismiss actions.
- Standardized the Installed and Add server states in the MCP extensions list so they look and read the same across categories and search results.
- The create issue dialog no longer shows red asterisks on required fields; optional fields like description and assignee are now labeled "(optional)" instead.
- The Run menu now names the active script in its running-state actions, so it's clear which script Stop, Restart, and View logs apply to.
- Tool calls from the Computer Use tool now show a mouse-pointer icon instead of a generic MCP icon.
- Updated the Power BI MCP server description in the recommended server catalog to better describe its semantic model authoring capabilities.
- When a session referenced from Chronicle or a deep link can no longer be resumed, you're now shown a confirmation dialog to start a fresh session on the same branch instead of an error message.
- Wide markdown tables in the chat transcript now expand to use available horizontal space instead of squeezing into the narrow reading column, only scrolling once they've grown too wide.

### Fixed

- Automations with a manual trigger no longer show a non-functional "Disable automation" command, since manual automations can't be disabled.
- Built-in canvases now appear before installed extension canvases in Customize.
- Built-in canvases now show their tailored icon in the Installed inventory instead of a generic fallback icon.
- Cancelled checks on a pull request are now grouped as skipped instead of being counted as failures.
- Clicking a check row in the pull request checks list now opens the actual check run instead of sometimes going to the reporting app's generic details page.
- Completed sessions no longer jump out of the Working section in the sidebar while you're viewing them; they move to Done after you navigate away.
- Copilot code review severity badges in review summaries now render as sharp icons instead of blurry images.
- Diagnostic output dialogs now use the selected theme's background instead of a fixed muted surface.
- Extension canvases now track the panel smoothly while resizing the window instead of jumping to their final size after you stop dragging.
- Fixed a bug where a Copilot "pick one" question prompt would repeatedly steal keyboard focus, dropping or misplacing keystrokes typed elsewhere on the page.
- Fixed a bug where a remote session could remain stuck showing as busy after the app restarted while a tool was still running.
- Fixed a bug where approving a plan in a Side chat would switch the workspace away from its main conversation and open the Plan tab unexpectedly.
- Fixed a bug where starting a new chat could occasionally be replaced by an empty session instead of continuing the one you started.
- Fixed a chat session becoming disconnected and unable to accept new prompts right after restoring an archived workspace.
- Fixed a completed automation run incorrectly showing a session unavailable error and blocking the composer when switching to chat.
- Fixed a duplicate attachment chip appearing when adding a folder or non-image file to the prompt composer.
- Fixed a flicker and choppy arrow movement when hovering over home page suggestion cards.
- Fixed a message sometimes appearing twice in the conversation, once in the transcript and once in the queue.
- Fixed a misleading message that claimed you had used 100% of your allowance for any unrecognized rate limit; it now shows a neutral "You've hit a limit" message instead.
- Fixed a pasted issue or pull request reference in the message composer spinning forever when it couldn't be loaded; it now shows a clear "Couldn't load" state instead.
- Fixed a race condition where Agent Merge could interrupt an active turn instead of waiting for it to finish.
- Fixed a rare issue where sending a message could leave the conversation stuck with no response; you'll now see a clear error and can retry.
- Fixed a session sometimes appearing idle or complete, releasing keep-awake, or missing notifications while it was still waiting on a background subagent task.
- Fixed a session sometimes appearing stuck as running after sending a message that the runtime never acknowledged.
- Fixed a session sometimes remaining stuck showing as loading after the backend had already finished responding.
- Fixed a transient error and duplicate prompt that could appear when a queued follow-up message started after a remote session's turn completed.
- Fixed a workspace briefly appearing to have uncommitted changes and showing a Create PR button right after it was created.
- Fixed a workspace that could remain stuck showing as initializing after it had actually finished setting up.
- Fixed accessibility issues on the onboarding Health Check step: copying results now announces success to screen readers, and the Check again and Export logs buttons keep keyboard focus while busy.
- Fixed accessible names for the sidebar's back, forward, new, and user menu buttons so screen readers and voice control announce the visible label first.
- Fixed agent merge action settings so enabling it in one session no longer overwrites or hides another session's saved choices.
- Fixed Agent Merge getting stuck without acting when it couldn't verify whether a pull request still had unresolved review comments.
- Fixed an error that could occur when pasting text while a horizontal rule was selected in the message composer
- Fixed an issue where a closed dropdown panel could leave an invisible overlay in place that blocked clicks anywhere in the window.
- Fixed an issue where connecting to a WSL environment could fail to register or start the managed daemon depending on the user's shell configuration.
- Fixed an issue where deleting a session could sometimes fail with a "Directory not empty" error while its workspace was still being set up.
- Fixed an issue where opening the same browser preview in multiple sessions could cause the app to freeze.
- Fixed an issue where pull request and issue conversations could show fewer comments than actually loaded after the conversation stream reconnected.
- Fixed an issue where quickly switching between chats could show the wrong scroll position or message content briefly.
- Fixed an issue where recovering a stalled chat session could leave it permanently stuck instead of restarting cleanly.
- Fixed an issue where resuming or reopening a chat could briefly make its tools unavailable, or interrupt tools in other open chats.
- Fixed an issue where sending a follow-up message right after reconnecting to or resuming a session could start a duplicate response instead of queuing against the one already in progress.
- Fixed an issue where the message composer could steal keyboard focus away from Quick Open.
- Fixed an issue where your initial prompt could be lost from the composer if a session restarted before it was sent.
- Fixed an unintended horizontal scrollbar appearing in the feedback textarea when sharing feedback.
- Fixed archiving or deleting a remote workspace failing after restarting the app or host.
- Fixed assistant responses briefly appearing incomplete when they contained a GitHub pull request or issue link
- Fixed authentication for private GitHub plugin marketplace sources that specify a branch or ref
- Fixed automatic session update notifications sometimes being shown as a queued message waiting to be sent, even though nothing was queued.
- Fixed automation cards with multiple triggers crowding or overflowing by showing a compact "Multiple" badge that reveals the full trigger list on hover.
- Fixed background shell details sometimes showing "No output was captured" even after output had been read.
- Fixed background task activity sometimes appearing stuck on "Waiting for activity…" even while the task was actively running.
- Fixed background tasks sometimes staying stuck showing "Working" even after the task had actually finished.
- Fixed being signed out of Copilot entirely when only a secondary GitHub account's token expired, instead of only prompting to reauthorize that account.
- Fixed browser previews on Windows sometimes showing a blank placeholder instead of the requested page.
- Fixed cloud automation pull request triggers so selecting multiple events keeps all of them instead of replacing the previous selection.
- Fixed collapsed "N unmodified lines" rows in the diff view shifting out of alignment when opening a comment on a diff.
- Fixed collapsed file headers growing taller than expected when the diff pane was narrowed with line wrapping enabled.
- Fixed completed background tasks sometimes getting stuck in the composer and failing to clear.
- Fixed conversation compaction getting stuck showing "Compacting conversation..." indefinitely when the session was interrupted; it now shows a clear failure message instead.
- Fixed Copilot CLI processes sometimes continuing to run in the background after closing or quitting the Windows app.
- Fixed Customize discarding an unsaved skill draft without warning when a deep link opened a different tab or dialog; you'll now be prompted to keep editing or discard.
- Fixed deep links that open a new session scoped to a repository that isn't already attached, and error dialogs for a failed repository add now name the repository.
- Fixed delegated sessions sometimes never notifying you when their task finished.
- Fixed diff code text running against the right edge of the diff view, so wrapped lines no longer look clipped.
- Fixed disabled custom cron scheduled workflows being unexpectedly re-enabled after restarting the app.
- Fixed disabled danger buttons showing a red border on hover, which made them look interactive.
- Fixed dragging a tab along the tab bar sometimes accidentally splitting the pane.
- Fixed extra padding around short completed messages in the chat conversation.
- Fixed featured cards in Customize appearing with uneven heights when their descriptions wrapped to different numbers of lines.
- Fixed find in Markdown files failing to highlight any matches, and sometimes throwing an error, when the file contained a dotted capital İ.
- Fixed find-in-file jumping to the next or previous match freezing the app briefly when searching large files.
- Fixed git operations using the wrong GitHub account's credentials when multiple accounts share the same host, causing failures on repos owned by a non-default account.
- Fixed GitHub Enterprise Cloud address errors during onboarding relying on color alone; error messages are now labeled with text so they're clear regardless of color perception.
- Fixed image thumbnails in background task tabs not opening the full-size preview
- Fixed images sent earlier in a conversation sometimes failing to display after resuming a session
- Fixed images shown in tool results disappearing after the original file was deleted or when reopening a chat.
- Fixed inconsistent vertical spacing around "file deleted" and other no-diff notices in the diff view.
- Fixed issue and pull request creation failing on GitHub Enterprise Server repositories when the linked account was lost; the agent now guides you to complete the creation with the local GitHub CLI instead.
- Fixed keyboard focus being lost after removing an advanced filter pill in the My work filter bar.
- Fixed keyboard focus being lost after renaming a file or folder in the Files tree
- Fixed keyboard focus jumping away from the selected plan option when returning to a session with a pending exit-plan decision.
- Fixed keyboard/screen reader focus sometimes moving away from the step heading when navigating between onboarding steps.
- Fixed linked identifiers in Markdown tables (like PR numbers) wrapping character by character instead of keeping a readable column width.
- Fixed long chat histories with subagent activity sometimes loading incompletely or out of order.
- Fixed Markdown content shifting position (tables, checkboxes, code blocks, headings, and lists) when switching between editing and reading a document
- Fixed markdown rendering incorrectly hiding a leading horizontal rule and the content after it as frontmatter.
- Fixed Markdown task lists rendering duplicate checkboxes for items with extra paragraphs or content
- Fixed MCP servers provided by a plugin showing an empty or misleading configuration editor. They now show as read-only, with enable/disable, connection status, and OAuth sign-in still available.
- Fixed Mermaid diagrams keeping their old colors when switching the app theme, instead of updating to match.
- Fixed messages sometimes getting stuck without starting instead of sending right away
- Fixed new sessions sometimes taking a very long time to start when many workspaces were being cleaned up in the background.
- Fixed Overview reporting the wrong Git version on macOS when a different Git install is used for repository operations
- Fixed PageDown and PageUp in the prompt composer moving the background view instead of scrolling within a long prompt.
- Fixed queued follow-up messages disappearing from the composer when a busy session's runtime restarts.
- Fixed Quick Open sending a cancelled private preview code to GitHub's search after dismissing the private preview page.
- Fixed repository configuration trust prompts failing to apply for WSL-hosted sessions when accepted right after the session started.
- Fixed screen readers not announcing option position, count, and selection state in dropdown pickers with unlabeled groups.
- Fixed screen readers not announcing the selected provider or the "Add provider" option in model provider and MCP server pickers.
- Fixed screenshot annotations showing resize handles and staying selected while drawing, and fixed resizing the capture region distorting existing arrows, rectangles, and comments.
- Fixed searching for a pull request or issue by number with a leading "#" (e.g. "#3026") in Create from
- Fixed session creation failing for GitHub Enterprise Server repositories when using a GitHub.com or GitHub Enterprise Cloud account for Copilot.
- Fixed session creation failures and hangs silently discarding your prompt and error details; failures now stay visible and can be retried.
- Fixed sessions incorrectly showing as still working after their background tasks had already finished.
- Fixed sessions sharing a CLI process getting stuck appearing to run after that process failed; affected sessions now show as interrupted and resume successfully on a new process.
- Fixed sessions sometimes staying stuck in a running state after delegating work to a background session.
- Fixed sessions using a custom agent without branch/session rename tools getting instructions that required those tools
- Fixed sessions with inherited auto-approval unexpectedly reverting to manual approval and prompting for command tools after a permissions refresh.
- Fixed shapes in the PowerPoint canvas that take their fill color from the slide theme not rendering.
- Fixed slash command cards losing their rich formatting and showing raw reference markup instead of readable labels.
- Fixed Streamer Mode hiding the Environments settings tab, which blocked access to WSL hosts.
- Fixed suggestion menus (like @-mentions, emoji, and slash commands) not reopening after being dismissed and then retyping the same text.
- Fixed suggestion popovers (like @file or @session mentions) staying visible on top of dialogs such as Settings when opened via keyboard shortcut.
- Fixed the app crashing when opening certain malformed Excel (.xlsx) files, showing a file-open error instead.
- Fixed the app failing to start on some older macOS versions.
- Fixed the app not picking up an updated GitHub Copilot plan or access until you signed out and back in.
- Fixed the browser preview sometimes appearing over the wrong session after switching sessions.
- Fixed the bulk-delete dialog so sub-sessions of a pinned session are also protected from accidental deletion.
- Fixed the Cancel button in the skill editor dialog not closing the dialog when no changes were made.
- Fixed the changed files view losing resolved conflict files and going blank while validation ran during a merge or rebase, instead of showing live progress until the operation completes.
- Fixed the chat composer replacing an entire bracketed token (e.g. a file path) when clicking or arrowing into it to edit a single character.
- Fixed the composer not showing skill suggestions when typing "/" right after starting a new line with Shift+Enter.
- Fixed the Create skill dialog incorrectly warning about unsaved changes when reopened with an empty form.
- Fixed the Customize view's category tabs disappearing or becoming unreadable at narrow window widths
- Fixed the diff view scrolling to the wrong position when expanding or collapsing a review thread.
- Fixed the Extensions "Plan, build, and ship" cards prematurely stacking into a single column at moderate window widths.
- Fixed the featured Figma MCP server preset to pre-fill the correct remote HTTP endpoint instead of a stale local address.
- Fixed the GitHub authorization banner sometimes showing no explanation when your authorization was rejected.
- Fixed the MCP server editor dialog resizing and the server list shifting while opening, and prevented a stray tooltip from appearing over the extensions carousel after closing the dialog with Escape.
- Fixed the model picker briefly showing a raw model ID or an error state when resuming a session
- Fixed the model picker occasionally failing to load models with a "catalog unavailable" error on a cold app start.
- Fixed the model picker showing a "Retry loading models" error when reopening a session that needed to reconnect its runtime.
- Fixed the New Issue dialog briefly showing "No assignees found" while assignee search results were still loading, and improved assignee search to include all repository collaborators.
- Fixed the palette search box in Settings > Themes so leading or trailing spaces no longer hide matching palettes.
- Fixed the pull request Files view getting stuck scrolled to the top after returning from a commit view, so scrolling and navigating to other changed files works normally again.
- Fixed the quota gauge sometimes showing stale usage for the previous account or project after quickly switching between them.
- Fixed the recommended Fabric IQ MCP server preset, which pointed to an endpoint that returned an error when connecting.
- Fixed the right-click context menu on an inactive tab sometimes appearing in the corner of the window instead of at the click location.
- Fixed the scheduled session indicator in the sidebar disappearing or replacing the session status icon; it now stays visible alongside the status for every session state.
- Fixed the send and queue icons in the compact composer button appearing offset when the operating system text size is increased.
- Fixed the session usage pane showing a sub-agent's context breakdown instead of the main session's while sub-agents were running.
- Fixed the Steer and Queue shortcut tooltip in the message composer showing an extra keycap and incorrect spacing.
- Fixed the Windows app becoming unresponsive after a WebView2 crash by automatically restarting instead of leaving a black window.
- Fixed typing in the prompt composer sometimes appearing reversed or showing an unexpected gray suggestion on macOS.
- Fixed uneven spacing and an extra divider between the My work header and its filter tabs, and aligned them with the pull request and issue detail tabs.
- Fixed workspaces sometimes getting stuck on "Preparing workspace" when branch list refreshes queued ahead of workspace startup.
- Fixed WSL worktrees using directory names that could be misread by editors, which sometimes caused an integrated terminal to open in the wrong folder.
- Forked sessions now correctly receive their own workspace context instead of continuing to reference the original session's worktree.
- Improved accessibility of model provider setup and settings forms by clearly marking required and optional fields for screen readers, and showing an "(optional)" label only on fields that can actually be left blank.
- Improved contrast of placeholder text in message and search fields.
- Mathematical formulas and equations now render correctly in chat responses, including inline math inside list items.
- MCP server connection failures now show the underlying error details when available, instead of just a generic "Connection failed" status.
- Nested sessions started from a session in a manual sidebar group now inherit that group instead of appearing outside it.
- Pressing Escape while filter query suggestions are open now dismisses just the suggestions, so it no longer also closes a surrounding dialog or panel.
- Pull and Sync are now unavailable when local changes are present, with guidance to commit, stash, or resolve them first.
- Questions asked by the agent, along with any draft answer you were typing, are now restored if the app or session is restarted before you answer.
- Quoting selected text in Side chat now inserts it into the Side chat composer instead of the main composer.
- Reduced jank and flickering placeholders when scrolling through comment-dense pull request diffs
- Removed the `&` session mention option from the prompt composer on cloud sessions, since those references couldn't be resolved there.
- Restored the branch name next to the session title in the workspace titlebar.
- Resuming a chat by session ID (or clicking its reference in a message) now reopens the existing chat instead of mistakenly adopting it into a new project and workspace.
- Screen readers now announce the API key and model ID field hints on the model provider setup screen during onboarding.
- Sessions that got permanently stuck failing to resume with remote control enabled now automatically resume with remote control turned off, with a toast explaining what happened and how to turn it back on.
- Show a clear "Worktree missing" message and recovery option when a session's linked local worktree can no longer be found, instead of silently replacing the session or losing conversation history.
- Sidebar group headers no longer show a pointer cursor or reveal the collapse/expand arrow when hovering elsewhere in the group; the arrow now only appears when hovering the header itself.
- The branch picker no longer appears for Workspace sessions on a remote host, since remote workspaces always use the host checkout's current branch.
- The composer now shows when Copilot is running commands in a sandbox because it couldn't confirm your organization's policy, instead of incorrectly reporting the sandbox as off.
- The loading indicator now shows "Resuming session" while a previous session is resuming, instead of a stale or misleading status.
- The model picker now keeps your configured provider models selectable and shows a clear, retryable message when Copilot's model list temporarily fails to load, instead of getting stuck loading or prompting you to sign in again.
- The Run button's tooltip and accessible name now show the default script it will run when multiple run scripts are configured.
- Typing `/fleet` in front of a prompt in a new, unsent chat no longer refuses the message with a remote-host error — it starts the chat as a Fleet, matching Home and workspace drafts.
- WSL connection and project errors now show clear recovery guidance naming the affected distribution instead of raw internal error details.

## v1.1.14

### Highlights

- Model, reasoning effort, and context window selection are now combined into a single menu in the message composer.
- Added an "Open in external browser" option to the context menu for browser preview tabs.
- Fixed Agent Merge sometimes treating a pull request's reviews as fully resolved when it had only checked the first page of review comments.
- Fixed automations discarding the selected agent when saved, so scheduled and manual runs now use the agent chosen in the automation editor.
- Fixed the # mention picker so pull requests and discussions can be found on repositories with many issues, instead of only ever showing issues.

### Added

- Added an "Open in external browser" option to the context menu for browser preview tabs.

### Changed

- Model, reasoning effort, and context window selection are now combined into a single menu in the message composer.
- Moved the Open in menu back to the session titlebar.
- Skill load failures now show as a neutral, dismissible notice instead of replacing the entire skills list.

### Fixed

- Fixed Agent Merge sometimes treating a pull request's reviews as fully resolved when it had only checked the first page of review comments.
- Fixed an issue on the Home screen where pasting a GitHub URL into the prompt could switch the selected project away from the one you explicitly chose.
- Fixed an issue where a resume failure could replace a session with an empty one even though its conversation history still existed.
- Fixed automations discarding the selected agent when saved, so scheduled and manual runs now use the agent chosen in the automation editor.
- Fixed browsing public marketplaces on Windows, where loading would fail before cloning.
- Fixed missing accessible names for issue and pull request sidebar controls (type, labels, reviewers, assignees), so screen readers now announce them correctly.
- Fixed the `#` mention picker in the prompt composer so pull requests and discussions can be found on repositories with many issues, instead of only ever showing issues.
- Your prompt now stays visible and selectable in the conversation if session creation fails, instead of being replaced by a full-page error.

### Removed

- Removed the "Uncommitted work preserved" toast when archiving sessions; uncommitted work is restored automatically with the session.

## v1.1.13

### Highlights

- Customize is now available to everyone, letting you browse and manage plugins, skills, MCP servers, and canvases in one place, and even create your own personal skills.
- Pull request overviews now show and let you edit closing issues, and you can link pull requests to issues right from the header menu.
- Azure DevOps is now available to install and open from Customize > Featured.
- You can now toggle worktrees on or off for all repositories at once when starting a new session across a repository collection.
- Added an opt-in setting to stabilize screen reader transcript navigation while a response streams.

### Added

- Added 180-day and 360-day options to the Copilot CLI session history picker in Settings.
- Added a "Reset zoom level" action to the command palette to quickly return the app to its default zoom.
- Added a checkbox to toggle worktrees on or off for all repositories at once when starting a new session across a repository collection.
- Added an opt-in setting to stabilize screen reader transcript navigation while a response streams.
- Azure DevOps is now available to install and open from Customize > Featured.
- Customize is now available to everyone, letting you browse and manage plugins, skills, MCP servers, and canvases in one place, and create, edit, or remove your own personal skills.
- Pull request overviews now show and let you edit closing issues; link pull requests to issues from the header overflow menu.

### Changed

- Alternate GitHub accounts now live in a "Switch account" submenu, keeping the account menu simpler when you have several accounts.
- Check runs in the pull request checks panel now show elapsed or total runtime instead of relative timestamps like "just now" or "1h ago".
- Improved canvas discovery and management in Customize: featured canvases now show clearer Install/Installing states and update automatically once installed, canvas details show provider and requirements with a New session action, and canvas context menus offer New session, View details, and provider management actions.
- Made loading, retry, and empty-state messaging in the Customize view clearer and more consistent, and stopped background refresh indicators from shifting content.
- Moved the client protocol and agent daemon version details from Settings > Environments to the Health check dialog.
- Pinned sessions can now be selected and deleted in Manage sessions, just like other sessions.
- Pull request activity feeds now show the title, status, and an actionable reference card when an issue or pull request is linked or unlinked.
- Refined tooltip open and close animations with a smoother, snappier motion.
- Refreshed artwork in the Customize view, adding featured card images and tailored icons for built-in canvases like the editor, browser, terminal, Word, Excel, and PowerPoint.
- Reorganized the Customize > Featured tab so Azure DevOps is highlighted in Editor's picks, Figma appears alongside planning and shipping tools, and connected-work integrations are reordered.
- Session automations are now available by default, so scheduled prompts run without needing to be enabled first.
- Shortened the descriptions on featured extension cards so they display without truncation.
- Simplified and standardized the source labels shown for installed skills, plugins, canvases, agent extensions, and MCP servers in Customize > Installed.
- Simplified the queued message menu to Move up, Move down, Edit, and Copy, removing duplicate send/discard actions already available on the row.
- Standardized fallback icons for MCP servers, skills, plugins, connectors, and canvases in the Customize view so each resource type shows a consistent, distinct icon.
- The account switcher now shows just the username for accounts on the same host, only showing the full host/username when you have accounts on multiple hosts.
- The checks panel on pull requests now shows contextual check names (like workflow and job) and matches GitHub.com's status wording and durations for running, successful, failing, and other check states, with skipped checks grouped separately from neutral checks.
- The plan pill in the composer now keeps a stable "Plan" label as items complete, showing progress only through its count.
- When adding a repository fails, you now see specific guidance about why (like needing to sign in to another account) instead of a generic error, with quick actions to add an account or open the health check.

### Fixed

- A project's selected custom agent is now remembered across app restarts instead of resetting to the default agent.
- Collapsing a sidebar group for a session or chat you're currently working in no longer automatically re-expands it.
- Conversation history now stays visible and readable if a session temporarily can't reconnect, with a retry action to reconnect.
- Creating a Local session without picking a branch no longer forces an unexpected checkout, preserving your current branch instead.
- Dropdown menus now block clicks on background elements until the menu is dismissed, preventing accidental actions while a menu is open.
- Fixed a brief freeze and loss of keyboard focus that occurred when a long streaming response finished.
- Fixed a bug where a session running a long command could be shut down mid-task, losing track of its progress, before the command finished.
- Fixed a bug where rapid file changes in a collection workspace could spawn many overlapping Git processes and make the app unresponsive.
- Fixed a bug where the queued messages count could show entries with no visible content when expanded.
- Fixed a crash that could occur when deleting a column from a table in the composer.
- Fixed a crash that could occur when sorting files in the diff view for repositories with directory names that differ only by casing.
- Fixed a crash when opening certain malformed Excel files, which now show an error instead.
- Fixed a folder session getting stuck showing a spinner with no way to view files.
- Fixed a Linux crash where running git commands after the app auto-updated or restarted itself could fail with a library-loading error.
- Fixed a memory leak on macOS where repeatedly opening and closing canvases left background processes running.
- Fixed a race condition where restoring an archived session while archiving was still in progress could orphan its conversation history and create empty duplicate sessions.
- Fixed a session sometimes getting stuck showing as running indefinitely after a tool finished.
- Fixed a session's pull request link getting permanently stuck on a closed or merged pull request instead of updating to a new one opened on the same branch.
- Fixed a Windows UI freeze that could occur when loading MCP app content.
- Fixed activity row labels being misaligned with their leading icons.
- Fixed an issue on Linux where the app could show a phantom media player entry with no title and, over time, cause the app to freeze or use excessive CPU.
- Fixed an issue on Windows and Linux where relaunching GitHub Copilot while it was already running could sometimes start a duplicate copy of the app instead of bringing the existing window to the front.
- Fixed an issue on Windows where archiving a session could fail and leave the archived session reappearing after restart.
- Fixed an issue on Windows where the app could occasionally crash with a "This page is having a problem" error.
- Fixed an issue where archiving a session could fail with an "Access is denied" error if files in the workspace were still locked by another process.
- Fixed an issue where closing Quick Open could leave keyboard focus on the message composer instead of a newly opened question that needed a response.
- Fixed an issue where directly installed plugins could fail to uninstall with a "not installed" error.
- Fixed an issue where restoring an archived workspace could let you send a prompt before the session was fully ready, causing it to appear sent but never reach Copilot.
- Fixed an issue where sending a follow-up message while background agents were still finishing up could be rejected instead of being queued and sent once they settled.
- Fixed archiving a session from a worktree that lost its git link, so it no longer fails with an "Archive failed" error.
- Fixed background subagent task details getting slower to update the longer a running message streamed in.
- Fixed Computer Use settings sometimes showing permissions as ready before they were actually granted, and made dependent controls clearly disabled until permission status is confirmed.
- Fixed extra visual spacing from repeated blank lines in the Markdown editor, so blank runs now render with consistent spacing while still showing exact blank-line markers when your cursor is nearby.
- Fixed GitHub alert callouts (e.g. Note, Tip, Warning) not rendering correctly in the plan panel and canvas markdown preview when the alert body started with plain text.
- Fixed high CPU usage and laggy typing on the Home screen caused by Mona's animation reacting to prompt input.
- Fixed keyboard focus disappearing after dismissing a chat confirmation dialog, so keyboard navigation continues from where you left off.
- Fixed keyboard focus dropping out after confirming removal of an account in Settings -> Accounts, so it now moves to a neighboring account instead.
- Fixed keyboard shortcuts and menu navigation silently discarding an unsaved New issue draft instead of prompting to confirm.
- Fixed links in chat references and the right-click Open link menu silently doing nothing when they failed to open, showing an error message instead.
- Fixed math expressions using different delimiter styles right next to each other (e.g. `\(a\)$$b$$`) showing a parse error instead of rendering correctly.
- Fixed MCP server entries in Customize opening with an empty configuration form; they now open pre-filled with the correct command, arguments, and environment fields.
- Fixed messages sent by a coordinated session sometimes not appearing in the conversation while the queue count still included them.
- Fixed misaligned icons and toggles for installed skill rows in Customize > Installed.
- Fixed multi-paragraph LaTeX display expressions (delimited by \[ ... \]) not rendering correctly when separated by blank lines.
- Fixed newly created sub-issues sometimes not appearing in the sub-issues list until the issue was reloaded.
- Fixed onboarding sometimes skipping past the repositories step before its choices were visible when pressing Continue's keyboard shortcut twice quickly.
- Fixed opening a WSL project failing when the shell prompt printed extra output after the git repository info.
- Fixed pasting a copied table from apps like Numbers or Excel into the prompt composer, which previously attached a broken image and dropped the table content.
- Fixed Pick & Polish so it works when previewing local HTML files in the browser preview.
- Fixed pull request checks incorrectly showing obsolete, cancelled reruns as failing instead of reflecting the latest check attempt.
- Fixed Quick Open and other command palettes not responding to Enter after clearing the search query with the keyboard.
- Fixed Quick Open losing keyboard focus when a permission or decision prompt appeared
- Fixed repository and session-picker popups (like the GitHub repository selector and "Start session in repository") not announcing their title to screen readers.
- Fixed responses blocked by content filtering appearing to complete silently; the conversation now explains that the response was blocked and announces it for screen readers.
- Fixed review comment navigation in diffs so jumping to a comment reliably expands the right file and context, avoids duplicate comment panels, and keeps line gutters aligned.
- Fixed session creation being incorrectly blocked for repositories whose remote URL includes a GitHub username matching a signed-in account, such as when multiple GitHub accounts are configured on the same machine.
- Fixed session creation failing for repositories cloned over SSH with a custom username, such as GitHub's SSH certificate authority clone format.
- Fixed setup scripts sometimes failing on newly created workspaces before the workspace files were fully available.
- Fixed slash commands for personal skills not being invoked correctly.
- Fixed streamed chat answers containing a line break inside a table becoming progressively slower and janky the longer the answer got.
- Fixed system prompt cards overflowing or getting cut off in narrow chat panes by wrapping long labels and subtitles.
- Fixed task completion summaries getting an extra scrollbar and height cap instead of flowing normally in the conversation.
- Fixed the app freezing briefly when copying a long assistant response
- Fixed the Changes view incorrectly showing no changes for a workspace whose branch had already been merged into the base branch.
- Fixed the comment editor's formatting toolbar being cut off and unclickable at narrow window widths.
- Fixed the composer's model picker not announcing the selected model to screen readers when Auto mode is on.
- Fixed the conversation view briefly freezing when moving the pointer over long answers containing code blocks.
- Fixed the Dim theme option appearing active in light appearance even though it only applies in dark appearance.
- Fixed the dock/taskbar badge count to match the sessions actually showing an attention indicator in the sidebar, so it no longer overcounts sessions that are working again after being unread.
- Fixed the environment variables reference table in project Settings > Scripts being clipped and unreadable at narrow window widths.
- Fixed the filter buttons in Automations, Appearance settings, and Keyboard shortcuts settings being too small to click reliably.
- Fixed the fix-checks and resolve-comments slash commands so they are available when reviewing a pull request, not just one you created.
- Fixed the Installed tab in Customize so refreshing MCP servers and plugins no longer shifts content; loading status now shows as a small indicator next to the header actions.
- Fixed the keyboard focus indicator not being visible on the selected day (or range endpoints) in the date picker.
- Fixed the keyboard focus ring in the Settings navigation being clipped at the top, bottom, and off-screen edges.
- Fixed the local sandbox toggle incorrectly showing in the new session composer when Cloud was selected.
- Fixed the model selector (and other composer menus/popovers) getting stuck open in the corner of the window when the agent asks a follow-up question while the panel is open.
- Fixed the onboarding logo wave animation continuing to render in the background when the app was minimized, reducing unnecessary CPU usage.
- Fixed the onboarding theme picker losing the selected palette from the grid when clearing search, filtering by color, or returning to the step.
- Fixed the project Settings tab clipping the "Create config file" button and overflowing horizontally at high zoom or narrow window widths.
- Fixed the session timeline's time axis being announced as an interactive control with no action for screen reader and keyboard users.
- Fixed the sidebar context menu sometimes acting on a stale multi-selection instead of the session that was right-clicked.
- Fixed the Stop button in the message composer becoming hard to see when focused with the keyboard.
- Fixed the Stop button sometimes disappearing (and Esc no longer working to stop a turn) in GitHub-hosted sessions while the agent was still working.
- Fixed the sub-agent activity view losing the latest streamed output while it was updating, so it now stays scrolled to the bottom automatically.
- Fixed tool call results showing "No output" when an MCP tool returned its result as an embedded resource instead of plain text.
- Fixed VoiceOver not announcing the position of rows in the Run options menu's Running, Recents, and Automations sections.
- Fixed Word documents using excessive CPU while idle with the cursor placed but no typing happening.
- Fixed WSL sessions failing to start or falling back incorrectly when a configured workspace folder no longer existed.
- Markdown documents with YAML frontmatter no longer show the metadata as visible content in the document body.
- Pinned sessions now stay in their own Pinned section when the sidebar is grouped by status, instead of being mixed into the status groups.
- Restored the row dividers in the available MCP server list on the Customize page.
- Restored the Show submenu in Configure sessions, letting you display project and branch info under session names, and fixed a small jitter when hovering over sidebar rows.
- Submitting a slash command that isn't currently available now shows an error explaining why, instead of silently doing nothing (or, in some cases, sending the command text as a plain chat message).
- The `/pr-approve` and `/pr-request-changes` commands are now disabled with an explanation when you try to review your own pull request, instead of submitting a verdict GitHub always rejects.
- The plan panel no longer shows view options that could hide the task list when a plan contains only tasks.
- The Skills list now explains when a skill file couldn't be loaded, instead of leaving that skill silently missing from the list.
- Tooltips with long text now wrap within a consistent maximum width instead of growing unbounded, and keyboard shortcut hints stack neatly below wrapped labels.
- Typing an issue or pull request number in the `#` mention picker now always resolves it, even if the item is older than the picker's recently prefetched suggestions.
- When an MCP server disconnects mid-session, its reference chip now explains why it failed instead of just showing "failed".

## v1.1.12

### Highlights

- You can now use /ask and /btw to ask a side question without interrupting the current response.
- The pull request Files view now lets you expand the diff to see more surrounding code, matching the controls already available in Compare changes.
- Fixed a security issue where tool approval prompts requested by a hook could be skipped instead of always requiring your explicit approval.
- Active agent sessions now pick up the latest pull request state, like a merge or ready-for-review change, instead of reasoning from stale information.

### Added

- Added a Copy > Session ID action to session context menus in the sidebar.
- The pull request Files view now lets you expand the diff to see more surrounding code, matching the expand up/down/whole file controls already available in Compare changes.
- You can now use /ask and /btw to ask a side question without interrupting the current response.

### Changed

- Moved Search into the sidebar header next to Back and Forward, and moved Open in from the workspace header into the Files and Changes toolbars.
- Refined the command palette's selection styling with a more compact row height and a full-width highlight showing a Return icon for the active item.
- Sidebar archive actions now distinguish merged and closed pull requests, and merged pull requests are included for archiving even after their worktree is cleaned up.
- Widened the plan view so plan content is easier to read.

### Fixed

- Active agent sessions now pick up the latest pull request state (like a merge or ready-for-review change) instead of continuing to reason from stale information.
- Assistant responses using LaTeX delimiters like \( ... \) and \[ ... \] now render as math instead of showing raw brackets and commands.
- File tab close buttons in chat are now always visible and easier to reach with touch or keyboard, instead of only appearing on hover.
- Fixed a security issue where tool approval prompts requested by a hook could be skipped instead of always requiring an explicit approval from you.
- Fixed a skill load failure incorrectly showing "Loaded skill" instead of "Failed to load skill".
- Fixed Agent Merge sometimes taking much longer than expected to re-check a pull request after your computer wakes from sleep.
- Fixed Ctrl/Cmd+T not opening the Add to panel picker for a workspace whose right panel had never been opened.
- Fixed dragging and dropping files onto the app on Linux, which previously did nothing.
- Fixed keyboard focus and screen reader announcements when confirming account removal in Settings > Accounts.
- Fixed pull request checks incorrectly showing as failed to load when some check details were restricted by organization security settings.
- Fixed repositories disappearing from the onboarding "Connect your repositories" step after navigating back from a later step.
- Fixed rows in the command palette shifting position when highlighted while arrowing through results.
- Fixed screen readers announcing a generic label instead of the actual question when navigating confirmation prompts (permissions, rate limits, browser sharing, repository setup, and similar dialogs).
- Fixed several terminal commands that could silently write files or change system settings without asking for approval; these now require confirmation like other non-read-only commands.
- Fixed the "Started" and "Last read" timestamps in the shell task detail panel so they can be revealed with the keyboard and are announced correctly by screen readers.
- Fixed the Add MCP Server form's error message to mention that server names can't contain a closing brace (}).
- Fixed the Changes panel showing raw Git error output when a workspace's checkout was missing or invalid; it now shows a clear, actionable error message with retry and details options.
- Fixed the Files tab becoming slow and unresponsive when filtering large repositories.
- Fixed the model picker trigger being announced as a combobox by screen readers instead of a button.
- Fixed the model picker's "Retry loading models" button so it actually retries instead of doing nothing when models failed to load.
- Non-openable file and MCP references in chat can now be revealed and read with the keyboard and screen readers, not just by hovering.
- The Updated, Created, and Location details in the Manage sessions table can now be revealed and read by keyboard and screen reader users, not just with a mouse hover.
- When a cloud session can't be created because cloud sandboxes aren't enabled for your organization or enterprise, you now see a clear explanation with the option to view detailed logs, instead of a generic failure or being sent to the Health check.
- Workflow run rows now announce the full date and time to screen readers, instead of only showing it in a hover tooltip.

## v1.1.11

### Highlights

- Added a branch update strategy setting in project settings, letting you choose whether session branches are updated by merge commit or rebase.
- Added a Session cleanup section to Sessions settings, letting you enable automatic archiving of inactive sessions and permanent deletion of archived sessions on separate schedules.
- You can now select a range of commits in the Changes commit picker to view their combined diff.
- When switching to Autopilot mode with tool permissions set to Always ask, Copilot now recommends a permission mode that lets it keep working unattended, with a one-click option to apply it.
- The sidebar now has a configuration menu for grouping and ordering sessions, filtering by status/PR/environment/source, collapsing all groups, and marking all as read.

### Added

- Added a "Plan" option to the right panel's "+" menu in chat sessions, so you can open the plan tab from there instead of only from the plan pill above the composer.
- Added a branch update strategy setting in project settings, letting you choose whether session branches are updated by merge commit or rebase.
- Added a Session cleanup section to Sessions settings, letting you enable automatic archiving of inactive sessions and permanent deletion of archived sessions on separate schedules.
- Outdated pull request comments that aren't tied to a file are now collapsible on their own and collapse together with the "Collapse all files" action.
- Overflowing code blocks now support keyboard scrolling (Tab in, then use arrow keys, Home, End, Page Up/Down), and macOS shows a draggable scrollbar on hover for mouse users.
- Right-click a recent automation run to stop it or open its session, without opening the run details first.
- Starting a new session from an issue now prefills a fix command and keeps the linked issue visible while the workspace is created.
- The command palette now includes quick actions for managing sessions, keyboard shortcuts, accounts, health check, help center, and app updates.
- When switching to Autopilot mode with tool permissions set to Always ask, Copilot now recommends a permission mode that lets it keep working unattended, with a one-click option to apply it.
- You can now enable Canvas Dev Mode from the command palette on extension canvases to switch to a read-only developer view and refresh the canvas.
- You can now select a range of commits in the Changes commit picker to view their combined diff, instead of only one commit at a time.
- You can now Shift-click checkboxes in Manage sessions to select or deselect a range of sessions at once.

### Changed

- Autopilot mode in the prompt composer now uses a rocket icon instead of the robot icon, making it easier to distinguish from the agent picker.
- Clarified the description of the Assisted tool approval mode to explain that requests are automatically approved only after passing an LLM safety check.
- Clarified the warning message shown for unsupported media previews in the files view.
- Exported session gists now include the full conversation detail—reasoning, tool activity, and timing—matching what you see in the app.
- Linked and unlinked issues and pull requests now show consistent icons and reference cards in the issue timeline.
- Reduced padding on user chat message bubbles for a more compact conversation view.
- Refined home page suggestion cards with simpler icons and responsive layouts.
- Removed Draft from the sidebar's Status filter (draft pull requests remain available under the PR filter), and merge-ready pull requests no longer count toward sessions needing attention.
- Removed the redundant branch label from the completed pull request widget, showing only the title, draft badge, and diff stats.
- Renamed the side panel toggle, resize, and width controls to use panel-neutral wording instead of "review panel".
- Shortened chat and session context menu actions to Pin, Archive, and Delete, and grouped copy actions into a new Copy submenu with Branch and Pull request. My Work tabs now stay highlighted while their context menu is open.
- Shortened the placeholder text shown in the message box across chat, plan, and autopilot modes.
- The "Ask in Side chat" action on question prompts now stays visible instead of only appearing on hover.
- The pull request view now shows every status check instead of stopping at the first 100.
- The sidebar now has a configuration menu for grouping and ordering sessions, filtering by status/PR/environment/source, collapsing all groups, and marking all as read.
- The Stop/Stop all button in the workspace header is now icon-only for a more compact toolbar.
- Tightened spacing in menus, context menus, and selection popovers for a more compact feel.
- Updated Manage sessions menus to match My Work's sizing and density, removed the redundant heading, shortened Archive and Delete labels, and improved ellipsis-button menu placement and visibility.
- Updated the queued message label to use sentence case.
- Widened workspace tabs so labels and close controls have more breathing room.

### Fixed

- Expanding the sidebar no longer briefly freezes the app, and opening feedback from a collapsed sidebar now reliably opens the feedback dialog instead of doing nothing.
- Files tabs now show the selected file's name and file-type icon again instead of a static "Files" label.
- Find in a diff now searches text revealed by expanding a collapsed section or the full file, instead of reporting no results for content that's visible on screen.
- Fixed a brief input lag when switching between mouse and keyboard while typing.
- Fixed a bug on Windows where archiving a session could fail permanently, leaving it stuck and unable to be archived.
- Fixed a closed session's tab strip sometimes appearing at the bottom of the conversation panel.
- Fixed a crash on Windows that could occur when the app's tray menu was rebuilt while it was being closed.
- Fixed a duplicate divider appearing in the Run options menu.
- Fixed a duplicate tooltip appearing on the Update branch action in the diff toolbar when its label was already visible.
- Fixed a misleading error when an extension's MCP server was blocked by an organization policy; the app now explains that the server is disallowed by policy and directs you to your administrator.
- Fixed a phantom media player entry appearing in the system media controls on Linux while playing videos in the app
- Fixed Agent Merge getting stuck and not resuming when a pull request's mergeability status was temporarily unknown, such as right after a conflicting base update.
- Fixed an issue on Linux where a leftover copy of the app's bundle could interfere with git operations, causing fetch failures and blocking session creation.
- Fixed an issue on Windows where the app update could fail because the installer started before the previous app process had fully exited.
- Fixed an issue where an in-progress diff comment could be silently lost when selecting text on a diff or switching to comment on a different line.
- Fixed an issue where archiving a workspace could fail if the workspace folder was only partially removed.
- Fixed archived sessions sometimes briefly reappearing in the session list while cleanup was still in progress.
- Fixed archiving a workspace sometimes failing on Windows when a file in the workspace was briefly locked by another process.
- Fixed archiving or deleting a workspace sometimes failing with a git error when its files had already been partially cleaned up.
- Fixed automation run pills and generated cards so plans, background tasks, widgets, factories, and GitHub references open in the run sidebar without losing pending plan approvals.
- Fixed avatar fallback initials being announced by screen readers as part of surrounding labels, such as repository filter options.
- Fixed background agent task labels not showing which model was used when no specific model was requested.
- Fixed C4 diagrams (C4Context, C4Container, C4Dynamic) failing to render with a "Failed to load rendered diagram" error.
- Fixed chat progress indicators freezing after collapsing and reopening a sidebar repository group.
- Fixed clearing an automation's project in the automation editor not actually removing it, and added an error message when saving an automation fails.
- Fixed collapsed sidebar sections re-expanding and losing their collapsed state when they contained the active session.
- Fixed connecting a GitHub repository by URL when signed in with multiple accounts on the same GitHub host — it now resolves the account that actually has access instead of failing or opening the wrong project.
- Fixed corrupted terminal glyphs that could appear after switching away from a terminal tab and back.
- Fixed crashes that could occur when browsing very deep folder trees in the directory picker, when opening malformed external links, and when using code block controls in the composer.
- Fixed deleted sessions reappearing after restarting the app.
- Fixed empty sessions appearing on the Agents page after launching the app with remote access disabled.
- Fixed extra spacing above the first line and mismatched gutter background color when editing a code file.
- Fixed generated files in the Changes view snapping back to collapsed after you expanded them, whenever the diff was recomputed.
- Fixed globally installed plugin canvases showing up as duplicate entries once per project in the Canvases and Installed tabs.
- Fixed Go To File returning no results when typing a file path with backslash separators.
- Fixed hard-wrapped list items in the Markdown editor showing broken-looking line breaks instead of flowing together as one item.
- Fixed Home not allowing session submission for remote-only projects, such as Codespaces, that have no local checkout.
- Fixed hover-revealed row controls (selection checkboxes and overflow menus) in Manage sessions and My work so they're no longer invisibly clickable on touch devices, and are now visible at rest for touch input.
- Fixed keyboard focus being lost after closing a tab in the right panel
- Fixed keyboard focus jumping out of the MCP servers list in Settings after canceling or confirming a server removal; focus now stays on a sensible control in the list.
- Fixed keyboard navigation getting stuck when tabbing through action buttons on sidebar chat and repository rows
- Fixed MCP servers that require sign-in getting stuck on a loading spinner instead of showing a sign-in prompt.
- Fixed misaligned action rows (like Clone repository and Open folder) in the project picker dropdown
- Fixed misaligned labels and fields for the custom CRON expression in the automation dialog.
- Fixed Mona being clipped or hidden behind the composer on the new session page as it grows.
- Fixed My work inbox items not showing when the window is narrower than about 965px by switching to a single-pane layout instead of clipping the detail view.
- Fixed notification sounds sometimes not playing over Bluetooth speakers on Linux
- Fixed Pick & Polish screenshot region capture by selecting from a static browser preview without including the picker highlight or guidance in the captured image.
- Fixed Quick Open's "Keyboard shortcuts" entry, and the toggle thinking/file edits entries, advertising the wrong or a stale default key after a shortcut was remapped or cleared.
- Fixed relaunching the app on Windows sometimes leaving it hidden and unresponsive instead of restoring and focusing the existing window.
- Fixed repository search and Add GitHub Repository incorrectly matching a repository to the wrong signed-in account when multiple accounts had access to a repository with the same name.
- Fixed scheduled automations continuing to run and fail after their chat session was archived.
- Fixed screen readers announcing the selected repository instead of the search field when opening the My Work repository filter.
- Fixed screen readers not announcing which repositories are selected in the repository filter on the My work view.
- Fixed screen readers not reading the helper text next to toggles and fields in Settings > Projects, giving each script's Edit/Remove buttons a distinct name, and fixed the branch prefix validation error not being announced while the dialog was open.
- Fixed session titles overlapping the macOS window controls in the session grid view.
- Fixed sessions created automatically from a GitHub issue losing the selected context window size.
- Fixed skipped checks incorrectly showing as failed in the pull request checks panel
- Fixed slash commands completed with Tab in the Automation editor not being saved correctly.
- Fixed terminals sometimes getting stuck using slower rendering instead of GPU-accelerated rendering.
- Fixed the "Delete sessions without confirmation" setting also silencing the archive confirmation dialog. Archiving now has its own "Archive sessions without confirmation" setting.
- Fixed the "Find in workspace" position menu in Settings truncating longer option labels.
- Fixed the `/pr-fix-checks` and `/pr-resolve-comments` slash commands incorrectly reporting no failing checks or unresolved comments while a pull request's checks or comments were still loading.
- Fixed the app hanging for about 10 seconds on startup when launched from a terminal.
- Fixed the Changes view losing its file list after a pull request's session was merged.
- Fixed the commits menu in the Changes view losing its scroll position and selected row when selecting the first commit of a range.
- Fixed the Continue button staying disabled after typing feedback on a plan review, so it can be clicked to submit.
- Fixed the file-mention picker and Go-to-File suggesting ".git" as a file to reference
- Fixed the Files tab flickering and briefly hiding expanded folders while it refreshed in the background.
- Fixed the Files, Changes, and Commits tabs for workspaces created from a project containing multiple Git repositories, which previously failed to load or showed incorrect data.
- Fixed the final completion summary sometimes disappearing behind the collapsed activity when using Minimal verbosity.
- Fixed the loading timer resetting to 0s when starting a new session without a project selected.
- Fixed the Markdown canvas becoming read-only when it contained a Mermaid diagram; text before and after the diagram now stays editable.
- Fixed the model promotion banner's dismiss button text overflowing and getting clipped on narrow windows.
- Fixed the panel toggle keyboard shortcut not working in standalone chat sessions.
- Fixed the Run control not showing a newly added run script until the workspace was refreshed.
- Fixed the Settings dialog staying open when pressing Escape on the MCP "Add custom server" form while keyboard shortcuts were disabled in Settings > Accessibility.
- Fixed the side chat panel not opening when adding selected text to a side chat from a general chat.
- Fixed the side-panel resize splitter highlight and tooltips being hidden behind native browser previews and extension canvases.
- Fixed the sidebar layout pushing content off-screen on Linux when using GNOME's Large Text setting or certain tiling window managers.
- Fixed the stop/cancel button on background task and shell rows sometimes being covered by overflowing task text.
- Fixed the toolbar in the inline message editor so its buttons respond where they appear instead of being offset.
- Fixed the workspace popover showing the wrong Session ID; it now shows the actual Copilot CLI session ID and stays hidden until a session exists.
- Fixed typing or pasting in a session grid cell sometimes landing in a different cell's composer instead of the one you clicked.
- Fixed window resizing feeling janky by removing an unnecessary full-window restyle on each resize.
- Improved screen reader support for plan review, question, and input request prompts, and fixed the selected option losing its highlight when focus moved away.
- Improved screen reader support in the My Work list: rows now announce repo, author, updated time, labels, checks, changes, comments, and assignee names, and row checkboxes have clear, consistent labels.
- Links to specific issue or pull request comments now open in-app and scroll to the referenced comment instead of just opening the parent issue or pull request.
- Local repository projects now detect missing, changed, or unreadable origin remotes before session creation. Safe origin mismatches can be restored automatically, while other problems include repair or re-add guidance.
- Project MCP servers settings now show a distinct message when a config file exists but loaded no servers, instead of the same empty state as having no config file at all.
- Quota usage percentages no longer round up, so displayed usage matches the actual remaining quota.
- Removed the duplicate "Remove app" menu row for custom apps in the "Open in" menu, keeping a single inline remove action that remains keyboard accessible.
- Renaming a branch now preserves letter case in the name you type, so case-sensitive ticket references like TICKET-123 are no longer lowercased.
- Screen readers now announce only the model name when opening the model information dialog in the model picker.
- The origin recovery notification for a failed session now updates to match the current problem and offers the right fix instead of showing stale guidance after you retry.
- The plugin details dialog now lists the MCP servers a plugin provides alongside its skills, so it's clear what installing or uninstalling the plugin adds or removes.
- Use the pull request icon for the Copy > Pull request action in the session menu.
- Videos now play inline in the Files tab instead of showing a "can't be previewed" message.
- Voice dictation now shows a clear error and a way to retry or open settings when the speech-to-text model list fails to load, instead of silently doing nothing when you click the mic button.
- When starting a session fails because a repository's remote origin is missing, mismatched, or can't be verified, your prompt, attachments, and settings are now preserved with a notification offering to fix the origin or retry, instead of losing your work.

## v1.1.10

### Highlights

- Background items and queued message management are now available to everyone, enabled by default.
- You can now repair a saved diff for a merged pull request session when it can no longer be loaded.
- Plugins can now be updated automatically, including their extensions, from Customize → Plugins.
- Right-click a side panel tab to close it, close others, or close tabs to the right.
- You can now remove a pending queued or steering message directly from the conversation transcript.

### Added

- Added a way to repair a saved diff for a merged pull request session when its saved diff can no longer be loaded.
- Added an option in Customize → Plugins to update installed plugins and their extensions automatically.
- Background items and queued message management are now available to everyone and enabled by default.
- Right-click a tab in the side panel to close it, close other tabs, or close tabs to the right.
- You can now remove a pending queued or steering message directly from the conversation transcript in local sessions.

### Changed

- Copilot work events in the pull request timeline now show a small Copilot icon instead of an avatar.
- Deleting or automatically cleaning up sessions with uncommitted work no longer shows a recovery toast; the work is still backed up before deletion.
- Made composer list panel titles match the sidebar's group header styling.
- Opening an issue or pull request link for a repository you haven't added now offers to add it and opens the link automatically once it's ready.
- Refreshed the question prompt shown when the agent asks you a question, with a more compact layout and a collapsible details view.
- Returning to a session's Files tab now shows the previously loaded file tree immediately instead of rebuilding it, and switching between files no longer briefly flashes the previous file's content.

### Fixed

- Copy buttons in Add Account and the device code screen now announce success to screen readers, and the "Copy link" button no longer changes its label after copying.
- Emoji are now only inserted when you select one from the suggestions menu, so typing or pasting a shortcode like `:rocket:` keeps it as literal text.
- Fixed "Repair saved diff" not being able to recover the diff for a merged pull request whose source branch had been deleted.
- Fixed "Reply to thread" cards not navigating to their inline diff thread when the card lacked workspace information.
- Fixed a brief console window flash on Windows when opening a workspace.
- Fixed a brief visual jump in the conversation transcript after dismissing the repository configuration prompt.
- Fixed a bug where app updates could delete user-added skills, such as migrated slash commands.
- Fixed a rare crash on Linux where the app could abort without a crash dialog while updating the tray menu.
- Fixed an issue on the Home view where tapping near a discovery card's hidden dismiss button on a touch device could accidentally dismiss the card.
- Fixed automation runs loading forever when their chat had been deleted or archived; these now show a clear unavailable state instead.
- Fixed crashes that could occur when editing tables or selecting typeahead suggestions in the chat composer.
- Fixed new worktree sessions sometimes running outdated repository setup scripts and skipping the trust prompt instead of using the worktree's own configuration.
- Fixed opening a new session deep link sometimes starting two sessions instead of one.
- Fixed pull request descriptions sometimes incorrectly showing as empty when they actually failed to load, and added a retry option to recover them.
- Fixed repository configuration approval being forgotten and re-prompted when switching between worktrees of the same project.
- Fixed right-panel tabs so moving and splitting them (via drag or the tab context menu) works consistently, and the Changes tab no longer renders blank when split alongside the pull request overview.
- Fixed screenshot and file links in chat losing their preview; clicking a linked screenshot now opens it in the image viewer, and other file links open in the artifact viewer.
- Fixed the "Off" CLI session retention setting so it actually stops automatically importing CLI sessions instead of still retaining them for seven days, and sped up startup for accounts with many stored sessions.
- Fixed the copy logs button in the setup script logs dialog rendering smaller than the adjacent edit script button.
- Fixed the cursor getting stuck showing the wrong icon when moving over embedded content in the browser preview panel.
- Fixed the diff view not auto-collapsing generated build output (like dist/ or build/ folders) when it appeared at the top level of the repository.
- Fixed the Manage sessions table freezing or lagging when many sessions were shown at once.
- Fixed the pull request sidebar to show successful checks before neutral checks and to display skipped checks with a distinct icon instead of the generic neutral dot.
- Fixed the review panel resize handle so it can be dragged reliably across its full grab area.
- Fixed the run browser sometimes opening a server's login page instead of the URL containing the auth token, and fixed browser popup links doing nothing in chat sessions.
- Improved loading and scrolling performance on the Files tab for very large pull requests, keeping the file tree stable while it refreshes.
- Made the Manage sessions status filter respond immediately when toggling it with a large number of sessions
- Restarting a session no longer loses a queued prompt — it is restored to the composer instead.
- The model picker now shows the provider name next to duplicate custom models with the same name, so they can be told apart and found when searching by provider.

## v1.1.9

### Highlights

- You can now create, edit, and remove personal skills directly from Customize, with Markdown preview and validation.
- You can now update installed plugins from Customize or Settings, individually or all at once, and see each plugin's installed version.
- Files marked as generated are now automatically collapsed in the diff view and labeled with a Generated tag.
- Agents can now attach screenshots, diagrams, and recordings to pull request descriptions and comments without requiring staff access.
- Added the Shades of Purple color theme, available in both dark and light variants.

### Added

- Added the Shades of Purple color theme, available in both dark and light variants.
- Background agents now show their requested model, reasoning effort, and context size in the Background activity panel.
- Completed automation runs now show their duration alongside the timestamp.
- Files marked as generated are now automatically collapsed in the diff view and labeled with a Generated tag, so machine-generated changes don't bury the rest of the review.
- You can now create, edit, and remove personal skills directly from Customize, with Markdown preview and validation.
- You can now remove a queued follow-up message directly from the conversation.
- You can now update installed plugins from Customize or Settings, individually or all at once, and see each plugin's installed version.
- You can now use the Left and Right arrow keys to move between images when previewing an image attachment.

### Changed

- Agents can now attach screenshots, diagrams, and recordings to pull request descriptions and comments without requiring staff access.
- Aligned the session status indicators and empty-value placeholders in the My work table for a more consistent look.
- Moved the context window size next to the reasoning effort control instead of showing it on the model picker.
- Re-authorizing an existing GitHub account now uses a device code instead of an automatic browser sign-in: copy the code shown and paste it into the browser page that opens to finish signing in.
- Restored a compact "Last commit" option in the Changes commit dropdown, with the full commit history available on demand.
- Simplified the bulk delete sessions confirmation dialog with clearer, more compact copy and storage estimates.
- Simplified the warning text in the delete sessions dialog when deleting multiple sessions.
- Simplified trigger selection when creating automations that run in the cloud, grouping related triggers by subject with the specific event shown inline.
- Smoothed the open/close transition for menus, submenus, and popovers.
- Tables now scroll horizontally using the operating system's native scrollbar instead of a custom one.
- The model picker now shows all available context sizes for a model in one row, with token prices reflecting your currently selected context option.
- The pull request activity feed now merges related timeline events into a single row and collapses long runs of low-signal activity behind a disclosure.
- Workspaces now use a redesigned full-height right panel layout with compact titlebar actions and updated panel tabs by default.

### Fixed

- Automatic branch sync now honors the project's "update with rebase" setting instead of always creating a merge commit.
- Clicking a factory-owned agent now opens its full prompt and response history in the side panel.
- Collapsed sessions with nested sub-sessions now keep their activity indicator visible until you hover or focus the row.
- Fixed "Create PR" staying hidden for the rest of a session after its pull request was merged or closed, even after making further changes.
- Fixed a bug where a failed workspace session could silently retry and create a new session in the wrong directory instead of showing an error.
- Fixed a bug where accepting a session switch in one app window could navigate other open windows as well
- Fixed a bug where creating a new session on a remote environment (like WSL) without an initial prompt would incorrectly create the workspace locally instead.
- Fixed a duplicate "Review inline code" entry appearing in the conversation after posting an inline diff comment.
- Fixed a rare issue where the diff view could display the wrong line of code (and copy the wrong text) after re-rendering a file.
- Fixed an issue where a newly created pull request's description could be silently overwritten by a follow-up edit.
- Fixed automation gallery cards showing stray backslashes instead of the automation's prompt as written.
- Fixed Cmd+A (Select All) not working correctly in the integrated browser on macOS.
- Fixed completed background activity items sometimes failing to clear or clearing the wrong item after a session restart.
- Fixed diff search to correctly match queries with leading or trailing spaces and to stop returning matches from hidden hunk metadata.
- Fixed duplicate results appearing when searching for a pull request by number using "#" in the prompt box.
- Fixed find-in-page not finding text below the viewport in long markdown responses on macOS and Linux.
- Fixed Git operations failing on Windows when Git is installed via Scoop.
- Fixed GitHub issue and pull request links in a conversation appearing unresponsive when the workspace's local files were unavailable; they now open in your browser instead.
- Fixed in-document markdown links (like a table of contents) so clicking them scrolls to the linked section instead of doing nothing.
- Fixed inline review comments briefly disappearing, the viewport jumping, or an empty row flashing while new comments and replies loaded.
- Fixed issue and pull request pickers (like adding a sub-issue, dependency, or closing as a duplicate) sometimes showing "No matching issues." after searching in Quick Open.
- Fixed keyboard focus getting lost from the model picker's retry button when the window is resized
- Fixed muted text losing its color and becoming hard to read in some cases.
- Fixed onboarding's theme and sample repository suggestions being unevenly randomized, so all options now have a fair chance of showing up.
- Fixed pasted plain text (like Windows file paths) losing backslashes when pasted into the message composer.
- Fixed project changes (creating, renaming, or deleting a project) not always showing up in other open windows
- Fixed pull request review comments occasionally drifting, stacking at the top of a file, or overlapping diff rows when the diff updated while reviewing.
- Fixed pull request stack ordering and position indicator to match the order shown on GitHub.com.
- Fixed Quick Open so untitled chats, shown as "New chat", can now be found by typing that name.
- Fixed remote session diffs sometimes being clipped instead of filling the Changes view.
- Fixed repositories with an unusual or broken HEAD reference sometimes being treated as empty when added as a project, so sessions now correctly start with the repository's existing commits and files.
- Fixed run date headings on the Automations page showing the wrong day around daylight saving time transitions
- Fixed screen readers announcing extra button names when navigating skill rows in project settings.
- Fixed session titles automatically changing again after being renamed by the agent.
- Fixed sessions with a merged or closed pull request incorrectly showing as "Working" in the sidebar until clicked; they now appear under "Done" right away.
- Fixed sharing a secret gist showing a misleading "sign out and sign back in" message when GitHub actually refused for another reason, such as gists being disabled for Enterprise Managed User accounts; the app now shows GitHub's actual explanation.
- Fixed sign-in getting stuck when entering www.github.com or api.github.com:443 on the GitHub Enterprise Cloud sign-in screen.
- Fixed starting a session for a repository whose HEAD points at a missing branch, which previously created an empty session workspace instead of using the repository's existing commits.
- Fixed text selection in the diff view starting from the wrong spot in spaced file cards, and added Quote and Copy actions plus hoverable, modifier-clickable links for selected diff text.
- Fixed the "Add project" control being cut off the edge of the new session composer and impossible to click at narrow window widths.
- Fixed the add-account dialog hanging on "Copying code to clipboard..." when re-authenticating after a GitHub sign-in expired or was revoked.
- Fixed the app window rendering incorrectly after waking macOS with an external display connected.
- Fixed the automatic browser preview opening the wrong port (or nothing) when a Run script's dev server printed its address in less common formats.
- Fixed the Automations view freezing briefly when opening it with many workflows, each with several runs.
- Fixed the bookmark button shifting position in the response toolbar when bookmarking or unbookmarking a message.
- Fixed the chat composer dropping the first character and getting stuck when typing with certain IME input methods (e.g. Chinese, Japanese, Korean).
- Fixed the conversation view lagging briefly behind the composer when shrinking it, such as after deleting lines of text.
- Fixed the diff view so collapsing a file no longer causes an unexpected scroll jump, and a file revealed by search navigation stays open until you navigate to another match.
- Fixed the focus accent bar on comboboxes (command palette, autocomplete, and select menus) appearing on mouse hover; it now shows only during keyboard navigation.
- Fixed the integrated terminal failing to start Microsoft Store PowerShell on Windows
- Fixed the keyboard shortcut for selecting an option on a question so it works no matter which button in the prompt has focus.
- Fixed the keyboard shortcuts for switching between the Overview and Changes tabs in the pull request view, which never worked despite being advertised in the tab tooltips.
- Fixed the Local workspace branch picker to show all of the repository's branches instead of only the default branch.
- Fixed the markdown editor rewriting indentation of fenced code blocks you never touched when saving a file.
- Fixed the Markdown preview in the Files view losing its scroll position when the underlying file was refreshed in the background.
- Fixed the onboarding welcome and theme steps still responding to keyboard shortcuts (like starting sign-in or changing the theme) after keyboard shortcuts were turned off in Settings.
- Fixed the worktree location example in Settings > Sessions to correctly show a repository-relative path for custom templates anchored at the repository.
- Improved keyboard and screen reader support for expanding and collapsing items in the inbox.
- Outdated inline review comments in diffs can now be replied to and resolved instead of only offering delete, and stay anchored near their original content as the diff changes.
- Projects no longer disappear from the sidebar when all of their sessions are pinned.
- Quick Open no longer loses focus when a question from Copilot arrives while it's open; the first Escape now closes Quick Open instead of accidentally answering the question.
- Restored word-level highlighting for changed words on long lines in the diff view
- Screen readers now announce keyboard shortcuts for buttons like Comment, Reply, Save, and Create, instead of just the button name.
- Scrolling up to read earlier messages while a response is still streaming now stays in place, instead of being pulled back to the bottom.
- Softened the text selection highlight color in light GitHub themes so it no longer appears too strong.
- The Compare Changes view now shows a clear recovery action (Restore session or Retry) when a diff can't load because its underlying Git ref was changed or deleted outside the app, instead of a generic error.
- The Share as secret gist action is now shown as inactive with an explanation for Enterprise Managed User accounts, which cannot create gists.

## v1.1.8

### Highlights

- Chats now support Files, Plan, and background task tabs, with terminals and file mentions using the chat's actual working directory.
- Error toasts now include a View logs action that opens the full error details with a copy button.
- You can now configure supported reasoning effort levels for custom provider models in Settings, enabling the reasoning effort control for those models.
- A new keyboard shortcut (Cmd/Ctrl+Shift+.) jumps focus to the selection actions bar when items are selected in My Work or the sessions list.
- The conversation timeline now shows a "will change" notice as soon as you switch models or reasoning effort mid-turn.

### Added

- Added a keyboard shortcut (Cmd/Ctrl+Shift+.) to jump focus to the selection actions bar when items are selected in My Work or the sessions list, with Escape returning focus to where you started.
- Chats now support Files, Plan, and background task tabs, and terminals and file mentions use the chat's actual working directory.
- Error toasts now include a View logs action that opens a dialog with the full, selectable error details and a copy button.
- The conversation timeline now shows a "will change" notice as soon as you switch models or reasoning effort mid-turn, so your selection is confirmed before the agent finishes.
- You can now configure supported reasoning effort levels for custom provider models in Settings → Model providers, enabling the reasoning effort control in the composer for those models.

### Changed

- Made the file tree toggle icon-only and aligned it to the same side as the file tree in the Changes, Files, PR files, and file/Markdown editor views
- Renamed the "Cached" row in response details to "Context", which now clearly shows whether a response reused context, rebuilt the cache, or used no caching.
- Session startup now shows clearer progress, distinguishing repository preparation from starting the Copilot session.
- The trusted-source guidance in the Manage marketplaces dialog now uses the same visual style as the Add canvas from URL dialog.
- When mentioning someone in an issue or pull request comment, people already participating in the conversation (author, reviewers, commenters) are now suggested first, ahead of other repository members.

### Fixed

- Agent Merge now always replies to pull request review feedback inside the reviewer's comment thread and resolves it, instead of sometimes posting a separate top-level comment and leaving the thread unresolved.
- Cancelling a plan review (or pressing Escape) now stops the current turn without approving the plan.
- Clicking a plan action now submits it immediately instead of requiring a separate Continue click.
- Clicking Try again on a pull request description that failed to load now shows loading feedback instead of appearing unresponsive.
- Custom apps in the "Open in" menus can now be removed using only the keyboard.
- Fixed "/fork" discarding a trailing prompt — any text after "/fork" is now sent to the newly created forked session.
- Fixed "Delete empty sessions" not removing placeholder sessions whose local checkout folder was already missing.
- Fixed a bug where creating a new session could get stuck indefinitely if the connection was briefly interrupted; session creation now fails clearly and can be retried instead of hanging.
- Fixed a crash that could occur when opening the home view.
- Fixed a crash that could occur when pressing Enter inside a code block in the message composer.
- Fixed a deleted chat sometimes reappearing as a blank chat if it was deleted while it was still starting.
- Fixed a freeze on Linux where the app could hang indefinitely after certain crashes instead of closing.
- Fixed a message sent while reconnecting sometimes not showing session activity until a later event, which could make it look ignored.
- Fixed a misleading error when reopening a conversation failed but the conversation was still saved on your device — you'll now see a clearer message telling you to retry instead of a message that suggested it was lost.
- Fixed a session sometimes losing its history and turning into a new empty session when resuming it failed, instead of showing an error and keeping the history recoverable.
- Fixed a visual artifact where scrolling a list, such as My Work, showed a small notch next to the scrollbar on macOS.
- Fixed adding an enterprise account with a GitHub.com URL getting stuck on the device code screen instead of showing the code.
- Fixed an issue where a quick chat could repeatedly duplicate itself into new empty sidebar chats when it failed to resume.
- Fixed an issue where submitting a pull request review with a staged inline comment on a single line could fail and post none of the comments.
- Fixed coordinated sessions appearing stalled by notifying the parent session as soon as a child session's plan needs approval.
- Fixed crashes related to the file editor cursor position and keyboard shortcut handling.
- Fixed crashes that could occur when browsing extensions in the plugin catalog or filtering a large folder in the directory picker.
- Fixed custom keyboard shortcuts with Shift and punctuation (like Ctrl+Shift+,) being recorded and displayed incorrectly.
- Fixed deleting a session sometimes failing to fully clean up its workspace directory, particularly on Windows.
- Fixed dragging from a line number in the diff view or pull request Files view to start a line selection and open the "Ask about these lines" composer.
- Fixed file mentions with bracketed path segments (e.g. Next.js dynamic routes) getting truncated instead of resolving to the full path.
- Fixed find highlights flickering off and on with every keystroke while searching in a workspace conversation.
- Fixed focus outlines showing up during mouse use in menus, the command palette, autocomplete, and the select panel, and when opening Settings with a mouse click. The outline now only appears for keyboard navigation.
- Fixed forking a session in a project whose repository has no commits, which previously failed with a raw git error.
- Fixed Keep Awake sometimes not actually preventing the computer from sleeping while a session was running, even though the setting appeared enabled.
- Fixed large token counts overflowing outside the session information popover.
- Fixed Markdown file tabs sometimes showing stale content after an agent edits the file.
- Fixed MCP servers disabled in mcp-config.json incorrectly showing as enabled in Settings; affected servers now show their configuration state and can be edited to enable them.
- Fixed MCP servers in Customize briefly flashing a sign-in or error status on startup before reconnecting with cached credentials
- Fixed MCP servers that use OAuth sometimes not being available to the agent right after starting a new chat, even when already signed in.
- Fixed model selection in active sessions not reflecting repository allowlists; unavailable selections now switch to an allowed model and let you know when this happens.
- Fixed neutral surfaces (disabled controls, muted text, overlays, secondary buttons) rendering with an unintended pink tint in some themes.
- Fixed pull requests sometimes failing to load from a locally saved snapshot, and sped up issue descriptions appearing while the rest of the issue details continue loading.
- Fixed Quick Open and pull request/issue link resolution sometimes matching the wrong pull request or issue when a pasted URL contained hidden invisible characters in its number.
- Fixed reasoning effort unexpectedly changing when switching models
- Fixed remapped keyboard shortcuts using Space, plus, greater-than or asterisk so they work correctly instead of never firing (or, for asterisk, firing on every keystroke).
- Fixed restoring an archived workspace sometimes leaving the session stuck showing "Setting up workspace…" instead of becoming ready to use.
- Fixed selecting a range of lines in the diff view when the selection spans expanded context lines
- Fixed session and workspace names you renamed being overwritten by automatic title updates.
- Fixed sessions sometimes showing a stuck "Answer required" badge after finishing, most noticeably on agent-created child sessions.
- Fixed sign-in occasionally failing with a "Failed to fetch user info" error after a successful GitHub authentication.
- Fixed submitted pull request review comments reappearing as a pending review after reloading the app.
- Fixed the "Merge when ready" button showing a perpetual spinner when auto-merge could be enabled, now showing a stable merge icon instead.
- Fixed the /fleet command being unavailable when composing a new session; it now starts Fleet as soon as the session is created.
- Fixed the agent silently overwriting a pull request description that had changed since it last read it, so a conflicting edit now fails with a clear retry message instead of reporting false success.
- Fixed the app crashing on Linux when previewing a local file:// page in the embedded browser preview.
- Fixed the app window reopening at a smaller default size on macOS after quitting while maximized, instead of restoring maximized at the saved size.
- Fixed the Changes pill above the composer not reopening the Changes panel after it had been dismissed.
- Fixed the Changes view in linked worktrees not updating immediately after committing from a terminal or IDE outside the app.
- Fixed the conversation view sometimes staying scrolled away from the latest message after new content loaded, instead of automatically returning to the bottom.
- Fixed the Customize search box carrying over its query when switching between tabs.
- Fixed the expanded (fullscreen) view of a Mermaid diagram closing unexpectedly while chat content kept streaming in.
- Fixed the keyboard focus outline on the "Select all" checkbox in table headers being clipped and hard to see.
- Fixed the message composer losing focus when returning to a session that had a markdown file open.
- Fixed the model-change indicator so it stays pending until the current response truly finishes, instead of appearing to switch mid-turn.
- Fixed the pull request checks panel showing cancelled or skipped check suites as failures when they had no check runs.
- Fixed the pull request merge status to clearly show pending or awaiting required checks as a merge blocker instead of an endless loading state, and clarified the required checks summary text.
- Fixed the pull request timeline so Copilot code review activity is labeled as reviewing instead of appearing identical to Copilot coding work.
- Fixed the reviewers, assignees, and labels pills briefly disappearing and reappearing in the pull request view while details were still refreshing.
- Fixed visual artifacts appearing next to the scrollbar in the Manage Sessions table, and the My Work table cutting off columns instead of letting you scroll sideways to reach them.
- Fixed workspace auto-sync creating unnecessary merge commits and repeated sync loops after rewriting local commit history (e.g. amending or rebasing).
- Improved text selection contrast when using external color themes
- New sessions for multi-repository folder projects now include repositories added after the project was created.
- Newly pinned sessions now appear at the top of the pinned list instead of the bottom.
- Reduced the delay before large sessions become visible when resuming them locally by loading the most recent messages first and streaming older history in the background.
- Show the Outdated badge before the Resolved indicator in grouped pull request review thread headers
- Smoothed out Mermaid diagram previews while a diagram is still being generated, and fixed the expanded diagram view occasionally showing a diagram whose source didn't match its rendered image.
- The merge panel now explains when a pull request's required merge rules could not be verified, instead of showing an indefinite "Checking merge status" spinner.

## v1.1.7

### Highlights

- Ask a question in Side chat during a session to explore options without answering the original question yet.
- My Work now automatically detects when a repository was renamed or transferred on GitHub and updates your local project to match.
- Orchestrators can now create child sessions in a project's existing local checkout instead of always creating a new isolated worktree.
- PR creation now finds pull request templates in more locations, including the repository root and docs folder, not just .github/.
- Composer status pills (plan, background tasks, factories, loading widgets) no longer shimmer, keeping labels static while counts still update.

### Added

- Added an "Ask in Side chat" action to questions asked during a session, letting you explore the options in a Side chat without answering the original question yet.
- My Work now automatically detects when a repository was renamed or transferred on GitHub and updates the local project to match, so a stale repo name heals without reopening the branch picker.
- Orchestrators can now create child sessions that run in a project's existing local checkout instead of always creating a new isolated worktree.

### Changed

- Added visual separators to group related tabs in the Customize view for easier scanning.
- PR creation now finds pull request templates in more locations, including the repository root and docs folder, not just .github/
- Removed the shimmering animation on composer status pills (plan, background tasks, factories, and loading widgets) so labels stay static while counts and completion states still update.

### Fixed

- Copilot no longer navigates you to an archived chat that opens as a blank "New chat"; it now tells you the chat is archived and needs to be restored first.
- Fixed "Merge when ready" and "Queue when ready" incorrectly appearing on pull requests in repositories where auto-merge is disabled, which caused merging to fail.
- Fixed a bug where sending a message to an archived session could resume it outside its original project directory instead of prompting you to restore it first.
- Fixed a crash that could occur when the agent opened the browser preview with a malformed URL containing quotation marks.
- Fixed a crash when browsing a workspace containing recursive directory links, and stopped a spurious error from appearing after closing an Excel spreadsheet.
- Fixed a restored chat staying stuck with an "Answer required" badge after being archived while waiting on a response.
- Fixed adding private plugin marketplaces so you can sign in or switch GitHub accounts when authentication is needed, instead of the add hanging or failing with a generic error.
- Fixed an error when accepting a repository's configuration file from a new session's trust prompt before the session had been created.
- Fixed an issue where background updates to an open canvas document could steal keyboard focus away from the chat composer while typing.
- Fixed an issue where switching to or adding an account whose organization disabled the Copilot app could bypass the access restriction; the app now correctly blocks access whenever any signed-in account is restricted.
- Fixed an issue where the slash-command menu could briefly lose plugin commands right after a session started.
- Fixed buttons with a keyboard shortcut tooltip (like New chat, Send, Stop, and tab controls) not announcing the shortcut to screen readers.
- Fixed cloud task transcripts rendering the final answer above the tool calls that produced it instead of below them.
- Fixed committing changes when a branch workspace's checkout is in a detached HEAD state.
- Fixed completion summaries sometimes rendering as part of preceding tool activity instead of as their own row.
- Fixed copies made with Ctrl+C on Windows not appearing in the Windows clipboard history (Win+V).
- Fixed crashes that could occur when browsing very deeply nested directory trees or during onboarding on some browsers.
- Fixed editing and saving an MCP server in Settings from silently resetting its tool allowlist and working directory.
- Fixed Find (Cmd+F) not searching the pull request diff when opening a pull request's Changes tab from My Work without first clicking a file.
- Fixed image attachment thumbnails collapsing to an unreadably small size in some chat messages.
- Fixed keyboard focus in menus and pickers being nearly invisible by showing the standard accessible focus ring instead of a faint grey highlight.
- Fixed keyboard navigation in the My Work inbox becoming slow and dropping keypresses after loading more rows.
- Fixed Markdown previews (including Mermaid diagrams and read-only file previews) so their text can be selected and copied.
- Fixed middle-click paste (PRIMARY selection) on Linux for text selected in the diff view
- Fixed My Work briefly flashing a "Refreshing..." banner and shifting the layout during background data refreshes.
- Fixed opening a document canvas for a missing file silently creating a blank file instead of showing a load error.
- Fixed opening a plain folder that contains a single nested Git repository incorrectly using the nested repository as the project instead of the folder you selected.
- Fixed plan review feedback being lost when switching to another chat before sending it.
- Fixed pull requests disappearing from My Work when a background refresh moved them up the list.
- Fixed pull requests merged via the merge queue incorrectly showing a "closed this" event in the activity feed.
- Fixed reasoning effort and context window controls disappearing when the recommended model is shown instead of a previously selected one
- Fixed renaming a branch to a nested path (e.g. "feature/foo/bar") collapsing it into a single dash-separated name, and updated the rename branch action to show the branch name actually used.
- Fixed skills saved with a UTF-8 byte order mark not appearing in Automations or in workflow prompt autocomplete.
- Fixed submitting feedback from the app failing for accounts without permission to add labels, both when submitting directly and when using the prefilled GitHub issue fallback.
- Fixed the "What's new" card on Home getting stuck showing an old release after a failed refresh, instead of updating once the network recovered.
- Fixed the command palette becoming slow to respond when typing a search with a large number of workspaces or sessions.
- Fixed the Files pane not updating when the agent created, moved, or deleted files, so changes now show up without switching tabs.
- Fixed the Files tab changing its label and icon to match the selected file instead of staying labeled "Files" with a consistent folder icon.
- Fixed the focused view tab in My work scrolling out of view when reordering it with the keyboard.
- Fixed the hover highlight on extension rows in Customize so it no longer obscures the icon, name, description, and actions in high-contrast mode.
- Fixed the Markdown editor carrying over bold, italic, or code formatting when using the arrow keys to move out of a blockquote or code block
- Fixed the Markdown editor's Raw mode rendering source lines with extra spacing between them
- Fixed the merge button and merge drawer showing a generic "Merge blocked" state for pull requests that are behind their base branch, instead of offering the "Update branch" action.
- Fixed the merged pull request icon disappearing from a session in the sidebar once the session was no longer actively working and its local checkout had been removed.
- Fixed the message box to respect native spelling and text replacement preferences, so configured text replacements (like macOS shortcuts) now expand correctly.
- Fixed the mode selector icon overlapping the model icon in the composer toolbar at narrow window widths.
- Fixed the stop and cancel controls for background tasks and shells looking like checkboxes in some themes by using a filled stop icon.
- Fixed the terminal's text-selection highlight (and scrollbar) becoming invisible when the terminal's light/dark tone is set differently from the app's.
- Fixed the worktree branch picker not showing local branches created outside the shared clone, such as branches checked out in another editor or tool
- Fixed web search being unavailable in app sessions.
- Reopening a file tab now shows the file's latest content instead of a stale cached preview.
- Restored the native right-click menu (e.g. Paste) when right-clicking inside text inputs and rich text editors.
- Screen readers now announce the selected item count when selecting multiple items in My Work and Manage sessions
- Show an error message with a retry option in the sidebar when the session list fails to load, instead of leaving it blank.
- The pull request review panel no longer offers Approve or Request changes on your own pull requests, since GitHub doesn't allow authors to use those verdicts on their own work.
- Triple-clicking a line in the diff view now selects the whole line instead of a single word.
- Unsent prompts on the Home screen are no longer lost when the app restarts.
- Updated the search placeholder in Customize's All tab to indicate it searches MCP servers.

## v1.1.6

### Highlights

- Added controls to delete outdated local review comments and conversations from the Changes view without affecting GitHub review data.
- Pull request review comments now show an Outdated badge when their original code has changed, with a simplified file path label.
- Improved the Manage marketplaces dialog with clearer source rows, in-dialog error and progress feedback, and better focus handling.
- Sidebar and right-side panels now open and close instantly, without animation, keeping your conversation scroll position stable.
- Bulk-archiving sessions now prioritizes closed and merged pull request sessions first before archiving everything in a section.

### Added

- Added controls to delete outdated local review comments and conversations from the Changes view without affecting GitHub review data.
- Show an Outdated badge on pull request review comments whose original code has since changed, and simplify the location label to just the file path.

### Changed

- Archiving closed or merged pull request sessions from the sidebar now happens immediately, without a confirmation dialog.
- Bulk-archiving sessions grouped by date or status now prioritizes archiving closed and merged pull request sessions first, only falling back to archiving all sessions in a section when there is nothing completed to clean up.
- Improved the Manage marketplaces dialog with clearer source rows, in-dialog error and progress feedback, and better focus handling when removing marketplaces or their plugins.
- Issue and pull request timeline events now show clearer per-event icons, including a distinct closed icon for pull requests that were closed without merging.
- Moved the context window (long context) option into the reasoning picker in the composer, keeping the model details view focused on informational pricing details.
- Sidebar and right-side panels now open and close instantly, without animation, and keep your conversation scroll position stable.
- Simplified merge blocker messages for repository rules, required checks, and approvals to be more concise.
- Simplified the wording and layout of the storage and worktree location settings.

### Fixed

- "Open in Visual Studio" now opens the workspace's solution file instead of landing on the folder view.
- Editing a Markdown file with nested lists indented using something other than four spaces no longer rewrites the whole file's list indentation and adds stray backslashes on save.
- Fixed a blank conversation view when opening a child session immediately after creating it; a "Creating worktree..." progress indicator now shows until the session is ready.
- Fixed a bug in the Files tab where right-clicking a nested folder and choosing New file, New folder, Rename folder, or Delete folder could unexpectedly collapse its parent folder, hiding the resulting input field.
- Fixed a bug where enabling or refreshing plugins during an active session could break the session and cause subsequent messages to fail.
- Fixed a bug where the new automation dialog could get stuck showing "Loading tools…" indefinitely when cloud automation tools failed to load; it now shows the error with a retry option.
- Fixed a crash that could occur when attaching a file while the cursor was in certain positions in the prompt box.
- Fixed a double scrollbar in the outdated comments panel and improved spacing between comment groups from different files.
- Fixed a failed session archive removing the session from the sidebar even though it was never actually archived.
- Fixed a failing check's "Open on GitHub" action not opening when its log link couldn't be resolved safely, falling back to the pull request's checks page instead.
- Fixed a phantom media player showing up in the system tray/notification area on Linux.
- Fixed a session's sidebar status staying stuck on Done when the agent resumed work on its own without a new message from you.
- Fixed an issue on macOS where a file change in one folder could incorrectly be reported for a same-named file in a different folder.
- Fixed an issue on Windows where the app could fail to recover its local data after an unexpected shutdown or corruption.
- Fixed an issue where long-running responses could be stopped unexpectedly after conversation compaction happened multiple times in a row.
- Fixed an issue where switching models or manually compacting a conversation could incorrectly trigger the "compaction repeated too quickly" safety message on the next response.
- Fixed archiving or deleting a workspace on Windows sometimes failing because an open terminal was still using the workspace's folder
- Fixed crashes that could occur in markdown rendering, the Invertocat animation, and tab navigation.
- Fixed duplicate/ghost file headers appearing in the diff view around review threads until scrolling.
- Fixed extension canvas content in the right panel sometimes staying misaligned over the conversation after resizing the sidebar or panel layout.
- Fixed external links on Windows re-prompting after you dismissed a shell-open prompt, and added a copyable error toast when a link genuinely fails to open.
- Fixed external links sometimes silently failing to open on Windows by falling back to the system file explorer when the default launch method fails.
- Fixed GitHub issue and pull request links in automation run transcripts so they open in the run's side panel instead of doing nothing.
- Fixed inbox widget links pointing to github.com instead of the correct GitHub Enterprise URL for PRs and issues.
- Fixed issue and pull request labels sometimes showing the wrong color family (e.g. a pale yellow label appearing auburn).
- Fixed local-only branches not appearing as selectable base branches when creating a new workspace from an existing branch.
- Fixed removing a project appearing to do nothing while it deletes, which could let a second confirmation trigger duplicate deletion attempts. The project now disappears immediately with a status toast, and reappears automatically if removal fails.
- Fixed reopening a pull request that was previously closed getting stuck with a broken session instead of starting a fresh one.
- Fixed the bottom fade in the conversation view overlaying the last message when the transcript is scrolled to the bottom.
- Fixed the changed-files list briefly showing an empty state instead of loading while file changes were still being loaded.
- Fixed the chat transcript getting stuck and unable to scroll while text was selected.
- Fixed the cloud automation dialog blocking creation when no optional tools were selected, so automations relying only on built-in tools can now be created.
- Fixed the composer's slash-command skill menu getting permanently stuck and no longer showing newly available skills after a failed skill list refresh.
- Fixed the conversation and composer shifting and getting clipped when changing the app's zoom level on Linux.
- Fixed the Enterprise Cloud server address field getting stuck after a failed sign-in attempt, so you can correct and resubmit the address.
- Fixed the environment picker sometimes hiding "This machine" as an option after attaching an existing project's checkout on another environment.
- Fixed the header corners of a collapsed inline comment thread appearing disconnected from an open reply draft.
- Fixed the in-app feedback form incorrectly staying unavailable after switching from a managed account to a personal account.
- Fixed the Insights tab not appearing when clicking "View session insights" from the session title popover.
- Fixed the Manage sessions title overlapping the sidebar toggle when collapsed.
- Fixed the markdown editor endlessly widening a code span that contains only spaces every time the file was saved or reopened.
- Fixed the message edit box scrolling out of view or being hidden behind the composer when editing a chat message.
- Fixed the model picker sometimes resetting to "Select model" and losing the session's reasoning effort and context tier after switching models while a turn was in progress.
- Fixed the outdated comments panel overlapping or duplicating content in the diff view, and grouped multiple outdated comments for the same file under one heading.
- Fixed the plugin details dialog sometimes showing skills from the previously-viewed plugin when switching between plugins.
- Fixed the Terminal tab being unusable in a new local folder session until the first message was sent.
- Fixed unpublished pull request and issue comments being lost when navigating away and back.
- Launching the app again while it's already running now focuses the existing window instead of opening a duplicate instance.
- Links in assistant responses that point to files in your project now open in the Files panel instead of being stripped as invalid links.
- MCP server statuses in Settings no longer flicker to unauthenticated or failed while reconnecting after opening MCP settings or changing a server. Failed connections now show a clearer "Connection failed" message with full, readable error details.
- Screen readers now announce the default timeout hint when adding or editing MCP servers
- Uninstalling or disabling a plugin now stops its extension process instead of leaving it running in the background.
- When a commit fails or appears to hang because your signing key can't prompt for a passphrase, the app now explains what happened and how to fix it, instead of showing a raw git error or seeming to do nothing.
- WSL environment settings no longer appear on macOS and Linux, where they can't be used.

## v1.1.5

### Highlights

- Added a Resume button to the sidebar hover preview so you can resume interrupted or errored sessions without opening them.
- Closing the main window now keeps the app running in the background instead of quitting, with tray/dock support to bring it back.
- Pinned sessions in the sidebar can now be dragged into a custom order that persists across restarts.
- Hovering a link in a chat message now shows its full destination URL.
- Permission modes are now aligned with the CLI while keeping the app's existing slash commands like /permissions and /yolo.

### Added

- Added a Resume button to the sidebar hover preview for interrupted or errored sessions, so you can resume them without opening the session.
- Closing the main window now keeps the app running in the background instead of quitting. On macOS, closing hides the window and the Dock or tray restores it. On Windows/Linux, this is on by default when the system tray is enabled, with an opt-out setting under the tray settings.
- Hovering a link in a chat message now shows its full destination URL.
- Pinned sessions in the sidebar can now be dragged into a custom order that is remembered across restarts.
- Settings now has a skip link: tabbing from the search field reveals a control that moves keyboard focus past the navigation list straight to the panel content.

### Changed

- Aligned permission modes with the CLI while preserving the app's existing slash commands: use `/permissions manual|assisted|allow-all|show`, `/allow-all-tools on|off|show`, `/yolo on|off|show`, or `/reset-allowed-tools`.
- Improved the sidebar disk space banner so its graph segments and legend labels clearly match, with per-segment tooltips and a tighter compact layout.
- Permission prompts now show the specific reason a command wasn't automatically approved, instead of a generic message.
- The disk space banner's "Manage sessions" button now shortens to "Manage" at narrow sidebar widths so it stays legible alongside "Not now".

### Fixed

- Adding a local clone during onboarding now links the project to the repository you selected, instead of defaulting to your fork when it happens to be named 'origin'.
- Adding multiple projects at once (like selecting several repositories during onboarding) no longer navigates away from what you're working on as each one finishes importing.
- Chat sessions can now add Insights and installed extension canvases from the panel's Add tab menu, matching the workspace view.
- Custom worktree location settings that are rejected now show an inline error instead of failing silently.
- Expanding a message or tool row inside a background task's details no longer jumps the scroll position of the main conversation.
- Fixed a bug where certain shell commands with quoted flags could run without showing the expected permission prompt when "Always ask" was set.
- Fixed a bug where opening the terminal canvas with a command could run it without asking for permission.
- Fixed Agent Merge treating a required check that hasn't reported yet as passing, which could let merges proceed too early; it's now correctly treated as still pending.
- Fixed an intermittent issue on macOS where copying text, code, or images could occasionally fail or crash the app.
- Fixed background shells incorrectly showing as still running with a non-functional Stop action after restarting the app.
- Fixed crashes in the message composer that could occur when pressing Enter inside a code block or when switching away from a tab while editing a table.
- Fixed Ctrl+Arrow (Windows/Linux) not moving the caret by word inside composer code blocks
- Fixed extension canvases sometimes staying frozen behind a screenshot after closing a dialog like Settings.
- Fixed forking a conversation in a folder-based project, which previously failed.
- Fixed forking a session losing or corrupting changes to files tracked with Git clean filters (such as Git LFS).
- Fixed git clone and fetch failures on Fedora, RHEL, and other non-Debian Linux distributions by falling back to the system git when the bundled git can't load its libraries.
- Fixed keyboard focus being lost from the model or branch picker in the prompt composer toolbar when resizing the window or toggling the sidebar caused the toolbar to switch to its compact layout.
- Fixed Markdown images with explicit width/height being resized incorrectly, and images using legacy alignment attributes no longer appearing misaligned with adjacent text.
- Fixed missing tooltips on the "Change view" and "Filter actions" buttons in My Work when hovering or navigating with the keyboard.
- Fixed My Work list rows not opening when clicking the diff stats, comment count, or assignee avatars at the right edge of a row.
- Fixed nearly-invisible text selection highlighting in the GitHub dark theme.
- Fixed right-click selection menu not appearing when selecting text in background task details, so Copy selection works there like it does in the main conversation.
- Fixed Run scripts not being detected when a session's branch adds repository configuration that the default checkout doesn't have, and improved the empty-state message to explain why no Run scripts are available.
- Fixed starting a pull request or issue session for a repository accessed through a configured upstream remote, so it reuses the existing fork checkout instead of reporting the repository hasn't been added.
- Fixed switching the composer mode (e.g. from Autopilot to Plan) unexpectedly submitting the draft message instead of preserving it for editing.
- Fixed the AppImage failing to launch on some Wayland desktops.
- Fixed the composer occasionally showing the wrong permission mode (autopilot/ask before every action) right after resuming a session.
- Fixed the conversation view drifting away from the bottom after zooming out while pinned to the latest message.
- Fixed the conversation view getting out of sync when editing a message failed, so the message history now correctly reflects the actual state and an error is shown.
- Fixed the Files tab context menu so using "Copy path" on a nested file no longer collapses its parent folder.
- Fixed the home page's animated logo continuing to redraw indefinitely while idle, which caused unnecessary CPU and battery usage.
- Fixed the sidebar lagging behind the cursor while dragging its resize divider, so resizing now tracks the pointer smoothly.
- Fixed the sidebar stuttering and lagging behind the keyboard while its resize divider is adjusted with a held arrow key, so keyboard resizing is now as smooth as dragging.
- Fixed video previews getting stuck on Linux by showing a clear message with an option to open the file in your default app instead.
- Improved screen reader support for environment variable and header rows in MCP server settings, so each row is announced as a group and named after its variable or header.
- Restored the ability to fix unresolved review comments directly from a pull request's conversation tab.
- Screen readers now announce what each toggle in Settings > Accessibility controls (e.g. "Reasoning announcements") instead of just its bare name, even when the toggle is reached directly via Tab or a deep link.

## v1.1.4

### Highlights

- Navigate between related pull requests in a stack with a new stack menu, plus a stack summary in the merge drawer.
- Copilot can now create GitHub issues in a different repository than the current session.
- Customize where new session worktrees are created with a new Worktree location setting.
- Control whether agent-authored commits include a Co-authored-by trailer with a new Commit attribution setting.
- View and edit the milestone on issues and pull requests directly in the app.

### Added

- Added a Commit attribution setting under Sessions settings to control whether agent-authored commits include a Co-authored-by trailer.
- Added a one-click copy button for the session name in workspace and chat session information popovers.
- Added a stack menu next to a pull request's status to navigate between related pull requests in a stack, plus a stack summary in the merge drawer showing which pull requests will be included.
- Added a Worktree location setting in Settings > Sessions to customize where new session worktrees are created, using a path template with repository, branch, and name placeholders.
- Added an "Enable sound" toggle to the onboarding accessibility preferences dialog, so you can turn on notification sounds during setup.
- Cmd/Ctrl+click a quick chat in the sidebar to add it alongside sessions in the session grid.
- Copilot can now create GitHub issues in a different repository than the current session, not just the session's own repository.
- Right-clicking a session you've selected in the grid view now shows bulk actions (send, mark read/unread, archive, delete) for the whole selection.
- Settings > Sessions now shows file-backed instructions discovered from your system alongside the app-managed instructions, including their source path with copy and reveal-in-file-manager actions.
- The model-change notice can now be expanded to show which model you switched from and how much context was reused from cache.
- You can now view and edit the milestone on issues and pull requests in the app.

### Changed

- Forked sessions now appear as independent top-level entries in the sidebar instead of being nested under their source session.
- Improved the plan review experience: newly created plans now open automatically with the approval prompt focused, the plan panel shows a rendered checklist with search and an easy switch to edit the raw Markdown, and completed plans are clickable in chat history to reopen them.
- In the sidebar's group-by-project view, top-level sessions no longer show a redundant repository label on hover since they already inherit it from their project header. Nested sessions still show their repository label.
- Increased the contrast of selected-state backgrounds for a clearer visual highlight.
- Session history now loads faster by reading the transcript from disk immediately instead of waiting for the agent to resume.
- Smoothed out scrolling while tool calls stream in with Balanced verbosity, so the view stays anchored to the bottom, scrolling up to review earlier tools isn't interrupted, and edge fades transition more gradually.
- The composer's empty placeholder text now mentions typing "&" to reference other sessions.
- The credits usage notification is no longer shown when you have a bring-your-own-key or local model configured.
- The Plan tab now uses the standard plan review experience by default; you can still opt into the canvas rich text editor for plan.md in settings.

### Fixed

- Agent merge now shows a status message when it's paused waiting on a commit status check, instead of silently parking with no explanation.
- Archived pull request diffs that were previously blank or missing now show correctly when possible, or a clear explanation when the underlying changes can no longer be recovered.
- Checking for updates in Settings > General now announces status to screen readers, and the check button stays keyboard-reachable while a check is running.
- Comment boxes (like inline review replies and draft review threads) now correctly receive keyboard focus when they open, so typing immediately after opening no longer gets lost.
- Completed pull requests and issues no longer linger in the home page's Up next section.
- Expanding a composer pill panel (like queued messages or background activity) no longer shifts the chat history.
- Fixed a bug in the canvas editor where saving a file containing an image with backslashes in its alt text (such as a Windows-style path) would corrupt the alt text a little more with every save.
- Fixed a bug where a custom storage location directory named "worktrees" or "copilot-worktrees" could be incorrectly altered when saved.
- Fixed a bug where clicking the model picker could submit your draft message instead of opening the picker.
- Fixed a bug where commands run through `env` could bypass the shell command permission prompt.
- Fixed a bug where newly added skills didn't show up in the `/` autocomplete menu until a session started or the app was restarted.
- Fixed a bug where sending a message while the assistant was responding could leave your message displayed below the assistant's reply instead of in chronological order.
- Fixed a confusing browser permission prompt that could appear when reading the clipboard on Windows.
- Fixed a crash in the terminal that could occur after the graphics context was lost.
- Fixed a crash that could occur when resuming a session with very large files in its artifacts; oversized files now show a clear "file too large" message instead.
- Fixed a crash that could replace the entire app with an error screen when typing certain search terms (like "constructor:") into a filter query, such as in My work or the cloud automation trigger filter.
- Fixed an issue where pressing Stop while a follow-up message was queued sometimes required pressing Stop a second time before the session became idle.
- Fixed archived workspaces sometimes showing a file count with a diff that never loads by falling back to the last saved diff when it can no longer be reconstructed.
- Fixed branch renaming so the configured branch prefix is no longer applied twice when Copilot renames a session's branch.
- Fixed child sessions sometimes showing an incorrect model, reasoning effort, or context size in the composer instead of the configuration inherited from the parent session.
- Fixed clones of the same repository sharing sidebar labels and settings, which could merge their sessions or route actions to the wrong clone. Clones with the same name now show distinct, path-qualified labels.
- Fixed collapsed resolved and staged review comment threads showing an unnecessary "Outdated location" banner, keeping the collapsed row compact.
- Fixed conversation compaction sometimes getting stuck in a repeating loop that could run indefinitely; affected turns now stop automatically with guidance to resend the message.
- Fixed copying selected text in the read-only file viewer, which previously copied nothing to the clipboard.
- Fixed emoji in the integrated terminal being measured too narrow, which shifted the rest of the line and broke alignment in tables, box-drawing layouts, and similar output.
- Fixed extra vertical spacing on session communication entries like "Received message" and "Read session" in the conversation view.
- Fixed keyboard and screen reader navigation for clickable list rows so their action buttons can be reached and activated independently.
- Fixed keyboard shortcuts silently stopping when focus was on a tab's close button, such as switching tabs or submitting a pull request review.
- Fixed noticeable lag when viewing diffs containing very long lines (like long strings or near-minified code), which could take over a second to syntax highlight.
- Fixed pasted URLs with underscores being incorrectly converted to Markdown emphasis in the composer
- Fixed plugin-provided skill slash commands failing with an "Unknown slash command" error
- Fixed pressing Escape to close the provider dropdown during onboarding's model provider setup from discarding the whole form, including a typed API key.
- Fixed pull requests incorrectly showing as mergeable when they actually had merge conflicts.
- Fixed reasoning effort incorrectly defaulting to "None" for some models when starting a new session.
- Fixed right-click context menus not appearing for files and folders in the Files tab
- Fixed screen readers announcing extra button text when navigating the notification sound picker and the "Open in" app menus, so each option is now announced clearly.
- Fixed screen readers not reading the helper text next to the auto-update toggle and the Suggestion cards Restore button in Settings, and fixed focus loss and missing confirmation when restoring suggestion cards.
- Fixed shell commands sometimes never running in terminals using a customized shell prompt.
- Fixed skill directories configured in config.json or settings.json being ignored when the file contained comments or trailing commas
- Fixed skill directories from config.json or settings.json not being recognized when the file started with a UTF-8 byte order mark.
- Fixed stuttering when scrolling wide file diffs sideways in the conversation view.
- Fixed the "Add Enterprise account" form in Settings so an invalid server address is announced to screen readers, and an empty submission now explains what to fix instead of doing nothing.
- Fixed the /compact command sometimes showing no progress or result, or requiring a second run to display feedback.
- Fixed the app launching to a blank window on some Linux systems due to a font-rendering crash triggered by certain color emoji or monospace fonts.
- Fixed the completion summary at the end of a task being incorrectly grouped with the preceding tool call.
- Fixed the conversation view growing and jumping when a long sequence of tool calls runs in Balanced verbosity mode by keeping the live tool list scrollable until it settles.
- Fixed the find-in-chat popup overlapping and covering the chat header buttons.
- Fixed the Fix action getting stuck on "Working on a fix..." for pull request review comments authored under your own account, including feedback from your review agent.
- Fixed the Markdown file editor sometimes overwriting newer changes made to a file on disk while the editor still held older content; it now shows the reload-or-keep-local-changes prompt instead.
- Fixed the merge drawer sometimes hiding auto-merge and showing a direct merge action instead while merge requirements were still loading.
- Fixed the model picker sometimes showing the wrong model after a switch failed while a session was reconnecting.
- Fixed the onboarding Repositories step's Retry keyboard shortcut so it no longer intercepts letters typed into search or dialog fields, disappears once the Retry button is gone, and respects the "Use keyboard shortcuts" accessibility setting.
- Fixed the pull request tab not resolving correctly for sessions linked to a private security advisory fork.
- Fixed the resize divider between split panes so dragging anywhere along it resizes the split, instead of only the top half responding.
- Fixed the scroll wheel not scrolling the command menu (/, @, #, or session) when the pointer stayed over the prompt composer's text box.
- Fixed the Up Next list on Home sometimes showing the same pull request twice.
- Fixed workspace/worktree setup failures (such as a failing Git command) being mislabeled as an "invalid argument" error, so the message now correctly describes it as a workspace initialization failure.
- Long branch names in the pull request header no longer wrap to a second line; they now truncate with the full name available on hover.
- Pinned sessions are now protected in Manage sessions: their checkbox is disabled and "select all" no longer includes them, preventing accidental bulk archive or delete. Also added a "Manage sessions" launcher in Settings > Sessions.
- Scheduled workflows no longer fail permanently when a transient network error occurs while starting the session; they now retry briefly before giving up.
- Sessions stopped by a network or service error now show a Failed status in the sidebar instead of appearing idle.
- Settings > Skills now lists skills defined in your repository's .github/skills/ directory instead of showing them as not found.
- Show a clear error message when creating a session from a pull request fails because GitHub couldn't be reached or the pull request couldn't be loaded.
- Typed answers to agent questions are no longer lost when navigating away from and back to a session.
- Use a stop icon for the button that stops a running background shell, so it no longer looks identical to the panel collapse action.
- Windows integrated terminals now pick up PATH and environment changes from your PowerShell profile, so tools like fnm-managed Node versions work without restarting the app.

## v1.1.3

### Highlights

- You can now request Copilot code reviews and re-request reviews from reviewers who have already responded.
- Pull requests that are part of a stack now show stack status and can be merged together as a stack from the merge drawer.
- Pull request views now show when a pull request is in the merge queue, including its queue position, with the option to remove it.
- A new `/side` slash command lets you open a side chat for a parallel question without interrupting the main conversation.
- When using Auto, completed responses now show which model was actually used, plus AI credits and cache details when available.

### Added

- Add a `/side` slash command to quickly open a side chat for a parallel question without interrupting the main conversation.
- Added a setting to control whether Shift+Tab cycles agent modes in the composer, so screen reader and keyboard users can restore native backward focus navigation.
- GitHub Copilot now appears automatically as a read-only model provider in the Model Providers settings when you're signed in with an active Copilot seat.
- If GitHub Copilot fails to start, it now shows a diagnostics dialog letting you copy details or open the log file instead of leaving you with a blank window.
- Local repository text and code files opened in a file tab or the Files viewer can now be edited directly, with changes automatically saved.
- Plan tabs can now be closed and restored from the Add tab menu in the full-height right panel layout, matching Changes and pull request tabs.
- Precise cross-row text selection and copying in diffs is now enabled by default, with an option to fall back to native browser selection if diff scrolling or selection feels slow.
- Pull request views now show when a pull request is in the merge queue, including its queue position, and let users with write access remove it from the queue.
- Pull requests that are part of a stack now show stack status and can be merged together as a stack from the merge drawer.
- When using Auto, completed responses now show which model was actually used, plus AI credits and cache details when available.
- You can now request Copilot code reviews and re-request reviews from reviewers who have already responded.

### Changed

- @-mention suggestions in comments now prioritize people already participating in the issue or pull request, such as the author and commenters.
- Cancelled checks now show a muted alert icon instead of a red failure icon, matching GitHub.
- Collapsed tool call groups no longer show a failed-call count in the summary; failure details still appear when the group is expanded.
- Files now open immediately when clicked, without a delay. Use Cmd/Ctrl-click to open a file in a new tab.
- Issue conversations now load progressively, with comments and timeline events streaming in as they arrive instead of waiting for everything at once. Issues with very large comment threads no longer get cut off.
- Large sessions now open faster by showing the most recent messages first while older history streams in the background.
- Pull request file diffs now appear progressively as they load, instead of waiting for the entire diff to be ready before showing anything.
- Removed the dropdown caret from the project, workspace type, and branch selectors in the new session composer for a cleaner look.
- Removed the metadata status bars (start time, duration, output summary) shown below tool calls and reasoning steps in the conversation timeline.
- Right panel tabs are easier to scan, close, and restore, with clearer close controls, adaptive label widths, and support for a narrower panel.
- SQL tool calls now show a human-readable summary in the conversation timeline instead of the raw query, which remains available in the expanded details.
- The Changes tab now uses a simpler diff icon in the full-height right panel layout.
- The file tree in the Files tab now starts at its minimum width by default, leaving more room for file content.
- The review panel can now be resized down to 25% of the workspace width, and the 25% width preset now works correctly.
- Updated the icon for Interactive mode in the prompt composer to a conversation glyph.

### Fixed

- Automations now correctly use the saved Long Context model setting when they run on schedule.
- Copying a selection from inside a code block now copies the raw text instead of converting it to markdown links.
- Ctrl+Enter now submits the kickoff prompt in the Sessions widget on Windows and Linux, matching Cmd+Enter on macOS.
- Fixed "Copy path" on files in the artifact tree copying only the file name instead of the full file path.
- Fixed "Create PR + agent merge" sometimes creating the pull request without actually turning on agent merge, especially when navigating away while the PR was being created.
- Fixed @ file mentions showing "No matching files" on Home and other pre-session composers when a project's files had loaded.
- Fixed a brief "Thinking" row flashing and disappearing in the conversation timeline before an agent's response started streaming.
- Fixed a brief flash of "No changes to compare" before a session's diff finished loading.
- Fixed a brief layout jump when responding to a permission prompt or resuming an interrupted session, so the composer settles into its final size immediately.
- Fixed a bug where a background session delivering a message could switch your active chat or side chat and steal focus while you were typing elsewhere.
- Fixed a bug where deleting a project while one of its sessions was still starting up could leave the app unable to close, stuck warning about an agent working in a project that no longer existed.
- Fixed a bug where deleting a session or workspace could silently discard uncommitted work in certain repository setups instead of preserving it.
- Fixed a bug where editing a markdown file could unintentionally remove backslash escapes on unrelated lines, causing escaped characters like headings, lists, quotes, and HTML tags to render incorrectly after saving.
- Fixed a bug where entering a branch name starting with a dash (e.g. "-D") when creating a worktree could silently delete an existing local branch instead of creating the new one.
- Fixed a bug where toggling a skill in Settings could silently re-enable a different skill you had previously disabled.
- Fixed a crash that could occur in the diff view when reviewing changes with an open comment draft while the diff was still updating.
- Fixed a crash that could occur when a message arrived while closing a session.
- Fixed a crash that could occur when deleting a table from the rich text composer.
- Fixed a crash that could replace the whole app window with an error screen when a code block's language label was "__proto__".
- Fixed a layout shift when a session loaded file-edit rows, where the row now appears in its final position immediately instead of shifting after diff stats loaded.
- Fixed a rare issue on Linux where the app could crash or hang and require a full relaunch to reconnect.
- Fixed a rare issue where the first message in a new session could fail to send, requiring you to manually resend it to continue the conversation.
- Fixed a small layout shift in sent user messages as they transitioned from pending to sent.
- Fixed adding two repositories with the same name from different organizations so each gets its own checkout instead of one add failing or pointing at the wrong repository.
- Fixed Agency falling out of date for users who don't run it directly in a terminal, by keeping it updated in the background when Agency mode is enabled.
- Fixed an issue where pressing Escape while typing in a Settings field (such as custom instructions, the branch prefix template, or the environments base path) could discard your edit instead of saving it.
- Fixed an issue where responding to certain agent prompts (choice selections or custom text answers) could leave the conversation stuck instead of resuming.
- Fixed an issue where sessions could get stuck asking for approval on every tool call instead of remembering your auto-approve preference.
- Fixed an issue where the "Expand up"/"Expand down" buttons in the diff view could occasionally fail to appear.
- Fixed an issue where the agent could automatically merge a pull request while its checks were still running or failing.
- Fixed automation card titles always showing a pointer cursor on hover, even when the "Show pointer on hover" accessibility setting was disabled.
- Fixed automation runs sometimes staying stuck showing as running after they had already finished.
- Fixed code blocks breaking in the markdown editor when opening files with Windows-style (CRLF) line endings
- Fixed conversation rows briefly overlapping earlier messages when opening a session's history.
- Fixed conversation rows sometimes overlapping after resizing the workspace split pane.
- Fixed editing an MCP server with an argument containing spaces silently corrupting its argument list when saved without changes.
- Fixed existing sessions failing to reopen when an organization policy disables unattended tool approval; the session now resumes with prompts enabled instead of getting stuck.
- Fixed folders in the Files tree not being collapsible or re-expandable while a filter is applied.
- Fixed follow-up text unintentionally appearing bold after quoting a bolded reply in the composer.
- Fixed hidden overflow-menu and row-action buttons in settings and other lists incorrectly capturing taps on touchscreens.
- Fixed inline review comments and replies so text with angle brackets (like `Array<string>` or `<summary>`) displays exactly as typed instead of being misread as HTML.
- Fixed inline review comments sometimes moving to the wrong line or disappearing when the diff changed while a draft review was open.
- Fixed keyboard focus getting stuck when Tab or Shift+Tab was pressed while an image preview was open.
- Fixed misaligned branch labels in the session branch popover
- Fixed model-change notices showing a stale reasoning effort after switching to a model that doesn't support configurable reasoning.
- Fixed new right panel tabs (like Insights) sometimes appearing in the middle of the tab bar instead of after existing tabs
- Fixed pressing Page Up or Page Down while typing in the prompt box scrolling the conversation view instead of scrolling within the prompt.
- Fixed pull request activity not loading further pages after opening a pull request that was previously prefetched by hovering or focusing it.
- Fixed pull request checks incorrectly showing as passing when a workflow failed before creating any check runs.
- Fixed pull request checks incorrectly showing pending or in-progress workflows as having failed to create check runs.
- Fixed references (like pull request or file mentions) in your messages showing as raw markup instead of chips.
- Fixed session and workspace names showing raw reference markup instead of the slash command text when starting a session with a repository skill.
- Fixed session deletion sometimes failing with a git timeout error on large or slow worktrees, and made the error clearer when it still occurs.
- Fixed sessions failing to start when an organization's policy disallows Approve all mode; the app now falls back to Ask every time and shows a warning explaining why.
- Fixed skills that are only invokable by the user (not by the model) failing to run when selected from the composer's skill suggestions.
- Fixed the "Connect your repositories" onboarding step not submitting when the app window was narrower than 768px, which previously advanced to the next step without cloning repositories or saving the storage location.
- Fixed the agent repeatedly re-engaging on a pull request as if there were new comments to review when there weren't any.
- Fixed the app briefly freezing when expanding a large file diff in a tool call.
- Fixed the app freezing for minutes when a slow or throttled git host caused the new-session branch picker to block other git operations in the same project.
- Fixed the Changes file tree sometimes missing files that were added while the Changes tab wasn't active.
- Fixed the Changes panel sometimes going blank and staying blank for the rest of the session after a brief git error, even though your edits were still there.
- Fixed the chat area not spanning the full width of the pane when the full-height right panel layout is enabled and the review panel is closed.
- Fixed the chat transcript visibly jumping or collapsing back to the recent tail while older history was still loading in large sessions.
- Fixed the cloud automation edit dialog getting stuck on a loading spinner when the automation's details failed to load. It now shows the error and lets you retry.
- Fixed the context-window usage bar in the session title popover appearing as a tiny stub instead of a full-width bar
- Fixed the conversation shifting left when the timeline first appeared in the full-height right panel layout with the review panel closed.
- Fixed the conversation view briefly shifting up and down when returning to a previously viewed session.
- Fixed the diff view not immediately reflecting changes after saving edits in a file tab.
- Fixed the diff view showing no changes for tracked files when your git configuration changes how diff headers are formatted
- Fixed the diff view's "expand context" and "expand full file" controls sometimes showing the wrong or truncated lines when a committed diff's file had uncommitted changes on disk.
- Fixed the edit and remove buttons on an MCP server row in Settings staying visible after clicking its enable/disable switch, instead of hiding again once you moved the pointer away.
- Fixed the initial message of a new session briefly appearing below live agent activity while the session was starting.
- Fixed the markdown editor rewriting untouched table rows (adding extra escaping to backslashes and special characters) whenever any part of the document was edited.
- Fixed the merge drawer sometimes staying stuck in a checking state for a stacked pull request even after it was ready to merge.
- Fixed the merge when ready toggle sometimes reverting to an older state when rapidly enabled and disabled.
- Fixed the permission prompt sometimes denying a tool request or dismissing the prompt when confirming a candidate in an IME (such as Japanese, Chinese, or Korean input) while typing a denial reason.
- Fixed the plan reply box submitting the reply prematurely when pressing Enter to confirm an IME (Japanese, Chinese, Korean) input candidate.
- Fixed the Plan tab sometimes showing an empty state or staying open when a session had no plan or to-dos.
- Fixed the Plugins, Skills, MCP servers, and Themes tabs in Settings overflowing horizontally and hiding controls (like the Install button) at narrow window sizes or high zoom levels.
- Fixed the pull request tab incorrectly showing "No pull request description provided." when the description simply failed to load; it now shows a retry option instead
- Fixed the reasoning-effort gauge needle in the composer toolbar appearing detached from its pivot at higher zoom levels.
- Fixed the repository picker showing identical names for multiple checkouts of the same repository.
- Fixed the review panel feeling unresponsive or slow to open, especially the first time it's opened in a workspace.
- Fixed the spacing and styling of commentless review approvals in the pull request activity feed so they align with the surrounding timeline events.
- Fixed the timeline label for SQL queries so it shows the query's description instead of a generic, duplicated label.
- Fixed the What's new preview on the Home screen mangling identifiers with underscores (like function or error names) into unreadable, unsearchable text.
- Fixed unread session indicators not persisting after restarting the app.
- Grok models now show the xAI logo in the model picker instead of a generic icon, and are no longer mislabeled as a hidden model in Streamer Mode.
- Improved extension canvas behavior when session is stopped
- Improved performance when switching into sessions with multiple open tabs in the right panel, such as large diffs, terminals, or markdown files.
- In Balanced verbosity, tool calls now stay visible while running and only collapse into a summary once the agent's work settles, with a smoother transition and no more placeholder labels on file edit rows.
- Links to a Copilot session now work even when that session isn't set up on this device yet. You'll be asked whether to add its project, then taken straight into the session.
- Marking a draft pull request ready for review now transitions directly to the merge action, without briefly flashing back to "Ready for review".
- Merge stack rows now show the correct pull request status icon and badge (open, draft, merged, closed, or queued) instead of always looking open.
- New automations now default to the same local repository or worktree preference used for new sessions, instead of always defaulting to a new worktree.
- Opening a file with Go to File now reveals and selects it in the Files tree, expanding its parent folders.
- Pasted images are now forwarded to nested sessions created from the "Create nested session" dialog, instead of only being described in text.
- Pressing Enter at the end of inline code (like a file name in backticks) in the prompt composer now sends the message instead of inserting a newline.
- Pull request approvals and change requests without a comment now appear in the activity feed.
- Reduced CPU usage on Linux caused by the animated Invertocat on the Home page.
- Refined the full-height right panel layout: tabs now size to fit their label, and the close button no longer overlaps the tab text.
- Repository dropdowns no longer show a duplicate row when the same repository is checked out in more than one folder.
- Restored the microphone and dictation option in the new session dialog, and disabled the Create button until dictation finishes
- Restored the Started, Duration, and Output details inside expanded individual tool call results.
- Reworked the "View usage and plan…" action in the credits usage popover: dropped the misleading chevron (it doesn't drill into a submenu), aligned the label with the Settings destination it opens, and matched the row's chrome to the app's standard menu-item pill.
- Running shell command labels now shimmer consistently with other in-progress tool actions.
- Sessions that stall or lose connection while a tool is running are now detected and shown as interrupted, instead of appearing to work forever.
- The health check now reports the configured Storage location for repos instead of always showing the default directory.
- The health check page now shows a warning instead of a false green "OK" for the GitHub CLI or Git rows when their version could not be determined.
- The low-disk-space banner now refreshes when the app window regains focus and periodically while disk space is low, so it no longer stays stale after space is freed.
- The terminal for a new session now shows a "Setting up workspace..." state instead of a dead-end "Terminal unavailable" error while the workspace is still being created.
- Updated the Accessibility icon in the Settings sidebar to match the stroke weight of the other section icons.

### Removed

- Removed the option to disable custom text selection in diffs — precise cross-row selection and copying is now always on.

## v1.1.2

### Highlights

- GitHub Copilot now appears automatically as a read-only model provider in Model Providers settings when you have an active Copilot seat.
- Cloud automation triggers with a query field now use the same smart search filter input as issue triggers, with qualifier autocomplete and hints.
- The default model selection now matches what's actually available to your account instead of always defaulting to a fixed model.
- The Impeccable design skill got a major upgrade, adding native iOS and Android design guidance and a new doctor command for diagnosing setup issues.
- WSL remote environments now include GitHub pull request and issue workflow skills, plus more reliable remote session connections.

### Added

- GitHub Copilot now appears automatically as a read-only model provider in the Model Providers settings when you're signed in with an active Copilot seat.

### Changed

- Cloud automation triggers with a query field, like pull request opened/synchronized/merged, now use the same search filter input as issue triggers, with qualifier autocomplete, placeholders, and hint text.
- The default model selection now matches what's actually available to your account instead of always defaulting to a fixed model.
- Upgraded the Impeccable design skill to a new major version, adding native iOS and Android design guidance, a new doctor command for diagnosing setup issues, and refined design review workflows.
- WSL remote environments now include GitHub pull request and issue workflow skills, along with reliability improvements to remote session connections.

### Fixed

- Copying a selection from a chat response now preserves rich formatting, including tables, when pasting into apps like Slack, Teams, or Word.
- Custom agents defined only on a branch or worktree now appear correctly in the agent picker and /agent autocomplete for that session.
- Fixed a layout shift when opening an issue or pull request in My Work, where the assignees, reviewers, and labels controls would pop in and shift the toolbar after loading.
- Fixed a stuck "waiting for review" state on a session's plan when a parent session approved or rejected it.
- Fixed an empty progress bar appearing under the app's Dock icon on macOS while an agent turn is running.
- Fixed an issue where the app could fail to open (icon appeared but no window) or repeatedly show onboarding to already set up users.
- Fixed Copy (⌘C/Ctrl+C) sometimes clearing the clipboard instead of copying the selected text.
- Fixed janky window resizing when a chat session is open and scrolled into its history.
- Fixed the sidebar sometimes opening collapsed on startup and saved inbox sections not persisting between restarts.
- Fixed URLs typed in the composer getting broken by stray backslashes (e.g. before underscores) when sent or rendered.
- The reasoning effort you pick for a session now sticks, instead of reverting to Medium when you resume the session or restart the app.
- The selection popup in the chat transcript no longer flashes at the top-left corner when dismissed, and copying selected text now keeps it highlighted instead of clearing the selection.
- Timestamp reveal buttons on relative times (e.g. "3h ago") now announce "show timestamp" to screen readers instead of the generic "more info".
- Timestamps in the activity feed are now accessible disclosures that keep their visible relative time and reveal the exact date when activated.

## v1.1.1

### Highlights

- Added a toggle in the Files tab to show or hide hidden files (like .env) normally excluded by .gitignore.
- Large sessions now open much faster, with older messages loading in the background instead of freezing the app.
- Pull requests with many comments and reviews now load faster in the conversation and diff views.
- Press Shift+Tab in the message composer to cycle between Plan, Autopilot, and Interactive modes.
- Fixed agent merge not actually merging pull requests after being enabled.

### Added

- Added a toggle in the Files tab to show or hide hidden files (like .env) that are normally excluded by .gitignore.

### Changed

- Auto now appears as a switch at the top of the model picker with its own summary, and older model versions are grouped into a Previous models section so current models are easier to find.
- Large sessions now open much faster, with older messages loading in the background instead of freezing the app.
- Press Shift+Tab in the message composer to cycle between Plan, Autopilot, and Interactive modes.
- Pull requests with many comments and reviews now load faster in the conversation and diff views.

### Fixed

- Autopilot mode now stays selected after the agent finishes a task instead of automatically switching back to Interactive.
- Business, Enterprise, and GHES sign-in no longer gets blocked because of the Copilot CLI policy; access is now based on whether your organization has the Copilot app enabled.
- Comment and review thread timestamps can now be activated to reveal the exact date and time, with an accessible label that matches the visible relative time.
- Fixed a crash that could occur when copying text with ⌘C.
- Fixed a delay showing the added/removed line counts on the Changes tab when opening large pull requests.
- Fixed agent merge not actually merging pull requests after being enabled, and made a previous merge opt-in carry over to new pull requests.
- Fixed crashes when pasting text into the composer and when displaying reasoning text containing many inline code spans.
- Fixed keyboard and screen reader focus landing on the Settings dialog instead of the opened panel's heading when opening Settings directly to a specific panel.
- Fixed keyboard focus not returning to the usage gauge button after closing Settings opened from its "View plan & usage" link.
- Fixed the "Create from" dialog briefly showing a "no results" message while a pasted pull request or issue URL was still loading.
- Fixed the Created and Updated timestamps in the My Work table view so screen readers announce the visible relative time before the full date when opened.
- Fixed the diff toolbar overflowing in narrow panels by collapsing the update branch action, uncommitted label, and commit navigation controls gracefully as space shrinks.
- Fixed the keyboard focus indicator being invisible when tabbing to a collapsed comment in the Files changed view.
- Fixed the updated-at timestamp on My Work board cards so it correctly announces the relative time and reveals the exact date when activated, instead of only announcing the exact date.
- Page Up/Down, Home/End, and arrow keys now scroll the pull request and issue overview panes and the diff view.
- Screen readers now announce relative time labels (like session reset countdowns and timestamps) with full words instead of spelling out abbreviations.

## v1.1.0

### Highlights

- Session grid, side chats in the review panel, and automatic session renaming to the pull request title are now available to all users.
- Added `has:` and `no:` search qualifiers to the My Work filter, letting you filter issues and pull requests by label, assignee, milestone, project, type, sub-issue, or parent issue.
- Mathematical notation written in LaTeX now renders as formatted math in chat responses.
- Added a "Share as gist" action to the session panel to quickly upload a session's debug logs as a secret gist.
- Cloud automation dialogs now support additional trigger types and let you require the triggering actor to have write access to the repository.

### Added

- Added `has:` and `no:` search qualifiers to the My Work filter, letting you filter issues and pull requests by whether they have a label, assignee, milestone, project, type, sub-issue, or parent issue set.
- Added a "Share as gist" action to the session panel to quickly upload a session's debug logs as a secret gist.
- Added a low disk space warning banner in the sidebar to alert you when local sessions are likely to run out of disk space.
- Added Catppuccin Macchiato and Catppuccin Mocha theme options, and renamed the existing Catppuccin theme to Catppuccin Frappé.
- Agents can now edit a previously staged PR review comment instead of creating a duplicate when asked to revise wording in the pending review draft.
- Cloud automation dialogs now support additional trigger types and let you toggle whether an automation requires the triggering actor to have write access to the repository.
- Expanded tool call inputs like search patterns, shell commands, and arguments are now syntax highlighted for easier scanning.
- Expanded tool call rows in the timeline now show a metadata footer with when they started, how long they took, and the output size. Expanded reasoning rows show when they started.
- Mathematical notation written in LaTeX now renders as formatted math in chat responses.
- Model promotions can now spotlight a newly available model with a "Featured" badge and custom message, in addition to discount promotions.
- Session grid (view multiple sessions at once), side chats in the review panel, and automatic session renaming to the pull request title are now available to all users and can be turned off in Settings.
- Show an estimate of local disk space that will be reclaimed when deleting sessions
- The prompt composer toolbar now switches to compact icon-only buttons at narrow widths, so labels no longer clip or overflow in small windows or split panes.

### Changed

- Clicking a code pointer to a specific line range now highlights the referenced lines in the file viewer, and links using GitHub-style line anchors are now recognized.
- Improved diff rendering performance and inline hunk expansion in the session Changes view and remote change panel, matching the pull request Files tab.
- Improved scroll performance and accuracy in the pull request Files view when comment threads are expanded or collapsed. You can revert to the previous behavior in Settings.
- Navigating back to a recently viewed pull request's changed files now shows the diff instantly instead of reloading it.
- Refined the full-height right panel layout: tab icons now render at a crisper native size with more symmetric padding.
- The commit banner in the workspace diff view now appears immediately when you select a commit, showing a loading placeholder for the addition/deletion counts until they're ready.

### Fixed

- Bulk-archiving old sessions from the sidebar now also archives old quick chats, and no longer archives pinned sessions.
- Comment timestamps in the diff view are now properly announced by screen readers, with the exact date and time available on demand.
- Computer Use permission prerequisites now show the correct helper app name to grant permissions to.
- Dropping a file (such as an image) onto the sidebar no longer shows a confusing "Couldn't add this repository" error — only folder drops create new projects.
- Files without extensions, such as Makefile, Dockerfile, or scripts starting with a shebang like #!/usr/bin/env python, now get proper syntax highlighting instead of showing as plain text.
- Fixed a crash in the Excel canvas that could occur when reloading or replacing a workbook.
- Fixed a duplicate browser tab appearing when switching away from and back to a session with a running dev server.
- Fixed a permission prompt (such as one for enabling extension hooks) getting stuck after being answered, which could leave a session unresponsive.
- Fixed a rare crash on Windows that could occur while processing window events, including during app shutdown.
- Fixed a rare startup timing issue that could cause a new session to use a different model than your saved default.
- Fixed a red "Retry commits" error flashing in the Changes tab while a session's workspace was still being set up.
- Fixed a stray keyboard focus ring appearing on the commit navigation menu after a mouse click, and made the loading state consistent between the pull request and session commit toolbars.
- Fixed a visible scroll jump when reopening a conversation that was scrolled to the bottom
- Fixed an issue on macOS where memory usage could grow excessively while a chat response was streaming.
- Fixed an issue where choosing "Create PR + agent merge" could silently fail to turn on agent merge for the pull request.
- Fixed an issue where confirming "Edit and rewind" on an edited message could close the dialog without rewinding the conversation.
- Fixed an issue where pressing Enter to confirm an in-progress IME composition (e.g. Japanese input) in the free-form answer box could submit a half-typed answer instead of finishing the composition.
- Fixed an issue where reopening a session could unexpectedly trigger a permission prompt.
- Fixed an issue where resuming a session could show a blank or partial transcript instead of its full history.
- Fixed an issue where settings like sidebar folder colors, custom repo names, pinned/Quick-chat order, and sidebar collapsed state could reset and onboarding could reappear on launch.
- Fixed an issue where the app could fail to open, showing a dock icon but never displaying a window.
- Fixed autopilot sessions sometimes showing permission prompts instead of running without interruption.
- Fixed copying an image from chat to the clipboard, which previously did nothing.
- Fixed crashes when opening malformed links, using transcript selection menus, or opening microphone system settings from voice mode.
- Fixed extension and skill row content being hidden behind the hover background in high-contrast mode.
- Fixed keyboard focus landing in the wrong place when navigating to a Settings section via a deep link; focus now moves to the section heading.
- Fixed missing syntax highlighting for C#, Java, Kotlin, PHP, and other languages in the file view.
- Fixed pasting a screenshot or copied image into a pull request or issue comment, which was previously silently dropped.
- Fixed quick chats moving to the top of the sidebar's Last updated order just from opening them, without any real activity.
- Fixed resuming a session sometimes showing a duplicate permission prompt and taking longer when auto-approve was toggled.
- Fixed saved theme and accessibility settings being reset to defaults on app launch
- Fixed scrolling jank when viewing pull request review comments that contain a lot of code.
- Fixed sessions started by an automation getting stuck with no review panel, panel toggle, or Run / Open in / Create PR buttons until the app was restarted.
- Fixed sessions started from a merged pull request briefly showing a "Closed" status before correcting to "Merged".
- Fixed sessions with remote control incorrectly being blocked as requiring a Copilot subscription, and clarified the error shown when remote control isn't available.
- Fixed the "opened this issue/pull request" timestamp so it can be revealed by click as well as hover, and reads its full date correctly to screen readers
- Fixed the "Uncommitted" scope control in the diff toolbar not responding to clicks when there were no other scopes to switch to, and updated its label to match the file count style used elsewhere in the toolbar.
- Fixed the commits list and commit count showing empty or zero for a branch after its pull request was merged with a merge commit.
- Fixed the conversation view occasionally stopping auto-scroll to the bottom while the agent was still responding.
- Fixed the conversation view sometimes getting stuck partway up the transcript instead of staying pinned to the bottom while an agent's response was streaming.
- Fixed the Create PR options menu expanding too wide.
- Fixed the diff view briefly showing a misleading "Retry" button while a new session's workspace was still being set up.
- Fixed the diff view losing your scroll position when toggling the file tree sidebar while viewing wrapped lines.
- Fixed the diff view's scope control (Files/Commits/Uncommitted) to land on the correct view for sessions with only uncommitted changes, allow selecting an empty commits view, keep the scope menu reachable when there are no commits yet, and cleaned up spacing alignment in the toolbar.
- Fixed the dock/taskbar badge count to accurately reflect unread sessions and blockers without duplicate or stale counts.
- Fixed the expanded artifacts list growing beyond the viewport, which could push its close button off-screen; it now scrolls within a fixed height instead.
- Fixed the keyboard focus ring on dropdown menus in Settings, which incorrectly appeared near-black instead of the standard blue.
- Fixed the labels picker not showing labels past the first 100 on repositories with a large number of labels
- Fixed the model selector spuriously reopening on its own after it re-enabled once a new workspace's session became ready.
- Fixed the onboarding "setting up" screen not announcing its status to VoiceOver screen reader users.
- Fixed the prompt composer so blank lines added with Shift+Enter stay visible instead of collapsing.
- Fixed the side panel drifting out of place and the conversation losing its scroll position or reading spot when the app's zoom level was not 100%.
- Fixed the workflow run status control so keyboard and screen reader users can reveal the exact run time
- Fixed triple-click line selection in the canvas markdown source view so each source line is selected as its own block.
- Fixed wrapped diff lines sometimes getting clipped after the diff refreshed from an edit.
- Fixed your own commits showing initials instead of your avatar in the commit banner when committing with a verified email other than a GitHub noreply address.
- Home and End (and Shift+Home/Shift+End) now move or select to the start/end of the current line in the composer, instead of behaving inconsistently.
- MCP App consent prompts no longer interrupt sessions running in auto-approve-all (YOLO) mode — the app's tool and message capabilities are auto-approved without prompting, matching the extension-permission gate.
- Opening a session in VS Code now always opens in a new window instead of reusing an existing one.
- Option+Enter now inserts a newline in the prompt composer on macOS, matching Shift+Enter.
- Pasted HTML in chat messages now appears as plain text instead of being rendered as markup or disappearing.
- Pressing Enter to confirm an IME candidate (e.g. Chinese Pinyin) while answering an agent question no longer submits the unconverted text.
- Removed a non-functional "Create from" action from the sidebar for projects containing multiple repositories.
- Screen readers now announce the description text next to the Agent merge toggle.
- Screen readers now announce the onboarding steps prompting you to install the Copilot CLI or enable Copilot features when they appear.
- Sessions and forks created in a different project now stay nested under their parent session's project group in the sidebar, showing their own project name on hover.
- The "Last updated" time on the issue artifact tab can now be selected with keyboard or mouse to reveal the exact date, and is properly labeled for screen readers.
- The plan reset time in Settings > Account is now keyboard- and screen-reader-accessible, so activating it reveals the exact reset date.
- The quota warning banner's reset countdown is now keyboard- and screen-reader-accessible, so you can reveal the exact reset date without a mouse.
- Typing an exact issue or PR number after # in the composer now shows that number at the top of the suggestion list instead of below unrelated matches.

## v1.0.26

### Highlights

- New "New session" and "Open session" actions let you hand off an issue or pull request link to a new or existing session without leaving your current one.
- Added a project MCP settings section to view connection status, sign in via OAuth, refresh, and enable or disable MCP servers from a trusted repository.
- The pull request Changes tab now supports commit navigation to step through individual commits and diffs, plus a review progress indicator.
- Cloud automations now support scheduling daily and weekly runs at quarter-hour times, matching local automation scheduling.
- The /allow-all-tools and /yolo slash commands now accept on, off, and show arguments to set or check a session's tool approval mode.

### Added

- Added "New session" and "Open session" actions to the right-click menu on Copilot's "Issue created" pill and on any GitHub issue or pull request link inside a session, so you can hand a reference off to a new or existing session without leaving the current one.
- Added a project MCP settings section so you can view connection status, sign in via OAuth, refresh, and enable or disable MCP servers defined in a trusted repository.
- Added commit navigation to the pull request Changes tab, letting you step through individual commits and view their diffs, plus a review progress indicator showing how many files you've reviewed.
- Cloud automations now support scheduling daily and weekly runs at quarter-hour times (e.g. :15, :30, :45), matching local automation scheduling.
- External links can now open a new chat with a prompt, after you confirm the request.
- The /allow-all-tools and /yolo slash commands now accept on, off, and show arguments to set or check a session's tool approval mode.

### Changed

- Auto-resolved merge conflict replies now show the app attribution as a highlighted note instead of italicized text.
- Improved keyboard and screen reader accessibility in the My Work list view, including clearer row labels and an announced "new updates" notification.
- Improved the merge panel with clearer merge status, review, and check details, plus a new section showing uncommitted local and remote file changes with a quick way to view them.
- Markdown tables now support the same row, column, and alignment controls in every composer, and inserting a new column keeps header styling intact.
- Simplified the "No changes to compare" empty state in the changes panel to a cleaner, less cluttered view.

### Fixed

- Added accessible names to form fields that previously relied only on placeholder text, so screen readers can announce them correctly.
- Changing the model, reasoning effort, or context tier while a session is busy now waits to apply until the session is idle, instead of risking the change being lost or applied inconsistently.
- Command palette dialogs now announce their name and result count to screen readers
- Disabled switches in settings, and settings lists like keyboard shortcuts and skills, are now properly announced and reachable by screen readers.
- Fixed a brief empty flash when reopening the details panel in My Work for a previously viewed pull request or issue.
- Fixed a brief visual jump in the conversation view when opening a chat scrolled to the bottom.
- Fixed a crash on Windows that could occur when previewing certain local web content.
- Fixed a crash that could occur when dropping or pasting a file into the message composer while the selected text changed
- Fixed a crash that could occur when reloading or saving Excel files.
- Fixed a false "Couldn't copy the code automatically" message during device code sign-in.
- Fixed a race where late messages from a previous session could still be processed briefly after switching away from it.
- Fixed an intermittent brief scroll jump in the conversation transcript, most noticeable when switching between sessions.
- Fixed an issue where a newly created subsession could appear in the sidebar but never actually start its task.
- Fixed an issue where subscribed users could be incorrectly shown a "Copilot subscription required" error when starting a remote session.
- Fixed background agents in the composer pill showing an incorrect, ever-growing duration and lingering indefinitely after being abandoned.
- Fixed composer pills (Changes, Workflow, PR, Issue, Plan, Queued, Background, and overflow) appearing transparent instead of solid when hovered.
- Fixed embedded diffs for multiline pull request review comments so they show the correct GitHub line numbers and affected range instead of restarting at line 1.
- Fixed external links (like "Explore plans" and documentation links) not opening on some Linux distributions.
- Fixed messages sent from another session sometimes appearing as plain user messages instead of showing which session they came from.
- Fixed My Work repo selections and saved section filters getting dropped after a GitHub repo is renamed or transferred.
- Fixed pull request and issue views occasionally getting stuck showing stale data when real-time updates silently stopped arriving.
- Fixed sessions occasionally hanging forever during startup, mid-turn, or resume, and improved shutdown and git checkout speed on machines with many sessions or large repositories.
- Fixed sessions sometimes getting permanently stuck when resuming, and added a "Restart session" option to recover if resuming fails.
- Fixed Settings opening behind (and hidden from screen readers behind) the New Automation dialog when opened from within it.
- Fixed sign-in and canvas links not opening a browser on some Linux distributions.
- Fixed the "Last run" and "Next run" time details in the automation details popover so the exact timestamp is properly announced by screen readers and can be dismissed without closing the whole popover.
- Fixed the agent being unable to read from or write to a terminal you had opened yourself, which previously caused it to open a separate hidden terminal instead.
- Fixed the AI credits usage popup so it can be opened and used with the keyboard and works correctly with screen readers.
- Fixed the composer keeping a selection you added to a new side chat in place, along with anything typed while it loaded, instead of scattering the text around it.
- Fixed the copy button not copying text to the clipboard on some X11 Linux desktops
- Fixed the feedback textarea's screen reader label so it matches the visible "Report a bug or suggest a feature" heading.
- Fixed the keyboard copy shortcut not copying selected conversation text when the selection popup was open.
- Fixed the My Work detail panel toggle so it stays aligned with header actions, shows a tooltip when closed, and keeps its icon static when closing.
- Fixed the right panel and its toggle being unavailable for worktree sessions that already had a diff or pull request.
- Fixed the session preview popup lingering on screen after collapsing the sidebar.
- Fixed the Settings dialog appearing behind the workspace side drawer instead of on top of it.
- Fixed the system tray icon being invisible on dark panels on Linux.
- Fixed tools installed via the login shell profile (e.g. custom PATH entries) not being found by extensions on Linux.
- Hid the "Re-run" action for checks that GitHub doesn't allow re-running, preventing an error when clicked.
- In Streamer Mode, the usage gauge now shows a clear hidden-usage icon instead of a barely visible ring, and its hover popover correctly shows "Usage hidden" instead of a misleading plan name.
- Issue label, assignee, type, sub-issue, and close/reopen controls now respect your actual permissions instead of appearing editable when you don't have access.
- Made the reset time in the token usage quota popup accessible to screen readers, so activating it announces the full reset date instead of only revealing it on hover.
- Pasting a GitHub Gist URL into the composer now creates a proper gist reference instead of being incorrectly split into a repository reference.
- Screen readers now announce the currently active sidebar view (Home, My work, Automations, Extensions).
- Settings search no longer shows results for subsettings that are currently hidden, such as notification sound options, keep-awake grace period, or recent model history.
- Switching back to a chat session with an open file editor no longer shows a loading flash while the file reloads.
- The automation dialog now announces "Unsaved changes" to screen readers when you edit a field.

## v1.0.25

### Highlights

- Discounted model promotions are now highlighted on the Home screen and in the model picker.
- Web search tool calls now show the search query inline in the conversation.
- The Files tab filter now autofocuses and supports arrow keys and Enter to navigate and open matches.
- Running automations now show a live indicator in Recent runs, and you can filter runs by Running status.

### Added

- Show discounted model promotions on the Home screen and highlight them in the model picker.

### Changed

- Added a subtle outline around label color dots so overlapping colors are easier to distinguish.
- In the tool confirmation prompt, the custom feedback field now appears after all other options, matching the order used elsewhere.
- Keep the worktree icon visible and shimmer the status label while a worktree-backed session is being created
- The Files tab filter now autofocuses when opened and supports Arrow Up/Down to move between matches and Enter to open the highlighted file.
- Web search tool calls in the conversation now show the search query inline.

### Fixed

- Automations that are still running now appear in Recent runs with a running indicator, and you can filter runs by Running status.
- Enterprise Managed User accounts now see a direct link to open a new github/app issue instead of a broken in-app feedback form.
- Fixed empty state descriptions in workspace panels wrapping awkwardly on wide panels.
- Fixed find-in-conversation (⌘F) reporting "No results" for text that is visibly on screen but stored with markdown escape characters.
- Fixed folder rows in the Files tab shifting horizontally right after the file tree finished loading.
- Fixed issue and pull request detail views sometimes showing raw error page content instead of a clear message with a retry option when a request failed.
- Fixed pressing the up arrow key in the message composer incorrectly recalling prompt history when the cursor was on a list item that wasn't the first line.
- Fixed the keyboard focus ring being clipped on the first row of the Files tree.
- Fixed the permission prompt's "Always allow" rows wrapping their label onto two lines, and made the "won't ask again" detail also appear on hover, not just keyboard focus.
- Fixed the sidebar and right panel animation so text no longer reflows mid-slide when expanding or collapsing them.
- Fixed workflow timeline hover previews rendering behind the prompt composer during an active run.
- Grouped tool call summaries now shimmer while any tool call in the group is still running, instead of looking finished before the group actually completes.
- Review drafts and comments now show the correct account that will submit the review, instead of always showing your default account.
- Sidebar and review panel toggle icons now show active color feedback while pressed, matching other icon buttons.
- Smoothly animate the sidebar and right panel when expanding or collapsing them, without the conversation scroll position jumping.

## v1.0.24

### Highlights

- Added an "Install from URL…" button in the Extensions Canvas tab to install a canvas extension from a gist or GitHub folder URL without an active session.
- You can now enable or disable an automation directly from its context menu in the automations list.
- Added Error duration and Announcement duration settings under Accessibility to control how long notifications stay on screen.
- Issue details now appear instantly using cached data while the latest information loads in the background.
- The right panel's "+" add-tab button now opens a compact menu of tabs instead of the full command palette, with extensions grouped under an Extensions submenu.

### Added

- Added an "Install from URL…" button to the Extensions Canvas tab, so you can install a canvas extension from a gist or GitHub folder URL without needing an active session.
- Added an option to enable or disable an automation directly from its context menu in the automations list.
- Added Error duration and Announcement duration settings under Accessibility to control how long notifications stay on screen before automatically dismissing.

### Changed

- Issue details now appear instantly using cached data while the latest information loads in the background.
- Lightened the font weight of view titlebar titles for a less bold appearance.
- Reduced the size of the stop icon on the workspace run button to better match the icon sizing used elsewhere in the app.
- The folder tree sidebar in the Files tab now opens at its minimum width by default, giving more room to file content.
- The right panel's "+" add-tab button now opens a compact menu of tabs to add instead of the full command palette, with extensions grouped under an Extensions submenu.
- The Run and Open buttons in the workspace titlebar are now icon-only, freeing up space in the header.
- The selected file path in the Files tab now styles the directory prefix and filename the same way as the Changes tab, for a more consistent look.

### Fixed

- Fixed a stray console window appearing on Windows when using WSL-backed environments, which could unexpectedly terminate the session if closed.
- Fixed Account settings not offering a way to sign in to GitHub.com when the only signed-in account is a GitHub Enterprise Cloud account.
- Fixed an error that could appear when canceling a native file open or save dialog on Windows.
- Fixed an issue where deleting a session with a large workspace could fail and leave behind a corrupted, partially deleted directory.
- Fixed dependency information on an issue not updating when a linked blocking issue was closed or reopened
- Fixed Minimal verbosity mode leaving some completed tool calls and messages visible outside the collapsed summary.
- Fixed Shift+Enter in message composers so markdown shortcuts (lists, quotes, headings) keep working on new lines and line breaks are preserved in the sent message.
- Fixed the chat transcript showing through the composer's floating pills by fading it out behind them, and added a matching fade at the top of the transcript when scrolled down.
- Fixed the file count in the Changes tab being misaligned with the diff content it labels.
- Pressing Cmd/Ctrl+Enter to post a comment on an issue or pull request no longer also opens a session.
- The repository filter popup in My Work now widens to fit long org/repo names instead of truncating them.

## v1.0.23

### Highlights

- Added a Files tab to the right panel so you can browse and open files without leaving the diff or terminal.
- Added a low disk space warning in the sidebar with a breakdown of Copilot session storage and quick session management.
- Opening a workspace in VS Code or VS Code Insiders now also focuses the matching Copilot CLI chat session.
- Pull request file changes now load incrementally, showing file metadata and the sidebar sooner on large pull requests.
- Pull request pages now show the title, description, and key details first, loading comments and activity in the background.

### Added

- Added a Files tab to the right panel so you can browse and open files without switching away from the diff or terminal.
- Added a low disk space warning in the sidebar that shows a breakdown of Copilot session storage and a direct way to manage sessions when your disk is running low.
- Opening a workspace in VS Code or VS Code Insiders now also focuses the matching Copilot CLI chat session, not just the folder.

### Changed

- Improved screen reader support in the sessions sidebar, and added an "Interaction hints" preference under Accessibility settings to control whether keyboard shortcut hints are announced.
- Pull request file changes now load incrementally, so file metadata and the sidebar appear sooner while the rest of the diff continues loading on large pull requests.
- Pull request pages now show the title, description, and key details first, then load comments and activity in the background.

### Fixed

- Copy buttons now consistently announce "Copied to clipboard" for screen reader users and show a visible confirmation, with clearer accessible names.
- Fixed a crash in the formatting toolbar that could occur when text selection changed outside the message composer.
- Fixed a crash on the My Work tab when previously saved section view configuration contained malformed data.
- Fixed a crash that could occur when running a slash command or terminal command with malformed or unexpected data.
- Fixed an issue where a pull request review thread resolved outside the app could keep showing as unresolved in the conversation view.
- Fixed an issue where a pull request's conversation could appear stuck loading additional timeline events indefinitely.
- Fixed crashes that could occur when typing to focus the message box, using the voice mode keyboard shortcut, or selecting text to reveal the markdown formatting toolbar.
- Fixed duplicate slash command entries occasionally showing up in the composer's command menu.
- Fixed inconsistent capitalization of the "Go to repository" group heading in the command palette
- Fixed pasting a GitHub pull request or issue URL with extra suffixes (like /changes or a #discussion anchor) not matching the correct item when creating a session
- Fixed pull request review comment threads sometimes showing stale resolved/unresolved status in the conversation, files, and merge blocker views after resolving or unresolving a thread.
- Fixed the Agent Merge options popover sometimes appearing behind an open canvas instead of on top of it.
- Fixed the Extensions view's MCP tab sometimes spinning forever when the server list failed to load, and added a retry button if loading takes too long.
- Fixed the formatting toolbar in the Plan tab being clipped or hidden behind the tasks rail when selecting text.
- Fixed the response toolbar (copy / bookmark / fork) appearing repeatedly during multi-session coordination turns instead of only on the final response.
- Improved screen reader support for icons in the workspace popover, including token usage indicators and the QR code link.
- Pasting a GitHub branch URL into the command palette now starts a session on that branch instead of just adding the repository.
- Pressing Shift+Enter in the composer now inserts a line break instead of starting a new paragraph.
- Switching from Overview to Changes and back on a pull request no longer resets your scroll position on the Overview tab.
- The Background agents pill now only shows agents that are still running, removing finished ones instead of leaving stale entries behind.
- The QR code panel can now be opened with a click and operated via keyboard and screen readers, instead of requiring mouse hover.

### Removed

- Removed the find-in-page (Cmd+F) shortcut from the Home view; it remains available on other views.

## v1.0.22

### Highlights

- Add to panel now shows a "Relevant from session" group so you can quickly open issues and pull requests recently mentioned in the conversation.
- The full-screen pull request Changes view now displays each file in its own card with addition/deletion counts in the sidebar.
- Saved memories now appear in the conversation timeline, showing the fact that was remembered.
- The issue timeline now shows a reference card with status icon, title, and issue number for blocked/blocking relationships.

### Added

- Add to panel now shows a "Relevant from session" group with issues and pull requests recently mentioned in the conversation, so you can open them as panel tabs without hunting for the original link.

### Changed

- In the full-screen pull request Changes view, each file now appears in its own spaced, rounded card, and the files sidebar shows addition/deletion counts for each file.
- Saved memories now appear in the conversation timeline, showing the fact that was remembered.
- Settings search now finds specific controls within a section (not just whole sections) and reliably focuses the matching control when selected. Cmd+F while Settings is open now refocuses the settings search.
- Show a feedback icon (instead of a bug icon) on the Share feedback button in the sidebar.
- The issue timeline now shows a reference card (status icon, title, and issue number) when an issue is marked as blocked by, or blocking, another issue, instead of a bare action line.

### Fixed

- Fixed an issue where creating a session with an initial prompt could sometimes create an empty session with the prompt never delivered.
- Fixed browser preview tabs continuing to play audio and use resources after being closed
- Fixed crashes that could occur from unusual keyboard events and when resizing the right panel.
- Fixed expanding a message panel in a conversation sometimes scrolling the whole window instead of just the conversation.
- Fixed file drag-and-drop onto the composer, sidebar, and comments not working correctly when the app was zoomed in or out
- Fixed the environment picker in the new session composer showing every codespace under every project, even ones for a different repository.
- Fixed the run status tooltip in the automations runs table overlapping nearby content by showing it above the row instead of to the side.
- Fixed the storage location in Settings > General displaying mixed path separators on Windows; it now shows native Windows-style separators.
- Hidden HTML comments in markdown (e.g. in pull request descriptions and comments) are no longer shown as visible text, while comments inside code blocks are still displayed correctly.
- Long session durations in the Insights panel now show as hours and minutes (e.g. "2h 0m") instead of large minute counts.
- Sessions that are just resuming or loading history no longer show up under Working in the sidebar.

## v1.0.21

### Highlights

- Clarified that the "GitHub Enterprise" sign-in option is for GitHub Enterprise Cloud with data residency (*.ghe.com).
- Fixed a workspace's pull request status incorrectly showing as merged after the agent opened a new pull request for it.
- Fixed queuing a pull request for merge when it's waiting on a required review — auto-merge now enables automatically so it queues once requirements pass.

### Changed

- Clarified during sign-in and in account settings that the "GitHub Enterprise" option is for GitHub Enterprise Cloud with data residency (*.ghe.com).

### Fixed

- Fixed a workspace's pull request status incorrectly showing as merged after the agent opened a new pull request for that workspace.
- Fixed queuing a pull request for merge when it is waiting on a required review — the app now enables auto-merge so it queues automatically once requirements pass, instead of failing to queue.

## v1.0.20

### Highlights

- Added a /security-review slash command to start a security review of the current diffs.
- In local sessions, you can now edit a previous message to rewind the conversation and resend it as a new turn.
- Nested sessions in the sidebar now show connected hierarchy lines between parent and child rows for easier scanning.
- Simplified the loading state of the pull request checks panel to show a single animated header instead of duplicate loading indicators.

### Added

- Added a /security-review slash command to start a security review of the current diffs.
- In local sessions, you can now edit a previous message to rewind the conversation from that point and resend it as a new turn.

### Changed

- Nested sessions in the sidebar now show connected hierarchy lines between parent and child rows, making it easier to scan deeper session relationships.
- Simplified the loading state of the pull request checks panel to show a single animated header instead of a duplicate loading message and skeleton.

### Fixed

- Clicking the header of a session plan file in the diff view now opens the Plan tab instead of doing nothing.
- Collapsed project rows in the sidebar keep their project icon for working, paused, or completed sessions, only replacing it when a session needs input, is interrupted, or has failed.
- Collapsed repository groups in the sidebar now keep showing the repository icon when all sessions are completed or ready to merge, instead of looking like a single session.
- Fixed a spurious "Model changed to..." message appearing in the transcript when resuming a session with an unchanged model.
- Fixed agent merge getting stuck and not re-prompting after a required check finished running while another check was still failing.
- Fixed empty draft sessions sometimes remaining after leaving the multi-session grid view
- Fixed pull requests briefly jumping out of "Ready to merge" in the sidebar while a merge was in progress before landing in "Done".
- Fixed repository labels in the sidebar fading too early; hover and keyboard actions now only reserve space when revealed
- Fixed the auto-merge agent sending unnecessary follow-up replies triggered by its own previous comments on a pull request.
- Fixed the line-selection hint in the file header overlapping the toolbar buttons on narrow panels
- Fixed the project removal confirmation dialog remaining visible after deleting a project in Settings.
- Fixed the pull request author sometimes appearing as their own reviewer in the Reviewers panel.
- Improved screen reader support in the Health Check dialog: diagnostic rows now announce their labels and pass/warning/error status, and copy-path buttons have distinct, descriptive names.
- The Create PR action no longer appears for a workspace after a pull request has already been created for it.

## v1.0.19

### Highlights

- Added a rich text editor for the plan in the workspace Plan tab while Copilot waits for approval.
- Deep links that create a new session can now nest it under an existing session, so it appears as a child in the sidebar.
- You can now close an issue as a duplicate and select the canonical issue it duplicates.
- "Create nested session" now opens a dialog to describe the task, letting the parent session spawn the nested session(s) instead of starting from an empty draft.

### Added

- Added a rich text editor for the plan in the workspace Plan tab while Copilot waits for approval.
- Deep links that create a new session can now nest it under an existing session using a parent parameter, so it appears as a child in the sidebar.
- You can now close an issue as a duplicate and select the canonical issue it duplicates.

### Changed

- "Create nested session" now opens a dialog to describe the task, letting the parent session spawn the nested session(s) instead of starting from an empty draft.
- Clarified the subtitles in the Editor's Picks and Browse by Category sections of the extensions view.
- Issue numbers now appear inline next to the title in the sub-issue picker, and stay visible even when a row isn't highlighted.
- Refreshed the styling of nested-session message rows in the chat timeline for a calmer, more consistent look.

### Fixed

- Automation-related actions in the conversation timeline now show clear labels like "Listed automations" and "Saved automation" instead of generic "workflow" wording.
- Clicking a GitHub Actions check in the checks drawer now opens the Actions job page instead of an incorrect pull request checks link.
- Corrected "Healthcheck" to "Health check" in dialog and error messages for better readability and screen reader pronunciation.
- Fixed "New session" on project-scoped canvases in the Extensions Canvas tab so it starts the session directly instead of opening the generic canvas picker.
- Fixed "View logs" in the PR checks menu sometimes doing nothing for failing checks; it now opens the check's logs on GitHub, or is hidden if no link is available. Re-running a workflow run that is older than a month now shows a clear, calmer message instead of a raw GitHub API error.
- Fixed text selection in the file view so the line-range highlight no longer lingers across hovered rows and copy behaves correctly.
- Fixed the browser preview's Reload button sometimes clearing the address bar and failing to reload the page.
- Fixed the keyboard focus outline being clipped on the first and last rows of the workflow runs and skills lists.
- Fixed the pull request Reviewers list sometimes appearing empty when reviewers had already submitted a review or when a team was requested for review.
- Fixed the text caret not appearing when focusing an empty pull request or issue comment box
- Made date-group labels in the Recent runs list navigable as headings for screen readers.
- Terminal canvas commands no longer re-execute when a session is restored after restarting the app.
- The "Create PR" button no longer disappears for up to a minute after committing changes in a cloud-hosted workspace.

## v1.0.18

### Highlights

- Added a "Default agent" setting so new sessions automatically start with your chosen custom agent.
- Added a context-window usage graph to Session Insights, showing usage over time with zoom and pan synced to the tool timeline.
- Collaboration links can now open a session on a specific existing branch instead of always creating a new one.
- Pull requests and issues you're viewing now update in real time instead of waiting for the next periodic refresh.
- Draft pull requests now get conflict resolution, CI fixes, and review replies from the agent instead of being skipped entirely.

### Added

- Added a "Default agent" setting in Settings → Sessions so new sessions automatically start with your chosen custom agent.
- Added a "Mark as unread" / "Mark as read" action to the right-click menu for sessions and quick chats.
- Added a "Show in Finder/Explorer/Files" action to the repository context menu in the sidebar.
- Added a context-window usage graph to the Session Insights tab, showing how much of the context window has been used over time, with zoom and pan synced to the tool timeline.
- Added a Location column to the Manage sessions table showing each worktree's path, and replaced misleading dashes with loading skeletons while file and chat sizes are being calculated.
- Collaboration links can now open a session on a specific existing branch instead of always creating a new one.

### Changed

- Clicking a GitHub issue or pull request link in a Quick Chat now opens the built-in viewer in the chat panel instead of your system browser.
- Consolidated the panel maximize and full screen buttons into a single maximize control in the panel tab bar.
- Improved loading and scrolling performance for large pull request conversations, reducing blank gaps and scroll jumps.
- Polished the sign-in screen layout, shortening button labels and moving the GitHub Enterprise sign-in option to a subtler link.
- Pull requests and issues you're viewing now update in real time as changes happen, instead of waiting for the next periodic refresh.
- The quick open dialog (Cmd+K/Cmd+P) now opens and searches files more responsively.

### Fixed

- Draft pull requests now get conflict resolution, CI fixes, and review replies from the agent instead of being skipped entirely; merging is still withheld until the PR is marked ready for review.
- Fixed an issue where deleting a custom model provider left its model stuck in the model picker, even after restarting the app.
- Fixed an issue where renaming a session could be interrupted or reset if an automatic title update arrived while you were still typing.
- Fixed context menus (e.g. in the sidebar) sometimes closing immediately after right-clicking instead of staying open.
- Fixed crashes in the browser preview and extension canvas, and a rare crash when pruning old log files.
- Fixed inconsistent styling of attachment and reference chips (files, images, PR/issue links) so they now look and behave the same in the composer and in the conversation view.
- Fixed misaligned Path, Project, and Session ID values in the workspace info popover
- Fixed new chats sometimes being silently discarded when navigating away right after sending the first message or after only using the terminal, so the session and its messages are no longer lost.
- Fixed session and setup step file paths on Windows to display with native backslash separators instead of forward slashes.
- Fixed slow scrolling in the diff view when files are collapsed.
- Fixed the conversation scrolling or jumping around while Mermaid diagrams are loading or rendering.
- Fixed the conversation view sometimes jumping or showing blank content when scrolling to the bottom of a long chat
- Fixed the conversation view sometimes landing above the latest messages instead of at the bottom when returning to a session that received new output while you were away.
- Fixed the Create PR button and workspace safety checks not working correctly on WSL projects.
- Fixed the emoji suggestion picker in the comment composer being clipped when typing near the bottom of a constrained view, such as a pull request review comment.
- Long node and edge labels in Mermaid diagrams now wrap correctly instead of overflowing their shapes
- Made the Stop button in the run split button use a consistent subtle red styling across all color themes
- Screen readers now correctly associate labels with values (like Schedule, Next run, and Environment) in the automation details, session usage, and workspace/branch popovers, and the automation popover's dialog title now reads "Automation details" instead of "Workflow details".

## v1.0.17

### Highlights

- Added an optional sparse-checkout setting so new worktrees for very large repositories can include or exclude selected top-level directories.
- Added an Insights tab to the session panel showing a timeline of tool calls, sub-agent activity, and time spent per tool.
- Right-click a file, image, or reference chip in the prompt composer to open it, reveal it in your file manager, copy its path or link, or open it on GitHub.
- You can now leave multiple inline comments on a pull request diff and submit them together as a single review, plus react with emoji and reply within threads.
- Auto-merge, queueing, and ready-for-review actions now show their progress directly on the button you clicked, so the merge drawer no longer shifts during the action.

### Added

- Add an optional sparse-checkout setting in project settings so new worktrees for very large repositories can exclude or include only selected top-level directories.
- Added an Insights tab to the session panel showing a timeline of where a session spent its time, including tool calls, sub-agent activity, and a summary of time spent per tool.
- Right-click a file, image, or reference chip in the prompt composer to open it, reveal it in your file manager, copy its path or link, or open it on GitHub.
- You can now leave multiple inline comments on a pull request diff and submit them together as a single review, with the Review button showing how many comments are staged. You can also react to review comments with emoji and reply within threads.

### Changed

- Auto-merge, queueing, and ready-for-review actions in the merge drawer now show their progress directly on the button you clicked instead of a separate status message, so the drawer no longer shifts while the action is in progress.
- Restyled the "Show full diff"/"Show full file" expander as a full-width hover bar for easier reading.
- Simplified the feedback dialog to focus on reporting bugs or suggesting features, removing the topic and mood selectors.
- The Insights tab in the workspace panel is now closed by default and can be reopened from the "+" add-to-panel menu, instead of always appearing automatically.
- The Run menu now shows a Stop button while a script is running (instead of a disabled label) and lists recently run commands under a Recents group.
- Tightened wording of the prompt composer's placeholder text across modes for clarity and consistency.

### Fixed

- Clicking a GitHub reference like #123 now correctly opens an issue or pull request tab based on what it actually is, instead of sometimes guessing wrong.
- Enterprise Managed User and enterprise-only accounts now see a clear message explaining that a personal GitHub account is required to share feedback, instead of a confusing failed submission.
- Fixed a bug where editing a message you had sent to steer the assistant mid-response could blank out or corrupt the earlier part of that response.
- Fixed a visual jitter of the category icon on home screen suggestion cards when hovering in Safari
- Fixed adding a plugin marketplace failing on Windows with bundled git due to the credential helper sidecar not launching.
- Fixed custom skill directories configured in settings being ignored when running skills, causing them to fail
- Fixed image files (PNG, JPG, GIF, WebP, SVG) generated by the agent showing "This file can't be previewed" instead of rendering inline in the preview pane.
- Fixed installing plugins or adding a marketplace failing to clone private repositories.
- Fixed loading spinners appearing out of sync with each other.
- Fixed popover alignment for the reviewers, labels, and reaction pickers in the pull request view, and cleaned up the minimized comment header.
- Fixed resolved pull request review comments not showing their content and replies when expanded in the diff view.
- Fixed the app icon and tray unread badge showing a count that couldn't be cleared when a background automation finished running.
- Fixed the conversation view occasionally scrolling away from the bottom when sending a message or when content height changed during layout settling.
- Fixed the diff view stalling or scrolling erratically when viewing large pull requests.
- Fixed the keyboard focus ring being clipped on composer pill buttons (Changes, PR, Plan, etc.)
- Fixed the merge drawer disappearing abruptly instead of closing smoothly when actions like fixing unresolved comments or failing checks were triggered.
- Fixed the pull request activity view showing a "0 comments" heading and unusable filter/sort controls when there were no comments.
- Fixed the sidebar's "Last updated" sort so a session group moves to the top when one of its nested sessions is updated, not just the top-level session.
- On macOS, pressing Home or End in a text input no longer inserts a stray box glyph.
- Pushed commits now appear in the pull request conversation feed alongside comments.

## v1.0.16

### Highlights

- Selecting multiple projects when starting a new chat now starts a single orchestration chat across those repositories, with the sidebar grouping the spawned sessions together.
- Right-click a sidebar session to create a nested session or detach it.
- Mentioning a session with & in the composer now shows a removable pill, and pasted session IDs are automatically recognized the same way.
- When archiving or deleting a session with nested sessions, you're now prompted to also archive or delete them so they don't become orphaned.
- Added a copy button to the slash command and additional instructions sections of the system prompt detail dialog.

### Added

- Added a copy button to the slash command and additional instructions sections of the system prompt detail dialog.
- Mentioning a session with & in the composer now shows a removable pill, and pasted session IDs are automatically recognized and shown the same way.
- Right-click a sidebar session to create a nested session or detach the session.
- Selecting multiple projects when starting a new chat now starts a single orchestration chat across those repositories, and the sidebar groups the sessions it spawns together.
- When archiving or deleting a session that has nested sessions, you're now prompted to also archive or delete them, so they no longer become orphaned in the sidebar.

### Changed

- Refined the look of file attachment chips in the composer with rounded pill shapes and clearer, more consistent file type icons.
- The account chip in the sidebar now shows the account a project actually bills against, so opening a session switches it to the right account instead of showing your default.
- The agent merge status in the conversation now updates at minute-level granularity instead of ticking every second.
- Updated the theme search placeholder and label to say "palettes" instead of "themes".
- Updated v3 diff notices for files without textual differences to use a muted, padded treatment.

### Fixed

- Fixed a crash in the message composer that could occur when replacing its content.
- Fixed a crash that could occur in the message composer's formatting toolbar and when using select all with certain keyboard input.
- Fixed a crash that could occur when hovering table cells while editing a markdown table.
- Fixed a slight vertical misalignment between typed text and the placeholder in the message composer.
- Fixed connected Copilot Free accounts showing as "Copilot Pro" in Accounts settings.
- Fixed git operations failing on Linux AppImage builds after the app self-updated and restarted.
- Fixed inconsistent spacing between labels and inputs in project settings
- Fixed MCP server connection status getting stuck on "authenticating" for third-party OAuth servers even when the server was actually connected and its tools were working.
- Fixed screen readers announcing incomplete or missing information for the automation name and breadcrumb navigation in the automation details view.
- Fixed sessions using your own model (BYOK) getting silently switched to Auto when you hit a Copilot rate limit.
- Fixed tab strips that overflow now clip cleanly at the panel edge with a subtle fade, instead of cutting off scrolled tabs mid-label.
- Fixed the "Browse catalog" button in model provider settings not showing a tooltip on hover
- Fixed the Agent Merge status note so it no longer says "active" after Agent Merge has been turned off.
- Fixed the conversation view occasionally drifting away from the bottom as new messages arrived while scrolled to the end.
- Fixed the Hours and Day of week menu buttons in workflow scheduling so screen readers announce the full list of selected values, not just a summary count.
- Fixed the sidebar showing no projects when one project failed to load, so healthy projects now still appear even if another project has an error.
- Fixed third-party MCP servers requiring sign-in (like Slack) getting stuck on a failed status with no way to authenticate; they now show a Sign in button in MCP settings.
- Screen readers now announce the correct label and description for each control in the New automation dialog, and its field labels are clickable.
- Screen readers now announce when the composer mode changes via keyboard shortcut or slash command.

## v1.0.15

### Fixed

- Fixed the default branch reverting to the repository's default branch every time a project was reopened after being manually changed in Settings.

## v1.0.14

### Highlights

- Added an /init slash command to generate or improve a repository's Copilot instructions file.
- You can now type & in the composer to mention and reference another session by name.
- The home screen now shows prompt cards with suggested tasks that fill the composer when clicked.
- Added /model and /models slash commands to open the model picker or select a model by name or ID.
- AI credit usage warnings now appear above the chat composer with a next step when you run low or out.

### Added

- Added /clear and /reset slash commands to reset the current chat session transcript while staying in the same workspace or chat context.
- Added /model and /models slash commands to the prompt composer to open the model picker or select a model by name or ID.
- Added a /rename slash command to rename the current session or chat directly from the composer.
- Added a `/chronicle reindex` slash command to rebuild the Chronicle session index.
- Added a `/init` slash command to generate or improve a repository's Copilot instructions file.
- AI credit usage warnings now appear above the chat composer, with a plan-aware next step when you run low or run out.
- In the diff view, you can now open a file directly from its header, and right-click a file header to copy its file path or relative path, or open the file in a new tab or your browser.
- Session ID is now shown in the workspace and chat title popovers with a one-click copy button, making it easy to reference a session when working across multiple chats.
- The home screen now shows prompt cards below the composer with suggested tasks to try. Clicking a card fills the composer with the suggested prompt using a typewriter animation.
- You can now type & in the composer to mention and reference another session by name.

### Changed

- In repository settings, the trust actions (Accept, Revoke, Keep local, and Create config file) now show a spinner and become non-interactive while the request is in flight, so it's clear the action was registered.
- Refactored the repository configuration section of project settings into a reusable, presentational `RepositoryConfigFileSettings` component, with Storybook coverage now backed by the real component. No change to behavior.
- Shift+Tab in the chat composer now moves focus backward as expected for keyboard and screen-reader users, instead of cycling the session mode. Change modes from the mode menu or with ⌘/Ctrl+Shift+M (remappable in Settings → Keyboard Shortcuts).

### Fixed

- Agent merge check-in prompts no longer clutter the composer's prompt history.
- Closed pull requests that were previously drafts now show the closed icon in the sidebar instead of the draft icon.
- Fixed an error that could prevent bring-your-own-key models from working in project and workspace sessions.
- Fixed keyboard focus returning to the wrong place after closing the "Add from GitHub" repository picker during onboarding, so keyboard and screen-reader users can navigate correctly.
- Fixed lag when switching between chat sessions, especially very large conversations.
- Fixed pull request and issue lists, pull request details, and creating or updating pull requests/issues breaking after a repository was renamed or transferred on GitHub.
- Fixed the coding agent auto-merging a pull request before GitHub's own merge checks (e.g. required status checks) were satisfied.
- Fixed the composer's Changes pill not appearing on WSL workspaces when a session had uncommitted edits.
- Fixed the Impeccable design skill leaving behind stray cache files and git exclude entries in repos where no design issues were found.
- Fixed third-party MCP servers requiring OAuth getting stuck on an endless "authenticating" spinner instead of prompting to sign in.
- In project settings, the repository configuration file row is now hidden until a `.github/github-app.yml` config actually exists, instead of appearing before you've created one.
- Local automations now use your Settings and per-project instructions, matching interactive sessions.
- Widened the scrollbar thumb on Windows and Linux and fixed the dark theme hover color so the thumb is brighter on hover as expected.

## v1.0.13

### Highlights

- Chats can now be archived instead of only deleted, hiding them from the sidebar without losing history and letting you restore them later.
- A full-screen Present mode for canvas, diff, and file panels hides app chrome for a clean, distraction-free view.
- A new /compact slash command lets you manually compact a workspace or chat conversation on demand to reduce token usage.
- Selecting an HTML file in the Files panel now shows a globe button to open it directly in the integrated browser.
- You can now right-click an image in a pull request, issue, or comment to copy it, matching existing chat behavior.

### Added

- Added a "Show Copilot CLI Session" setting in Settings → Sessions that controls whether sessions created by the Copilot CLI appear in the sidebar and, if so, how far back to surface them. The setting defaults to Off, so CLI sessions are hidden until you opt in.
- Added a full-screen Present mode for canvas, diff, and file panels: an Enter full screen button in the panel tab bar hides the app chrome and window header for a clean, full-bleed view, and can be exited with the button, Esc, or the OS fullscreen toggle.
- Chats can now be archived instead of only deleted. Archive a chat from its sidebar context menu to hide it from the sidebar without losing its history, and restore it later from Manage sessions.
- New /compact slash command lets you manually compact a workspace or chat conversation to reduce token usage, with optional focus instructions. Compaction already happens automatically when a conversation grows large; this lets you trigger it on demand.
- Selecting an HTML file in the Files panel now shows a globe button in the header that opens the file in the integrated browser.
- Session spend now shows a separate "Agent merge" line when background agent merge activity contributed to the total, making it easier to see how your credits were used.
- You can now right-click an image in a pull request, issue, or comment to copy it, matching the existing behavior for images in chat.

### Changed

- Clicking an issue or pull request reference — in a conversation message or the prompt composer — now opens it in the in-app viewer instead of the browser when a workspace is active. Cmd/Ctrl-click still opens it in the browser.
- Copying an assistant response now pastes as formatted rich text (headings, bold, lists, tables, code) into apps like Teams, Outlook, and Word, instead of raw markdown.
- Improved rendering performance while assistant and reasoning messages are streaming in: completed parts of the message no longer get re-parsed on every update, making long streaming responses smoother.
- Pull requests in a merge queue now show a "Queued" status across all PR status surfaces, including badges, sidebar icons, tray menu labels, and the MyWork list, instead of appearing as open or merge-ready.
- Reworked the Add filter dropdown to show common filters first, with an "All filters" option to reveal the full grouped list and search across all filters.
- Screen readers now announce the number of matching results when filtering repositories and other item pickers.
- The branch name shown in the pull request view now includes a built-in copy button, merged into a single pill instead of a separate icon next to it.

### Fixed

- Automated agent check-in prompts no longer show up as ticks on the conversation timeline scrubber, and clicking the last tick now scrolls to its actual message instead of overshooting to a trailing automated exchange.
- Cloud automations now let you choose a model and reasoning effort, and remember your choice when you edit the automation later. Previously the model selection was ignored and reasoning effort couldn't be changed.
- Fixed a doubled border at the bottom of the merge summary card when a pull request is ready to merge
- Fixed an issue where messages sent while the agent was working could get stuck showing as pending, and could cause the earlier message to appear to disappear from the conversation.
- Fixed incorrect ARIA roles on segmented controls throughout the app so screen readers now correctly identify single-choice settings (theme mode, filter mode, plugin/skill/shortcut filters, etc.) as radio groups rather than tab controls, and added missing panel labels to the genuine tab controls (markdown editor, MCP settings).
- Fixed keyboard and screen-reader navigation order in the onboarding steps — on wide screens, the Continue/Finish button is now reached after the choices it applies to, matching the visual and expected reading order.
- Fixed screen readers announcing the Mode and Terminal theme options in Settings > Themes as tabs instead of radio buttons, and added missing group labels and descriptions.
- Fixed the sidebar session status spinner sometimes staying stuck on "working" after a session went idle.
- Hid the redundant scrollbar in the conversation view when the timeline is visible.
- In repository settings, the "Trusted" status label now appears to the left of the "Revoke" button, following the expected state-then-action order.
- Opening a new terminal from the add-tab menu or command palette now focuses the terminal immediately instead of leaving focus on the button you clicked.
- Screen readers now announce each control's name and description when navigating the Sessions settings panel.
- Screen readers now announce the empty-selection hint in the onboarding Repositories step when no repositories are selected.
- Screen readers now announce the field name and description when focusing the Mode and Font dropdowns in Settings > Themes.
- Screen readers now hear the sign-in code copy confirmation before the browser opens during device-code sign-in, so users are no longer dropped into the browser with no context of what happened.
- The attention badge dot on the Windows and Linux system tray icon is now amber instead of black, making it visible on dark taskbars.
- Toggling merge settings (like "Merge pull request") for a workspace with agent merge enabled now takes effect immediately instead of waiting up to 10 minutes for the next automatic check.

## v1.0.12

### Highlights

- Added an agent picker to the chat composer toolbar so you can select a custom agent before or during a session, including sessions opened from issues and pull requests.
- HTML files can now be opened in the integrated browser directly from the editor header, file tree, and inline chat references.
- Draft pull requests now open the full PR panel, giving access to agent-merge options and a "Ready for review" action.
- When creating GitHub issues, the agent now follows the repository's issue templates, preserving headings, sections, and comments.
- Fixed a bug where renaming a repository's default branch on the remote caused the diff view to show a large phantom diff of hundreds of files.

### Added

- Added an agent picker to the chat composer toolbar, letting you select a custom agent before or during a session. The selected agent is also applied to sessions spawned from issues, pull requests, and other entry points.
- HTML files can now be opened in the integrated browser directly from the file editor header, the file tree context menu, and inline file references in chat messages. File browser tabs also now show the file name instead of a blank label when opening local files. Build-step apps (for example Vite or React projects) that reference ES modules or server-root assets can't render from a local file, so the browser panel now shows a short "run a dev server" explanation instead of a blank page. Global agent discovery now degrades gracefully on CLIs that do not implement `agents.discover`.
- Right-clicking a chat image now shows a "Copy image" option that copies the image to your clipboard, available on both inline thumbnails and in the image viewer.

### Changed

- Draft pull requests now open the full PR panel, giving access to agent-merge options and a "Ready for review" action from the same place as other PR states.
- Quote in reply now appends quoted text to the end of your existing draft, preserves inline code and formatting, supports a keyboard shortcut (Cmd+Shift+'), and places the cursor on the line after the quote.
- The theme picker in Settings > Appearance is now fully keyboard and screen-reader accessible: arrow keys navigate between theme cards, Enter or Space applies a theme, Escape resets to the default GitHub theme, and selecting a theme announces its name to assistive technology.
- When creating GitHub issues, the agent now checks for and follows the repository's issue templates, preserving headings, sections, and HTML comments.

### Fixed

- Fixed a bug where renaming a repository's default branch (e.g. master → main) on the remote would cause the diff view to show a large phantom diff of hundreds of files even though the working tree was clean.
- Fixed keyboard focus loss on Windows after Alt+Tab — the chat composer now correctly regains focus when switching back to the app.
- Fixed panel scrollbars being unclickable on Windows because resize handles were overlapping them.
- In Project Settings, the "Open on GitHub" link for the config file is now hidden when the file has not yet been committed to the default branch. A "Reveal in file manager" button is shown instead so the file can still be found locally.
- Navigating to a Settings section via the in-dialog search or contextual buttons now moves keyboard focus to that section's heading, so keyboard and screen-reader users land directly on the destination content instead of the dialog container.
- On Windows, the tray now uses the main app icon so it keeps enough contrast in both light and dark taskbar modes.
- Opening a Markdown file in the editor canvas no longer silently rewrites its contents (e.g. escaping underscores or changing fenced-code indentation) when an external no-op file refresh occurs.

## v1.0.11

### Highlights

- Local automations now support custom CRON expressions, letting you schedule workflows at any cadence using a segmented expression editor with inline validation and a human-readable preview.
- Screen readers now announce agent activity in Sessions and Quick Chats — including replies, tool calls, and CLI commands — with new per-category announcement toggles in Settings > Accessibility.
- The Manage Sessions filter bar now supports "is not" exclusion on all four filters, and the State filter offers distinct values (Open, Draft, Merged, Closed, No pull request) instead of a two-bucket grouping.
- Fixed workflows failing to run when configured with a local or custom provider model (e.g. Ollama or Foundry) — scheduled and manual runs now correctly route to the selected model.
- Added a folder icon button next to the session path in the workspace dropdown to reveal the session folder in your native file manager.

### Added

- Added a folder icon button next to the session path in the workspace dropdown to reveal the session folder in the native file manager (Finder, Explorer, or Files).
- Local automations now support custom CRON expressions, letting you schedule a workflow at any cadence (e.g. "every 15 minutes on weekdays") using a segmented expression editor with inline validation and a human-readable preview.
- Screen readers now announce agent activity in Sessions and Quick Chats — including replies, tool calls, CLI commands, and a loading heartbeat — so non-sighted users get real-time feedback without leaving the prompt field. New per-category announcement toggles are available in Settings > Accessibility.

### Changed

- Plugin marketplace groups in Settings > Plugins are now collapsed by default, reducing visual clutter when opening the page.
- The "Open in" app list in session context menus is now collapsed into a single "Open in…" submenu, keeping the menus more compact when multiple apps are configured.
- The issue timeline now shows a reference card (status icon, title, and issue number) when a sub-issue or parent issue is added or removed, instead of a bare action line.
- The Manage Sessions filter bar now supports "is not" exclusion on all four filters (Status, State, Repository, Environment), and the State filter now offers distinct values — Open, Draft, Merged, Closed, and No pull request — instead of the previous two-bucket Open/Closed grouping.
- The prompt composer's borders, focus rings, and send button now consistently reflect the active mode color — neutral for interactive, blue for plan, green for autopilot, and orange for shell.

### Fixed

- Editing an automation's project now saves correctly even after the automation has run at least once.
- Fixed an issue where the fork button disappeared after a model change, skills reload, or agent switch notice appeared in the conversation.
- Fixed an issue where the scrollbar in the conversation timeline area was nearly impossible to grab when timeline markers were visible.
- Fixed an issue where typing an org name in the sidebar clone search could skip repos that belong to that org.
- Fixed missing Changes pill, command palette session actions, and side-panel toggle for existing sessions when the right panel started closed.
- Fixed the horizontal scrollbar in Manage sessions: it now scrolls to reveal all columns when they overflow, and disappears when all columns fit.
- Fixed workflows failing to run when configured with a local or custom provider model (e.g. Ollama, Foundry, or custom OpenAI-compatible). Scheduled and manual workflow runs now correctly route to the selected provider model instead of returning "model not available".
- Forking a session that had been idle for ~10 minutes no longer fails with a "not found" error.
- Page Up and Page Down now scroll the conversation transcript when focus is on the conversation area.
- Scrolling the slash-command and mention menus no longer dismisses the menu on Windows — dragging the scrollbar now scrolls as expected.
- The checks panel now shows a "Checks are starting" pending state instead of the neutral "No checks have run yet" message when GitHub has queued checks that haven't reported individual results yet, preventing the empty state from being misleadingly reassuring.

## v1.0.10

### Highlights

- Orchestrator sessions can now approve or redirect a child session's plan while it's paused in plan mode, instead of waiting for a human.
- "Share extension as gist" now appears in the command palette whenever a shareable extension is installed, and automatically opens the new gist in your browser.
- On macOS, the native menu bar now reflects your current keyboard shortcut bindings, and the View menu item has been renamed from "Open Search" to "Command Palette".
- On Windows, tools installed to the user-level PATH (such as winget or nuget) are now correctly found when running agent sessions or the integrated terminal.
- When a project is linked to the wrong GitHub account, the app now detects the correct account and prompts to re-authorize instead of silently failing.

### Added

- Orchestrator sessions can now approve or redirect a child session's plan while it's paused in plan mode, instead of the child waiting for a human. Plan-ready children notify their creator, the plan is surfaced via get_session, and the new respond_to_session_plan tool resolves it.

### Changed

- "Share extension as gist…" now appears in the command palette whenever a workspace session has a shareable extension installed, not only when an extension canvas is open. Sharing an extension now also opens the new gist in your browser so the result is obvious.
- Nested folders in workspace file trees now use a smaller indent step so deeply nested folder hierarchies are more compact and easier to read.
- Renamed "Quick Chat" / "Quick Chats" to "Chat" / "Chats" throughout the app (sidebar, tray menu, workflows, project picker, and menus).

### Fixed

- Automation run detail header no longer overlaps at narrow window widths — run status hides and action buttons compact to icon-only before the toolbar can crowd.
- Conversation scroll position is now correctly restored when switching between session tabs.
- Conversation scroll position is now preserved when switching back to a previously visited session.
- Fixed a crash that prevented the app from launching on macOS when a repository's configuration file contained a quoted YAML value with 16 or more consecutive spaces.
- Fixed a doubled border line appearing between adjacent file headers in the diff view when files are collapsed or when a sticky header slides into view.
- Fixed a wide empty gap in the GitHub authentication banner on wide windows — the message and action buttons now sit flush together instead of being separated by dead space.
- Fixed an issue on Windows where browser-based features could fail when the app was launched using Windows application compatibility settings.
- Fixed sidebar toggle button being unclickable when the sidebar is collapsed on the home view
- Fixed the spinner on the Merge when ready button freezing instead of animating in WebKit.
- On macOS, the native menu bar now reflects your current keyboard shortcut bindings — remapped shortcuts appear correctly in the menu. The View menu item has also been renamed from "Open Search" to "Command Palette", and the keyboard shortcuts settings search now shows only your active bindings.
- On Windows, tools installed to the user-level PATH (such as winget, nuget, or any per-user tool install) are now correctly found when running agent sessions or the integrated terminal.
- Onboarding now correctly shows badges for all selected GitHub repositories, including those found via search.
- Slash command and mention suggestion popovers in the chat input now span the full width of the composer.
- The Add files and Add folder dialogs now open in the active workspace directory instead of an arbitrary OS default location.
- The Plan pill no longer shows a shimmer animation or count when a background agent is running but no plan exists.
- The Quick chats sidebar section now shows a "No quick chats yet" message when empty, instead of a blank area.
- The search query no longer resets when selecting repositories in multi-select mode.
- Timeline navigation now smoothly animates when jumping to conversation history items that are offscreen, and clicking the expanded timeline lane correctly selects the hovered item.
- When a project is linked to the wrong GitHub account, the app now detects the correct account and prompts to re-authorize it, instead of silently failing with errors on repository actions, pull request creation, and pull request polling.

## v1.0.9

### Highlights

- Quick chats now support tool-approval commands (/yolo, /allow-all-tools, /reset-allowed-tools) and session forking, bringing them to feature parity with code sessions.
- The Settings → Usage & Plan page now shows your active Copilot plan name directly beneath the Plan heading, so you no longer need to visit GitHub.com to see which plan you are on.
- Sessions awaiting your input now display a question-mark icon in the sidebar instead of a small dot, making the needs-input state easier to recognize at a glance.
- Fixed orphaned git fsmonitor daemon processes accumulating after each app quit — daemons are now stopped on worktree removal and when the app exits.
- Fixed the Windows tray icon disappearing against the taskbar when using a dark system theme — the icon now uses a theme-appropriate asset and updates automatically.

### Added

- Quick chats now support tool-approval commands (/yolo, /allow-all-tools, /reset-allowed-tools) and session forking, bringing them to feature parity with code sessions.
- Searching or filtering in Settings (Themes, MCP servers, Skills, Experimental, and Plugins) now announces the number of matching results to screen readers.
- The Settings → Usage & Plan page now shows your active Copilot plan name (e.g. Copilot Max, Copilot Pro+, Copilot Business) directly beneath the Plan heading, so you no longer need to visit GitHub.com to see which plan you are on.

### Changed

- Folder rows in the Files and Changes trees now show only a chevron (no redundant folder icon), and changed-file status icons align with the folder gutter — matching VS Code's file-tree style.
- Improved the empty states in the automations view when search or filters return no results: the runs list now shows a title, description, and a "Clear filters" button consistent with the gallery section.
- Removed the inline Split down and Split right buttons from the tab bar. Splitting is still available via the tab right-click context menu, drag-and-drop to a pane edge, and keyboard shortcuts.
- Sessions awaiting your input now display a question-mark icon in the sidebar instead of a small dot, making the needs-input state easier to recognize at a glance.
- The model-change notice in the conversation now displays the long-context window as a dot-separated suffix (e.g. "Claude Opus 4.8 · 1M") and renders the reasoning effort label with proper spacing, matching the model picker's style.

### Fixed

- Clicking an attachment label in the overflow menu no longer accidentally removes the attachment — removal now requires clicking the explicit X button.
- Clicking an attachment row in the composer overflow menu now opens or previews the attachment, matching the behavior of clicking the visible attachment pill.
- Column resizing in table views (such as manage sessions) now works reliably when dragging.
- Fixed orphaned git fsmonitor daemon processes accumulating after each app quit. Daemons are now stopped on worktree removal and when the app exits.
- Fixed the repository visibility selector (Public/Private) in the Create new repository and Publish to GitHub dialogs to use correct radio-group semantics, so screen readers now properly announce the selected option and its description.
- Fixed the Windows tray icon disappearing against the taskbar when using a dark system theme. The tray icon now uses a theme-appropriate asset and updates automatically when the system theme changes.
- Keyboard focus now moves correctly when adding or removing environment variable and header rows in the MCP server settings editor.
- Screen readers now announce the keyboard shortcut when focusing the Search button in the sidebar (e.g. "Search, Command + K" on macOS, "Search, Ctrl + K" on Windows/Linux).
- The "Feeling lucky" button in the theme picker now announces the number of new themes and the name of the theme it applied to screen readers, replacing an inaccurate theme count.

## v1.0.8

### Highlights

- Sessions now automatically remember your last model, reasoning effort, and long-context state — no more configuring a default model in settings.
- Screen-reader users can navigate the chat transcript message-by-message using heading navigation, with each message announced as 'You said:' or 'Copilot said:'.
- The issue pill in the composer now shows a color-coded status icon (open, completed, not planned), matching pull request pill behavior.
- The Changes panel file list now always displays as a tree view, with a file count and diff stat shown in the toolbar.
- Closing a Terminal tab now prompts for confirmation before ending the session, with a 'Don't ask again' option for future closes.

### Changed

- Canvas tool calls in the conversation now show the canvas icon instead of a generic tools icon, making them easier to recognize at a glance.
- Closing a Terminal tab in the right panel now shows a confirmation dialog before ending the session. A "Don't ask again" checkbox lets you skip the prompt for future closes.
- Merged pull requests now display the merge icon instead of the pull request icon, making merged state easier to recognize at a glance.
- Screen-reader users can now navigate the chat transcript message-by-message using heading navigation — each message is announced as "You said:" or "Copilot said:" followed by a preview of the text.
- The Changes panel file list now always displays as a tree view (the flat/tree toggle has been removed), the toolbar shows a file count and diff stat, file header names use lighter typography, and a doubled border under the toolbar is fixed.
- The issue pill in the composer now shows a color-coded status icon (open, completed, not planned) matching the existing pull request pill behavior.

### Fixed

- Fixed microphone test playback in Settings → Voice playing only in the left ear on Linux when using multi-channel audio interfaces.
- Fixed the selected file scope label in the Files panel toolbar (e.g. "Committed") showing in muted text instead of the default color, making the active selection easier to read.
- In the Last updated sidebar view, session groups with recent child activity now correctly float to the top and land in the right date bucket (e.g. "Recent sessions") instead of staying pinned to the parent session's older timestamp.
- Opening the Changes tab with the mouse no longer leaves a stuck focus ring on the file list.
- The 'Created session' tool call row in conversations now shows the correct icon instead of a generic wrench.
- The main composer is now hidden while an "Ask Question" prompt is open, preventing accidental messages from being sent instead of answering the prompt.

### Removed

- Removed the "Default model" section from Sessions settings. New sessions now automatically start with the model, reasoning effort, and long-context state from your last selection in the session model picker.

## v1.0.7

### Highlights

- Added a "Quick chat" option to the home screen project picker, letting you start a chat session directly without selecting a repository.
- Automation runs now show token, context, and AI-credit usage in the run details popover, matching what chat sessions already display.
- The model picker now widens to fit long custom model names, and custom model providers show their own brand icons in the picker.
- macOS traffic light buttons are now native controls, restoring accessibility support and the green button long-press window management menu.
- Fixed agent-merge incorrectly declining to merge pull requests that the user has permission to merge.

### Added

- Added a "Quick chat" option to the home screen project picker, letting you start a chat session directly without selecting a repository.
- Automation runs now show token, context, and AI-credit usage in the run details popover, matching what chat sessions already display. Reopening a past run shows the spend from that run.

### Changed

- macOS traffic light buttons are now native controls, restoring accessibility support and the green button long-press window management menu.
- The model picker now widens to fit long custom model names, and custom model providers show their own brand icons (Ollama, Azure, Microsoft Foundry, Foundry Local) in the picker and the "Model changed" message. The "Custom" badge on custom models now flows inline with the model name.
- Updated the top-level fuzzy-matchable slash commands for the Impeccable design skill. The promoted shortcuts are now `/impeccable audit`, `/impeccable critique`, `/impeccable live`, `/impeccable polish`, and `/impeccable distill`.

### Fixed

- Closed issues now show the correct status indicator everywhere, including the inbox: purple for completed, and grey with a circle-slash icon for issues closed as not planned or duplicate (instead of red or a generic closed badge).
- Fixed a crash in the tray menu that could occur on startup when store data arrived while the menu was being built.
- Fixed agent-merge incorrectly declining to merge pull requests that the user has permission to merge.
- Fixed clipped border corners on settings textareas (e.g. the Instructions field) caused by the horizontal scrollbar gutter.
- Sidebar tooltips now dismiss immediately when the sidebar is collapsed, instead of remaining visible and floating disconnected from their triggers.

## v1.0.6

### Highlights

- Type @ in any comment or description composer to get autocomplete suggestions for mentionable users and org teams in the current repository.
- Manage sessions now supports pill-style filters, a bulk-select toolbar, and bulk archive or delete with a confirmation step.
- The Automations screen now has a unified search that filters both automation cards and runs simultaneously, with matched text highlighted.
- Opening a background agent's activity tab now scrolls to the latest output and shows a live progress indicator while the agent is working.
- Manually renamed sessions and workspaces are no longer overwritten by the agent's automatic rename.

### Added

- Images in the canvas editor markdown preview now render for all users.
- Type @ in any comment or description composer to get autocomplete suggestions for mentionable users and org teams in the current repository.

### Changed

- Composer status pills that don't fit on one row now collapse into a circular "…" button; clicking it opens a menu listing the overflowed items instead of wrapping onto a second line.
- Conversation image attachments now preserve their natural aspect ratio instead of being cropped to a square, and multiple images are displayed in a balanced grid layout.
- Conversation transcript polish: long ask-user questions can now be expanded and collapsed with a chevron disclosure (keyboard accessible), while short questions that already fit stay as a plain row; the timeline picker only selects when you click an actual tick (not surrounding whitespace) and only reveals near the bars; the native scrollbar is no longer hidden when the timeline picker is showing; Cmd+K in the terminal now clears the buffer instead of opening the command palette; and the New Window shortcut is hidden unless multi-window support is enabled.
- Manage sessions now uses pill-style filters to narrow the list, a bottom toolbar to select and bulk-archive or bulk-delete sessions, and a confirmation step for all bulk actions.
- Opening a background agent's activity tab now scrolls to the latest output and shows a live progress indicator while the agent is working.
- Renamed the sidebar "Group by" time option from "Updated" to "Last updated" for clarity.
- Routine agent actions (internal memory bookkeeping, read-only session/workspace lookups, and session/workspace renames) are no longer shown as individual rows in the conversation timeline, reducing clutter. Completed thinking and activity blocks now start collapsed by default.
- The "Manage sessions" view now shows two separate disk usage columns — "Files (Disk)" for the session's working files and "Chat (Disk)" for the chat history — instead of a single combined column. Both columns are sortable.
- The Automations screen now has a unified search input that filters both automation cards and runs simultaneously, with matched text highlighted. A filter icon inside the search bar provides access to Project, Status, and 'Runs of' filters. No-match states now show a proper empty state with a 'Clear filters' button.

### Fixed

- Action buttons in the home page "Up next" list are now visible when focused via keyboard, not only on mouse hover.
- Ctrl+Z (undo) and Ctrl+Shift+Z / Ctrl+Y (redo) now work in the chat composer on Linux, where WebKitGTK doesn't bind those keystrokes to native editing by default.
- Fixed a Windows resource leak where tray menu rebuilds could accumulate USER objects over time, potentially causing the app to malfunction after many session changes.
- Fixed an issue where the "This project's GitHub account was removed" banner could stay stuck even though the correct account was still connected.
- Fixed empty system sounds picker on Linux in notification settings
- Fixed image preview bounding box being wider than the image for wide (e.g. panoramic) images in conversations.
- Fixed the chat composer floating in the middle of the screen instead of staying pinned to the bottom when there are only a few messages.
- Fixed the in-app pull request view failing to load on GHES and GHE.com (data residency) hosts, where it previously showed a GraphQL schema error.
- Manually renamed sessions and workspaces are no longer overwritten by the agent's automatic rename.
- Running a script now focuses its terminal tab, so the command starts and streams output immediately instead of waiting until you click into the tab.
- Screen readers now correctly announce punctuation and arrow-key shortcuts in the command palette (e.g. "Command + Comma" for the Go to Settings shortcut), instead of silently dropping them.
- Slash command menu now filters more accurately and no longer surfaces unrelated commands when nothing matches the typed query. Keyboard shortcut glyphs in menus are now sized to match the surrounding text.
- The sidebar resize handle now shows a visible hover stripe when you drag to resize, making it easier to discover; Swift files now display syntax highlighting in the file viewer.
- The terminal now shows a clear, actionable error when your $SHELL points to a path that no longer exists, instead of a raw system error.
- When viewing a referenced pull request in the session panel, the Overview and Changes tabs are now shown so you can browse the PR diff.

## v1.0.5

### Added

- Model Providers configuration — connect your own API keys from OpenAI, Anthropic, Azure, and others — is now available to all users in Settings.

### Fixed

- Fixed a sidebar status flicker where merging a pull request briefly bounced between "Ready to merge" and "Done" before settling.

## v1.0.4

### Highlights

- Fixed a bug where backslashes (e.g. in Windows paths, LaTeX, or regex) were doubled on every save in the markdown editor, progressively corrupting files.
- Fixed multi-second freezes when opening the right-click context menu, command palette, and merge drawer while content was loading — open times now stay consistently fast.
- After an Autopilot task finishes, the session mode now automatically reverts to Interactive so your next prompt isn't silently run in Autopilot.
- The /impeccable design skill's subcommands are now discoverable and selectable directly in the slash-command palette.
- Fixed a frame-rate drop to ~5fps when typing in the composer while the agent streams a response.

### Added

- Added a `ghapp://automations/new` deep link that opens the new automation dialog with name, prompt, and trigger schedule pre-filled — the workflow is not created until the user clicks Create.
- Added an "Automatically check for updates" toggle in General settings. When turned off, the app no longer runs background update checks on launch or hourly; the manual "Check for updates" action still works.
- After the agent finishes an Autopilot task, the session mode now automatically reverts to Interactive so your next prompt is not silently run in Autopilot.
- The /impeccable design skill's subcommands (shape, craft, critique, polish, and more) are now discoverable and selectable directly in the slash-command palette.
- When the Impeccable design skill is enabled, the design hook now fires automatically after each file edit, giving the agent immediate design feedback to incorporate into its next step.

### Changed

- Internal: Desktop's Copilot CLI sessions can enable memory through typed copilot-sdk session configuration when the Session memory experiment is enabled.
- Renamed the "Recent sessions" menu item and view title to "Manage sessions" to better reflect that it supports search, bulk archive, and delete — not just a list of recent activity.
- Running a script now opens the run output as a regular tab instead of forcing a bottom split, so your current view stays undisturbed when the panel is already open.
- Settings tabs now preserve their state (search queries, expanded rows, and scroll position) when switching between sections, and switching back to a previously visited tab is instant.
- The Auto model row in the model picker now shows an info popover explaining that Auto selects the best model for your request and that usage through Auto is billed at a 10% discount.
- When the agent views multiple images in a single batch, they now collapse into a single "View N images" tool call that expands into a row of clickable thumbnails when clicked.

### Fixed

- Fixed a bug in the markdown editor canvas where backslashes (e.g. in Windows paths, LaTeX, or regex) were doubled on every save, progressively corrupting the file.
- Fixed a frame-rate drop (down to ~5fps) when typing in the composer while the agent is streaming a response, caused by an ungated per-row ResizeObserver in the conversation list.
- Fixed a remaining cause of multi-second freezes when opening the right-click context menu, command palette, and merge drawer while a diff, checks, or conversation was loading — open times now stay consistently fast.
- Fixed background agent duration showing an inflated time (e.g. "67h 8m") in the composer pill after resuming a session.
- Fixed image drag-and-drop onto the prompt composer being silently ignored on macOS Retina displays.
- Fixed the bulk selection toolbar in My Work wrapping the item count onto two lines when many items are selected.
- In multi-account setups, the avatar shown on ask_user prompt answers now correctly reflects the account linked to the session's repository instead of always showing the default account.
- Issue type indicators in the issue detail toolbar now show as hollow rings instead of filled circles, matching the style used elsewhere in the app and on GitHub.com.
- Keyboard users can now navigate the PR comment reaction picker using arrow keys, with Home/End to jump to the first or last emoji.
- Links in rendered markdown content now show a pointer cursor on hover, making them feel correctly interactive.
- Question and answer text in ask_user conversation rows is now selectable and copyable.
- The My Work detail panel now shows a proper empty state with a close button when no item is selected, so the panel is no longer a dead end.
- When an agent creates a sub-session via the `create_session` tool and specifies a custom agent in the kickoff parameters, the child session now correctly loads that agent instead of inheriting the parent session's agent.
- When multiple local clones of the same repository are open, the project picker now shows distinct labels (e.g. "work/webapp" and "personal/webapp") instead of identical names.

## v1.0.3

### Highlights

- Fixed a critical bug where an in-app update could silently wipe all workspaces and session history — the app now automatically recovers from a backup if the database is found empty or corrupt at startup.
- Daily scheduled workflows now support selecting multiple hours, so the same automation can run at several times per day without writing a custom cron expression.
- Settings now has a dedicated Sessions tab grouping session-related options — default model, custom instructions, auto-approve, agent merge attribution, remote access, and session lifecycle.
- The session info popover now shows a complete context window breakdown — system prompt, tools, MCP tools, messages, free space, and buffer — at any time, not just during an active turn.
- Fixed a progressive slowdown when opening the right-click context menu, command palette, and merge drawer after extended use — open times now stay consistently fast.

### Added

- Daily scheduled workflows now support selecting multiple hours, so the same automation can run at several times per day without writing a custom cron expression.
- Deep links now support opening a specific cloud automation or cloud automation run directly in the app (e.g. from a notification or the GitHub automations page).
- You can now customize project groups in the sidebar with a display name and color — right-click a project group and choose Customize to personalize it.

### Changed

- Bash command rows now show a live elapsed timer while a command is running, making it easy to tell how long a command has been going.
- Failed workflow run errors now show an inline copy button on hover, making it easy to copy exact error text without interfering with clicking the row.
- Merged pull requests now display the same pull request icon as open pull requests, distinguished by color, for a more consistent appearance everywhere they're shown.
- Pull request descriptions that fail to load now show a clear error with a Try again button instead of an empty description.
- Settings now has a dedicated "Sessions" tab grouping session-related options (default model, custom instructions, auto-approve, agent merge attribution, remote access, and session lifecycle) separately from general app settings.
- The send button in the prompt composer now changes color to match the active session mode — blue for Plan mode and green for Autopilot mode.
- The session info popover now shows a complete context window breakdown — system prompt, tools, MCP tools, messages, free space, and buffer — at any time, not just during an active turn.
- The Submit review and Cancel buttons in the PR review panel are now right-aligned, with Cancel to the left of Submit review, matching standard dialog conventions.

### Fixed

- Agent autocomplete now reflects newly installed or removed plugin-provided agents without requiring a restart.
- Changing reasoning effort without switching models now shows the correct notice (e.g. "Reasoning effort changed from Medium to High.") instead of incorrectly saying the model changed.
- Fixed a bug where an in-app update could silently wipe all workspaces and session history on the next launch. The app now automatically recovers from a backup if the database is found empty or corrupt at startup.
- Fixed an issue where the PR button always used "main" as the target branch even when a different base branch was selected, especially when clicking the button quickly before changes had loaded.
- Fixed conversation messages overlapping a long first prompt when scrolling through the chat history.
- Fixed file drag-and-drop missing the drop target on high-DPI displays.
- Fixed near-black hue colors in the Monochrome theme in light mode — colored elements now render as distinct, visible hues instead of collapsing to near-black.
- Fixed progressive slowdown when opening the right-click context menu, command palette, and merge drawer after extended app use — open times could grow from milliseconds to several seconds and now stay consistently fast.
- Fixed the breadcrumb in the pull request detail view being hidden behind macOS window controls when the sidebar is collapsed.
- In the sidebar's group-by-status view, a session tree now surfaces in its most urgent group, so a ready-to-merge or needs-input child session bubbles the whole tree up instead of being hidden under the root session's group.
- Issues that were transferred between repositories no longer get stuck on "Loading..." when opened, whether from the inbox or inside a session.
- Pull requests that have automatic merge enabled but with the 'Merge pull request' action turned off now correctly appear as ready to merge in the sidebar.
- The auto-merge button in the pull request merge drawer no longer flashes back to its previous state while the request is in flight — enabling or disabling auto-merge now immediately reflects the new state.
- Voice dictation no longer prevents the Linux app from launching on PipeWire or bare ALSA systems without PulseAudio client libraries installed.

## v1.0.2

### Highlights

- Session forking is now available to all users: fork a session from a completed agent response to explore an alternative approach, then merge the forked work back to the parent session.
- Pull request creation now automatically creates or reuses forks for public repositories when you don't have push access to the upstream.
- Start a Copilot session in any repository directly from an issue's context menu in My Work, not just the repository the issue was filed in.
- Weekly automations can now be scheduled to run on multiple days of the week.
- Remote sessions are easier to find: the sidebar's new-project menu includes a 'Resume remote session…' option, and the command palette groups remote sessions by repository.

### Added

- Added a "New session in repository..." option to the issue context menu in My work, letting you start a session in a different repository than the one the issue was filed in. The bulk Actions picker can also start individual sessions in a chosen repository.
- Pull request creation can now automatically create or reuse forks for public repositories when the current user cannot push to the upstream repository.
- Session forking is now available to all users: fork a session from a completed agent response to explore an alternative approach, then merge the forked work back to the parent session.
- Weekly automations can now be scheduled to run on multiple days of the week. Select multiple weekday checkboxes when creating or editing a weekly automation; the trigger displays a compact summary (e.g. "3 days selected") and the selected days are restored when you reopen the automation.

### Changed

- Clicking a GitHub issue link in chat or a canvas opens the issue in the app's side panel instead of the system browser. Right-click the link to open it in your default browser or copy it; in a canvas, Cmd/Ctrl-click also opens it in your browser.
- In the sidebar, sessions with an open pull request now appear above sessions that are still actively running.
- Remote sessions are now easier to find: the sidebar's new-project menu includes a 'Resume remote session…' option, and the command palette groups remote sessions by repository with pull-request or branch icons.
- Search and grep tool results are now grouped by file, showing each file path once as a header with a line-number gutter, making results easier to scan.
- Sessions whose PR is ready to merge now appear under a dedicated "Ready to merge" group in the grouped sidebar view, instead of being mixed into "Needs input".
- Settings sidebar navigation is now organized into logical groups, labels use consistent sentence case ("MCP servers", "Model providers"), and Model providers has a new icon.
- The composer now shows a dedicated Plan pill and a separate Background agents pill again, instead of a single combined Tasks pill.
- The default branch prefix now uses a dash separator (e.g. `username-my-feature`) instead of a slash (e.g. `username/my-feature`) for newly generated branch names.

### Fixed

- An error message now appears under the repository name input in the create repository dialog when the name contains disallowed characters, instead of the Create button silently staying disabled.
- Fixed a file-watcher leak that could accumulate while opening, archiving, and deleting workspaces over a long session, eventually exhausting the app's file watchers and causing it to stop detecting file changes until restart.
- Fixed an issue where editing the interval of a workspace-bound automation workflow (e.g., manual → hourly) would silently revert to the previous value after saving.
- Fixed an issue where the composer pills (Changes, PR, Plan, Tasks) would briefly stack vertically when closing an expanded panel.
- My Work list rows now stay highlighted while their context menu is open, making it clear which item the menu applies to.
- Opening the Automations view via a deep link on cold start no longer intermittently shows a blank screen.
- Repository name input no longer auto-capitalizes the first letter — the exact casing you type is now preserved.
- The add-tab (+) button in the right-panel tab bar now sits immediately after the last tab instead of floating at the far right edge of the bar.
- The changed-files count no longer resets to zero when a file-watcher error occurs; the last known file list is preserved until a successful update arrives.
- User, plugin, and remote agents are now shown in the /agent command when working inside a project, not just project-scoped agents.

## v1.0.1

### Highlights

- Added configurable branch prefix settings — set an app-wide default and a per-project override for the prefix used when generating worktree branches.
- External links can now open the app and pre-fill the plugin install form via deep links, letting plugin marketplace READMEs link directly into Settings → Plugins.
- Sketch is now available as a recommended MCP server in Settings, letting you connect Copilot to your Sketch designs.
- GitHub issue and pull request links now open in-app by default, showing them in right-panel tabs or the My Work detail view instead of the system browser.
- The "Default model" option has been removed from General Settings — your model, reasoning effort, and context tier selections in the composer are now automatically used for new sessions.

### Added

- Added configurable branch prefix settings — set an app-wide default and a per-project override for the prefix used when generating worktree branches.
- External links can now open the app and pre-fill the plugin install or add-marketplace form via deep links, letting plugin marketplace READMEs link directly into Settings → Plugins.
- Sketch is now available as a recommended MCP server in Settings, letting you connect Copilot to your Sketch designs.

### Changed

- GitHub issue and pull request links now open in-app by default across markdown and timeline cross-reference surfaces. In workspace sessions they open in right-panel issue/PR tabs, and in My Work they navigate to the corresponding detail view. Right-click on these links shows a consistent Open link and Copy link menu, where Open link and Cmd/Ctrl-click still open the system browser.
- In the composer Tasks panel, group headers ("To-dos" / "Background agents") are now hidden when only one group is present, reducing visual clutter.
- MCP settings now groups servers into categories — 'On this device', 'Plugins', and 'Built-in' — making it easier to see which servers come from plugins versus your own configuration.
- The "My work" filter bar now shows only your active filters instead of listing all available filters as placeholder pills. Adding a filter and then clearing its value keeps the picker open so you can choose a new value, and closing the picker with no value removes the pill. Filters showing "Any" now appear visually muted.
- The feature tip on new-session and quick-chat empty states is now stable for the duration of a session. The auto-rotating behavior and the "Show another tip" button have been removed.
- The sidebar's 'Filter sessions' dropdown (Sort by, Projects) has been replaced with a single toggle button to switch between grouped and flat session views.
- Updated slash command descriptions to use "session" instead of "workspace".
- When the agent asks you a question, your answer now shows your GitHub avatar and a curved connector linking the question to your response.

### Fixed

- Fixed an intermittent error ('Cannot rebase onto multiple branches') that occurred when running git rebase or git pull --rebase in a workspace while the app was open and polling for sync status in the background.
- Fixed the focus ring not appearing on the Keyboard Shortcuts settings heading when navigating to it via deep link on macOS.
- Keyboard focus ring now appears correctly when navigating the server-type selector in Settings → MCP Servers → Add server using arrow keys on macOS.
- Label color dots in the pull request and issue metadata toolbar now match the colors shown in the labels dropdown.
- macOS: pressing `Home` or `End` on an external keyboard no longer inserts an invalid `.notdef` box character (U+F729 / U+F72B) into the chat composer, home-screen prompt, or other text inputs.
- On Windows, the app no longer becomes unresponsive to NVDA and Windows Voice Access after the window loses focus or is covered by another window.
- On Windows, the Open dialog now shows the correct icon for PowerShell (Core / 7+) and correctly labels the legacy entry as "Windows PowerShell".
- Opening a dialog (such as Settings) now closes any open menu instead of leaving it visible on screen.
- Opening a non-text binary file (e.g. a font or other binary file) in the workspace file viewer now shows the "This file can't be previewed" placeholder instead of a "Failed to load workspace file." error banner.
- Restored the separate "Show another tip" button on the empty-state rotating tips, so the tip text is read as content instead of being hidden inside the button's accessible name.
- Right-clicking an item in My Work and choosing "New session" from the context menu now opens the session composer (where you can choose a model and write a prompt) instead of immediately starting an automatic review.
- Screen readers now announce the number of matching shortcuts (e.g. "3 shortcuts found" or "No shortcuts found") when filtering the keyboard shortcuts list in Settings → Accessibility.
- Text in extension canvases (editor preview, browser, terminal, and others) now renders with the same font smoothing as the rest of the app.
- The in-app terminal now correctly reports its terminal type as xterm-256color regardless of how the app was launched, fixing broken colors and missing capabilities in shells and TUI programs when the app was started from tmux, screen, or the macOS dock.
- Users on unlimited plans now see an infinity icon and a 'No usage limit' label in the prompt composer usage gauge instead of a blank space.
- Videos attached to a pull request or issue now play in the detail panel instead of showing a blank area.
- When editing an existing cloud automation, the "Run in the cloud" switch now correctly shows as enabled and disabled (read-only) instead of being hidden, and clicking the label text no longer accidentally toggles the switch.
- When opening the Keyboard Shortcuts settings section via the command palette, the section heading is now focused and scrolled into view.

### Removed

- The "Default model" option has been removed from General Settings. Your model, reasoning effort, and context tier selections in the composer are now automatically used when creating new sessions.

## v1.0.0

### Highlights

- The Recent sessions view now supports bulk actions — select multiple sessions and archive or delete them at once, with new sortable Branch and Created columns.
- The composer now shows a dedicated Tasks pill combining to-dos and background agents, plus a separate Plan pill that opens the plan document.
- In Local mode, the session composer now includes a branch picker so you can choose which branch to start a session on.
- Business, Enterprise, and GHES users whose organization had 'Editor preview features' disabled are no longer blocked from accessing the app during sign-in.
- Your local repository vs. new worktree preference for new sessions now carries across projects, defaulting to the type you last chose.

### Added

- Added an About dialog (accessible via the GitHub menu) that includes a License and Open Source Notices section listing third-party dependency licenses.
- Added an AI disclaimer — "GitHub Copilot uses AI. Check for mistakes." — at the bottom of the home view.
- In Local mode, the session composer now shows a branch picker so you can choose which branch to start a session on instead of always using the current branch.
- The Recent sessions view now supports bulk actions: select multiple sessions via checkboxes and archive or delete them at once. The view also gains sortable Branch and Created columns and a header actions menu with options to reset column widths or delete all archived sessions.

### Changed

- The composer now shows a dedicated Tasks pill that combines to-dos and background agents in one panel, plus a separate Plan pill that opens the plan document. The right-panel Plan tab is reserved for plan.md content and no longer appears for to-do-only sessions.

### Fixed

- Business, Enterprise, and GHES users whose organization had "Editor preview features" disabled are no longer blocked from accessing the app during sign-in.
- Enlarged the checkbox hit target in the My work and Recent sessions tables so the full cell area toggles selection, not just the small checkbox box.
- Fixed accessibility issues when customizing keyboard shortcuts in Settings: focus is now properly managed when entering capture mode, screen readers now announce shortcut recording state and results, and conflict resolution buttons are reachable by keyboard.
- The local repository vs. new worktree choice for new sessions now carries across projects — opening a project you haven't configured before defaults to the type you last chose, instead of always resetting to a new worktree.

## v0.2.34

### Highlights

- Added a Plugins tab in Settings to install, manage, and browse Copilot plugins from marketplaces, with enable/disable toggles, update, and uninstall.
- Pull request and issue detail views now show a metadata toolbar below the title with one-click editing for reviewers, assignees, and labels.
- You can now select and copy text from the diff view, with selections preserved as you scroll.
- New session screens display rotating feature tips covering slash commands, file references, modes, and more.
- Clicking a choice in an ask-user prompt now confirms it immediately, removing the need for a second Continue click.

### Added

- Added a Plugins tab in Settings to install, manage, and browse Copilot plugins from marketplaces, including enable/disable toggles, update, and uninstall.
- Added an "Open in default browser" option to the right-click context menu on links in chat messages.
- New session screens now display rotating feature tips — covering slash commands, file references, modes, and more — so you can discover what Copilot can do while you think about your first message.
- Pull request and issue detail views now show a metadata toolbar directly below the title with pill-shaped buttons for reviewers, assignees, and labels — each editable in one click.
- You can now select and copy text from the diff view, with selections preserved as you scroll through virtualized content.

### Changed

- Clicking a choice in an ask-user prompt now confirms it immediately, removing the need to click Continue as a second step.
- The rotating tip in the empty states is now more accessible: its shuffle control names the action in its accessible name ("Show another tip"), and a newly shuffled tip is announced to screen readers.
- You can now scroll the mouse wheel over the right-panel tab bar to reveal tabs that don't fit on screen, in addition to using the overflow menu.

### Fixed

- Fixed a horizontal scrollbar appearing in the Settings dialog at high browser zoom levels.
- In the keyboard shortcuts help dialog, screen readers now read each shortcut as a structured list that pairs the action with its keys, and announce punctuation keys such as comma, brackets, and backtick by name instead of skipping them.
- Long single-word pull request and issue titles (such as test method names) now wrap correctly instead of overflowing the container in both the full-screen and sidebar panel views.
- On Linux, middle-click paste no longer unexpectedly attaches a clipboard image to the message composer.
- Screen readers now announce the correct last-updated time for sidebar workspace rows instead of always saying '2 minutes ago'.
- Screen readers now announce which item is active in the Settings navigation panel, making it easier to orient within the Settings dialog without leaving the navigation list.
- Screen readers now correctly announce "Settings" (instead of "Projects") when the Settings dialog opens.
- The 'No GitHub repositories yet' empty-state heading in My Work is now a real heading, allowing screen-reader users to reach it via heading navigation.
- The Settings dialog page title is now properly announced as a heading by screen readers, improving navigation for assistive technology users.
- VoiceOver now announces Skills settings rows correctly — the disclosure reads only the skill name instead of including the action buttons' labels in the announcement.

## v0.2.33

### Highlights

- Added a /orchestrate composer command for coordinating multi-session and multi-repo work, letting the agent delegate tasks across child sessions.
- Added /context and /usage slash commands to view your session's token usage and AI credit spend, or your plan's usage and rate limits.
- The agent can now create cloud sessions on your behalf when using the create_session tool, in addition to local sessions.
- MCP App UI panels can no longer send chat messages or invoke tools without a user gesture, closing a security vulnerability where a server-authored panel could act automatically on load.
- Mermaid diagrams now render using the improved Beautiful Mermaid renderer by default, with automatic fallback for unsupported syntax.

### Added

- Added /context and /usage slash commands in the chat composer. /context opens the session usage summary (token count, context window, and AI credit spend); /usage opens your plan's usage and rate limits.
- Added a /orchestrate composer command for coordinating multi-session and multi-repo work, letting the agent delegate tasks across child sessions instead of working inline.
- File paths mentioned in assistant messages that point to generated artifacts are now rendered as clickable links that open the file in the right panel.
- The agent can now create cloud sessions on your behalf when using the create_session tool, in addition to local sessions.

### Changed

- Error toasts now show up to 4 lines of text, stay visible for 10 seconds, and include a "Copy error" button for messages with dynamic content so you can easily capture error details for bug reports.
- File paths mentioned in agent responses are now always clickable, opening the file directly in the editor.
- Images in conversations and pull requests now load lazily and use less memory.
- Improved accessibility of the Share feedback dialog: the topic menu now announces its current selection, the feedback textarea has a proper label, the submit button stays focusable and is announced as unavailable when empty, the mood picker uses correct radio button semantics with arrow-key navigation, and Tab no longer dismisses the dialog when focus is on the last control.
- Improved the command palette's session actions: added an "Open in panel..." item to open a terminal, browser, or other panel without leaving the keyboard; removed the now-redundant individual "Open terminal" and "Open browser" items; reordered thinking controls so "Set thinking effort" appears before the reasoning toggle; moved share and extension items to the bottom; and hid "Create PR" when the session has no changes. Also added a keyboard-shortcut tooltip to the right panel's "+" add-tab button.
- Mermaid diagrams now render using the improved Beautiful Mermaid renderer by default, with automatic fallback to the legacy renderer for unsupported syntax.
- The Azure DevOps popular MCP server preset now uses the hosted remote endpoint instead of a local npx command, so adding it no longer requires a local Node.js install.
- The find dialog (Cmd+F) is now unified across the conversation, diff view, and Home — one consistent experience with shared scope toggles wherever you search.

### Fixed

- Agent merge no longer silently enables on draft pull requests. Previously, a sticky per-project default could inherit onto a new draft PR and queue GitHub auto-merge without the user's knowledge.
- Binary and non-text files (e.g. .xlsx) now show a helpful empty state with "Show in Finder" and "Open file" actions instead of a raw error message. "Show in Finder/Explorer/File Manager" is also available in the file tree context menu and in the artifact editor toolbar.
- Copy, share, and bookmark actions now reliably appear on assistant responses in conversations that include tool use, task completions, or resumed historical sessions.
- Creating a session from a pull request no longer silently fails when the project's linked GitHub account is missing. The link is automatically restored if possible, and if not, an actionable error message is shown with the option to reassign the account in Project Settings.
- Dismissing the auto-cleanup prompt (via the X button, Escape, or swipe) now permanently suppresses it instead of allowing it to reappear on every app launch or every 6 hours.
- Fixed a bug where a new empty chat was created in the sidebar on every app launch.
- Fixed extra spacing on the Changes tab when no diff stats are present, so all workspace tabs now have consistent padding.
- Fixed the "GitHub authorization needed" banner flashing on and off during normal use.
- MCP App UI panels can no longer send chat messages or invoke tools on behalf of the user without a user gesture, closing a security vulnerability where a server-authored panel could do so automatically on load.
- Pasting rich content into the composer now imports supported formatting without inserting raw HTML markup. Cmd/Ctrl+Shift+V (paste as plain text) reliably inserts literal text without applying markdown formatting or link wrapping.
- Pending message bubbles now display a clearly visible dashed outline instead of a faint one.
- Pending user messages now show a "Pending" label on hover instead of a misleading timestamp.
- Quick chats are now automatically renamed by the agent based on the conversation content, matching the behavior of project sessions.
- Screen readers now announce correct item counts, keyboard shortcut names, and external-link affordances in app menus.
- Selecting a session from the Cmd-K palette now focuses the prompt composer on arrival, so you can start typing immediately without an extra click.
- The "Create from…" dialog now shows "Matching pull requests" and "Matching issues" instead of "Cached pull requests" and "Cached issues" when searching.
- The command palette now shows 'User extension' or 'Project extension' next to identically named extensions, making it easy to tell them apart when both scopes are installed.
- The sidebar toggle is now visible and usable while a workspace panel is maximized, so you can show or hide the sidebar without leaving panel focus mode.
- Toggle switches now maintain clear visual contrast across all themes, including custom and monochrome themes in both light and dark mode.
- Tooltips in the bottom pane of a split layout now display correctly instead of being hidden behind a browser preview pane.
- Voice mode mic test playback no longer hijacks the system play/pause media key.

### Removed

- Agent merge no longer remembers the last selection per project. This sticky default could enable agent merge on PRs the user never explicitly opted in for; agent merge is now always opt-in per PR.

## v0.2.32

### Added

- Export markdown content as a secret GitHub Gist from the workspace plan canvas, markdown file editor, and assistant reply actions.
- Free Copilot plan users now see an upgrade prompt in Account settings highlighting higher usage limits, premium models, and AI reviews.
- Use the /agent slash command in the prompt composer to select a custom agent for your session. The active agent is shown in the branch popover and persists across app restarts.

### Changed

- Creating a new session is now significantly faster — model data is preloaded in the background while the workspace is being set up, reducing cold-start time by ~900ms.
- Inline-code file paths in the markdown file viewer are now rendered as clickable pills that open the file directly, matching the behavior already present in chat messages and tool-call results. Newly created files also become clickable immediately without requiring a reload.
- The label filter picker in the work filter bar now renders GitHub emoji shortcodes (e.g. :bug:) as emoji glyphs instead of raw text.
- When a project's startup script fails, the error notification now shows a tail of the captured script output inline, along with a "View logs" action to see the full output and an "Edit script" action to jump directly to the project's script settings.

### Fixed

- Browser preview and extension canvas panels now correctly reflect the app zoom level instead of staying at a stale zoom when the zoom setting is changed.
- Centered dialogs no longer overflow off-screen or hide their footer and close button when the viewport is short or the user has zoomed in.
- Fixed a bug where toggling a state filter value off in the My work filter bar would have no effect when the view was saved with a legacy state qualifier (e.g. built-in views like Active), leaving the selection permanently stuck.
- On Linux, selecting a .desktop application from the "Open in..." custom app picker now correctly launches the app and displays its icon.
- Pressing ArrowDown from the newest prompt history entry now restores the saved draft and closes the history popover, instead of leaving the composer stuck at the most recent history item.
- Sleep prevention (keep awake) now works on Linux via systemd-logind D-Bus inhibit; the settings toggle is also visible on Linux.

## v0.2.31

### Added

- A new Background agents pill above the composer lists active background tasks; clicking a task opens its output in a side panel. In-chat subagent rows now also open task output in a side panel and show agent-type icons.
- Added a per-row actions menu to the pull request checks panel, letting you re-run failed checks, cancel pending checks, and open check logs without leaving the workspace.
- Agent merge now remembers your last choice per project. When you create a pull request, the agent-merge selection you last used in that project is reapplied automatically, so you don't have to re-enable it every time.
- GitHub Projects URLs pasted into the chat composer now render as styled reference pills (with the project name and icon), matching the existing behavior for Issues and Pull Requests.
- Quick chat now shows an empty state with a GitHub mark and rotating tips when no messages have been sent yet, helping users discover available commands and features.
- Right-clicking a GitHub-backed project in the sidebar now shows an "Open on GitHub" option that opens the repository in the browser.
- Right-clicking selected text in a conversation reply now shows a context menu with options to copy the selection or quote it as a follow-up in the composer.

### Changed

- Active tabs now use medium font weight instead of semibold, giving tab strips a lighter, more balanced appearance across the app.
- Git operations (such as status and diff) are now significantly faster when working with large repositories.
- The onboarding screen for users without access now directs them to explore Copilot subscription plans instead of joining a waitlist.

### Fixed

- Agent merge now starts its first check promptly after a pull request is created instead of waiting up to a minute.
- Clicking the scrollbar or padding in the slash command, skill mention, and file reference menus no longer closes the menu before you can scroll.
- Diff comments containing bare GitHub URLs no longer render clipped or invisible after their link metadata loads.
- Fix the Linux clipboard via the native backend: images now paste when the webview doesn't expose them, and copy buttons work on wlroots Wayland compositors (such as Hyprland).
- Fixed a 2–3 second UI freeze on macOS when enabling voice dictation for the first time and the microphone permission prompt appeared.
- Fixed a security issue where agent-generated links using dangerous URL schemes (javascript:, data:, vbscript:) could execute code in the app.
- Fixed git operations failing with "terminal prompts disabled" when working in repositories with non-GitHub remotes (Azure DevOps, GitLab, Bitbucket, etc.)
- Fixed high GPU usage and fan spin-up on macOS while the app is idle, particularly noticeable on high-refresh-rate (120 Hz ProMotion) displays.
- Fixed intermittent server errors when performing pull request actions (such as queuing, toggling auto-merge, and adding reactions) by automatically retrying transient failures.
- Fixed the merge panel incorrectly showing "Merge blocked" when a pull request is in the merge queue; it now correctly shows "Queued to merge".
- Fixed the Update branch button in the merge drawer incorrectly triggering the conflict-resolution agent flow when the branch was simply behind the base branch with no merge conflicts.
- Links and avatars in the inbox, pull request view, and prompt URL chips now correctly point to the right host when connected to a GitHub Enterprise Cloud Data Residency instance.
- Mention, issue, and commit autolinks in pull request and comment bodies now resolve to the correct host when connected to a GitHub Enterprise Cloud Data Residency instance.
- On macOS and Linux, the app now restricts the local database file (which may contain an auth token) to owner-only permissions (0600), and repairs existing installations on the next launch.
- Opening Settings is now faster.
- Opening the command palette (⌘K) is now faster and feels instant: it no longer triggers redundant network subscriptions on every open (which could cause multi-second delays for users with many pull requests), renders its overlay through a dedicated portal to avoid expensive whole-window style recalculation, and appears immediately instead of animating in.
- Project attachment pills in the composer now show the correct project icon and project name instead of the GitHub owner avatar and a user-like label.
- Screen readers now announce the actual key combination when focusing a keyboard shortcut chip in Settings › Accessibility › Keyboard shortcuts, instead of only reading the command name.
- The app now attempts to bring itself to the foreground when opened via a deep link from the browser, including when the app window is on a different macOS Space.
- The auto-merge agent no longer blocks on or attempts to fix optional (non-required) CI checks; only checks required by branch protection are considered when determining whether a PR is mergeable.

## v0.2.30

### Added

- Added a "Remote sessions" setting in General settings that lets you choose the default remote behavior for new sessions: Off, Export (transcript only), or Remote control.
- Added a new "Agent merge reply attribution" toggle in Settings > General (on by default). When enabled, agent merge appends a short attribution line to the replies it posts when resolving pull request review threads, indicating the reply was made automatically by the GitHub Copilot app.
- Quick Chat now includes an integrated terminal in its right panel, so you can run commands without leaving the chat.
- You can now paste or drag-and-drop images directly into GitHub comment boxes (issues, pull requests, reviews, and the create issue dialog) — the image uploads automatically and the hosted link is inserted into the comment.

### Changed

- Agent questions now appear as a card above the composer instead of replacing it. Clicking a choice or pressing its number key highlights it; pressing Enter or clicking Continue confirms. Pressing Escape or sending a normal message dismisses the prompt.
- Anthropic model names now display in full (e.g. "Claude Opus 4.8", "Claude Sonnet 4.6") in the model picker and model-change messages, matching how GPT and Gemini models are already shown.
- Clicking Run now opens the run-script terminal in a bottom split of the right panel instead of taking over the main tab group, so the diff or files surface stays visible above the run output.
- The command palette placeholder now mentions sessions, making it easier to discover that you can search for active sessions from the same entry point.
- The pull request inbox now loads initial results faster; diff stats and check status badges appear shortly after in a follow-up update.

### Fixed

- (Windows/Linux) Deep-links now route to the focused app instance when multiple instances are running, and closing one instance no longer breaks deep-link handling in others.
- API errors (billing misconfiguration, bad credentials, server errors, connection failures) now display as readable messages in the conversation instead of raw JSON or HTTP response text.
- Canvas tabs (extension, editor, and browser canvases) no longer reappear after restarting a session when the user had previously closed them.
- Closing a terminal canvas now persists across session switches — it no longer reappears when reselecting a session.
- Enabling remote control now shows a clear error when the session is unavailable (e.g. blocked by enterprise policy) instead of a false success notification with non-functional actions.
- Fixed a bug in the Rich view editor where saving a markdown file containing snake_case identifiers in tables caused backslashes to double on every save, ballooning the file size and freezing the session.
- Fixed a false "Copilot CLI failed to start" error that could appear on busy machines even when the CLI was healthy.
- Fixed a performance issue where opening multiple workspaces could pin a CPU core at 100% and cause the app to drop to near-zero frames per second.
- Fixed an error when opening an installed extension canvas from the "+" menu that caused a "Failed to open canvas" error for extensions with longer names.
- Fixed an error where USB microphones reporting 24-bit or 32-bit audio formats (such as the Jabra Link 380 on Windows) failed with "Unsupported microphone sample format" in Voice mode.
- Fixed an issue on macOS and Linux where Git Credential Manager would repeatedly display a "GitHub Sign in" dialog during background git operations, causing a loop of prompts that could not be permanently dismissed.
- Fixed an issue where clicking "Re-run" in the pull request Checks panel would open duplicate browser tabs instead of re-running the check.
- Fixed an issue where reopening a pull request with an already-provisioned workspace would stall the UI indefinitely on "Preparing project..."
- Fixed an issue where the GitHub re-authentication banner would appear repeatedly during transient GitHub API outages, even when the account token was still valid.
- Fixed deep-link callbacks on Linux opening a new instance instead of routing to the running one.
- Fixed Linux updates so deb and rpm installs show release-page guidance instead of failing to self-update, while AppImage installs can self-update again.
- Fixed markdown rendering: footnotes now appear as smaller muted text with a dividing line, task-list checkboxes stay vertically centered at all text sizes, and GitHub issue/PR reference links wrap correctly inside task lists.
- Fixed unreadable word-level diff highlights in the GitHub Light High Contrast theme, where changed words appeared as dark text on a dark background.
- Inbox search results now respect the requested sort order instead of always being sorted by most recently updated.
- Model provider icons in the model picker now correctly reflect the active light/dark theme tone, including on first paint.
- Pasting multiline text inside a blockquote now keeps all lines within the quote instead of only the first line escaping into unquoted text.
- Project pickers in the automation dialog and new-session view now label each entry by its unique project name, so multiple worktrees or folders of the same repository are distinguishable.
- Sessions are now correctly renamed by the agent when the first-prompt auto-generated name contained punctuation or mixed casing that differed from its stored form.
- Switching to a model that does not support reasoning effort (such as Auto or MAI Code 1 Flash) no longer causes session creation to fail when a reasoning effort was previously configured.
- Unsaved filter refinements in the My work inbox are now preserved when navigating away and back within the app.

## v0.2.29

### Changed

- Bare GitHub PR and issue URLs in markdown now render as compact references (owner/repo#123, or #123 for same-repo links); in list items, they also include a state-aware icon and title to match github.com rich reference behavior.
- Clicking a linked issue from the pull request body or the issue system-prompt card now opens the issue directly in the right panel instead of navigating to an external browser tab or displaying generic system prompt.

### Fixed

- Fixed automations failing to run after switching to a model that does not support reasoning.
- Fixed terminal failing to launch on Windows when PowerShell 7 was installed from the Microsoft Store.
- Fixed the timeline picker's collapsed hover area so it no longer accidentally intercepts mouse events on nearby controls in narrow viewports
- Restoring an archived session no longer fails when the session's local git branch has been deleted (e.g. after a pull request is merged and its branch auto-deleted).
- The "working" activity indicator (sidebar Working badge and the in-conversation loading row) now keeps animating when the OS has Reduce Motion enabled, instead of freezing into a static shape that looked stuck.

## v0.2.28

### Added

- Press Cmd+F (Ctrl+F on Windows/Linux) inside a conversation to search for text, with match-case and match-whole-word toggles, navigation between matches, and a configurable dialog corner in General settings.
- Quick chats now show token usage, context window, and AI credit spend in the chat title menu, matching the detail already available in regular sessions.
- When starting a session from an issue, a new "New session in repository..." option in the start menu lets you pick which of your project repositories the session opens in.

### Changed

- Comments in the pull request and merge drawers now render their content progressively as you scroll, reducing load time when opening pull requests with many comments.
- Issue pills above the composer now show the entity type in the label (for example 'Issue #1234'), matching the existing pattern used for pull request pills ('PR #6483').
- Pasting a GitHub URL (e.g. github.com/org/repo/pull/123) into the "Add GitHub repository" search now automatically extracts the repository and searches for it instead of treating the full URL as a query.
- Scheduled session automations now show a badge in the sidebar and display the next scheduled run time in the hover preview.
- The banner shown during an in-progress merge, rebase, cherry-pick, or revert now reads "Resolving …" instead of "… paused", more accurately reflecting that the operation is actively being handled by the agent.
- The conversation timeline is now always shown by default — no setting required. Timeline navigation and bookmarks are available whenever there is enough conversation history.
- The deep link URL for the Inbox view has changed from `ghapp://inbox` to `ghapp://mywork`.

### Fixed

- Collapsing a session in the sidebar now correctly hides all of its descendants, even when they belong to different repository groups.
- Fixed a soft-lock during onboarding where the "Sign in to GitHub" button never appeared for users with the system Reduce Motion accessibility setting enabled, or when the headline text was empty.
- Fixed blank terminal tab and scripts not executing when running commands on Windows with Command Prompt (cmd.exe) as the default shell.
- Fixed the Plan pill in the composer being taller and misaligned compared to other pills.
- Unlimited plans no longer show incorrect exhausted-quota indicators, and session AI-credit spend is now shown consistently in the usage gauge and workspace info popover.

## v0.2.27

### Fixed

- Fixed task-list checkboxes overflowing outside the card boundary in the pull request drawer, and enabled interactive checkbox toggling in that view.
- The "Read documentation" link on the home screen now opens the GitHub Copilot app-specific getting started guide instead of the generic Copilot documentation page.

## v0.2.26

### Added

- Added support for toggling task list checkboxes (`- [ ]` / `- [x]`) directly in the embedded pull request and issue descriptions. Changes are saved back to GitHub.
- F6 and Shift+F6 now cycle keyboard focus through major regions of the app, making it faster for keyboard and screen-reader users to navigate between the sidebar, conversation area, composer, and other landmarks.

### Changed

- Reduced worktree session startup time by roughly half, from ~6 seconds to ~3.5 seconds.
- The token usage section in the workspace branch popover now shows cached tokens and reasoning tokens in addition to input and output token counts.

### Fixed

- Conversation no longer replays a long catch-up scroll when returning to a session after display sleep, App Nap, or extended window occlusion.
- Fixed @mentions, EMU usernames, and commit SHA links not rendering correctly in pull request descriptions containing raw HTML (e.g. `<details>` blocks).
- Fixed an issue where delegated sessions using `notify_on_idle: "always"` would send a flood of repeated desktop notifications with no new content.
- Fixed an issue where deleting a worktree session could force-delete the local branch even when it contained local commits that were never pushed, causing data loss.
- Fixed an issue where the model picker would revert to the session's previous model when switching back to an existing session, discarding any model selection the user made.
- Fixed inline images in private-repository issues, pull requests, and comments failing to load with an HTTP 404 error once the page had been open for a few minutes. These images now refresh their short-lived signed URLs on demand.
- Fixed several keyboard navigation issues in the sidebar chat list: Tab now correctly exits the list instead of getting trapped, activating "Show more" moves focus to the first newly revealed item, and pressing Space no longer accidentally activates a chat row while typing a search.
- Fixed the end-of-response actions toolbar (copy, share, bookmark, fork) appearing on an assistant message while the response was still in progress. The toolbar now stays hidden across the whole in-flight response and only surfaces once the turn genuinely ends.
- Removed spurious "No comments yet." placeholder from the pull request conversation area and review draft panel when there are no comments.
- Settings dropdowns now immediately reflect the chosen archive and delete windows after accepting the auto-cleanup prompt, instead of showing "Disabled" until the next app restart.
- Show a loading spinner in the diff view when file changes are still loading, preventing a blank white area with no visual feedback.
- The branch sync indicator now correctly shows when a workspace branch is both diverged from its upstream and behind the PR base, instead of silently dropping the behind-base count and showing a misleading status.

## v0.2.25

### Fixed

- The app now restores your last viewed page after a reload (such as waking your Mac from sleep), instead of returning you to the home screen.

## v0.2.24

### Fixed

- In worktree sessions, the agent now correctly anchors file paths to the worktree's own checkout instead of the project's main checkout, preventing edits from silently landing on the wrong branch.

## v0.2.23

### Fixed

- Fixed automatic sync incorrectly resetting local branch checkouts, which could silently discard local commits or move the branch behind its expected position.
- Fixed canvas panels disappearing while a modal overlay (such as the command palette or settings dialog) was open; the canvas now stays visible beneath the overlay.

## v0.2.22

### Fixed

- Fixed slash commands (e.g. /chronicle) being incorrectly displayed as incoming cross-session messages instead of normal user messages.
- Fixed the app becoming slow and unresponsive when opening a pull request or workspace with a very large diff.

## v0.2.21

### Added

- Added a long context toggle in the model picker for models that support extended context windows, with the active tier shown in the model picker button.
- Added support for a `gh://session/new` deep link that opens the app and starts a new session for a given repository, pull request, or branch — with optional prompt and mode query parameters.
- Several experiments are now on for all users: canvases, MCP apps, the inbox tray menu, the channels view, cli sessions, browser-agent tools, the workspace uncommitted scope, the invertocat minigame, and editing files by selecting lines. Cloud workflows are also always on, and cloud sessions remain user-toggleable but default on for everyone. Voice dictation is now opt-in for everyone from Settings → Experimental.
- The agent can now read back the rendered output from a terminal after running a command, enabling it to see and act on command results in the terminal.

### Changed

- Copilot Pro, Pro+, and Max subscribers are now taken directly to the repository selection step after sign-in, bypassing the waitlist.
- The copy button next to PR and issue references is now always visible instead of only appearing on hover.
- The remove-project and delete-session dialogs now accurately explain that session worktrees are force-deleted, that uncommitted work is snapshotted to a recovery ref, and that recovering that work is a manual git step.

### Fixed

- Automation run timeline now displays older runs above newer runs, matching the order used in the session timeline picker.
- Command Palette now shows "Go to My work" (with the correct icon) instead of the outdated "Go to Inbox" label.
- External links clicked inside the browser preview now show a confirmation dialog offering to open the URL in your default browser, instead of being silently blocked.
- Fixed a bug where clicking "Update branch" after a local branch diverged from its upstream remote would send Copilot to merge or rebase the wrong target branch instead of the correct remote tracking branch.
- Fixed a spurious scrollbar appearing in the inline diff comment textarea on macOS when "Always show scrollbars" is enabled.
- Fixed app sluggishness (slow typing, slow session switching) when multiple concurrent sessions are streaming responses at the same time.
- Fixed images embedded in issue timelines failing to load due to an HTTP 400 error on signed attachment URLs.
- Fixed the !cmd shell shortcut when triggered from the home screen or an empty/new session — it now correctly bootstraps a workspace and opens a terminal tab in the session worktree directory instead of failing or running in the wrong location.
- Pasting a pull request URL into the quick-open palette (cmd-k) now opens the session that created that PR instead of offering to start a duplicate. Sessions are also now findable by the PR title or URL even when the session name differs.
- Quota usage percentages now display as whole numbers, consistent with the Copilot CLI.
- Removed the floating "No comments or activity yet." text that appeared visually in the pull request and issue detail view when there was no activity.
- Restored the hidden octocat minigame on the home screen, which had stopped appearing after a recent update.
- Restored the message composer during active automation runs, allowing users to respond to prompts and permission requests without first opening the session separately.
- Searching for "high contrast" in Settings now surfaces the Mode section where the High Contrast option lives.
- The model picker and session info popover now correctly show the context window size when long context is enabled.
- Uncommitted and untracked files are now preserved in a recoverable git ref before archiving or deleting a session, preventing silent data loss when removing worktrees.

## v0.2.20

### Added

- Added a long context toggle in the model picker for models that support extended context windows, with the active tier shown in the model picker button.
- Added support for a `gh://session/new` deep link that opens the app and starts a new session for a given repository, pull request, or branch — with optional prompt and mode query parameters.
- Several experiments are now on for all users: canvases, MCP apps, the inbox tray menu, the channels view, cli sessions, browser-agent tools, the workspace uncommitted scope, the invertocat minigame, and editing files by selecting lines. Cloud workflows are also always on, and cloud sessions remain user-toggleable but default on for everyone. Voice dictation is now opt-in for everyone from Settings → Experimental.
- The agent can now read back the rendered output from a terminal after running a command, enabling it to see and act on command results in the terminal.

### Changed

- Copilot Pro, Pro+, and Max subscribers are now taken directly to the repository selection step after sign-in, bypassing the waitlist.
- The copy button next to PR and issue references is now always visible instead of only appearing on hover.
- The remove-project and delete-session dialogs now accurately explain that session worktrees are force-deleted, that uncommitted work is snapshotted to a recovery ref, and that recovering that work is a manual git step.

### Fixed

- Automation run timeline now displays older runs above newer runs, matching the order used in the session timeline picker.
- Command Palette now shows "Go to My work" (with the correct icon) instead of the outdated "Go to Inbox" label.
- External links clicked inside the browser preview now show a confirmation dialog offering to open the URL in your default browser, instead of being silently blocked.
- Fixed a bug where clicking "Update branch" after a local branch diverged from its upstream remote would send Copilot to merge or rebase the wrong target branch instead of the correct remote tracking branch.
- Fixed a spurious scrollbar appearing in the inline diff comment textarea on macOS when "Always show scrollbars" is enabled.
- Fixed app sluggishness (slow typing, slow session switching) when multiple concurrent sessions are streaming responses at the same time.
- Fixed the !cmd shell shortcut when triggered from the home screen or an empty/new session — it now correctly bootstraps a workspace and opens a terminal tab in the session worktree directory instead of failing or running in the wrong location.
- Pasting a pull request URL into the quick-open palette (cmd-k) now opens the session that created that PR instead of offering to start a duplicate. Sessions are also now findable by the PR title or URL even when the session name differs.
- Quota usage percentages now display as whole numbers, consistent with the Copilot CLI.
- Removed the floating "No comments or activity yet." text that appeared visually in the pull request and issue detail view when there was no activity.
- Searching for "high contrast" in Settings now surfaces the Mode section where the High Contrast option lives.
- The model picker and session info popover now correctly show the context window size when long context is enabled.
- Uncommitted and untracked files are now preserved in a recoverable git ref before archiving or deleting a session, preventing silent data loss when removing worktrees.

## v0.2.19

### Fixed

- Extension permission dialogs no longer disappear when the agent finishes a turn, preventing the extension from becoming permanently blocked waiting for approval.
- Fixed an issue where the extension-permission dialog could appear on session start even when "auto-approve all tools" was enabled.
- Fixed the session hover card appearing in the wrong position (top-left corner) when hovering over a pinned workspace in the sidebar.

## v0.2.18

### Changed

- The files panel toolbar no longer shows redundant insertion/deletion counts when the active scope's stats match the Changes tab total (e.g. the "All changes" scope, or "Committed" with a clean working tree).

### Fixed

- Cross-session messages and workspace kickoffs now show the clean message text across all clients instead of the verbose internal wrapper, while the desktop still shows the sender attribution banner.
- Fixed an issue where leaving an active streaming session with the display asleep caused the entire session to replay character-by-character on wake, with heavy repainting and blocked session switching.
- Spell-check squiggles no longer appear in the freeform answer text box when responding to agent prompts.
- The README toggle in the new repository dialog now shows a visible label and description, making the option clearer for sighted users.
- When Git is not installed, the error shown during repository cloning now clearly states that Git is required and prompts you to install it, instead of showing a confusing system-level error message.

## v0.2.17

### Added

- Extensions can now be installed from a GitHub repository folder URL (e.g. `https://github.com/{owner}/{repo}/tree/{ref}/{path}`), in addition to gist URLs.
- The agent can now edit GitHub Actions workflow files (`.github/workflows/`) directly using its OAuth token, without requiring separate local Git credentials or the `gh` CLI.

### Changed

- Workflow tool calls (such as renaming sessions, running SQL queries, storing memory, and navigating) are now visible in the conversation timeline instead of being hidden, so you can see more of what the agent is doing.

### Fixed

- Clicking the plan.md filename link in a Create/Edit tool-call card now opens the Plan tab instead of doing nothing.
- Decision prompts (questions, plans, permission requests) no longer steal focus when they appear, preventing accidental option selection or dismissal while typing.
- Fixed a floating "Loading conversation…" label that was incorrectly visible while pull request comments were loading; the text is now hidden visually but still announced to screen readers.
- Model picker tooltip now correctly shows context window size and pricing details when connected to a cloud session.

## v0.2.16

### Added

- Sessions created by another session are now shown nested under their parent session in the sidebar.

### Changed

- Automation runs no longer flicker as placeholder sessions in the sidebar. Starting a run now immediately shows a 'Preparing automation' progress state. The 'Open session' button is promoted to a primary action in the run view. The Automations sidebar item now shows green/red counts of succeeded and failed runs instead of a single status dot.
- The pull request detail view in My Work now displays branch labels with an arrow instead of verbose merge text, and the split-pane view now shows the PR title, status badge, and labels in a compact inline row.

### Fixed

- "Always allow for this project" permission approvals now persist correctly across sessions when using git worktrees — the approval dialog no longer re-prompts on every new worktree-backed session.
- Fixed EGL_BAD_PARAMETER crashes on Wayland systems (Arch, Fedora 42) when launching the Linux AppImage
- Fixed the "Last commit" diff scope incorrectly showing an empty "No changes to compare" state and a nonsense branch label when the tip commit had changes.
- The context window size shown in the workspace header now displays the correct default tier value instead of the maximum long-context window. AI credit usage is also preserved when resuming a previous session.

## v0.2.15

### Changed

- Branch (in-place) workspace sessions now create pull requests in-place by default instead of redirecting the agent to spawn a parallel worktree session. Picking a branch workspace is treated as the signal that work belongs in the local clone, and repo-specific guidance in AGENTS.md / CLAUDE.md takes precedence over the app's general advice. The `create_pull_request` soft gate that previously refused on branch workspaces without `allow_in_place: true` has been removed.

### Fixed

- Reduced UI lag in the system tray menu during workspace switching and streaming

## v0.2.14

### Added

- Added a copy button to the markdown editor toolbar so you can copy the full document contents to your clipboard without manually selecting all the text.
- The app now prompts you to review and trust a repository's `.github/github-app.yml` configuration file before applying any of its customizations (scripts, system-prompt injections, or automation settings). The conversation input is blocked until you approve or dismiss, and you can review or revoke trust at any time from the project settings.
- The rubber-duck agent is now enabled by default for all users, providing constructive feedback on code and designs via the /rubber-duck slash command.

### Changed

- Exporting a reply as a secret gist no longer shows a success toast — the browser opens the gist automatically and the URL is copied to your clipboard.
- Improved the MCP Servers settings page with a unified Add server button, a searchable popular servers grid with text highlighting, and a better empty state with actionable guidance.
- Reordered settings for easier access — Scripts now appears higher in Project Settings, and Default model now appears higher in General Settings.
- The Status filter in the filter bar now supports multi-select, letting you view open and closed items at the same time.

### Fixed

- Expanded sidebar project groups with no sessions now show a 'No sessions yet' label instead of appearing blank.
- Fixed spurious "git-lfs is not installed" errors when creating worktree sessions for repositories that use Git LFS, even with git-lfs installed and working in your terminal.
- Fixed the keyboard shortcuts dialog so the "Current view" tab (previously "Contextual") only shows shortcuts specific to the active view, hides the tab selector entirely when no view-specific shortcuts exist, and scrolls to the top when switching tabs
- Loading spinners now rotate around their own center instead of an offset point.
- On macOS, the bash tool in agent sessions now correctly inherits your login shell's PATH, so tools installed via Homebrew, fnm, nvm, and similar managers no longer report "command not found".
- Slash commands (such as /chronicle) now show their short command text in the conversation timeline instead of the full verbose system prompt.
- The Changes toolbar no longer shows a branch sync button for folder workspaces that have no local git context.

## v0.2.13

### Added

- Added experimental Voice dictation that lets you capture speech locally and insert transcripts into the composer using a configurable shortcut, with support for push-to-talk or toggle mode, microphone device selection, and local transcription model management.

### Changed

- In workspace sessions, Cmd+T (Ctrl+T on Windows/Linux) now opens the add-tab palette for the right panel instead of creating a new chat session.
- Inline review threads the agent skipped (e.g. when several comments arrive at once and the agent collapses them into a single reply) now show an "Unanswered" badge instead of the alarming "Error" badge. The "Error" label is reserved for true failures where a reply was produced but didn't stick. The inline review prompt also now explicitly tells the agent that each thread in a batch needs its own reply_to_comment call.
- Skill invocations (e.g. /e2e-test-author, /design-foundations) now appear as a labeled card pill in the conversation instead of showing the raw prompt text.
- The branch sync indicator now shows 'Behind origin/`<base>` (N↓) · Update branch' when your branch is behind its PR base, making it easier to distinguish this case from being diverged from your own remote.
- The macOS Help menu now has working links to Documentation, What's New, Automations, MCP Servers, and Skills resources, and menu items have been reorganized and relabeled for clarity.
- Workspaces now silently auto-sync to their server branch when it's safe to do so. PR review workspaces fast-forward when the local tree is clean and there are no unpushed commits; author workspaces fast-forward or, when there are clean unpushed commits and `merge-tree` predicts no conflicts, auto-merge upstream into the local branch. Anything riskier (dirty tree, predicted conflicts) keeps today's manual "Sync" / "Resolve conflicts" affordance.

### Fixed

- Clicking a session or action in the system tray menu now reliably brings the app to the foreground on macOS.
- Filter queries using GitHub's comma-list shorthand (e.g. `repo:a/b,c/d`, `label:bug,docs`) now parse into separate filter pill values instead of a single literal value with embedded commas.
- Fixed crash when editing certain MCP servers in Settings and corrected server type badge display
- Help menu items (Keyboard Shortcuts, Share Feedback, Run Health Check, Show Home Tips Again, Credits, Manage Copilot Subscription) are now correctly disabled and grayed out during onboarding instead of appearing active but doing nothing when clicked.
- Pasting a full GitHub URL (e.g. an issue or PR link) into the Add GitHub Repository field now correctly resolves to the repository instead of returning no results.
- Pasting a GitHub repository URL into the quick-open dialog now correctly finds and shows the matching repository.
- Selecting multiple values in a filter pill (e.g. Author, Assignee) now correctly matches any of the selected values instead of silently returning no results.
- The session list now only includes sessions that were directly created by the CLI.

## v0.2.12

### Added

- Added a Comments filter pill to My work for filtering by total comment count. Pick an operator (greater than, at least, less than, at most, exactly, or between) and enter a number.
- Added a copy-to-clipboard button to the pasted text preview dialog, and made the text selectable so content can be copied via standard text selection.
- Added a hidden minigame to the home screen — find the secret platform to start an infinite jumping adventure with power-ups, hazards, and a persistent high score.
- Added a native system tray menu with live session status, PR checks and review info, badge notifications for sessions needing attention, quick actions to create sessions and chats, and a Settings toggle to show or hide the tray icon.
- Added a terminal font picker in Settings that lists your installed fonts, previews each in its own typeface, and applies your selection to the embedded terminal.
- Right-clicking a pull request or issue reference in a conversation now shows a context menu with a "Copy link" option to quickly copy the GitHub URL.

### Changed

- Error screens now show a plain text recovery UI instead of an illustration.
- Project color picker in the repository context menu now displays as a compact 4x2 grid of color tiles, making it faster to scan and select. Orange has been added as a new color option.

### Fixed

- Avatar fallback initials no longer overflow for multi-word names — they are now capped at two letters.
- Fixed a spurious "Error" badge appearing on inline review comment threads after the agent successfully replied to a review comment.
- PR and issue badges now correctly respect the 'Use a pointer cursor over buttons and links' accessibility setting instead of always showing a pointer cursor.

## v0.2.11

### Added

- Added a Conversation timeline toggle in Settings > General, letting you enable a timeline scrubber and bookmark controls for quickly navigating long conversations.
- Added Toolbox in Foundry to the popular MCP servers list in Settings, making it easy to connect a Microsoft Foundry-hosted toolbox endpoint without manual configuration.

### Changed

- Account usage in Settings now shows AI credits terminology, contextual Manage budget and Upgrade plan links, and updated overage copy for users on usage-based billing plans.
- The copy button next to the PR or issue number now copies the full GitHub URL instead of just the bare number.
- Users on usage-based billing plans now see AI credit quota labels, accurate quota error messages, and session AI-credit spend in the composer gauge and sidebar.

### Fixed

- Emoji reactions and the approve/request-changes badge are now shown on PR review summary comments in the pull request view.
- Fixed filter pills (Author, Assignees, etc.) appearing to return no results when typing — items were rendered but hidden behind an invisible block.
- Fixed scroll position drifting off the viewport in the pull request diff view when inline review threads grow taller (e.g., when a new reply is added to a review thread).
- Pasting a closed or merged pull request URL into the workspace creation dialog now correctly finds and shows the pull request.

## v0.2.10

### Changed

- Merging a pull request now updates the UI immediately with a pulsing "Finalizing merge…" indicator, rather than waiting for the full server round-trip to complete.
- Model picker now groups models by capability tier (Versatile, Powerful, Lightweight), shows recently used models, and adds an Unavailable section for policy-gated models. Anthropic model labels no longer include the redundant "Claude" prefix.

### Fixed

- Fixed the diff view jumping or shifting when the agent edits files while you are scrolling through changes.
- Slash-command menu on the home screen no longer appears behind the logo, making its options readable.

## v0.2.9

### Added

- Branch-mode scheduled workflows now bind to a dedicated branch workspace pinned at first run, with a workflow icon in the sidebar for workflow-owned workspaces. Project-less workflows run as general chat sessions, and the sidebar filter menu gains a "Hide workflow sessions" toggle.
- New /chronicle slash commands let you view session history, generate standup summaries, search past activity, and get workflow improvement tips directly from the chat input.
- Session automations (scheduled wake-ups and recurring prompts) are now supported in workspace sessions, in addition to general chat sessions.

### Changed

- Multiple workspace package scripts can now run at the same time. The Scripts menu shows running scripts first with per-script stop and log controls, and a Stop all option separates active scripts from idle ones.

### Fixed

- Clicking the find button in the markdown file toolbar now opens the find overlay and focuses the search input, matching the behavior of the Command-F keyboard shortcut.
- Fixed a bug where expanding a full file in the diff view after a prior partial expansion could leave some rows displaying stale line numbers and text from other lines.
- Fixed an issue where browser previews could become unresponsive after being hidden or minimized in the background.
- Fixed an issue where the agent could get stuck in a loop replying to the same inline review comment multiple times instead of moving on.
- Spellcheck is now disabled in comment fields and search inputs, removing false-positive red underlines on code, file paths, and identifiers.
- Syntax highlighting now works correctly for .mjs, .cjs, .mts, and .cts files in the file view.
- Terminal processes (dev servers, scripts) are now properly stopped when a workspace is deleted or archived, preventing orphaned background processes from continuing to run.
- The model selected in the draft composer is now consistently used when starting a new session, including from the command palette and other workspace creation paths.
- When automatic feedback submission fails, the feedback form now offers a prefilled GitHub issue URL as a fallback instead of timing out silently.

## v0.2.8

### Added

- Scheduled workflows now bind to a dedicated workspace (worktree by default). Successive runs reuse the same workspace, and the workflow creation/edit dialog includes a workspace type selector matching the regular session flow.
- Workspace files panel now offers a three-scope dropdown: "All" (working tree vs base), "Branch" (HEAD vs base), and "Uncommitted" (working tree vs HEAD). "All" is the new smart default for git-backed workspaces. Empty states for each scope offer a one-click switch when another scope has changes.

### Changed

- Improved keyboard and screen-reader accessibility on the onboarding theme step: focus now returns to the color-family filter button when its menu closes, and selecting themes via search or the "Feeling lucky" button announces results to screen readers.
- Renamed the "Branch" file scope option to "Committed" in the workspace Files panel dropdown, so it pairs clearly with "Uncommitted".
- The Settings "Add account" flow now uses the device-code authentication experience, matching the sign-in flow for both GitHub.com and GitHub Enterprise Server accounts.

### Fixed

- Browser tabs opened by the agent now correctly appear as shared in the UI.
- Chat sessions now show their title in the back/forward navigation history menu instead of raw URLs or duplicate "Chat" entries.
- Fixed a bug where the model picker displayed one model (e.g. Claude Opus 4.6) but sessions were started with a different model when no model had been explicitly selected or after using "Reset to recommended".
- Fixed a false "Session appears to have been interrupted" banner appearing on app restart for sessions that had ended cleanly.
- Fixed a keychain timeout error on macOS when interacting with the Keychain Allow/Always Allow prompt during sign-in. The timeout has been raised from 5s to 30s to accommodate user interaction with the dialog.
- Fixed a regression syncing the model picker between home and pending sessions.
- Fixed an infinite session recreation loop on startup that could silently replace conversation history with empty sessions when resuming sessions failed.
- Fixed an issue where session resume could fail due to a CLI ping response deserialization mismatch.
- Fixed an issue where the My Work filter preview would re-run aggressively while the autocomplete dropdown was open, causing the list to refilter underneath it.
- Fixed an issue where typing `- ` in the message editor would immediately convert to a list, preventing users from creating task-list items with `- [ ]`.
- Fixed branch label truncation in the workspace branch popover so both the session branch and parent branch shrink proportionally when space is limited, preventing the session branch from being crushed to a sliver.
- Fixed browser preview misalignment in the chat canvas area after the panel finishes animating open
- Fixed diff not refreshing after file edits in branch workspaces on the default branch.
- Fixed emoji shortcode picker not opening when typing a bare `:` in the live markdown editor
- Fixed GHE/Proxima user avatars expiring and falling back to initials by refreshing the stored avatar URL on every connection.
- Fixed incorrect inline review thread statuses where threads could be mislabeled as Error or Answered and status badges could disappear after a page reload.
- Fixed markdown canvas briefly showing a loading spinner when unrelated UI updates occurred (e.g., typing in the composer, browser tab edits).
- Fixed misalignment of the "3. Suggest changes" number in the exit plan prompt.
- Fixed Mona logo anchoring on the home screen when using the rich text composer.
- Fixed Session Rename not triggering reliably
- Fixed silent workspace creation failures on large repositories where git initialization could exceed the previous timeout, causing kickoff prompts to be dropped with no error feedback
- Fixed the canvas markdown editor flashing a loading spinner multiple times during chat session startup.
- Fixed the floating markdown toolbar link button sometimes appearing to do nothing when clicked
- Fixed the integrated browser preview remaining overlaid on the app UI after archiving a session that had it open.
- Git operations no longer override `core.sshCommand`, fixing broken SSH authentication for users with custom SSH setups such as SSH certificate wrappers, 1Password SSH agent, and similar tools.
- Improved keyboard and screen reader accessibility for toggle switches in Settings, including proper focus indicators and correct announcement behavior.
- Improved screen reader navigation across the app shell with proper landmarks and heading hierarchy: the sidebar, main content area, view headers, and key panels now expose semantic landmark elements with accessible names, and each view declares an `<h1>` so assistive technology users can orient themselves and jump between sections.
- Improved screen reader support on the onboarding theme, repositories, enterprise URL, and authorize steps: each step now exposes its title as a visually-hidden heading that receives focus on mount, so assistive technology announces the new step on navigation.
- On macOS, Ctrl+A in the rich composer now correctly moves the caret to the start of the line instead of selecting all text.
- Recent pull requests and issues now populate immediately when opening the "Create from…" dialog on a GitHub-backed repository, instead of appearing empty until a search query is typed.
- Screen readers now announce onboarding setup progress messages as they appear during the final setup step.
- The "Create From" dialog no longer surfaces archived sessions as existing workspaces, and selecting a branch always creates a new workspace instead of navigating to an existing one.
- The /agent-merge slash command now correctly enables the agent-merge loop, preventing work from stalling on wait states like pending CI or awaiting review.
- Traffic lights no longer dim when focus moves to the browser preview on macOS

## v0.2.7

### Added

- Added a "Pause all sessions" command palette action that suspends every running session at once, enabling clean restarts without triggering interrupted-session banners when resuming.
- Added keyboard shortcuts for adding comments on plan text, with support for rebinding via the command palette.
- Added OAuth Client ID field to the remote MCP server configuration form, and added Slack as a popular MCP server preset.
- Canvas markdown editor now shows a floating formatting toolbar when text is selected, making inline formatting actions available right where you're working.
- Emoji shortcode picker in the message composer: type `:` to search and insert GitHub emoji shortcodes (e.g. `:rocket:` → 🚀). Shortcodes are rendered as emoji while editing and preserved as `:shortcode:` in the exported markdown.
- Git is bundled with the app under a staff-only experiment, paving the way for users to no longer need git installed on their system.
- Health check view now shows a Database section with schema version, latest supported version, and database file path (with copy button)
- Rich Markdown editors now support table editing with row and column insertion, deletion, and column alignment controls.
- Sidebar workspace hover previews now show when a PR has auto-merge or agent merge enabled.

### Changed

- GitHub Enterprise Server onboarding now uses the device-code authentication flow, matching the GitHub.com experience.
- Improved markdown list editing in the rich composer: nested lists now render correctly, indent/outdent actions are available via toolbar buttons and Tab/Shift+Tab (or Cmd/Ctrl+[/]) when the cursor is in a list item, and raw markdown editing mode uses a monospace font.
- Plan review now shows a single unified toolbar when selecting text, combining the comment action and formatting options in one place.
- The artifact file picker now starts collapsed by default when opening a markdown editor from the chat canvas panel, keeping the editor focused on the new document.

### Fixed

- Anchor navigation in the integrated browser now works correctly without disrupting the current page view.
- Cross-session messages (send_session_message / send_chat_message) are now reliably delivered even when the target workspace session is not currently active, instead of silently failing while reporting success.
- File tree folders can now be manually collapsed even when they contain the currently selected file
- Fixed a Linux-only bug where temporary files created during PR comment replies would appear in the repository root and show up in diffs.
- Fixed an issue where clicking "New session" on a pull request or issue could create duplicate workspaces in the sidebar.
- Fixed an issue where creating a new session for a repository that was still cloning would silently create the session in a different, already-cloned repository instead.
- Fixed an issue where navigating away while a merge or review drawer was open would leave the backdrop stuck over the app.
- Fixed an issue where plan canvas comments would disappear the first time a user attached one during exit-plan review.
- Fixed an issue where the model could repeatedly call the session rename tool instead of continuing with the user's task.
- Fixed browser preview layout on Linux where the preview appeared as the bottom half of the window instead of in the right panel.
- Fixed the inline review reply loop and duplicate agent replies that could occur when multiple comments were posted on the same thread in quick succession.
- Improved canvas markdown editor performance during window resize.
- Improved error guidance when app update signature verification fails — users now see a clear message with a link to download and reinstall the latest release.
- Inline review comments from agent reviews no longer get permanently stuck showing an "Investigating" badge.
- PR review comments can now be added to deleted lines (shown in red) in the diff view, not just added or context lines.
- Restored undo/redo (Cmd+Z / Ctrl+Z) functionality in the composer, and fixed an issue where focus could be unexpectedly pulled back into the composer textarea.
- Screen readers now announce the Welcome page heading immediately when the onboarding step appears.
- Status updates during the app authorization flow (code copied, browser opened, waiting for authorization, timeout hint) are now announced to screen readers.

## v0.2.6

### Added

- Added a "Share as secret gist" button to the assistant message hover toolbar, allowing you to save a reply as a secret gist with one click. On success, the gist URL is copied to your clipboard and opened in the browser.
- Multi-select and bulk actions on the My work table — select multiple PRs or issues and act on them all at once via the command palette
- Repository clone deep links (`gh://clone/owner/repo` and `gh://github.com/owner/repo`) now open Quick Open prefilled with the repository URL, routing you into the existing clone/add repository flow.
- Visual Studio installations are now detected and available in the "Open in" IDE list on Windows.

### Changed

- In branch (in-place) workspaces, the agent now routes PR creation to a new worktree-backed session by default instead of opening a PR directly from the local clone. Users can still create a PR from the current session by explicitly asking (e.g. "open the PR from this branch").
- Moved the file folder picker button and tree to the left side of the file view, next to the file path.
- The agent-merge feature now re-checks CI and pull request status every 10 minutes by default, down from 30 minutes, so the agent responds more promptly after CI finishes.
- The command palette now animates smoothly on open, scaling and fading in instead of appearing abruptly.
- The folder tree is now the permanent file navigation experience for workspace files. The experimental settings toggle to disable it has been removed.
- Updated onboarding discovery cards to better clarify that sessions run in their own worktree and that pull requests are created manually when you're ready.

### Fixed

- Added `read:org` scope to OAuth token requests, fixing `gh pr edit` and other org-scoped operations hanging for ~3 minutes before timing out
- Arrow keys now move the cursor correctly when renaming a file inline, instead of being intercepted by tree navigation.
- Bold and italic toolbar formatting in the Markdown editor now visually appears in the editor surface as expected.
- Chart canvases now update live when the agent edits the backing artifact, instead of showing stale content.
- Clicking an artifact pill in group view now navigates to the correct session before opening the artifact.
- Comments and replies on diff lines no longer interrupt the agent mid-task — they are now queued and delivered after the current agent turn completes.
- File viewer (Cmd-P) now refreshes automatically when the underlying file is updated by a tool or other change, instead of showing stale content.
- Fixed a bug where the agent's reply-to-review-comment tool could send duplicate replies to the same review thread in a loop.
- Fixed an issue where editing a saved workflow prompt that starts with a slash command would immediately show the slash suggestions popup, obscuring the edit form.
- Fixed an issue where formatting in the markdown editor could trigger an unnecessary loading spinner during autosave
- Fixed an issue where the diff view would get stuck in an outdated state when a comment composer was opened but abandoned without entering any content
- Fixed broken images in pull request bodies and comments that appeared as broken placeholders in the app.
- Fixed file sort order in the changed-files sidebar to match github.com when directory names share a prefix.
- Fixed markdown editors in the right panel flickering back to a loading state when the agent modified files.
- Fixed Share Feedback from the macOS Help menu not working when the sidebar was collapsed.
- Fixed the agent `create_session` tool failing to create sessions in folder-backed projects. It now creates a folder workspace instead of attempting a git worktree against a non-git directory.
- Forking a pinned session now keeps the fork pinned in the sidebar automatically.
- Markdown images in the PR view now render at their intrinsic size and scale down proportionally when the panel is narrower than the image.
- Merge assistance now correctly handles stacked PRs whose base branch has been auto-retargeted by GitHub, avoiding stale base branch data during merges.
- Pasting a PR URL into Cmd-K for a repository not yet connected to the app now correctly opens that PR after the repository is cloned, instead of falling back to a generic draft session.
- PR check run rows now open the GitHub PR checks page for that run, instead of the provider's external details URL
- Queued messages panel no longer expands wider than the composer when messages contain long content
- Reduced flickering and blank states when switching between Repository and Artifacts in the file-tab folder picker.
- Reduced UI lag when switching between sessions with multiple sessions open
- Session references in markdown now correctly resolve and navigate to the referenced session, including when the session is known through workspace state.
- The file tree filter now stays visible while scrolling through long file lists, so you no longer need to scroll back to the top to filter the tree.
- Windows installers now clean up legacy installs, removing stale shortcuts and registry entries that could cause the old app to launch unexpectedly.
- Workflow prompts now support multi-line input using the Enter key.
- Workflow sessions are now correctly scoped to their project's account, preventing GitHub Enterprise repositories from inheriting the wrong host (github.com) when running project workflows.

## v0.2.5

### Added

- Workflow schedules now support quarter-hour start times (e.g. 12:15 AM), giving more flexibility when configuring daily and weekly automations.

### Changed

- Composer status pills are now hidden while prompt or widget takeover surfaces are active, keeping the focus on the current decision. Pending-decision row numbers also stay aligned when choices wrap to multiple lines.
- Improved accessibility across onboarding, including better keyboard navigation, focus rings, and screen reader support for theme selection, as well as clearer repository-selection semantics.

### Fixed

- App auto-update now retries failed authenticated requests anonymously, fixing update failures for users whose GitHub token is blocked by SAML/SSO enforcement.
- Fixed an issue where workflow creation could get stuck on clean installs due to the model picker showing a default model that wasn't recognized by the workflow dialog.
- Fixed focus ring rendering issues on home composer buttons — including clipping, z-order, WebKit ghost outlines, and pixel misalignments.
- Fixed sidebar navigation snapping back to the active chat when clicking Workflows or other sidebar items while the quick chat composer was focused.
- Fixed the composer send button visibly shifting position when switching between sessions.
- Follow-up messages submitted in the composer while a session is starting are now queued and shown immediately, instead of being blocked until the session is ready.
- In-place (non-worktree) sessions now stay on the current branch by default. The agent will no longer create new branches, switch branches, or commit without being explicitly asked to do so.
- Long branch names in the home screen branch picker no longer overflow their container.
- Nested lists in the markdown editor now render with correct indentation.
- Nested markdown lists now render with correct indentation.
- Restored bottom spacing and muted backdrop on the draft session composer so the project and branch pickers are visually grouped with the composer card.
- Restored live git clone progress updates (e.g. "Receiving objects: 42%") in the workspace cloning indicator
- Session creation no longer fails when a stale git lock file is present — the lock file is now automatically removed and the operation retried.
- The My Work inbox filter panel now remembers whether it was open when navigating away and back.

## v0.2.4

### Added

- Queued follow-up messages are now available by default during active sessions, allowing users to queue prompts while a response is in progress.
- Skills now appear as slash commands in the Quick chat composer, matching the behavior already available in Home and draft workspaces.

### Changed

- Consecutive tool calls are now grouped into a single collapsible panel with a natural-language summary (e.g. "Edited foo.ts and 3 other tool calls"), reducing visual noise in the conversation timeline. The panel shows a live spinner while tools are running, auto-opens during active work, and auto-closes when complete.
- PR number labels now display as "PR #123" instead of bare "#123" in the workspace PR tab and composer PR pill, avoiding potential confusion with issue references.

### Fixed

- Fixed blurry app icon on Windows at all DPI scales
- Fixed fullscreen toggle appearing on the wrong side in split panel layouts
- Restored spinner animation for in-progress todos in the Plan tab
- Fixed sidebar navigation snapping back to the active quick chat when clicking another section (e.g. Workflows) while the chat composer was focused
- Quick chats with unsent composer drafts are no longer discarded when navigating away from the chats view, so typed text isn't lost when switching to another sidebar section

## v0.2.3

### Added

- Right-click context menu (New session / View session, Quick chat, Copy link) is now available in the My Work inbox list view, matching the existing context menu in the table view.
- Session automations are now available as an opt-in experiment in Experimental settings, letting you repeat prompts on a schedule.
- Skills now appear in the slash command picker on the Home screen and in draft workspaces, so you can invoke `/skill-name` before starting a session.

### Changed

- Adding a GitHub repository now opens the command palette repo picker instead of the older dialog.
- The feedback form now shows a notice that submissions will be posted as public GitHub issues, and the submit button is labeled "Share feedback".
- The folder view is now available by default when viewing individual files, and the Changes panel no longer shows an "All files" scope.

### Fixed

- Bot account names (e.g. `github-actions[bot]`) are now displayed without the `[bot]` suffix in issue/PR rows, author cells, assignee avatars, search cards, and other UI surfaces.
- Draft sessions no longer show incorrect setup or worktree state before a prompt is submitted. A loading indicator is shown while a repo is cloning, and the project picker is now available in the draft composer footer.
- Feedback drafts are now preserved when accidentally dismissing the feedback popover (e.g. outside click, Escape, or sidebar collapse), so you no longer lose what you've typed.
- Fixed an issue where the find-in-file search window could render outside the app window when opened near the right edge of the screen.
- Fixed worktree creation timing out with "Timed out fetching the base branch" on large repositories by streaming fetch progress with an idle timeout instead of a fixed wall-clock limit.
- Recent sessions header now shows correctly in the sidebar when no sessions exist yet
- Skill files and MCP configs are now correctly rediscovered when resuming a session, fixing a bug where they were silently lost on resume.
- The Changes pill label in the composer now stays visible at medium session widths, making the diff entry point easier to find.

## v0.2.2

### Added

- Added a context menu to folder tree file rows with options to open the file in a new tab and copy its absolute path.
- Added a folder tree for navigating workspace files, with stable toolbar controls when switching files, search support for markdown files, and automatic reveal of the active file when the tree opens.
- Added column visibility controls to the My Work table view, letting you show or hide individual columns from a new Columns submenu. Reset options for column widths, order, and visibility are now grouped under a Reset submenu.
- Agents can now share and interact with the integrated browser preview — navigating pages, reading content, taking screenshots, and performing clicks and input — when the browser agent tools experiment is enabled.
- Canvas and browser tabs in the chat panel can now be split side by side
- The folder tree view for file navigation is now available as an opt-in experiment in Settings for all users.
- The slash command palette now shows argument autocomplete — enum-argument commands (like `/remote`, `/collect-debug-logs`, `/skills`) keep the palette open with allowed values after you type a space, while freeform-argument commands show a ghost-text hint describing what to type.

### Changed

- Added subtle vertical dividers between right panel tabs for easier visual distinction.
- Clicking an author or assignee avatar in the My Work inbox now opens that user's GitHub profile in your browser.
- Improved accessibility of the repository connection onboarding flow for screen reader and voice control users.
- Polished My work views and table interactions: the new view button now shows a 'New view' tooltip, the reset button is renamed from 'Clear' to 'Reset', deleting a custom view now shows a confirmation dialog with a 'Don't ask again' option, right-clicking an avatar in the inbox table now correctly opens the row context menu, and a separator was added above 'Copy link' in the row context menu.
- Queued follow-up prompts now use a consistent icon across both the submit button (when holding Cmd/Ctrl) and the queued-message pill.
- Redesigned the home screen as a discovery surface — surfaces inbox previews and contextual feature prompts to help you understand what to do next.
- Refined the My work inbox: restyled the filter editor as an inset card, added a split Save menu with "Save to this view" and "Save as new view" options, renamed "Reset to default" to "Clear", added right-click context menus on inbox tabs (Edit, Duplicate, Delete) and on table rows with a new "Quick chat" option to start a chat about the selected pull request or issue.
- Renamed the "View inbox" button to "View all" in the Up next section of the home screen.
- Revamped the default inbox sections: replaced "Needs my attention" with "Active" (issues and PRs assigned to you, plus PRs you authored) and "Review requests" (PRs where you or a team you're on is requested as a reviewer), and fixed the "Done" section so it no longer shows closed-unmerged pull requests.
- Reworked the My work filter editor with two distinct modes: a quick-filter mode (funnel toggle) for query-only edits with an inline Undo button and save/revert menu, and an edit mode for renaming a view and resetting it to its defaults.
- Right-panel tab close button now appears in the leading icon slot instead of as a right-side overlay, providing a more consistent interaction target.
- Sidebar badges and state pills for ready-to-merge and completed workspaces now use green success styling.
- Submitting a prompt on the home page without selecting a project now starts a quick chat instead of silently doing nothing.
- The "new updates" banner in the My work inbox is now displayed as a full-width strip flush against the filter bar, making it easier to spot when new items are available.
- The My Work inbox now remembers your last active tab and returns you to it on next load.

### Fixed

- Arrow keys now move the cursor correctly inside the new workspace search input instead of switching between source tabs.
- Browser preview pages no longer have unexpected DOM mutations (color-scheme attributes, injected style tags, or matchMedia overrides) applied by the app.
- Command palette "Set thinking effort" action now works correctly when no active session has started yet
- Discarding a draft session now shows a dedicated confirmation dialog with appropriate copy, instead of the generic delete dialog.
- Discovery cards on the home page are now automatically dismissed for items completed during onboarding, so already-configured features no longer appear as suggestions after setup.
- File attachment icons in chat messages now match the size used in attachment chips
- Fixed a crash that could occur when loading pull request checks for PRs with large check result pages
- Fixed a crash that could occur when loading pull request details with deeply nested check contexts.
- Fixed a crash that could occur when refreshing PR details with a large number of status checks.
- Fixed a gap between the sidebar and content area when using zoom levels above 1x.
- Fixed an error that could appear in the document navigator when opening files in ephemeral markdown canvases.
- Fixed an issue where adding an empty GitHub repository could cause the first feature branch pushed by a session to become the repo's default branch.
- Fixed an issue where attaching files to a chat could stop working after a draft session was converted into an active session.
- Fixed the add-tab menu alignment so it opens anchored to the trigger button edge instead of centering beneath it.
- Home screen discovery cards now correctly show actionable onboarding cards first, with tip cards as fallback, regardless of onboarding completion status.
- MCP tool calls now display with the correct server label and icon (e.g. "GitHub · Search code") instead of a raw slug like "Github Mcp Server · Search Code".
- Pull requests no longer appear as ready to merge when GitHub's merge requirements are not yet satisfied.
- Selecting a file in the Changes panel's All files tree now keeps the selected row highlighted while its content is displayed.
- Split controls now appear in a pane whenever any tab in that pane can be split, instead of being hidden when the active tab is pinned or otherwise unsplittable.

## v0.2.1

### Added

- Added `/skills reload` slash command in the composer palette to reload skills mid-session, with an inline transcript notice showing the updated skill count.
- Added a hover-to-reveal copy button to inbox item links
- Added an onboarding step for Business, Enterprise, and GHES users that detects when required Copilot preview features are not enabled and guides them to enable the necessary settings.
- Live progress is now shown while cloning a GitHub repository, with per-stage status (receiving objects, resolving deltas) and percentages streamed from git.
- Section editor qualifiers now support comma-separated multi-values (e.g. `repo:a,b,c`, `label:bug,docs`). Typing a comma after a value reopens the autocomplete with already-selected options filtered out.

### Changed

- My Work inbox filter tabs can now be reordered by dragging, and the "All" tab appears first by default.
- The "Archive sessions" button in the sidebar now shows the number of sessions that will be archived (e.g. "Archive 5 sessions" or "Archive 1 session").

### Fixed

- Browser preview theming now uses native OS appearance (macOS webview appearance, isolated Windows WebView2 profiles) instead of injecting scripts into the previewed page, preventing hydration mismatches in frameworks like Next.js. The theme toggle is hidden on Linux where native external theming is unsupported.
- Browser previews now retain their page state (URL, title, favicon) when switching panels or navigating away from a session.
- Fixed a bug where adding a new GitHub repository would briefly show the new workspace then redirect to the home page, hiding clone progress and any error dialogs.
- Fixed an issue on Windows where the app would become unresponsive to screen readers (NVDA) and voice control software after losing window focus.
- Fixed an issue on Windows where the browser preview could appear duplicated due to the native WebView2 surface being out of sync with the React placeholder.
- Fixed sidebar header controls overlapping main content at non-default zoom levels
- Fixed theme toggle not applying correctly in browser preview on Windows
- Fixed update error messages in Settings > General appearing as a second status line below the app version subtitle instead of replacing it
- Git error toasts for failed push, pull, and commit operations now show the actual git error message instead of the raw command arguments.
- Improved alignment and visual consistency across the Settings dialog: switch rows are now vertically centered; the account removal confirmation no longer shows a nested card or double border; MCP server action button spacing is consistent with the rest of the UI.
- Merge and auto-merge availability now correctly reflects GitHub's actual merge permissions, fixing cases where the merge button appeared disabled when it should have been enabled.

## v0.2.0

### Added

- Technical Preview for the GitHub app
