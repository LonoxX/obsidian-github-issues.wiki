# Projects Integration

Integrate GitHub Projects (v2), Gitea projects and GitLab issue boards with your Obsidian vault. View your project boards as Kanban views and track project-specific metadata like status, priority, and iterations.

## Overview

- GitHub Projects across organizations, Gitea projects and GitLab boards of your tracked repositories
- Visual Kanban board in Obsidian
- Custom field support (status, priority, iteration)
- Project-specific templates

## Getting Started

### 1. Load Projects

1. Open the **Projects** tab in the plugin settings (shown when a server is enabled)
2. Under **Browse projects** pick the server and click **Load**
3. Tick the projects, or use **Select all**
4. Click **Add selected**

GitHub loads the projects of your account and organizations, Gitea and GitLab those of your tracked repositories.

### 2. Configure Storage

For each project, configure where files are stored:

**Folder Template Variables:**

| Variable           | Description           | Example      |
| ------------------ | --------------------- | ------------ |
| `{provider}`       | Name of the server    | `Gitea`      |
| `{providerId}`     | Internal id of server | `forgejo-2`  |
| `{project}`        | Project title         | `My Project` |
| `{owner}`          | Project owner         | `LonoxX`     |
| `{project_number}` | Project number        | `1`          |

**Default:** `{provider}/{project}`, for example `GitHub/My Project/` or `Gitea/My Project/`

## Kanban View

Open the Kanban board with: **Open projects kanban** (command palette)

[[images/kanban.png|alt=Kanban board of a Gitea project]]

[[images/kanban-github.png|alt=Kanban board of a GitHub project]]

### GitLab boards

GitLab places the cards by rules, the plugin does the same:

- closed issues go to **Closed**
- open issues go to the first list whose label, assignee or milestone they match
- all other open issues go to **Open**

Project boards come from your tracked repositories, group boards from the groups they belong to.

[[images/kanban-gitlab.png|alt=Kanban board of a GitLab issue board]]

### Features

- Visual board organized by status columns
- Tab navigation between projects
- Click cards to open the note
- Read-only: the board mirrors the server, nothing is changed there

### Customize Columns

1. Open project settings
2. Find **Status Columns** section
3. **Drag** to reorder columns
4. **Toggle visibility** (eye icon) to show/hide
5. Click **Refresh columns** to reload them

**Options:**

- **Show Empty Columns:** Display columns with no items
- **Skip Hidden Statuses:** Don't sync items with hidden status

## Project Template Variables

When using templates with projects, additional variables are available:

| Variable                       | Description                 |
| ------------------------------ | --------------------------- |
| `{project}`                    | Project title               |
| `{project_id}`                 | Project ID (stable, unique) |
| `{project_url}`                | Project URL                 |
| `{project_number}`             | Project number              |
| `{project_status}`             | Item's status               |
| `{project_priority}`           | Priority value              |
| `{project_iteration}`          | Iteration/sprint name       |
| `{project_iteration_start}`    | Iteration start date        |
| `{project_iteration_duration}` | Iteration duration          |
| `{project_fields}`             | All custom fields as YAML   |
| `{project_field:FieldName}`    | Specific custom field       |

### Why `{project_id}` matters

The default note format writes `project_id` into the frontmatter automatically. If you use a
**custom content template**, add it yourself:

```markdown
project_id: "{project_id}"
```

The Kanban view uses this ID to decide which board a note belongs to. Without it the plugin
falls back to the folder path and the project title, which is ambiguous if two projects share
a folder or have the same name. The ID is stable and unique, so the assignment stays correct
in those cases.

Wrap it in a conditional so plain repository issues, which have no project data, don't get an
empty field. Keeping the line break _inside_ the block avoids leaving a blank line behind:

```markdown
url: "{url}"{project_id:
project: "{project}"
project_id: "{project_id}"
project_status: "{project_status}"}
tags:
```

## Conditional Content

Show content only when the issue is in a project:

```markdown
{project:## Project Info

- **Project:** [{project}]({project_url})
- **Status:** {project_status}
  {project_priority:- **Priority:** {project_priority}}
  {project_iteration:- **Iteration:** {project_iteration}}
  }
```

## Example Template

```markdown
---
title: "{title_yaml}"
project: "{project}"
project_id: "{project_id}"
status: "{project_status}"
priority: "{project_priority}"
---

# {title}

{project:> **Project:** [{project}]({project_url}) | **Status:** {project_status}
}

{body}
```

## Workflow Example

1. Create a project or board for your sprint on GitHub, Gitea or GitLab
2. Add issues to the project with status columns
3. Sync with Obsidian - issues get project metadata
4. Open Kanban view to see your sprint board
5. Change the status on the server, the board follows on the next sync
6. Link project issues in your daily notes

## Related

- [[Project-Settings]] - Detailed configuration
- [[Template-Variables#GitHub Projects]] - All project variables
- [[Example-Templates#Project Template]] - Complete template example
