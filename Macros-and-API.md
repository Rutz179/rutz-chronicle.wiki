# Macros & API

Once the world is ready, use `game.modules.get("rutz-chronicle").api`.

| Call | |
|---|---|
| `open()` | GM: opens the [export window](Export-Window). Others get a "GM only." warning. |
| `guide(lang)` | Opens the setup guide. `lang`: `"en"`, `"ko"` or `"ja"`; left out, Foundry's language (English when it is none of the three). |
| `online()` | GM: opens the [online settings](Settings#online-settings). |
| `mark(title)` | Posts a chapter marker, like `/scene Title`. The title is cut to 120 characters; an empty title does nothing. |

Example — a chapter macro, named after the current scene:
```js
game.modules.get("rutz-chronicle").api.mark(canvas.scene?.name ?? "New chapter");
```

## Chat commands
| Command | |
|---|---|
| `/chronicle`, `/기록`, `/記録` | Opens the export window. |
| `/scene Title`, `/장면 Title`, `/chapter Title` | Posts a chapter marker. |
