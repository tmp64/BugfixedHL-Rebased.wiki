BugfixedHL client and server supports three types of MOTD. On the server, all of them are *optional*.

- Text MOTD: it is sent to vanilla clients via MOTD user message. The contents are read from `motdfile` (default: `motd.txt`).
- Unicode MOTD: it is sent to clients that support Unicode via MOTD user message. The contents are read from `motdfile_unicode` (default: `motd_unicode.txt`).
- HTML MOTD: it is sent to clients that support HTML via HtmlMOTD user message. The contents are read from `motdfile_html` (default: `motd.html`).

However, the last two types require some server configuration changes.

1. Enable `sv_bhl_query_vars`. This will enable querying of `aghl_supports` client cvar to determine which MOTDs are supported.
2. If the server supports old p47 clients (like NGHL), enable `sv_bhl_query_wait_for_id` to prevent them from being kicked with `svc_bad` error.
3. Enable `sv_bhl_defer_motd`. It will defer sending of MOTD until after query response was received. It may delay showing of the MOTD dialog but usually query response arrives before client is fully loaded so there are no issues with that.