# Sovra Supabase plugin

An official [Sovra](https://github.com/Sovra-AI/SovraHarness) plugin for
[Supabase](https://supabase.com): the database, sign-in, file storage and cloud code
behind an app, all in one online service with a free plan.

Install it with one click, sign in to Supabase once in your browser, and Sovra can do
the rest for you: start a project, set up the tables your app keeps its information in,
add sign-in with email, Google or Apple, store photos and files, run code in the cloud,
answer questions about your data, and tell you when something is wrong. Anything that
costs money or deletes data asks you first. Sovra never sees or stores a password or
key: it works through your own Supabase account, and you can take that access back at
any time.

## What it does

- **Connect my Supabase account**: one sign-in in your browser; then Sovra checks it
  works and shows your projects.
- **Start a new Supabase project**: a name, a place in the world, and it is ready in a
  minute or two. Free unless you choose otherwise.
- **Set up tables for my app**: say what the app keeps track of and who may see it;
  Sovra makes the tables, the privacy rules, and the types for your code.
- **Add sign-in to my app**: accounts with email and password, a link or code by email,
  Google, Apple, GitHub and more, plus a profile for every person, wired into the app.
- **Ask questions about my data**: "how many people signed up this week?"
- **Store files and photos**: a place for uploads, with rules about who may see them.
- **Run code in the cloud**: welcome emails, payments, nightly jobs, webhooks.
- **Check on my Supabase project**: is it up, safe, fast, near a limit; what to fix first.
- **Run Supabase on this computer**: for people who build seriously and want changes
  in files, tried locally, then pushed live.
- **Disconnect Supabase**: take the access back, keep everything else.
- Two skills written by Supabase itself, **Supabase know-how** and **Database best
  practices**, so the helper checks current documentation and avoids the mistakes that
  quietly expose data. See [THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md).

## Use it

1. In Sovra open **Plugins → Made by Sovra** and choose **Install** on *Supabase*.
2. Press **Connect Supabase**. The **Connections** page opens with the address filled
   in; press **Connect**, sign in to Supabase in the browser window that opens, and
   choose **Authorize**.
3. Back in Sovra, say what you want: "set up tables for a recipe app", "add sign-in
   with Google", "how many people signed up this week?".

No account yet? Make one at <https://supabase.com/dashboard/sign-up>; the free plan
includes two projects.

## How it works

This plugin has no code of its own. It suggests one connection, Supabase's own hosted
server at `https://mcp.supabase.com/mcp` (listed in [`.mcp.json`](.mcp.json)), which
Sovra connects to with a browser sign-in. That server gives the helper Supabase's tools
for projects, tables, migrations, sign-in settings, functions, logs, advisors and
documentation, with your permissions. The skills in [`skills/`](skills) tell the helper
how to use those tools carefully, in plain words, for the jobs above.

Storage buckets and their rules are created with SQL migrations, so the connection's
storage tools stay off (Supabase's default). Creating a project or a branch quotes its
cost first and only goes ahead when you say yes.

## Making a plugin like this for another database

The same layout works for any service that offers a hosted MCP server with a browser
sign-in: copy this repository, change `.mcp.json` to the service's address, and rewrite
the skills around the jobs people actually want done. Keep the structure: one *connect*
skill that explains the sign-in, one skill per everyday job, each ending with what the
person can do next, and an `uninstall-plugin` skill that says what is kept. Sovra's
plugin rules are in
[docs/plugins.md](https://github.com/Sovra-AI/SovraHarness/blob/main/docs/plugins.md).

## Check before you share

The **Check plugin** workflow runs Sovra's own "Add from GitHub" rules on every push and
fails if anything would be left out. Locally, from a SovraHarness checkout:

```sh
cargo run -p sovra-skills --example check_repository -- /path/to/sovra-supabase Sovra-AI/sovra-supabase
```

## License

MIT. See [LICENSE](LICENSE). The two Supabase-written skills are MIT licensed by
Supabase; see [THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md).
