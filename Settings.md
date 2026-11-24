# Settings

*Configure Settings → Rutz's Session Chronicle*. Only the GM sees them.

## In the settings list
| Entry | | |
|---|---|---|
| Session log | **Open export window** | The same window as the chat button. See [Export window](Export-Window). |
| Online logs | **Online settings** | Opens the online settings window below. Not needed for HTML files. |
| Record portraits during play | On | Keeps each speaker's image path on the message, so the portrait is found even after the token or actor is deleted. |

## Online settings
Needed only for **Publish to site**. Saving HTML files needs none of them. At the top: **Setup guide** and **Move connection settings** (see [Moving the connection](Site-and-Archive#moving-the-connection)).

| Setting | Default | |
|---|---|---|
| GitHub repository | empty | `owner/repo`. A private repository is recommended. |
| Branch | `main` | |
| GitHub token | empty | Stored in this browser only. Give it *Contents: Read and write* on that repository only. |
| Cloudflare project name | empty | Only if the Cloudflare project's name differs from the repository's. Empty: taken from the site URL, else the repository name. |
| Site URL | empty | e.g. `https://session-logs.your-account.workers.dev`. Used for the link after publishing. |

## Hotkey
*Configure Controls → Rutz's Session Chronicle → **Export session log*** opens the export window. No key is set by default.

Next: [FAQ](FAQ)
