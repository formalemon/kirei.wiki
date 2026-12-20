# Files

`kirei-files` (`Mod+E`): the file manager, and, once enabled, **every
application's file chooser** through the desktop portal.

## The window

Each folder opens **under its ticket**: its name, what's in it, and a
fingerprint bar of the kinds of file it holds. Files carry their type as a
little D tag. A folder is listed in two passes, names at once and sizes and
dates after, so even a huge folder is on screen immediately.

Three views, chosen per folder (`Ctrl+1`, `Ctrl+2`, `Ctrl+3`):

- **list**: rows, with size and date
- **grid**: inked cards with thumbnails (freedesktop thumbnail cache)
- **columns**: the folder above, this one, and what's inside the one under
  the cursor

Each folder keeps its own view, sort and zoom
(`~/.local/state/kirei/views.toml`). Files follows folders as they change.

![Files, list view](https://raw.githubusercontent.com/formalemon/kirei/main/docs/files.png)
![Files, grid view](https://raw.githubusercontent.com/formalemon/kirei/main/docs/files-grid.png)
![Files, column view](https://raw.githubusercontent.com/formalemon/kirei/main/docs/files-columns.png)

## Keys

| | |
| --- | --- |
| `Up`/`Down`, `j`/`k`, `Ctrl+p`/`Ctrl+n` | move |
| `PgUp` / `PgDn` | a page |
| `Home`, `g g` / `End`, `G` | first / last |
| `Enter`, `Right`, `l` | open |
| `Left`, `h`, `Backspace`, `Alt+Up` | up a folder |
| `Alt+Left` / `Alt+Right`, `H` / `L` | back / forward |
| `Space` | choose, and move on |
| `Shift`+arrows | choose a run |
| `Ctrl+A` / `*` | choose all / turn the choice round |
| `/`, `Ctrl+F` | filter as you type |
| `Esc` | clear the filter, then the choice (a picker: then cancel) |
| `Ctrl+H`, `.` | show dotfiles |
| `~`, `g h` | home |
| `Ctrl+B` | the sidebar |
| `Ctrl+R` | reload |
| `F2` | rename (several chosen: rename them all at once) |
| `Menu` | the menu for this row |
| `Ctrl+Enter` | open the folder in a new tab |
| `Ctrl+Tab` / `Alt+1`…`9` | next tab / go to tab N |
| `Ctrl+W` | close the tab |
| `Ctrl+Shift+C` | copy the path |
| `Ctrl+Q` | close |

**Mouse:** middle-click a folder to open it in a new tab (or a tab to close it), click to go to, `Ctrl`/`Shift`+click to choose, double-click to
open, right-click for a menu, click the path to go up, side buttons for
back and forward, double-click the title row to maximise.

## Doing things

Copying, moving, renaming and deleting run with progress, ask about
conflicts, and can be undone. Deleting goes to the freedesktop **trash**
(on the home filesystem and others), which can be listed, restored from
and emptied.

**Bulk rename** (`F2` with several chosen): find and replace, numbering,
a template, or edit the names in `$EDITOR`. Set `bulk_rename = false` to
rename only the one under the cursor.

## Git, GitHub and GitLab

Files shows which repository a folder is in and its branch, and who
commits there ([Git profiles](#git-profiles)). Signed in to
**GitHub** or **GitLab** (gitlab.com or your own), it can clone your
repositories, publish a folder as a new one, and be git's way in for push
and pull.

Signing in uses the **device flow**: the forge shows a page, you type the
short code Files shows, and approve. No password passes through kirei.
Tokens are kept in the session's keyring ([[Passwords, Polkit and the Keyring]]),
never in a file.

It needs an OAuth app of your own on the forge. Its client ID is a public
identifier, not a secret:

- **GitHub**: github.com/settings/developers → New OAuth App, with *Enable
  Device Flow* ticked.
- **GitLab**: `<your GitLab>/-/user_settings/applications`, with the `api`
  scope and *Confidential* unticked.

### Git profiles

Git has no profiles, so Files keeps them as git's own config files, and
git in a terminal uses them too. A profile is who commits (a name and an
email) and which GitHub account pushes and pulls. **Settings → Git
profiles** makes and changes them; under **Found in your repositories**
it lists the identities your repositories already commit as, to make a
profile of in one press.

- **Folders**: give a profile folders, and every repository in them
  commits as it, the ones there now and any made later.
- **A new repository** (from a folder's menu) in a folder no profile has
  asks which profile commits there: one of yours, the global identity,
  or a name and email for that repository alone. **Commit as…** in the
  branch menu asks the same, any time.
- **Signs in as**: the account whose token git gets on push and pull.
  The account you signed in to in Files answers when it's that one; any
  other comes from the GitHub CLI (`gh auth login` for each account),
  so two accounts on github.com each push their own repositories. This
  needs *git pushes and pulls with it* on, under **Accounts**.

How it's kept:

| | |
| --- | --- |
| `~/.config/git/profiles/<name>.gitconfig` | the profile: `[user]`, and `credential.https://github.com.username` for the account |
| `include.path` in a repository's `.git/config` | that repository takes a profile |
| `includeIf "gitdir:<folder>/"` in your global git config | a profile's folders |

Choosing a profile for a repository takes away its own `user.name` and
`user.email`, and an empty credential helper that would stop git asking
for a token. Deleting a profile sends its repositories back to the
global identity.

## The file chooser for every app

```sh
kirei-files portal enable    # every app's file chooser, and what opens folders
kirei-files portal status
kirei-files portal disable   # give it all back
```

`./install` runs `enable`. The chooser offers nothing outside your home
directory. `kirei-files pick` opens it by hand.

## Configuration

```toml
[files]
hidden = false
sort = "name"              # size, modified, created, extension
descending = false
folders_first = true
density = "comfortable"    # or "compact"
view = "list"              # "grid", "columns"
bulk_rename = true
github_client_id = ""
gitlab_client_id = ""
gitlab_host = "gitlab.com"
```

## From the command line

```sh
kirei-files [FOLDER]
kirei-files --select PATH         # open PATH's folder with PATH chosen (repeatable)
kirei-files --bench list FOLDER   # time listing and sorting
```
