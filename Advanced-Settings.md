# Advanced Settings

Configure date formatting, content escaping, and global defaults.

[[images/advanced-settings.png|alt=Advanced settings in the General tab]]

### Examples

| Format                | Output                |
| --------------------- | --------------------- |
| `yyyy-MM-dd`          | `2026-01-15`          |
| `yyyy-MM-dd HH:mm`    | `2026-01-15 14:30`    |
| `yyyy-MM-dd HH:mm:ss` | `2026-01-15 14:30:45` |
| `dd.MM.yyyy`          | `15.01.2026`          |
| `MMMM d, yyyy`        | `January 15, 2026`    |

**Default:** Empty (uses system locale)

## Content Escaping

### Body Content Escaping

Security level for handling content from GitHub. This affects issue/PR body text and comments.

| Mode            | Description                 | Use Case                          |
| --------------- | --------------------------- | --------------------------------- |
| **Disabled**    | No escaping                 | Trust all content (security risk) |
| **Normal**      | Basic escaping              | Templater/Dataview compatibility  |
| **Strict**      | Remove dangerous characters | General use (recommended)         |
| **Very Strict** | Minimal allowed characters  | Maximum security                  |

Switching to **Disabled** asks for confirmation:

[[images/confirm-disable-escaping.png|alt=Confirmation before disabling escaping]]

### Escape Hash Tags

Escape `#` characters to prevent unintended Obsidian tags.

**Example:** `#1337-YesSr` becomes `\#1337-YesSr`

**When to enable:**

- Issue/PR titles or bodies contain hashtags that aren't meant as Obsidian tags
- You see unexpected tags in your notes

**Default:** Disabled

## Global Defaults

Default settings applied to all repositories. Individual repositories can override these settings.

### Issues Defaults

| Setting           | Description               | Default            |
| ----------------- | ------------------------- | ------------------ |
| Update mode       | How to handle updates     | None               |
| Allow deletion    | Auto-delete closed issues | Yes                |
| Folder            | Default issue folder      | `GitHub`           |
| Filename template | Default filename pattern  | `Issue - {number}` |
| Content template  | Custom content template   | (none)             |
| Include comments  | Include issue comments    | Yes                |

### Pull Requests Defaults

| Setting           | Description              | Default                |
| ----------------- | ------------------------ | ---------------------- |
| Update mode       | How to handle updates    | None                   |
| Allow deletion    | Auto-delete closed PRs   | Yes                    |
| Folder            | Default PR folder        | `GitHub Pull Requests` |
| Filename template | Default filename pattern | `PR - {number}`        |
| Content template  | Custom content template  | (none)                 |
| Include comments  | Include PR comments      | Yes                    |

### Override Behavior

Repositories can override global defaults by:

1. **Partially:** Change specific settings per repository
2. **Completely:** Enable "Ignore global settings" to use only repository-specific settings
