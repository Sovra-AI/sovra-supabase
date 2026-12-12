<div align="center">

<a href="https://github.com/Sovra-AI/SovraHarness"><img src="https://raw.githubusercontent.com/Sovra-AI/SovraHarness/main/crates/sovra-ui/assets/branding/sovra-logo.svg" alt="Sovra logo" width="72"></a>

<h1>Sovra Supabase plugin</h1>

<p><strong>Supabase on your own computer, set up and looked after by Sovra: a database, sign-in, file storage and background code, with nothing in the cloud.</strong></p>

<p>
  <a href="https://github.com/Sovra-AI/SovraHarness"><img alt="Official Sovra plugin" src="https://img.shields.io/badge/Sovra-official%20plugin-7c3aed"></a>
  <a href="https://github.com/Sovra-AI/sovra-supabase/actions/workflows/check.yml"><img alt="Checks" src="https://github.com/Sovra-AI/sovra-supabase/actions/workflows/check.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue"></a>
</p>

<p>
  <a href="#install">Install</a> ·
  <a href="#what-you-can-ask">What you can ask</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#make-a-plugin-like-this-for-another-database">Make one for another database</a> ·
  <a href="https://github.com/Sovra-AI/SovraHarness">Get Sovra</a>
</p>

<img src=".github/readme/card.png" alt="The Supabase plugin's card in Sovra: what it does, and an Install button" width="860">

</div>

An official [Sovra](https://github.com/Sovra-AI/SovraHarness) plugin for [Supabase](https://supabase.com), running in Docker on hardware you own. Sovra installs Docker and the Supabase tool for you, starts Supabase, and connects to it. From there you ask for what your app needs in ordinary words. No Supabase account is needed, and anything that deletes data asks you first.

## Install

1. In Sovra, open **Plugins → Made by Sovra** and choose **Install** on **Supabase**.
2. Press **Set it up here**. Sovra checks for Docker and the Supabase tool, installs what is missing (each command shows an approval card), and starts Supabase.
3. Press **Connect Supabase**. The **Connections** page opens with `http://127.0.0.1:54321/mcp` filled in; press **Add server**. There is nothing to sign in to.
4. Say what you want: *“set up tables for a recipe app”*, *“add sign-in with Google”*, *“how many people signed up this week?”*.

Your Supabase dashboard is at `http://127.0.0.1:54323`, and every email it would send is at `http://127.0.0.1:54324`. Supabase needs about 3 GB of room.

<p align="center">
  <img src=".github/readme/flow.png" alt="The Supabase card after installing: Connect Supabase, then Set it up here, Set up my tables, Add sign-in to my app and Check on it" width="860">
</p>

<p align="center"><sub>After installing, the card offers the next steps as buttons.</sub></p>

## What you can ask

Each skill also sits on Sovra's **Skills** page with a **Try the example** button.

<table>
  <tr><th align="left">Skill</th><th align="left">Say something like</th></tr>
  <tr><td><a href="skills/set-up-supabase-locally/SKILL.md"><b>Set up Supabase on this computer</b></a></td><td>“Set up Supabase on my computer so my app has a database and sign-in that I control”</td></tr>
  <tr><td><a href="skills/connect-supabase/SKILL.md"><b>Connect to my Supabase</b></a></td><td>“Is my Supabase running and connected to you? Start it if it isn't.”</td></tr>
  <tr><td><a href="skills/start-a-supabase-project/SKILL.md"><b>Start a new app with Supabase</b></a></td><td>“Start a new project for my book club app with its own Supabase on this computer”</td></tr>
  <tr><td><a href="skills/set-up-my-database/SKILL.md"><b>Set up tables for my app</b></a></td><td>“Set up tables for a recipe app where each person keeps their own recipes”</td></tr>
  <tr><td><a href="skills/add-sign-in-to-my-app/SKILL.md"><b>Add sign-in to my app</b></a></td><td>“Add sign-in to my app with email, Google and Apple, and give each person a profile”</td></tr>
  <tr><td><a href="skills/ask-my-data/SKILL.md"><b>Ask questions about my data</b></a></td><td>“How many people signed up to my app this week, and which day was busiest?”</td></tr>
  <tr><td><a href="skills/store-files-in-supabase/SKILL.md"><b>Store files and photos</b></a></td><td>“Let people in my app upload a profile photo that only they can change”</td></tr>
  <tr><td><a href="skills/run-code-in-supabase/SKILL.md"><b>Run code in the background</b></a></td><td>“Send a welcome email when someone signs up to my app”</td></tr>
  <tr><td><a href="skills/check-on-my-supabase/SKILL.md"><b>Check on my Supabase</b></a></td><td>“How is my Supabase doing? Is anything wrong, slow or unsafe?”</td></tr>
  <tr><td><a href="skills/run-supabase-on-my-server/SKILL.md"><b>Run Supabase on my own server</b></a></td><td>“Put my app's Supabase on the Linux box in my cupboard so my friends can use the app”</td></tr>
  <tr><td><a href="skills/uninstall-plugin/SKILL.md"><b>Remove Supabase from this computer</b></a></td><td>“Remove Supabase from my computer but keep a copy of my app's data first”</td></tr>
  <tr><td><a href="skills/supabase/SKILL.md"><b>Supabase know-how (from Supabase)</b></a></td><td>“Why does my Supabase app say permission denied when I read my own rows?”</td></tr>
  <tr><td><a href="skills/supabase-postgres-best-practices/SKILL.md"><b>Database best practices (from Supabase)</b></a></td><td>“Check my tables and queries against Supabase's Postgres best practices”</td></tr>
</table>

The last two skills are written by Supabase itself, so the helper checks current documentation and avoids the mistakes that quietly expose data. See [THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md).

## How it works

This plugin has no code of its own. It uses the Supabase tool (`supabase start`), which runs the whole of Supabase in Docker on your computer and serves a small local tool server at `http://127.0.0.1:54321/mcp`. Sovra connects to that address and gets Supabase's own tools for tables, migrations, keys, types, logs, advisors and documentation. The skills in [`skills/`](skills) tell the helper how to use them carefully, keeping every change as a file in your project.

Nothing in your data leaves the computer. Only documentation lookups (`search_docs`) and installs reach the internet.

<details>
<summary><b>Make a plugin like this for another database</b></summary>

<a name="make-a-plugin-like-this-for-another-database"></a>

Copy this repository and keep the structure: one *set up on this computer* skill that installs and starts the service in Docker, one *connect* skill, one skill per everyday job (tables, sign-in, data, files, background code, health), an *own server* skill, and an `uninstall-plugin` skill that says what is kept. The official card's **Connect** button comes from the `connection` entry in SovraHarness's [`official.rs`](https://github.com/Sovra-AI/SovraHarness/blob/main/crates/sovra-core/src/plugins/official.rs). Sovra's plugin rules are in [docs/plugins.md](https://github.com/Sovra-AI/SovraHarness/blob/main/docs/plugins.md).

</details>

<details>
<summary><b>Check before you share</b></summary>

The **Check plugin** workflow runs Sovra's own “Add from GitHub” rules on every push and fails if anything would be left out. Locally, from a SovraHarness checkout:

```sh
cargo run -p sovra-skills --example check_repository -- /path/to/sovra-supabase Sovra-AI/sovra-supabase
```

</details>

## License

[MIT](LICENSE). The two Supabase-written skills are MIT licensed by Supabase; see [THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md).
