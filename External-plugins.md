<!-- prettier-ignore-start -->
> _This wiki is automatically published from [ohmyzsh/wiki](https://github.com/ohmyzsh/wiki). To edit this page,_
> _go to [ohmyzsh/wiki](https://github.com/ohmyzsh/wiki), make your changes and submit a Pull Request._
<!-- prettier-ignore-end -->

## Non-Bundled Plugins

Unlike [themes](https://github.com/ohmyzsh/ohmyzsh/wiki/External-themes), there are no restrictions for integrating your plugin into the zsh bundle. However, the purpose of creating this page is to address a common concern: uncertainty about whether your plugin might inadvertently cause harm, potentially disrupting the system or its functionalities.

**Installation**: Clear instructions are crucial and should adhere to these [guidelines](https://github.com/ohmyzsh/ohmyzsh/wiki/Customization#overriding-and-adding-plugins).

---

### CLI

- [ccline](https://github.com/jianshuo/ccline)

  Type a natural-language thought directly at your zsh prompt — no command, no prefix. ccline intercepts `command_not_found_handler` and sends your query to Claude or Codex. If the AI response contains runnable commands, an interactive arrow-key menu lets you confirm and execute them in your live shell (so `cd`, `export`, etc. persist).

  [![ccline demo](https://raw.githubusercontent.com/jianshuo/ccline/main/docs/demo.gif)](https://github.com/jianshuo/ccline)

- [arc-zsh-plugin](https://github.com/dkryaklin/arc-zsh-plugin)

  Arc VCS prompt integration, status caching, and aliases. Supports agnoster theme with auto-injection.

- [better-chmod](https://github.com/Balzabu/zsh-better-chmod)

  Adds a `bchmod` command (and an optional `chmod` replacement) that accepts symbolic and octal permission formats with input validation and colored output.

- [fz](https://github.com/changyuheng/fz)

  Give tab-completions to `z`.

  [![fz demo](https://github.com/changyuheng/fz/raw/master/fz-demo.gif)](https://github.com/changyuheng/fz/blob/master/fz-demo.gif)

- [tenv](https://github.com/tofuutils/zsh-tenv)

  tofuutils tenv plugin providing autocompletions

- [zsh-copilot](https://github.com/Gamma-Software/zsh-copilot)

  Integrate ChatGPT to your terminal so that you can predict your next command based on command history. Ask to generate complexe commands. Or Fix a previous failed command.

- [Databricks CLI Plugin](https://github.com/SlavaYakovenko/zsh-databricks)
  Enhanced Databricks CLI integration for Zsh with convenient aliases and profile management.
  This plugin provides a set of convenient aliases and functions to streamline your Databricks workflow. All commands use the dbrs prefix to avoid conflicts with existing tools.

- [Docker ps output colorized](https://github.com/bouteillerAlan/dockolor)

  `dockolor` is a lightweight plugin that enhances your docker ps experience with color-coded output based on container status. It also replaces common aliases like dps and dpsa if defined.

- [zsh-indent-control](https://github.com/alberti42/zsh-indent-control)
	Turn leading Tab into spaces. Inserts a fixed number of spaces when you press Tab in the leading indentation area of the ZLE prompt, and otherwise preserves your normal Tab behavior (completion, etc.).

- [zsh-make-completion](https://github.com/pksublime/zsh-make-completion)
  
  Give tab-completion to `make` that behave like `bash` does out of the box.

- [zsh-dev-navigator](https://github.com/dvigo/zsh-dev-navigator)

  A minimal Zsh plugin to quickly navigate into development folders with recursive autocompletion, create new project directories, and open them in your preferred editor (VS Code, Cursor, Windsurf, etc.) with fuzzy finder (`fzf`) integration.

- [zsh-dual-history](https://github.com/odurif0/zsh-dual-history)

  Keeps AI agent instructions out of your shell history. CLI agents like Forge send `:`-prefixed instructions that pollute `history` and `Ctrl+R`; this plugin routes them to a separate `~/.zsh_ai_history` — intercepting every write path, including the agent's own history insertions — and turns `Ctrl+R` into an fzf interface switchable between All / Human / AI views (`Tab`, `Alt+H/I/A`), merged chronologically.

- [project-aliases](https://github.com/dvigo/project-aliases)

  Lightweight plugin to manage per-project shell aliases. It automatically loads aliases defined in a `.proj_aliases` file when entering a project directory and unloads them upon leaving, keeping your global shell namespace clean.

- [zsh-claude-code](https://github.com/matheus-poli/zsh-claude-code)

  Claude helpers at your prompt, built on the Claude Code CLI you already have logged in: `ask` for one-shot answers, `explain` to describe a command in plain English, `Ctrl+X` to rewrite a natural-language request on the command line into a shell command (you review it before pressing Enter), and `Alt+E` to explain the command you're typing without touching it. No dependencies beyond `zsh` and `claude`; every call runs with tools and MCP servers disabled, so it only returns text.

- [zsh-atomcode](https://github.com/TheoCui-Saulcy/zsh-atomcode)

  TAB completion for [AtomCode](https://github.com/atomgit-atomcode/atomcode), an open-source coding agent for the terminal. Completes subcommands, nested subcommands and options. The completion script comes from the installed `atomcode` and is refreshed in the background when a shell starts, so it matches your version. No aliases or key bindings.

### FUN

- [Doge Say](https://github.com/txstc55/dogesay/blob/master/dogesay.plugin.zsh)

  Get a doge to repeat every command you put in! See it in action:

  ![Alt Text](https://raw.githubusercontent.com/txstc55/dogesay/master/dogesay.gif)

- [matecito-zsh](https://github.com/uvallasciani/matecito-zsh)

  Displays quotes from your country's authors in your native language. Auto-detects locale. Simple, offline, no noise.

### GIT

- [Auto Status](https://gist.github.com/oshybystyi/475ee7768efc03727f21)

  If you found yourself constantly typing `git status` after bunch of commands like
  `git commit` and you want to avoid that, then this plugin is for you. This plugin is a nice addition to **git_prompt_status**.

- [Branch](https://github.com/cpwillis/omz-git-branch)

  This plugin visually formats the current git branch name or commit hash, considering customizable variables like hiding status, maximum branch length, prefix, and suffix trimming, with an option to display git status. For example;

  ```
  abc-custom-feature-xyz-12345678       -->  custom-fe...12345678
  user123/repo-9876/fix-bug-in-feature  -->  9876/fix...-feature
  ```

- [Custom Git](https://github.com/davidde/git)

  A small, tidy, lightweight notes app that creates a daily text file and timestamps every line of added text

- [git-clean-branches](https://github.com/adelbeke/git-clean-branches)

  Interactive git branch deletion tool with a beautiful UI powered by [gum](https://github.com/charmbracelet/gum). Shows branch info with last commit date and message. Automatically protects current branch and main/master branches.

- [git-commit-prefixer](https://github.com/dvigo/git-commit-prefixer)

  A Zsh plugin that automatically prefixes your Git commit messages with Jira issue keys, project prefixes, or branch names.

- [git-flow-shortcuts](https://github.com/cleversontrujilu/zsh-git-flow-shortcuts/)

  Short zsh aliases for the git-flow (AVH) workflow. Each command handles branch sync, auto-stash, origin publishing, and SemVer bumping, following Conventional Commits and SemVer.

- [git-switch-branch](https://github.com/adelbeke/git-switch-branch)

  Interactive git branch switching tool with gum-powered UI. Displays branch info with last commit date and message. Warns about uncommitted changes with optional auto-stash.

- [Mingit](https://github.com/evansendra/mingit/tree/master/mingit-ohmyzsh)

  An alternative to the default ohmyzsh git plugin.

  ```
  g a .                      // git add .
  g b other-branch           // git branch other-branch
  g b which                  // git branch --show-current (note this assumes git version >= 2.22)
  g c -m "made some changes" // git commit -m "made some changes"
  g co master                // git checkout master
  g d                        // git diff
  g f                        // git fetch
  g i                        // git init
  g m hotfix                 // git merge hotfix
  g pll                      // git pull
  g psh                      // git push
  g r                        // git reset
  g rsto                     // git restore
  g s                        // git status

  // autocompletions
  $ g co <TAB><TAB>
  HEAD         master       second-branch   ORIG_HEAD
  ```

- [zsh-git-sweep](https://github.com/rosado-io/zsh-git-sweep)

  A small Zsh plugin for cleaning up merged local Git branches and their worktrees, with protected branch patterns, dry-run previews, and optional interactive selection. Separate commands support explicit remote cleanup. Requires Git 2.36 or newer; installation instructions are in the README.

### GPG

- [History Sync](https://github.com/wulfgarpro/history-sync)

  GPG encrypted, Internet synchronized Zsh history using Git.

### NOTES

- [aterminal](https://github.com/guiferpa/aterminal)

  This plugin show platforms version.

  ![Demo](https://raw.githubusercontent.com/guiferpa/aterminal/master/images/demo.gif)

- [Bookmark](https://github.com/calmzhu/ohmyzsh-plugin-bookmark)

  Yet another ohmyzsh plugin to quick jump between cmdline directories with an intuitive design. _Add path to bookmarks, return an ordered number and use the numbers to switch between dirs finally._

- [zshnotes](https://github.com/jameshgrn/zshnotes)

  A small, tidy, lightweight notes app that creates a daily text file and timestamps every line of added text

### NODE

- [node-bin](https://github.com/remcohaszing/zsh-node-bin)

  Add `node_modules/.bin` directories to your `$PATH`.

### PYTHON

- [viper-env](https://github.com/DanielAtKrypton/viper-env)

  Automatically activates and deactivates python virtualenv upon cd in and out.

  ![Demo](https://github.com/DanielAtKrypton/viper-env/raw/master/make_animation/assets/final.svg)

### SSH

- [tmux-ssh-syncing](https://github.com/alberti42/tmux-ssh-syncing)

	Synchronize your [tmux](https://github.com/tmux/tmux/wiki) window names with active ssh sessions. This plugin dynamically updates the tmux window name to reflect the remote hosts of active ssh sessions in the same window. It also restores the original window name when all ssh sessions are closed.

	<img src="https://github.com/alberti42/tmux-ssh-syncing/blob/main/doc/screencast.gif" alt="Screencast" />

- [xxh](https://github.com/xxh/xxh)

  Bring Oh My Zsh wherever you go through the SSH. This allows you to bring Zsh with Oh My Zsh framework to the remote host without any installations, root access or affection on the host.

---

### UNORGANISED

- [TEMPLATE](https://github.com/cpwillis)

  I'm a template... when adding a new plugin, please follow my structure or copypasta me. Organise your addition into the existing sub-headings **alphabetically** (or make a new one). If you're unsure, just add it below and someone will organise it for you. :)
