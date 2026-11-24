# Site and archive

There are three ways to keep session logs. Set up only what you need; you can switch later. Players set up nothing in any of them.

| Way | Setup | What you get |
|---|---|---|
| **Files only** | None | One HTML file per session. Double-click to open; share it on Discord or anywhere. |
| **Archive** | A GitHub account | Every campaign in one private repository. Download it for the campaign list and search. |
| **Site** | GitHub + Cloudflare | A site locked to your players' emails, read from a link on phone or PC. |

GitHub and Cloudflare are free for this. Turning on Cloudflare Access (the login) asks for a payment card even on the free plan; it isn't charged.

## The setup guide
The module has a step-by-step **Setup guide** (English, Korean, Japanese): one action per step, the exact button names, and what you should see after each step. Open it from:
- the **?** button in the [export window](Export-Window)
- the button in the whispered chat message posted the first time a GM logs in
- *Configure Settings → Rutz's Session Chronicle → Online logs → **Online settings*** → **Setup guide**

In short:
1. Make a **private** GitHub repository with a README (the module can't publish to an empty one).
2. Make a fine-grained token for that repository only, with **Contents: Read and write**.
3. Put the repository (`username/repo`) and the token into the [online settings](Settings#online-settings).
4. **Publish to site** once. For *Archive*, you're done.
5. *Site*: in Cloudflare, create a Workers application from the repository. Give it the repository's name as the project name (or type the name you chose into **Cloudflare project name**). Put its address into **Site URL**.
6. *Site*: protect it with Cloudflare Access and allow your players' emails.

## What a publish does
- Each publish is one commit to the repository. Only changed files are uploaded; portraits already there are not sent again.
- The site files go into a `public` folder, next to a `wrangler.jsonc` that tells Cloudflare how to serve it. A README is added once. Don't edit these by hand.
- Cloudflare updates the site a minute or two later.

## Reading without a site
- **Files only**: double-click the saved HTML file.
- **Archive**: on GitHub, **Code → Download ZIP**, unzip and double-click `public/index.html`. Download again after new publishes.
- **Site**: **Download all** at the bottom left of the site gives the whole archive; **Save as HTML** on a session page gives one session.

## Moving the connection
The repository, branch, Cloudflare name and site URL belong to the world. The **GitHub token** is kept in this browser only, so players never see it; on another PC or browser, enter it once there.
- After a working publish, this browser remembers the connection.
- **Move connection settings** in the [online settings](Settings#online-settings) shows *This world* and *This browser*, with:
  - **Use this browser's settings**
  - **Import from file**
  - **Export to file** — tick *Include the GitHub token (don't share the file)* to take the token along.

Next: [Reading logs](Reading-Logs)
