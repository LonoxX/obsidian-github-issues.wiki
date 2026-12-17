# Getting Started

This guide walks you through the first setup, from the token to the first synced notes.

## Installation

### Via Community Plugins (Recommended)

1. Open Obsidian Settings
2. Navigate to **Community Plugins**
3. Click **Browse** and search for "Git Issues and Pull Requests"
4. Click **Install** and then **Enable**

### Manual Installation

1. Download the latest release from [GitHub Releases](https://github.com/LonoxX/obsidian-github-issues/releases)
2. Extract to `<vault>/.obsidian/plugins/github-issues/`
3. Enable the plugin in **Community Plugins**

## Setup assistant

On the first start the plugin opens a short setup assistant. It guides you through the first connection in four steps:

1. **Welcome**, with a short overview

   [[images/assistant-welcome.png|alt=Setup assistant, welcome step]]

2. **Provider**: choose GitHub, GitLab or Forgejo / Gitea (Codeberg)

   [[images/assistant-provider.png|alt=Setup assistant, choose the provider]]

3. **Connect**: enter the server address (self-hosted only) and a token, then click **Check connection**

   [[images/assistant-connect.png|alt=Setup assistant, connect the server]]

4. **Repository**: add the first repository and the folders for issues and pull requests, then sync

You can skip the assistant at any time. It is also available later in the **Providers** tab under **Setup assistant** and as the command **Open setup assistant**.

## The settings

Open Obsidian Settings - **Git Issues and Pull Requests**. Below the header with the links to the wiki, bug reports and support, the settings are split into tabs:

| Tab              | Content                                                    |
| ---------------- | ---------------------------------------------------------- |
| **Repositories** | Add a repository, tracked repositories, browse a server    |
| **Profiles**     | Folders, templates and filters shared by many repositories |
| **Projects**     | GitHub and Gitea projects, GitLab boards                   |
| **Providers**    | Your servers and their tokens, the setup assistant         |
| **General**      | Sync and advanced settings                                 |

[[images/settings-overview.png|alt=Plugin settings with the Repositories tab]]

As long as no server is connected, the settings point you to **Providers** first.

## Connect a server without the assistant

1. Create a read-only token on your server, see [[Providers#tokens]] for the required scopes
2. In the **Providers** tab switch the server on and click its gear icon
3. For self-hosted servers enter the **Server** address
4. Paste the token under **Access token**, or enable **Store token in keychain** (recommended, Obsidian 1.11+)
5. Click **Check** to test the connection

More servers, for example Codeberg, your own Forgejo or a second GitHub account, are added with **Add server**, see [[Providers]].

## Add Your First Repository

### Option 1: Add manually

1. Open the **Repositories** tab
2. Enter the repository in `owner/repo` format under **Add repository**
3. Choose the server it lives on and a profile, see [[Settings-Profiles]]
4. Click **Add** or press Enter

[[images/add-repository.png|alt=Form to add a repository manually]]

### Option 2: Browse a server

1. In the **Repositories** tab go to **Browse a server**
2. Pick the server and click **Load**. Nothing is loaded before you click
3. Open an owner and tick the repositories, or use **Select all**
4. Choose a profile and click **Add selected**

[[images/browse-repositories.png|alt=Browse a server directly in the Repositories tab]]

Tracked repositories are grouped by server.

## Run Your First Sync

1. Click the **Sync** button in the ribbon (left sidebar), or
2. Run the command **Sync all issues & pull requests**

Each issue and pull request becomes a Markdown note with its metadata as properties:

[[images/vault-after-sync.png|alt=Synced issues and pull requests in the vault]]

## Next Steps

- [[Providers]] - Add more servers and instances
- [[Settings-Profiles]] - Set up reusable configuration profiles
- [[Repository-Settings]] - Configure issue/PR tracking per repository
- [[Project-Settings]] - Set up projects and the Kanban view
- [[Sync-Settings]] - Configure automatic sync and cleanup
- [[Template-Variables]] - Customize how notes are generated
