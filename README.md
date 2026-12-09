# SurbeyLabs Bot Office

A live isometric office for the SurbeyLabs bot team, with the Shipping commands panel built in as a second tab on the same page.

This site is a static page. It does not store the private keys in the repository. Open it with one private link that carries both keys in the URL hash:

`https://<pages-host>/#o=YOUR_OFFICE_FEED_KEY&c=YOUR_COMMANDS_KEY`

The page saves both keys on the device, so the plain URL works afterwards there. If no key is known, the page asks you to paste the private link.

Old links still work: a bare `/#office-key` connects the office, and `commands.html#commands-key` redirects to `/?v=commands#c=commands-key`.

Anyone with the full link can read and post to the feeds, so keep it private.
