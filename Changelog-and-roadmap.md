## Changelog
Nothing yet. Changes will be tracked once releases have exposure.

## Roadmap
A glance into current progress and the future, near and far... This list of features is never quite complete, since bugs and technical efforts like code architecture are not listed. Delays caused by bugs and life also make timing difficult to ascertain.

✔️ = complete, ⌛ = slated for next release, 🔮 = pending for future release.

### Project health

⌛ User documentation  
⌛ API documentation  
⌛ Common scenario tutorials / videos  
⌛ Beta testing and feedback before release  
⌛ Unit testing  
⌛ Automatic CI checks  
⌛ Automatic deployment

### GUI features

#### Starting page

- ✔️ Links to play and edit
- ⌛ Links to play recent [installed only], edit recent [installed only]
- ⌛ Help link for how to make a storygame

#### Top menu

- ✔️ Options to change theme and language
- ⌛ Option to switch between edit and play mode
- ⌛ Edit options: new, open from url, open from file, open recent, save, save as
- ⌛ Play options: play from url, play from file, play recent, load last save, load savegame, load autosave, save
- ⌛ Settings and about pages

#### Settings pages

- User settings
  - 🔮 Edit keyboard shortcuts
- Player settings
  - ✔️ Settings for story style/behavior overrides
  - ⌛ Page to edit the settings (disable javascript, etc.)
  - ⌛ One-time javascript warning
- Author settings (per story)
  - ✔️ Settings for default story/behavior settings
  - ⌛ Page to edit the settings (limit rewind, disable saving, etc.)
  - ⌛ Encrypt/decrypt game (and associated dialog)
  - 🔮 Setting for custom savegame descriptions

#### Runner features
- Reading pane
  - ⌛ Add text highlighting and strikethrough to available text styles
  - ⌛ Page gutter minimum and maximum percentile or absolute widths
  - 🔮 Add spoiler text and spoiler images (spoilers track spoiled state by including the ID in a redux array)
  - 🔮 Support tables
  - 🔮 Optionally jump to the bottom whenever new content appears (player setting)
  - 🔮 Page gutter images
- Textbox
  - 🔮 Press up/down arrow to scroll through previous inputs
- Logging
  - ✔️ Running display of previous input/output
  - ⌛ Media support for graphics and audio by url
  - 🔮 Media support for graphics and audio by file [installed only]
  - 🔮 Export of playthroughs
- Map tools
  - 🔮 Navigation by clicking eligible rooms on map
- Additional panes
  - 🔮 Titlebar pane (in-game time, current location, custom description, etc.)
  - 🔮 Inventory pane (clickable items list)
  - 🔮 Dedicated commands pane (filterable list of valid commands the author hasn't omitted)

#### Editor features

- 🔮 Guided "getting started" wizard
- 🔮 Map editing
- Live playtesting
  - ⌛ Play/stop/restart controls
  - ⌛ Debugging tools
  - 🔮 Click in story to navigate to code
- ✔️ Raw source editing view
- ⌛ RTE editing
- ⌛ GUI list views, lists, dialogs for editing parser game features
- ⌛ Prompt to save changes when appropriate [installed version saves without file dialog]

### Functionality

#### Program-level features

- Automatically load most recent story in play/edit mode, whichever it was last in
  - ⌛ By url
  - ⌛ By file [installed only]
- 🔮 Import/export savegames

#### Runner features

- ⌛ Pre-built style profiles and ability to make new ones
- ⌛ Rewind history, respecting variables
- 🔮 Allow custom rewind logic for a page, which is executed before, after, or in place of normal logic
- 🔮 Track running time with game to see how long you've played (any other stats?)
- Images
  - ⌛ View images from base64, from web url or from relative local url [installed only]
  - ⌛ Inline image scaling options (always scales down to 100% of available width): scale up to X% of available width, don't scale up
  - ⌛ Inline image align options: align left, align center, align right
  - ⌛ Add syntax that executes as if a certain passage of text was typed on image click
  - Display images scaling up to percent size of available width
  - 🔮 Click to view full image in another tab (see about base64 here)
- Saving
  - ⌛ Savegame compatibility with future versions of same game (track changes, rollback rooms, drop unused variables, etc.)
  - 🔮 Option to include scrollback content when saving a game (all as output text)
- Styles and stylistic behavior
  - ⌛ Allow styling inline hyperlinks
  - ⌛ Add syntax that executes as if a certain passage of text was typed on inline hyperlink click
  - 🔮 Option to always show the textbox even when there is no handler for input, and vice versa
  - 🔮 Option to show the input textbox inline instead of at the bottom of the screen (author & player setting)
- Logging
  - ✔️ Default logged input prefixes (customizable): • from option, > from textbox
  - 🔮 Option to log input attempts that have no handler
  - 🔮 Option to log all options (as output) any time one is clicked (author & player setting)

#### Editor features
- Parsing capabilities
  - ✔️ Basic hyperlink game functions: output and options
  - Parser game functionality
    - ✔️ Textbox input
    - ⌛ Locations
    - ⌛ Objects and their properties
    - ⌛ Character objects and their properties
    - 🔮 Character walk paths
  - Additional functionality
    - ✔️ Expression resolution and assignment to variables
    - ✔️ Number and bool variables: set, print, use in expressions
    - ✔️ Conditional logic
    - ⌛ String variables: set, print, print, use in expressions
    - ⌛ Date variables: set, increment/decrement, use in expressions
    - ⌛ String functions: sentence/title/upper/lower casing, substring, regex, printf
    - ✔️ Math functions: rounding, arithmetic, exponentiation, trig
    - ✔️ Timers
    - ⌛ Change font styles for output, logs, options, and other display behaviors
    - ⌛ JavaScript blocks
    - ⌛ Support for case-sensitive proper nouns (and arbitrarily case-sensitive nouns/verbs)
    - ⌛ Support for commands to have non-matching texts, e.g. "you can't see that" and "did you mean"
    - 🔮 Implicit sequence of commands, e.g. "(first taking the key, then climbing on the desk) you unlock the door to the attic"
- ⌛ Support the common list of commands in a standard library, with standard names and short synonyms
- 🔮 Spelling helper utility (for English locales)
- 🔮 Grammar helper utility (for English locales)
- 🔮 Automatic story checks, e.g. identifying dead links, empty pages, etc.
- 🔮 Automatic story stats, e.g. total word count, average word count per page

#### Target platforms

- ✔️ Online version of program based on React
- 🔮 Desktop version of program based on Electron + React
- 🔮 Mobile version of program based on Native React

### API

- ⌛ Include program version with stories and savegames
- 🔮 Plugin registration hook to know when plugins are loaded, including plugin name, description, help url, stats
- 🔮 Hooks for, and ability to invoke, all consequential user actions (as possible)
- 🔮 Hooks to read, change, and add keyboard shortcuts
- 🔮 Reliable IDs for relevant HTML elements
- ✔️ Function hooks for adding content formatted as output, logging, and options
- 🔮 Function hooks to change current runner settings
- 🔮 Plugin data section in file formats with save hooks for plugins to inject data (keyed by plugin name)