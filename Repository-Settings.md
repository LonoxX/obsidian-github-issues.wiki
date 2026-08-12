# Repository Settings

Each tracked repository has its own configuration for issues and pull requests.

## Adding Repositories

### Load from GitHub

1. Click **Load Repositories** in the settings
2. Browse **Available Repositories** tab
3. Select one or more repositories
4. Click **Add Selected Repositories**

### Add Manually

1. Click **Add Repository Manually**
2. Enter `owner/repo` format (e.g., `LonoxX/obsidian-github-issues`)
3. Press Enter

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

Each repository is assigned a profile that provides its default settings. You can change the profile in the repository settings dropdown.

See [[Settings-Profiles]] for how to create and manage profiles.

## Global Settings Override

### Ignore Global Settings

When enabled, this repository uses **only** its own settings, ignoring [[Advanced-Settings#Global Defaults]].

Useful when you need completely different behavior for specific repositories.
