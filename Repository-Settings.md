# Repository Settings

Each tracked repository has its own configuration for issues and pull requests.

## Adding Repositories

Repositories are managed in the **Repositories** tab of the plugin settings. **Add repository** sits at the top, followed by the list of tracked repositories and **Browse a server** at the bottom.

### Add Manually

1. Enter `owner/repo` under **Add repository** (e.g., `LonoxX/obsidian-github-issues`)
2. Choose the server and the profile
3. Click **Add** or press Enter

[[images/add-repository.png|alt=Add repository in the Repositories tab]]

### Browse a server

1. In the **Repositories** tab go to **Browse a server**
2. Pick the server and click **Load**. Nothing is loaded before you click
3. Open an owner and tick the repositories, or use **Select all**
4. Choose a profile and click **Add selected**

[[images/browse-repositories.png|alt=Browse a server directly in the Repositories tab]]

## The repository list

[[images/settings-overview.png|alt=Repositories tab with one collapsible group per provider]]

- One collapsible group per provider
- A search field appears with more than six repositories

### Select several repositories

Tick repositories, or a whole provider group, then use **Remove selected**. Notes stay in your vault.

[[images/bulk-select.png|alt=Provider groups, one opened, with the bar for Select all, Deselect all and Remove selected]]

## Settings of a repository

Each row has **Sync now**, **Configure** (gear) and **Remove**. The gear opens the settings below the row:

- **Provider** and **Profile** of the repository
- **Escape hash tags** for this repository
- the **Issues** and **Pull requests** settings described below

[[images/repository-settings.png|alt=Settings of a single repository, opened below its row]]

## Issues Settings

### Track Issues

Enable or disable issue tracking for this repository.

### Issues Folder

Where issue files will be stored. Default structure: `GitHub/<owner>/<repo>/`

### Use Custom Folder

Instead of the default `Owner/Repository` structure, place all issues in a custom folder.

| Option   | Result                                 |
| -------- | -------------------------------------- |
| Disabled | `GitHub/LonoxX/my-repo/Issue - 123.md` |
| Enabled  | `My Custom Folder/Issue - 123.md`      |

### Issue Update Mode

How to handle updates when an issue changes on GitHub:

| Mode   | Behavior                                              |
| ------ | ----------------------------------------------------- |
| None   | Don't update existing files                           |
| Update | Replace entire content (preserves [[Persist-Blocks]]) |
| Append | Add new content to the end                            |

### Allow Issue Deletion

When enabled, issue files are deleted when:

- The issue is closed (after cleanup period)
- The issue no longer matches your filters
- The issue is deleted on GitHub

### Filename Template

Template for issue filenames. See [[Filename-Templates]] for variables.

Default: `Issue - {number}`

### Custom Content Template

Use a custom markdown template instead of the default format. See [[Content-Templates]].

### Include Issue Comments

Include comments in the generated markdown files.

### Include Closed Issues

Track closed issues (not just open ones). Useful for maintaining a knowledge base.

### Include Sub-Issues

Include GitHub sub-issues. See [[Sub-Issues]] for details.

## Pull Requests Settings

All PR settings mirror the issue settings:

- **Track pull requests** - Enable/disable PR tracking
- **Pull requests folder** - Storage location
- **Use custom folder** - Custom folder path
- **PR Update Mode** - none/update/append
- **Allow PR Deletion** - Auto-delete closed PRs
- **Filename Template** - Default: `PR - {number}`
- **Custom Content Template** - Custom markdown template
- **Include PR Comments** - Include comments
- **Include Closed PRs** - Track closed PRs

## Label Filters

Filter issues/PRs by their GitHub labels.

### Enable Label Filter

Turn on label-based filtering.

### Filter Mode

| Mode    | Behavior                                           |
| ------- | -------------------------------------------------- |
| Include | Only track items **with** these labels             |
| Exclude | Track all items **except** those with these labels |

### Label Filters

Comma-separated list of labels (case-sensitive).

Example: `bug, enhancement, help wanted`

### Fetch Labels

Click **Fetch available labels** to load labels from the repository.

## Assignee Filters

Filter issues/PRs by who they're assigned to.

### Enable Assignee Filter

Turn on assignee-based filtering.

### Filter Mode

| Mode                 | Behavior                               |
| -------------------- | -------------------------------------- |
| Assigned to me       | Only items assigned to the token owner |
| Assigned to specific | Items assigned to specific users       |
| Unassigned           | Only unassigned items                  |
| Any assigned         | All items with any assignee            |

### Specific Assignees

When using "Assigned to specific", enter comma-separated usernames.

### Fetch Collaborators

Click **Fetch collaborators** to load users from the repository.

## Reviewer Filters

Filter pull requests by requested reviewers. This filter only applies to pull requests.

### Enable Reviewer Filter

Turn on reviewer-based filtering for pull requests.

### Filter Mode

| Mode                           | Behavior                                       |
| ------------------------------ | ---------------------------------------------- |
| Review requested from me       | Only PRs where you are requested as a reviewer |
| Review requested from specific | PRs with specific requested reviewers          |
| No review requested            | Only PRs with no review requests               |
| Any review requested           | All PRs with at least one review request       |

### Specific Reviewers

When using "Review requested from specific", enter comma-separated usernames.

### Fetch Collaborators

Click **Fetch collaborators** to load users from the repository.

## Profile

Each repository is assigned a profile that provides its default settings. Change it with the gear icon.

See [[Settings-Profiles]] for how to create and manage profiles.

## Global Settings Override

### Ignore Global Settings

When enabled, this repository uses **only** its own settings, ignoring [[Advanced-Settings#Global Defaults]].

Useful when you need completely different behavior for specific repositories.
