# Providers

The plugin reads issues and pull requests from several kinds of servers. Each server you connect is a **provider instance** with its own token.

[[images/providers.png|alt=Provider overview in the plugin settings]]

| Provider                   | Issues | Pull / Merge Requests | Sub-issues | Projects |
| -------------------------- | :----: | :-------------------: | :--------: | :------: |
| GitHub                     |   ✓    |           ✓           |     ✓      |    ✓     |
| GitLab (incl. self-hosted) |   ✓    |           ✓           |     ✓      |    ✓     |
| Gitea                      |   ✓    |           ✓           |     –      |    ✓     |
| Forgejo (incl. Codeberg)   |   ✓    |           ✓           |     –      |    –     |

On GitLab, projects are issue boards. Forgejo has project boards on its website, but does not offer them through its API yet.

The plugin only reads from your servers. It never creates or changes issues, pull requests or comments.

## Adding a server

In the **Providers** tab pick the type under **Add server** and click **Add**.

You can add as many instances as you need, for example:

- a second GitHub account or your own GitHub server
- several self-hosted GitLab servers
- Codeberg next to your own Forgejo or Gitea server

Each row shows the connection status. The toggle switches a server on or off, the gear opens its settings.

[[images/provider-settings.png|alt=Settings of a Forgejo / Gitea server, opened below its row]]

Every server has the settings below. The first GitHub server always talks to github.com and has no address or display name.

| Setting                 | Description                                                                          |
| ----------------------- | ------------------------------------------------------------------------------------ |
| Server                  | Address of the server. Leave it empty for github.com, gitlab.com or codeberg.org     |
| Display name            | Optional label. It is shown in the settings and used by the `{provider}` placeholder |
| Store token in keychain | Keep the token in Obsidian's keychain (recommended, Obsidian 1.11+)                  |
| Access token            | Personal access token for this server                                                |
| Connection              | **Check** tests the token and shows the account it belongs to                        |

The first GitHub server cannot be removed.

Gitea projects and GitLab issue boards are read through the API of the server. Forgejo does not offer a project API yet, so its projects cannot be loaded.

## Tokens

Create a token with read access only. The plugin needs nothing else.

### GitHub

- **Classic token:** scopes `repo` and `read:org`, plus `read:project` for GitHub Projects
- **Fine-grained token:** read access to _Issues_, _Pull requests_ and _Metadata_ of the selected repositories

For your own GitHub server enter the address under **Server**, for example `https://github.example.com`. The API paths are added automatically.

### GitLab

Create a personal, group or project access token with the scope `read_api` (GitLab - Preferences - Access Tokens). A project access token is the safest choice if you only track a single project.

### Forgejo, Gitea and Codeberg

Forgejo is a fork of Gitea and both share the same API, so one provider type covers Codeberg, Forgejo and Gitea.

Create a token under **Settings - Applications** with these scopes:

- `read:issue`
- `read:repository`
- `read:user`
- `read:organization` (only needed for repositories of your organizations)

## Removing a server

Open the server with the gear icon and click **Remove**. Its tracked repositories are removed too, notes stay in your vault.

[[images/confirm-remove-provider.png|alt=Confirmation before removing a server]]

## Same repository name on several servers

When the same `owner/repository` exists on more than one server, give each server its own folder with the `{provider}` placeholder, see [[Settings-Profiles#folder-placeholders]]. Otherwise the notes of both servers would end up in the same folder.
