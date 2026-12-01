# Sovra Supabase plugin

An official [Sovra](https://github.com/Sovra-AI/SovraHarness) plugin for
[Supabase](https://supabase.com), **running on your own computer in Docker**: the
database, sign-in, file storage and background code behind an app, with nothing in the
cloud and every byte of data on hardware you own.

Install it with one click. Sovra then installs Docker and the Supabase tool for you (each
step asks first), starts Supabase on your computer, and connects to it. From there it can
set up the tables your app keeps its information in, add sign-in with email, Google or
Apple, store photos and files, run code in the background, answer questions about your
data, tell you when something is wrong, keep backups, and move it all to a server you own
when the app goes live. Anything that deletes data asks you first. No Supabase account is
needed.

## What it does

- **Set up Supabase on this computer**: Docker, the Supabase tool, a project folder,
  `supabase start`, and Sovra's connection to it.
- **Connect to my Supabase**: check it is running and connected; start or stop it.
- **Start a new app with Supabase**: a folder with its own Supabase; one or several.
- **Set up tables for my app**: say what the app keeps track of and who may see it;
  Sovra writes the tables, the privacy rules and the types for your code, as files in
  your project.
- **Add sign-in to my app**: accounts with email and password, a link or code by email,
  Google, Apple, GitHub and more, plus a profile for every person, wired into the app.
  Emails stay on your computer while you build.
- **Ask questions about my data**: "how many people signed up this week?"
- **Store files and photos**: a place for uploads, with rules about who may see them.
- **Run code in the background**: welcome emails, payments, nightly jobs, webhooks.
- **Check on my Supabase**: running, safe, fast, enough disk, a recent backup.
- **Run Supabase on my own server**: Supabase's self-hosting setup on a home server,
  mini PC or rented machine, behind a web address with a padlock, with backups and
  updates.
- **Remove Supabase from this computer**: keep a copy first, then take it off.
- Two skills written by Supabase itself, **Supabase know-how** and **Database best
  practices**, so the helper checks current documentation and avoids the mistakes that
  quietly expose data. See [THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md).

## Use it

1. In Sovra open **Plugins → Made by Sovra** and choose **Install** on *Supabase*.
2. Press **Set it up here**. Sovra checks for Docker and the Supabase tool, installs
   what is missing (each command shows an approval card), and starts Supabase.
3. Press **Connect Supabase** on the card. The **Connections** page opens with
   `http://127.0.0.1:54321/mcp` filled in; press **Add server**. Nothing to sign in to.
4. Say what you want: "set up tables for a recipe app", "add sign-in with Google",
   "how many people signed up this week?".

Your Supabase dashboard is at `http://127.0.0.1:54323`, and every email it would send
is at `http://127.0.0.1:54324`.

## How it works

This plugin has no code of its own. It uses the Supabase tool (`supabase start`), which
runs the whole of Supabase in Docker on your computer and serves a small local tool
server at `http://127.0.0.1:54321/mcp`. Sovra connects to that address (it is on your
computer, so there is nothing to sign in to) and gets Supabase's own tools for tables,
migrations, keys, types, logs, advisors and documentation. The skills in
[`skills/`](skills) tell the helper how to use those tools and the Supabase tool's
commands carefully, in plain words, keeping every change as a file in your project.

Nothing in your data leaves the computer. The one thing that reaches the internet is
documentation lookup (`search_docs`), and installs.

## Making a plugin like this for another database

Copy this repository and keep the structure: one *set up on this computer* skill that
installs and starts the service in Docker, one *connect* skill, one skill per everyday
job (tables, sign-in, data, files, background code, health), an *own server* skill, and
an `uninstall-plugin` skill that says what is kept. The official card's **Connect**
button comes from the `connection` entry in SovraHarness's
[`official.rs`](https://github.com/Sovra-AI/SovraHarness/blob/main/crates/sovra-core/src/plugins/official.rs).
Sovra's plugin rules are in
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
