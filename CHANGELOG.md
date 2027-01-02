# Changelog

## [1.2.3] - 2027-01-02

### Fixed

- Requests / second could be passed over HTTP/2. A script that sent many requests at the same moment was
  counted once, and short requests after a large answer were not counted at all. Now each request counts.
  When more would arrive at once than one second allows, XEKUTE closes the connection and tells the AI to
  use HTTP/1.1.
- Large downloads of scripts over HTTP/2 were slowed down by the request limit.

## [1.2.2] - 2027-01-01

### Added

- The main agent can choose how hard a subagent thinks, from the effort levels that OpenRouter lists for its
  model. The card of the subagent shows the level.
- The main agent can pause a subagent and let it go on from its last finished step, also in a later message.

### Changed

- What a subagent asks comes one question at a time. The main agent answers it when it knows, and asks you
  in its own chat when it does not. The next subagent's question comes after that answer.
- A permission that a subagent needs is asked in the chat of the main agent too. Each prompt shows which
  subagent asks and how many more are waiting.
- Only the main agent pauses a subagent now, so its card and its chat have no button for that. Stop in the
  main chat still stops all of them.
- The chat of a subagent has its checklist in a box of its own, beside its context window.
- The goal of a checklist is its headline, at most 120 characters, and no longer looks like a task. The tab of a subagent has its name.

### Fixed

- The main agent could think that a working subagent had stopped. It is now told before each step which ones
  work, what they did last, and which have ended.
- New work for a subagent that you had stopped failed at once.
- A subagent that was stopped while it waited for an answer never ended.
- The main agent's short answers to a subagent got lost.
- A command kept running after the main agent had stopped its subagent.
- An address that you entered while a new browser page was still opening disappeared from the address bar.

## [1.2.1] - 2027-01-01

### Added

- File > New Window opens a second XEKUTE for another project, with its own agent, browser and
  terminals. It starts with your settings. When you open a project there that another window
  already has, that window comes to the front, and an empty new window closes.
- Draw on a page in the browser: the pencil in the address bar shows a pen, rectangle, oval,
  arrow, line and eraser under the page. Send puts a screenshot with your marks in the prompt.
  It shows what you see, and more when your marks go further up or down. Nothing is sent to the
  AI until you send the prompt.
- Make your own subagents by asking for one in the chat. XEKUTE designs one with one
  clear job, what it must not do, and only the tools it needs, and a box under the final message opens its settings: name, when to use it, instructions,
  tools and model. Subagents work in every project. The gear in Settings > Rules, Skills, Subagents
  opens them too. A subagent cannot use a tool that is off in its settings.
- Type @ in the prompt to tag a subagent, up to 5 in one prompt.
- A subagent does one task at a time. When the AI starts one that is still working, XEKUTE ignores
  the second call and tells the AI so. Subagents write their own checklist, as the main agent does.
- Resume also continues the subagents that stopped with the main agent, from where they were, also after
  a restart. One that you stopped yourself stays stopped.
- The chat of a subagent has no prompt, only Stop while it works. Ask the main agent to tell it
  something: it gets your message at once while its subagents work, and passes it on.
- A new chat opens with "What are we working on?" and buttons for context, commands and terminals.
- The bottom panel has a Settings tab after MCP, with the operating limits and request headers of the
  project.
- Requests / second is now a real limit. The browser, the AI, its subagents, commands and scripts share
  it, and XEKUTE holds them back whatever speed they ask for. Scanners that connect by themselves,
  such as nmap and nuclei, get half of it, one at a time. A script that goes around the limit too fast
  is stopped.
- Request headers: headers that a program wants on every request, such as X-Bug-Bounty. They go to
  hosts in scope only. A command without them does not start.
- Settings > Terminal > AI commands at once sets how many commands the AI can run at the same
  time in one chat, from 1 to 20. The others wait their turn.
- Settings > Project > Testing windows: when you start something after the testing hours are over,
  such as a prompt, a terminal command, a Repeater request or a page in the browser, XEKUTE says so
  and asks if you want to continue. It asks once each time the hours end. The hours stay those of
  the place where you typed them when you travel, and the AI is not told about them.
- What the AI did is kept in each project, in `.xekute/audit-log.json`: every tool it used, with the
  command or request, the checks it passed and how it ended.
- File menu: Open Recent, Close Project, Save All, Auto Save, Show in File Explorer and Exit.
  Auto Save saves a file a second after you stop typing, and leaves it alone when something
  else changed it.
- Edit menu: Find, Replace, Find in Project, Copy File Path, Encode / Decode Selection and Send
  Selection to Chat.
- Right-click selected text to encode or decode it (URL, Base64, HTML, hex, and JWT to read) or
  to send it to the chat. This works in files, the prompt, chats, terminals and the Interceptor.
- When the AI finishes, it can suggest what to send next. The suggestion shows in the empty prompt
  in place of the usual hint. Tab puts it in the prompt, where you can change it before you send it.
- Interceptor: Responses stops the answers of a site as well, so that you can read and change
  them before the browser gets them.
- Interceptor: Rules finds and replaces text in browser traffic as it passes, in the address and
  headers or the body of requests and responses. A rule can also add a header.
- History: a filter for text (in addresses, headers and bodies), method, status, type and
  parameters, and a WebSocket view with the messages that pages sent and received.
- Intruder: Stop, the time that is left, and settings for the most requests and the pause between
  them.

### Changed

- The steps of the AI read as a timeline: an icon for each, a thin line through them, and at the right
  the lines an edit changed, and the time of a command or how it failed.
- A subagent's card shows its name, with its model and state under it.
- New Agent is ignored while a new chat that nobody has written in is still open.
- File and chat tabs are calmer, short names are no longer cut, the open tab stays in view, and the path shows its
  folders. Icons choose between formatted and text for Markdown files.
- A tab that is dropped on the open file no longer writes its path into it.
- The agent's cursor shows on every site. It was missing where a site has strict security rules, where
  screenshots could fail too, and after each click that opened another page.
- A command in the chat opens what it printed. A failed one opens at its error, and test runs show how
  many tests passed or failed.
- A lost connection to the model shows each new attempt. When none works, Retry goes on with the same
  task, and its subagents with it.
- The chat shows when your answers are being taken in, and keeps the steps that you did not allow.
- Created and Edited in the chat open the lines that changed, ten at a time. A button there opens the
  file.
- The descriptions of the tools that every AI request carries take about 40% less room. XEKUTE still
  checks every limit itself, and a refused call now says what the limit is.
- The AI can use at most 5 subagents for one message. XEKUTE stops the 6th and tells the AI.
- A goal stays in its bar as you wrote it. XEKUTE's checks of the goal no longer show in the chat.
- Date and time fields open a calendar in XEKUTE's own style.
- The Interceptor, Repeater and Intruder look like the rest of XEKUTE. The three tools are tabs at
  the top, with Clear and History beside them. Inspector is an icon next to Rules.
- Requests and responses are coloured: methods and header names in blue, the status by its kind,
  and JSON, HTML, form fields and cookies as well. Payload positions stand out in yellow.
- Ctrl+F in an open file searches that file. Ctrl+Shift+F searches the project from anywhere.
- Closing the window asks first when files have unsaved changes.
- Requests that the Interceptor stops wait in a list until you forward or drop them. Before, only
  the newest was shown and each one went on by itself after 60 seconds. Turning Intercept off lets
  all of them go. Images, styles, scripts and fonts are recorded but no longer stopped.
- History goes back to the first request of the project instead of the latest 500.
- Intruder sends up to 1,000 requests in one attack, or up to 10,000 when you set it, instead of 25.
  Other tools keep working while it runs.
- The checklist is one flat list, and XEKUTE hands the AI one task at a time. The AI says what it
  did to finish a task, or why it failed, and gets the next one. A failed task is red, with the
  reason when you point at it. A task ticked without any work is sent back once. For many similar
  things, such as 150 challenges, each one is a task. The AI can add, move, replace and delete
  tasks at any time, and the run ends with the last one.
- The AI plans and checks its work more carefully, whatever the task is. It decides beforehand how
  the result will be checked, tests one claim at a time, looks at the real result instead of its
  own code, fixes what it finds and checks again, and tells you what it could not check.
- Workspace tabs: the cross is smaller and shows when the mouse is over the tab. The other tabs
  make room while you move one, so you no longer aim for the edge of another tab.

### Removed

- The built-in recon and analyst sub-agent roles. Every sub-agent now gets the same tools. The
  subagents you define yourself in Settings work as before.

### Fixed

- A subagent that ran several commands showed a new "Worked for" section after each one. One run is
  one section again, also when its tab is closed and opened.
- The AI could miss a button or field in an embedded frame of another site, such as a payment form, when
  the browser was in the background.
- Stop marks the main agent as stopped when it is reviewing a subagent's result, and a stopped
  subagent is marked once.
- Stop also ends the commands that a subagent started. They went on running.
- After Resume, or after a message while a subagent worked, the main agent could stay busy forever, and
  its answer could be missing from the chat.
- With a local model, only the last of several calls to the same tool in one reply was run.
- Sites opened for the first time on 1 January did not open in the browser, because their
  certificate had expired when it was made.
- After a year no https site would have opened in the browser, because the XEKUTE root certificate
  ran out. XEKUTE now makes a new one. A browser or phone of your own has to trust the new one.
- Asking which tools are installed, such as `command -v curl` or a loop over tool names, was refused
  for having no target. Starting one of those tools is checked as before.
- "Intercept responses" did nothing.
- A site could stop opening in the browser for good when its saved certificate and key did not
  belong together. XEKUTE now makes a new pair by itself.
- A stopped request now shows its body, and the body can be changed.
- Opening an entry of the history no longer replaces a request that is still waiting.

## [1.2.0] - 2026-12-30

### Changed

- You can use a browser page while the AI has it: click, type, and use the address bar. When you
  change something while the AI works, it gets that with a picture at its next step, and the chat
  shows "Observed browser". Nothing is sent when the AI is not working. The picture needs an
  OpenRouter model that accepts images.
- The AI clicks into fields and types key by key, and sends a form with its button.
- The browser has no prompt bar of its own any more. Tell the AI what to do in the chat, which
  also lists what it does on the page.
- The agent can use the tools of every MCP server you connect in the MCP tab, from your next
  message on. No skill has to list them. The target of each call is checked against the scope,
  and you are asked when the call does not show one. The agent is told which servers are
  connected, and a message waits up to 20 seconds for one that is still connecting.
- An MCP server you connected connects by itself from then on: after a restart, and when its
  machine comes back, such as a Kali VM that starts later. Disconnect it to stop that. If its
  entry in mcp.json changes, it waits for you to connect it again.
- MCP servers that are started with npx or another .cmd script work on Windows, and a server
  that ended starts again when it is needed.
- The page no longer goes blank when XEKUTE loses the focus, for example while you take a
  screenshot.
- Text typed after you remove a picked "/" command is no longer yellow, and "/" opens the list
  again.
- Picking a second "/" command replaces the first one instead of leaving it in the text.
- An unknown "/" command keeps what you typed, and a message can start with a path such as
  /api/users.
- The "/" list closes when you click somewhere else.
- A tab that the AI controls has the moving blue and red outline of the AI search bar.
- When the bottom panel is too narrow for its buttons, Output, Terminal, Ports and MCP move into
  its "..." menu instead of lying under the buttons. A click on the name of the open one lists
  them too.
- The search box in the settings keeps its height when you make the bottom panel taller.

### Added

- The bottom panel has tabs: Output, Terminal, Ports and MCP.
  - Output lists what the agent, the capture proxy, MCP servers and XEKUTE do, and what was
    blocked for being outside the scope. It is not saved to disk.
  - Ports lists what your terminals, the agent and XEKUTE listen on and whether other computers
    can reach it. Open or copy a port from there, or stop its program with the cross. With "All
    programs" that works for other programs too, but not for those of Windows. A server that was
    started in the background is listed as well, also after its terminal or XEKUTE was closed.
  - MCP lists your MCP servers with their status, tools and errors. Connect or disconnect them
    there.
- A web link in a reply opens in a new tab of the browser. Before, a click did nothing.
- The agent is told when you stop a port or one of its commands, so it does not take that for a
  crash or start it again.
- The terminal has buttons to split it and to close it.
- Ask the AI about "the current browser tab" or "the tab with YouTube open". It looks the tab up
  in the app's own list, asks you which one when several match, and knows when you have no
  browser tab on screen or none open.
- When the AI wants to use a tab of yours, you choose: just look, let it control, or deny.

## [1.1.2] - 2026-12-29

### Changed

- Uninstalling XEKUTE now has the same window as the installer. It keeps your chats, settings
  and keys unless you choose to delete them too, and your project folders stay.
- It asks an open XEKUTE to close instead of ending it, removes nothing while another program
  uses its files, and warns when your own files are in the folder of XEKUTE.
- Uninstalling also removes downloaded updates, which stayed on the disk before.

## [1.1.1] - 2026-12-29

### Fixed

- The buttons in the installer of 1.1.0 did nothing when they were clicked with the mouse.
  Updates inside XEKUTE were not affected.

## [1.1.0] - 2026-12-29

### Changed

- A new installer that looks like XEKUTE: one window, one click, and the logo shows the
  progress. It updates an older version, asks an open XEKUTE to close instead of ending it,
  and says what is wrong when the disk is full, a file is blocked or the download is damaged.
- The installer never takes a folder with your own files in it. Before, removing XEKUTE from
  such a folder could also remove those files.

## [1.0.4] - 2026-12-29

### Fixed

- Install and Clear in the notifications did nothing with a real mouse click, because Windows took
  them for a part of the title bar.

## [1.0.3] - 2026-12-29

### Added

- The AI switch in the browser hands the page over for real. The agent is told which page it
  has, a bar under the address takes your instruction and shows what the agent is doing, and
  a page you take back is off limits for it.
- Chrome's developer tools beside or under the page: elements, console, network,
  application, sources and the rest (F12, or the browser's menu).
- Page source, find in page, zoom, print, save as PDF or web page, save a picture of the
  page, phone and tablet sizes, mute, duplicate and reopen a tab, and clear a site's data.
- History, bookmarks and suggestions in the address bar, encrypted and kept per project.
  Plain words in the address bar search the web.
- A right-click menu in pages and on tabs, and Chrome's keyboard shortcuts.
- Your own downloads go to the Downloads folder. A page asks before it uses your location,
  camera, microphone or notifications, and never while the agent has it.
- The agent can fill a whole form at once, wait for a text, and read a page's source,
  network requests, console and storage.
- Search filters for every day: `type:` for code, documents, images or an extension,
  `in:` for a folder, `secret:jwt` for one kind of secret, and `/a pattern/` for a regular
  expression.

### Changed

- The workspace search takes words in any order and looks in file names, folders and text at
  once. The best match comes first, small words such as "the" do not count, and when no file
  has every word it shows the closest ones and says so. What XEKUTE writes by itself comes
  last.
- `file:` and `path:` match a part of a name, so `file:report` is enough.
- The AI search picks words, others that mean the same and the kind of file, instead of
  writing a command. A filter that nothing passes is left out, and the search says so.
- Search results show the name of the file first, then its folder. A document or picture
  opens in the app that your system has for it.
- What the agent does with a page is now written in Rust, without Playwright. It gets a short
  text of the page, and after each action only what changed. In our test a click takes about
  0.05 to 0.3 seconds instead of 1 to 2, with a much shorter answer to the model.
- A simpler browser: slimmer tabs, one address field, one menu, and `+` opens a tab at once.
- The search in the settings finds single settings, not only pages, and opens the page at
  that setting. Its icon makes room for the text once you type.
- Search fields have the same cross as the rest of the app.

### Fixed

- The AI search for a report found nothing, because names of files were not searched.
- Certificates are checked with node-forge 1.5.0, which closes several security holes in how
  certificates are read and verified.
- Filters such as `status:500` no longer read every text file, which could take longer than 45
  seconds in a large project.
- Installing an update from its notification shows the progress there. Before, the message
  could be hidden behind a page in the browser, or stay at "Downloading update" for good when
  the update check had failed. The notification now stays until the update is installed, says
  what went wrong and can be tried again.

## [1.0.2] - 2026-12-29

### Added

- Find in the terminal with Ctrl+F, with match case, whole word and regular
  expressions.
- A right-click menu in the terminal: copy, paste, select all, find, clear, split and
  close. On a link it can also open or copy the link.
- Ctrl+click opens web addresses in the default browser, and file paths such as
  `src/app.js:42` in the editor at that line.
- A file dropped on the terminal types its path, quoted for the shell in use.
- Terminals can be renamed (double-click the tab) and given a colour and an icon
  (right-click the tab).
- Keys for scrolling (Shift+Page Up and Page Down, Ctrl+Home and End) and for the text
  size of the terminal (Ctrl+Plus, Minus and 0, or Ctrl and the mouse wheel).
- Copy command, Copy output and Rerun in the right-click menus of the terminal and its
  tabs, for PowerShell and for commands of the agent. A command of the agent runs again
  in a new terminal.
- Ctrl+Up and Ctrl+Down go from command to command in PowerShell.
- The command stays on top of the terminal while its long output is scrolled.
- Split terminals have a thin line between them. Drag it, or press Alt+Shift+Left and
  Right, to change their widths. Double-click it for equal widths.
- Join and Unsplit in the right-click menus of the terminal and its tabs.
- Open terminals come back after a restart, with their text, name, colour, splits and
  folder. The text is encrypted on disk. Programs that were running do not start again.
- The + menu lists the Linux systems of WSL. It can add any other shell and choose the
  default one.
- Open in Terminal in the right-click menu of files and folders.
- A terminal can move into a tab of the editor and back. Its tab can also be dragged
  into the workspace, where it opens beside the file in use, and dragged back.
- AI mode in the search bar. Press the XEKUTE button, write what you are looking for,
  and a small agent of its own turns it into a search command and runs it. The outline
  of the bar is red and blue while this is on.
- Helper agents in Settings, under Agents: the model for small jobs, which for now is the
  AI search. They always use the least reasoning the model allows.
- `/help` in the search bar lists all search commands.
- Permissions in Settings: what Full Authority, Ask for Approval and Approve for me
  allow, ask about or block, for commands, files, requests, the browser, web research
  and MCP tools. Rules can be added for one mode or all: deterministic ones match an
  action and its text, dynamic ones are a condition in your own words that a model
  checks. When the model is unsure or cannot answer, you are asked.
- Terminal settings: font, text size, cursor, lines to keep, copy on select, whether
  terminals come back after a restart, and the ones below.
- PowerShell suggests past commands of the project, files and folders while you type.
  Down chooses one, Tab types it. Nothing runs by itself.
- Terminals are drawn by the graphics card where there is one, which keeps long and
  fast output smooth.
- Emoji and wide characters such as Chinese ones keep the lines of the terminal straight.
- Programs can print pictures into the terminal once "Show pictures" is switched on.
- The editor's right-click menu and the command palette can run the selected text or the
  open file in the terminal. Running a file again uses the same terminal.

### Changed

- Test accounts have short names for the agent: `{{username1}}`, `{{password1}}` and
  `{{cookie1}}`. The number is the one in the account's title, and it stays the same when
  another account is deleted. The agent no longer sees usernames.
- XEKUTE asks before the agent writes a real password or cookie of a test account into a
  file, also with Full Authorization. Once you allow it, the same chat can edit that file
  again without asking.
- A test account is saved when you leave a field, apart from the other project settings.
- The dropdowns in the settings look like the other menus of the app.
- Settings have a new look: one column in the middle, even rows with thin lines, smaller
  switches without colour, and matching icons and buttons on every page.
- The search bar shows its results in rounded rows, with their number and the keys below.
- The workspace search is much faster. It is now part of XEKUTE's own Rust module, so it no
  longer needs ripgrep to be installed. It shows the first match in each file, 25 at a time,
  and finds more when you scroll to the end. Recorded traffic comes after your own files,
  and text files of up to 64 MB are searched instead of 5 MB.
- "Approve for me" no longer asks before the agent looks at a command it already started.
- Pasting several lines into the terminal asks first, because the shell runs each line
  as it arrives. A single line waits for Enter.
- Closing a terminal asks first when something is still running in it.
- Every popup has the same look: dialogs, the command palette and search, right-click
  menus, the help guide, the editor's own menus and find box. Buttons are white and
  gray, and only those that delete or stop something have a red accent.
- The close button of a terminal tab is a trash icon that shows only under the mouse.
- Escape closes the approval and chat mode menus.
- The last row of the history popups has rounded corners under the mouse.

### Fixed

- Test account fields no longer lose the focus and the typed text after a short pause.
  A pause could also save only a part of the password.
- A half-filled test account no longer stops the other project settings from being saved.
- The agent is told about the test accounts when the project has very long settings.
- Passwords with quotes or dollar signs reach commands unchanged.
- The report of a command that finishes later hides stored passwords and cookies.
- Making the terminal panel taller no longer wipes some of the older output.
- Alt+Left and Alt+Right move one terminal at a time instead of two.
- Leaving a file while it still loads no longer marks it as changed and empty.
- A PowerShell terminal whose prompt was replaced no longer counts as busy forever.
- Deleting a test account asks in XEKUTE's own dialog instead of a plain system box.
- The text of the help guide no longer breaks into separate lines at bold words.

## [1.0.1] - 2026-12-28

### Changed

- The + button in the terminal asks which shell to open. The arrow next to it is gone.
- The terminal history is a small popup with a search field. A past command opens in
  the terminal with its result. Commands of yours and of the agent share one list.
- With no project open, the sidebar shows only the icon and the two buttons.

### Fixed

- XEKUTE no longer crashes at times when it is closed with terminals open. On a new
  installation, a crash in the first seconds could make saved data unreadable.

## [1.0.0] - 2026-12-28

### Added

- The files in `.xekute/project_info` update themselves: after every second round
  of an Agent run and whenever a run ends. They take in the project settings,
  captured traffic, scanner results and what the agent learned. A run that used
  tools is followed by one extra request to its model.
- `project_info/endpoints.md` lists each endpoint with its URL, parameters,
  responses and the kind of credentials sent. Parameter values are never stored.
- The chat shows every screenshot the agent takes: a "Took screenshot" row with
  a thumbnail of the picture the model was given. Click it to open the picture and
  zoom. Screenshots taken close together share a row. Reopened chats show them again.
- The agent can capture a chosen part of a long page or the page to its end, up to
  6000 pixels at a time, and can take a picture of an address in one step. An
  address follows the same scope and approval rules as opening it.
- The skill router also picks from your own skills, next to the built-in ones, for
  the main agent and its subagents. It runs with OpenRouter models.
- The terminal has a history button. It lists the commands you ran in PowerShell and
  the ones the agent ran, with their results, and can search them or type one
  again. Yours are saved encrypted for each project and can be cleared.

### Changed

- The File, Edit, View and Help menus match the rest of the app. View ticks what
  is shown, Settings moved to File, and an open menu follows the mouse.

### Fixed

- The Edit menu works in the chat box, files and other fields. Paste did nothing,
  and no item worked in a file. Items that cannot do anything are greyed out.
- Ctrl+W closes the open tab, as the menu says.
- Creating a project says why when it fails. It used to look as if nothing
  happened. A new project gets a name that is still free.
- Switching projects closes the files of the other project and keeps a file with
  unsaved changes in view. It used to disappear.
- Switching to Ollama works. XEKUTE looked for it on port 11435 instead of 11434,
  went back to OpenRouter after Ollama was chosen, and asked for the OpenRouter
  model. The installed models that can chat are now offered right away, and each
  provider keeps its own model.
- `OLLAMA_HOST` can leave out `http://` and the port, as in Ollama itself.
- With Auto context, Ollama models use up to 32K tokens instead of their maximum,
  which filled the memory. A larger context can be chosen in the model menu.
- The open chat always uses the model shown under it.
- The Ollama settings are simpler: one address, one connection test and no second
  switch for the provider. Another address can be typed again; its switch used to
  turn itself off. "Saved" labels no longer show when nothing is saved.
- The notifications look like the rest of the app, and Clear only shows when there is
  something to clear.
- The agent icon is the >< sign from the XEKUTE logo, everywhere in the app.
- The narrow Settings sidebar keeps its icons in the middle.
- Switching a model on or off leaves it in its place in Settings. Enabled models
  move to the top the next time the page is opened.
- Small Ollama models answer a greeting with one short reply instead of starting
  tools and checklists, and a question ends with its first answer.
- Background work, such as project notes, no longer makes Ollama reload the model
  after every message, and it and greetings skip the model's thinking.
- An Ollama model is asked once, not up to 12 times, whether its answer is final.
- A run goes on without a checklist after three failed attempts to create one.
- A model that ends its turn without giving an answer is asked once for it.
- The agent's browser and the Interceptor work when another program, such as Burp
  Suite, has port 8080. They take a free port and the Interceptor shows which.
- Agent screenshots no longer fail with "The browser viewport is empty" when the
  browser tab was never shown.
- A project fact that contains `|` no longer gains a backslash each time its file
  is rewritten.

## [0.6.8] - 2026-12-25

### Changed

- XEKUTE runs on Electron 45. Support for Electron 43 ends in January 2027.
- Saved chats, test accounts, browser data and the OpenRouter key are encrypted
  with a data key of XEKUTE's own, which the operating system protects. Existing
  data is converted at the first start. Version 0.6.7 and older cannot read data
  saved from now on.

## [0.6.7] - 2026-12-25

### Fixed

- A scan that reads its targets from a file does not start if the targets change
  after the scope check, while the approval is open or the command is queued.

### Removed

- An unused file importer and an unused command runner.

## [0.6.6] - 2026-12-25

### Added

- `/goal`: keep the agent working until a goal is met.
- Queue messages while the agent works, with their images, and send any of them
  at once with "Send now".
- Records from recognised scanners (nmap, httpx, nuclei, ffuf and others) go
  into the assessment when the command finishes.
- User rules, skills and subagent profiles reach the agent and its subagents.
- A run cut off by a crash can be continued with the Resume button.

### Changed

- The goal, the current checklist step and the queued messages share one box
  above the message field.
- Checklists have a fixed shape: the main objective on top, then analysis,
  hypothesis, action, and a final check against the objective. Large sets, such
  as 150 challenges, are one counted item. Only the current challenge's steps
  are listed, and they are rewritten for each one.
- The agent finishes one checklist step at a time. A step it cannot finish is
  marked as an error with the reason, and it moves on to the next.
- Search, token counting and folder scans run in a native Rust module when it
  is built, with JavaScript versions as fallback.
- Chats save only what changed, and both processes use less memory during and
  after a run.
- Any remote host a command connects to must be in scope, whichever program runs
  it. Hosts that only appear in headers, request bodies, commit messages, notes
  or search patterns do not count.
- Tool downloads such as `git clone`, `pip install git+…` and `curl -O` ask once
  per host and project. Settings › Project › Scope lists the approved hosts. Full
  Authorization only downloads from hosts on that list.
- Scanners can take their targets from a workspace file (`nmap -iL`, `nuclei -l`,
  `sqlmap -r`). Every target in it is checked first.
- Commands can use variables in URL paths, and hosts held in plain variables.
- Commands against localhost run without a scope entry.
- "Allow private addresses" in the project scope lets in-scope names resolve to
  internal addresses, for company networks and labs.
- A refused command tells the agent what to do instead.
- "Approve for Me" no longer asks before commands that only read, such as `ls`
  and `git status`, commands whose targets are all in scope, or downloads from
  an approved host. Deleting, replacing files and sending local files out still
  ask.
- Shell commands run through a local proxy that only connects to in-scope hosts,
  so `curl -L` and scripts cannot follow a redirect out of scope. Set
  `HTTPS_PROXY` in the command's `env` to chain Burp or another HTTP proxy.
- When a request made with `replay_request` is redirected out of scope, a
  decision model reviews why the agent wants to look. An approved destination
  is only viewed with GET or HEAD, without cookies or credentials.
- OpenRouter models get their own reasoning back during a tool loop, and Claude
  and Qwen models cache the system prompt and tool list.

### Fixed

- In-app updates and the website's download work again. They now use a public
  downloads page. Version 0.6.5 and older need 0.6.6 installed by hand once.
- Certain short commands and search patterns no longer freeze the app while they
  are being checked.
- A chat changed on disk is no longer shown in its older version on Windows.
- A long task no longer ends without a word after 12 rounds of checklist steps.
  A finished step counts as progress, and a run that does stop says why.
- When several subagents finished with long reports, the main agent did not see
  the last ones. Every report now reaches it, shortened when they are long.
- Rate limits and server errors from OpenRouter are retried after the wait it asks
  for, instead of failing the agent or subagent at once.
- The main agent can see its running subagents again when it lists or inspects
  them.
- A subagent's report is read even when it comes with other text around it, and
  the subagent stops as soon as it has given it.
- Subagents finish and report in one step. Before, some models did the work and
  then ended without sending their findings.
- Tool calls that send a list or a number as text are read instead of refused,
  and subagent limits written as text now reach the subagent.
- A run no longer fails when the model that picks skills is unavailable.
- A chat no longer hangs on "Waiting for sub-agents" after the main agent gives up
  on reviewing their results. Messages sent then were queued and never read.
- A follow-up or a correction to a subagent needs only the new task.
- Subagent results reach a chat that is not open again, instead of failing with a missing function.
- The identity list opens again when an identity has a saved session.
- The main agent is told when a follow-up was stopped before it started.
- A follow-up sent to a subagent that is still working no longer adds a stray
  message to its chat.
- A greeting or a short question answered in plain text now ends the turn at once,
  instead of a second model call that repeated the answer.
- The checklist step counter stays at the bottom right, and only it highlights on
  hover and folds the list; the rows no longer do.
- While the agent is asking a question, only the question and its options show:
  the goal, checklist and queued messages hide under it, and the question panel
  has no leading icon, so its text lines up with the options.
- Stopping the agent from the message box pauses its goal, and resuming the agent
  resumes the goal. Pausing the goal from its bar leaves the agent alone.
- `replay_request` replaced a custom `Host` header without saying so, and refused
  requests with an `Origin` or `Host` header that named an outside host.
- `replay_request` could not reach in-scope private IP addresses or localhost.
- A network block was in scope when only its first address was, so
  `nmap 10.0.0.0/8` passed with 10.0.0.0/24 in scope.
- `web_research` could read pages on excluded hosts.
- Commands could reach hosts outside the scope through programs other than the
  known scanners, through less common domain endings, or with `nmap -v`.
- More ways of wiping the workspace are blocked, such as `git clean -fdx`,
  `Get-ChildItem | Remove-Item -Recurse` and deletes from inline scripts.
- XEKUTE no longer starts the previous task by itself at launch.
- A chat that was never saved no longer shows a missing-memory warning.
- Reloading the window keeps a running task and its open questions connected.
- A finished checklist no longer blocks the agent from reporting a goal as met.
- A run no longer ends while checklist steps are still open, for example right
  after the agent says it will now write a report.
- Small mistakes in a checklist call are corrected instead of rejected, and the
  next step starts by itself.
- The chat shows the final answer instead of an earlier announcement.
- The context meter shows the limit of the model that is running, not of the one
  picked for the next message.
- Changing a model's context limit applies to agents already running on it, before
  their next model call.
- At 90% of the context window the chat is always summarized before the next model
  call. Before, ejecting old blocks could take the place of the summary.
- Blocks are ejected only as the first step of a summary, and only those the
  summarizer could not read. The summary shows as one block that replaces the
  blocks merged into it.
- Closing or deleting the last chat no longer leaves its goal and queued messages
  above the message field of the next chat.
- Rejected tool calls count toward the context window, so the summary at 90% no
  longer comes too late.
- An unchanged context is saved again when its last save failed.
- Health checks of a running command no longer pile up on a busy PC. Each one
  starts a PowerShell, and overlapping checks could slow down the whole PC.

## [0.6.5] - 2026-10-25

### Added

- Agent-owned checklists, decision-model skill selection, skill-load activity,
  and interrupted-run resume controls.
- Browser action deadlines, dismissible browser notices, and on-demand editor,
  terminal, highlighting, and diagram loading.
- Adversarial hostname and malicious-markup regression tests.

### Fixed

- Checklist sequencing, steering-message ordering, duplicated streamed content,
  context accounting, and long-run checkpoint persistence.
- Wildcard scope consistency across browser and backend tool paths.
- Browser tab scrolling, native view bounds, startup visibility, DevTools
  lifecycle, and maximize/restore state.
- Diagram labels removed by SVG-only sanitization.
- Production verification on clean checkouts and packaging failure propagation.

### Changed

- Refresh checklist visuals, navigation, Settings toggles, and panel icons.
- Update security-sensitive runtime and build dependencies and pin production
  workflow actions to commit SHAs.

## [0.6.4] - 2026-10-20

This release refreshes the update prompt and the empty project panel, and
fixes the File menu and lost keystrokes after creating a file.

### Changed

- Redesign the update prompt with 6px corners, gray 4px buttons, the offered
  version, a flat download bar with a close button, and a check icon on
  completion.
- Use gray, evenly spaced buttons in the No Project Open and assessment setup
  panels.

### Fixed

- Disable File > Create New File, Create New Folder, Save File and Close
  Editor until a project or an editor is open.
- Keep keyboard focus in a newly created file, and stop background explorer
  refreshes from moving focus out of the editor or chat.

## [0.6.3] - 2026-10-20

This release lets the agent sign in with the project's test accounts without
seeing their secrets, fixes three interface bugs, and splits the renderer into
feature modules.

### Added

- Test account variables. The agent's project context lists each saved
  account's label, role, username and `{{account.<id>.username}}`,
  `{{account.<id>.password}}` and `{{account.<id>.cookie}}` variables. A
  variable in any tool input is replaced by the stored value only when the
  tool runs; approvals, the audit log and the transcript keep the variable.
- Tool results mask the project's stored passwords and cookies as their
  variables, including URL-encoded, form-encoded and HTTP Basic forms. An
  unknown account or unsaved field fails the tool call.

### Fixed

- Keep the embedded browser visible under menus and popovers by showing a
  frozen snapshot until the overlay closes.
- Make the Settings > Project section navigation opaque.
- Keep the question card icon at the top left on multi-line prompts.

### Changed

- Split the renderer composition root into feature modules under
  `src/ui/features` and `src/ui/core`, with shared state in `appState`.
  Renderer tests load code by declaration name, and the production gate
  checks every renderer module.

## [0.6.2] - 2026-10-19

This release hardens long-running agent sessions, project switching,
persistence, filesystem access, and proxy lifecycle behavior.

### Fixed

- Preserve the correct context and steering state when summarization is
  interrupted, retried, continued, or recovered after an application restart.
  Superseded model responses and queued tool actions cannot execute against
  an older task revision.
- Recover matching checkpoint and active-ledger state after partial writes
  or corruption. Keep the previous valid checkpoint available and prevent
  duplicate replay of conversation content already included in a checkpoint.
- Prevent stale project loads, file trees, directory maps, profiles,
  identities, guidance, and WebClone responses from replacing the active
  project's UI, including when switching from A to B and back to A.
- Keep manual saves and autosaves bound to their original project and form
  snapshot. Drain queued saves across projects, reject superseded account
  writes, and report rejected save requests without unhandled rejections.
- Prevent an older profile-save response from overwriting a newer profile,
  changing the current status, or starting stale identity and proxy refreshes.
- Persist canonical hypothesis, checklist, and evidence files through a
  durable artifact transaction journal. Include the derived project index
  in the transaction and recover committed state after a restart.
- Preserve committed artifact IDs and cached state when journal cleanup
  fails. Refuse to discard a transaction that already has a durable journal.
  Roll back transaction-owned changes on recovery conflicts while preserving
  conflicting external edits and quarantining the journal.
- Reject symlink and junction escapes in workspace file mutations, WebClone
  reads and builds, traffic storage, artifact destinations, and artifact
  transaction directories.
- Bind traffic reads, appends, and deletions to a validated open file
  descriptor so a swapped log path cannot redirect access to a symlink target.
- Apply assessment exclusions even when no positive allowlist is configured.
  Late traffic writes no longer recreate a project that has been removed.
- Prevent an asynchronous credential save from resurrecting an identity
  deleted while the save was in progress.
- Recover project profiles from a valid backup when the primary file is
  missing or corrupt, and preserve the known-good backup during recovery.
- Serialize proxy configuration changes so an older request cannot replace
  a newer project configuration. Cancel pending listener starts when stopped
  and prevent an earlier listener instance from reviving after a restart.
- Format IPv6 loopback proxy addresses correctly for browser launches.
- Reject private and loopback IPv4-mapped IPv6 addresses and IPv6
  documentation ranges at the public-target scope boundary.
- Finish terminating detached POSIX process groups even when their root
  process exits after SIGTERM.
- Allow repeated references to the same memory identity object while still
  rejecting actual cyclic structures.

### Changed

- Remove the unused bundled BGE model, transformer dependency, and ONNX
  runtime tree. Remove the retired model-asset verification and packaging
  rules. Package verification now rejects these obsolete runtime assets.
- Add regression coverage for interrupted and restarted sessions, partial
  artifact commits, project-switch races, save ordering, proxy lifecycle
  changes, and filesystem escapes.
- Publish version-specific release notes from the repository alongside the
  Windows installer and updater assets.

### Known limitations

- XEKUTE remains an alpha product. Artifact files follow a single-writer
  contract; an unrelated external process can still race the final
  hash-check and rename window when editing the same canonical file.
- The runtime dependency audit reports two low-severity advisories through
  Mermaid and KaTeX. The available automated remediation requires a breaking
  Mermaid major-version upgrade.

## [0.6.1] - 2026-10-19

- Upgrade Tier 1 checkpoint summarization for long engagements
- Context summarization, block release and memory saving hardening

## [0.6.0] - 2026-10-18

- Square off tabs and tighten tab spacing
- Native browser workspace, chat images, safer updates

## [0.5.5] - 2026-10-09

Fixes the immediate startup crash in the Windows v0.5.4 installer. The required crypto library is now bundled in the app rather than linked to a path on the build machine.

The installer also includes the compiled UI. New build checks verify the packaged dependencies, archive links, and UI files before publishing an installer. The pinned sharp dependency receives a security patch.

If v0.5.4 cannot open, download XEKUTESetup.exe from this release and run it to update your existing installation to v0.5.5.

Validation includes 795 passing tests, production and native dependency checks, the high-severity runtime audit gate, archive validation, and an isolated packaged-app startup check.

## [0.5.4] - 2026-10-05

- Let the orchestrator spawn a batch of sub-agents and wait
- Resolve CodeQL file-system race in search_workspace
- Improve agent terminals and chat workflows (0.5.4)

## [0.5.3] - 2026-09-16

- Agent authority, terminal supervision, chat UI

## [0.5.2] - 2026-08-31

- Persist interceptor captures as v0.5.1
- Isolate Tier 2 memory and close agent terminals

## [0.5.1] - 2026-08-31

No notes were written for this version.

## [0.5.0] - 2026-08-31

- Ship special skills and v0.4.1 UI updates
- Ship artifact-driven investigation state as v0.5.0

## [0.4.1] - 2026-08-24

No notes were written for this version.

## [0.4.0] - 2026-08-23

- Revamp UI and add advanced workspace search

## [0.3.2] - 2026-08-21

- Show current version in Updates

## [0.3.1] - 2026-08-21

### Updater hotfix

v0.3.1 packages the required `resources/app-update.yml` configuration and adds guarded download-error handling, preventing the missing-config failure that affected older builds.

If an existing v0.2.9 installation still reports **Update failed**, run the v0.3.1 installer once from the download below. After that bootstrap, subsequent in-app updates use the packaged updater configuration.

### Assets

The release includes the Windows installer, blockmap, `latest.yml`, SHA-256 checksums, and SBOM.

## [0.3.0] - 2026-08-21

- Ground-truth context capsules and compaction

## [0.2.9] - 2026-08-20

- Stable updates and agent workflows

## [0.2.8] - 2026-08-19

- Actually quit and install after the toast

## [0.2.7] - 2026-08-18

- Release security documentation
- Complete Electron 43.4.0 dependency update

## [0.2.6] - 2026-08-18

No notes were written for this version.

## [0.2.3] - 2026-08-18

- Add first-run installer flow

## [0.2.2] - 2026-08-18

No notes were written for this version.
