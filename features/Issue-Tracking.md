# Issue & Pull Request Tracking

Track issues and pull requests from GitHub, GitLab, Forgejo, Gitea and Codeberg directly in your Obsidian vault. Each issue and PR becomes a markdown note with metadata, making it easy to link, search, and organize your development work.

## Overview

- Track multiple repositories simultaneously
- Automatic sync on startup and in the background
- Filter by labels, assignees, reviewers, and status
- Custom filename and content templates
- Include comments in your notes

## Getting Started

### 1. Add a Repository

1. In the **Repositories** tab go to **Browse a server**
2. Pick the server and click **Load**. Nothing is loaded before you click
3. Open an owner and tick the repositories, or use **Select all**
4. Choose a profile and click **Add selected**

Or add manually by entering `owner/repo` (e.g., `LonoxX/obsidian-github-issues`).

### 2. Configure Tracking

For each repository, you can enable:

| Option                  | Description             |
| ----------------------- | ----------------------- |
| **Track Issues**        | Create notes for issues |
| **Track Pull Requests** | Create notes for PRs    |
| **Include Closed**      | Also track closed items |
| **Include Comments**    | Add comments to notes   |

### 3. Sync

[[images/vault-after-sync.png|alt=Synced issues and pull requests in the vault]]

Click the **Sync Git issues & pull requests** icon in the ribbon or use the command palette:

- **Sync all issues & pull requests**

## Filtering

### Label Filters

Only track issues/PRs with specific labels:

| Mode        | Behavior                                     |
| ----------- | -------------------------------------------- |
| **Include** | Only items **with** these labels             |
| **Exclude** | All items **except** those with these labels |

**Example:** Track only bugs and features:

- Enable label filter
- Mode: Include
- Labels: `bug, enhancement`

### Assignee Filters

Filter by who the item is assigned to:

| Mode                     | Behavior                          |
| ------------------------ | --------------------------------- |
| **Assigned to me**       | Items assigned to the token owner |
| **Assigned to specific** | Items assigned to specific users  |
| **Unassigned**           | Only unassigned items             |
| **Any assigned**         | All items with any assignee       |

### Reviewer Filters

Filter pull requests by who is requested to review:

| Mode                               | Behavior                                 |
| ---------------------------------- | ---------------------------------------- |
| **Review requested from me**       | PRs where you are requested as reviewer  |
| **Review requested from specific** | PRs with specific requested reviewers    |
| **No review requested**            | PRs without review requests              |
| **Any review requested**           | All PRs with at least one review request |

## Update Modes

Control how existing notes are updated when the GitHub item changes:

| Mode       | Behavior                                       |
| ---------- | ---------------------------------------------- |
| **None**   | Never update existing files                    |
| **Update** | Replace content (preserves [[Persist-Blocks]]) |
| **Append** | Add new content to the end                     |

## Automatic Cleanup

When enabled, closed items are automatically deleted after a configurable period (default: 30 days).

- Set the cleanup period in [[Sync-Settings]]
- Override per-file with `allowDelete: false` in frontmatter

## Example Workflow

1. **Morning:** Open Obsidian, automatic sync fetches latest issues
2. **During work:** Link issues to your daily notes using `[[Issue - 123]]`
3. **Add notes:** Write your own content in [[Persist-Blocks]]
4. **Evening:** Background sync keeps everything current

## Related

- [[Repository-Settings]] - Detailed configuration options
- [[Sync-Settings]] - Sync intervals and cleanup
- [[Markdown-Notes]] - Note templates and formatting
