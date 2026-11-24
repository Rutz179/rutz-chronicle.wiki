# Export window

The GM's window (*Export Session Log*). It has two tabs: **Current chat** (this world's chat) and **Import old .txt** (see [Old logs](Old-Logs)). The window can be resized; a taller window shows more speakers.

## Campaign and session
| Field | |
|---|---|
| Campaign | The campaign's name. Starts as the world's title. |
| ID | Letters and numbers used in site links. Made from the campaign name (the world's id when the name has no Latin letters). Keep one per campaign. |
| Session `#` | The session number. Starts at the last exported number + 1. |
| Session title | Optional. |
| Date | Empty = the date of the first message. |
| Summary | One or two lines for the session list (optional). |

**Recent exports** under the session line shows your last two exports: date, number, title, and whether it was a file or a publish.

## Range
| Option | |
|---|---|
| Since last export | Messages after your last **Publish to site** from this tab. The count is shown. |
| All chat | Every message in the chat log. |
| Period | Only messages between the two times you set. |

## Speakers
**Check speakers** reads the messages and lists everyone who spoke, player characters first. Under each name you see where the portrait came from (*Recorded in play*, *Token*, *Actor*, *User avatar*, *Set by you*…). A warning shows how many have no image; those get their initials.

| Button | |
|---|---|
| Change image (remembered) | Pick a picture. It is remembered for that name in later exports too. |
| Adjust face position | Opens *Face position*: drag to move, wheel or slider to zoom, **Default** or **Save**. Saved for that picture. |
| Back to automatic | Shown only for a picture you set; goes back to the automatic one. |

The automatic picture is, in order: the one recorded when the message was sent (see *Record portraits during play* in [Settings](Settings)), the token (its dynamic ring art when the ring is on), the actor's token, the actor's portrait, the user's avatar. Out-of-character messages use the user's avatar.

Changed the range or the chat? Press **Check again**. Saving or publishing without checking reads the messages first.

## Saving and publishing
| Button | |
|---|---|
| ? (Setup guide) | Opens the setup guide. |
| Save HTML file | Downloads one file, `<campaign id>-<session id>.html`, with the portraits inside. |
| Publish to site | Uploads the session to your GitHub repository. Greyed out until the repository and token are set in the [online settings](Settings#online-settings). |

- After a publish from Current chat, the next session number is ready and the range goes back to *Since last export*. With **Site URL** set, a link to the new session appears.
- Publishing the same campaign and number again replaces that session.
- **Delete exported messages from chat after publishing** (Current chat only): after a publish, it asks once, then deletes the exported messages. This can't be undone. Saving a file never deletes anything.

Next: [Site and archive](Site-and-Archive)
