# Old logs

Chat you exported from Foundry before (**Export Chat Log**, a `.txt` file) can become a session log too.

1. Export window → **Import old .txt** tab.
2. **Choose file** and pick the `.txt`.
3. The session number and title are read from the file name, for example `Campaign_30_Title.txt` → #30 "Title". The date comes from the first message. Anything you typed yourself stays.
4. **Check speakers**, fix portraits, then **Save HTML file** or **Publish to site**.

## Portraits
Old files only have names, so the module looks for a picture in this order: a picture you set for that name, an actor in this world with that name, a user with that name, then art from any actor compendium (translated names count). "Goblin 2" and "Name (Other name)" are matched too.

**Old mappings.json** reads the name → image table of the old converter and keeps every line as a picture you set.

## Limits
- Rolls come only from lines like `1d20 + 5 = 12 + 5 = 17`. Check names, outcomes, DCs and targets aren't in the file, so the log shows a note that some details are missing.
- Importing doesn't move *Since last export* or the session number of your current chat.

Next: [Settings](Settings)
