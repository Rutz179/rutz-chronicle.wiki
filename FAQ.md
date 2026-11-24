# FAQ

**I can't find the book button.**
It sits in the chat log's button row, next to Foundry's export and clear-chat buttons, and only the GM sees it. Type `/chronicle` in chat, or use *Configure Settings → Rutz's Session Chronicle → Session log → Open export window*. You can also set a hotkey ([Settings](Settings#hotkey)).

**Publish to site is greyed out.**
The repository and token aren't set in this browser. That's expected if you only save HTML files. To publish, fill in the [online settings](Settings#online-settings); the token is entered per browser.

**"The repository is empty."**
Add a README on GitHub, then publish again.

**An error with 401, 403 or 404.**
401: the token is wrong or expired; make a new one. 403 / 404: check the `owner/repo` spelling, that the token is for that repository, and *Contents: Read and write*.

**Published, but the site didn't change.**
Cloudflare needs a minute or two. Refresh, or check the project's deployments in Cloudflare.

**Since last export shows every message again.**
It counts from your last **Publish to site** from Current chat. Saving an HTML file doesn't move it. Use **Period** to pick the time yourself.

**Someone has initials instead of a portrait.**
In the speaker list, use the picture button (*Change image (remembered)*). Pictures that can't be read (videos, or images from another site that blocks copying) show as *Couldn't read image*.

**A portrait shows the wrong part of the face.**
Use *Adjust face position* and save. It's kept for that picture.

**Can players see whispers?**
Yes: whispers and blind rolls are in the log, marked with a badge, and everyone who can read the log sees them. Leave them out of the range or delete them before exporting.

**I published the same session twice.**
The same campaign and session number replaces the earlier copy, so nothing is doubled.

**Does it work in my system?**
Yes. Text, portraits, rolls and natural d20s work in every system. Pathfinder 2e and D&D 5e add the kind of roll, target, DC and outcome. See [What each system shows](Reading-Logs#what-each-system-shows).

**Who can see the site?**
Only the emails you allow in Cloudflare Access. Each GM has their own repository and site, so the logs stay on your accounts.

**Bugs and questions:** [Issues](https://github.com/Rutz179/rutz-chronicle/issues) · [Discord](https://discord.gg/bB7Ca666Bv)
