# Settings Profiles

Profiles are reusable configuration templates for repositories and projects. Instead of configuring each repository or project individually, you define settings once in a profile and assign it to multiple repositories or projects.

## Profile Types

There are two types of profiles:

### Repository Profiles

Control how issues and pull requests are tracked for repositories:

| Setting            | Description                                               |
| ------------------ | --------------------------------------------------------- |
| Track Issues / PRs | Enable or disable tracking                                |
| Update Mode        | None, Update, or Append                                   |
| Folder             | Storage path for files, supports placeholders (see below) |
| Filename Template  | Filename pattern (see [[Filename-Templates]])             |
| Content Template   | Custom content template (see [[Content-Templates]])       |
| Include Comments   | Include issue/PR comments                                 |
| Include Closed     | Track closed issues/PRs                                   |
| Allow Deletion     | Auto-delete when closed or filtered out                   |
| Include Sub-Issues | Include GitHub sub-issues                                 |

### Folder placeholders

The issue and pull request folders of a repository profile accept these placeholders:

| Placeholder    | Value                                                        | Example               |
| -------------- | ------------------------------------------------------------ | --------------------- |
| `{provider}`   | Display name of the provider instance                        | `GitHub`, `Gitea`     |
| `{providerId}` | Internal id of the instance                                  | `github`, `forgejo-2` |
| `{owner}`      | Repository owner, nested GitLab groups become nested folders | `LonoxX`              |
| `{repo}`       | Repository name                                              | `LonoxX-Testing`      |

Without `{owner}` or `{repo}` the notes go into `owner/repo` subfolders, just like before. So `Issues/{provider}` stores the issues of `LonoxX/LonoxX-Testing` on GitHub in `Issues/GitHub/LonoxX/LonoxX-Testing`.

Use `{provider}` whenever you track repositories with the same name on different servers, so their notes do not mix.

[[images/profile-folders.png|alt=Repository profile with the folder Issues/{provider}]]

### Project Profiles

Control how project items are stored and displayed:

| Setting              | Description                                         |
| -------------------- | --------------------------------------------------- |
| Issue / PR Folder    | Folder path (supports `{provider}` and `{project}`) |
| Filename Template    | Filename pattern for issues and PRs                 |
| Content Template     | Custom content template                             |
| Skip Hidden Statuses | Don't sync items with hidden status columns         |
| Show Empty Columns   | Display empty Kanban columns                        |
| Include Sub-Issues   | Include GitHub sub-issues                           |

## Managing Profiles

### Default Profiles

The plugin comes with two built-in default profiles:

- **Default** (Repository) - Used for all repositories unless changed
- **Default** (Project) - Used for all projects unless changed

Default profiles can be edited but not deleted.

### Create a Profile

1. Open the **Profiles** tab in the plugin settings
2. Click the **+** button next to the profile dropdown
3. Enter a name for the profile
4. Select the type: **Repository** or **Project**
5. Configure the profile settings, they are shown right below the dropdown

### Duplicate a Profile

Click the **copy** button to create a copy of the currently selected profile. The copy will have the same settings with "(Copy)" appended to the name.

### Rename a Profile

Select a custom profile and change it under **Name** below the dropdown.

### Delete a Profile

Click the **trash** button to delete a custom profile. Any repositories or projects using this profile will be reassigned to the default profile.

## Assigning Profiles

### To Repositories

When adding a new repository, select a profile from the dropdown. You can also change the profile of an existing repository in its settings under [[Repository-Settings]].

### To Projects

When adding a new project, select a profile from the dropdown. You can also change the profile of an existing project in its settings under [[Project-Settings]].

## Example Workflow

1. Create a profile "Work Projects" with specific folder paths, update mode, and a custom content template
2. Create a profile "Open Source" with different settings
3. Assign "Work Projects" to your company repositories
4. Assign "Open Source" to your open source repositories
5. When you change a profile, all assigned repositories update automatically
