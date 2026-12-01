---
name: set-up-my-database
description: Use when someone wants to set up, change or look at the tables their app keeps its information in — "my app needs to remember recipes and who made them", add a column, add a relationship, keep each person's data private, list the tables, or get the types for their code — on the Supabase running on their computer.
metadata:
  sovra-title: Set up tables for my app
  sovra-example: Set up tables for a recipe app where each person keeps their own recipes
---

# Set up the information an app keeps

Supabase keeps an app's information in a Postgres database on this computer, as tables.
This skill turns a plain description of an app into tables with the right privacy rules,
and keeps every change as a file in the project folder (`supabase/migrations/`), so the
history is complete, lives with the app, and can be replayed on any other computer or
server the person owns.

If you have no Supabase tools (`list_tables`, `execute_sql`), use the **Connect to my
Supabase** skill first. Before writing any table, read the **Database best practices
(from Supabase)** skill and the security checklist in the **Supabase know-how (from
Supabase)** skill: they list the mistakes that quietly expose data. Use `search_docs`
when unsure (it reads Supabase's public documentation; nothing about their data leaves
the computer).

## 1. Understand the app in plain words

Ask only what you need, one question at a time:

- What does the app keep track of? (recipes, bookings, customers, posts)
- Who can see what? "Everyone can read, only the author can change" is the most common
  answer. "Only the person themselves" is the next. Say these two back as choices.
- Do people sign in? If yes, each table that belongs to someone gets a `user_id` that
  points at their account (`auth.users`). If sign-in is not set up yet, offer the
  **Add sign-in to my app** skill afterwards.

Then describe the tables you plan in a short plain list ("A *recipes* table: title,
ingredients, steps, who made it, when") and confirm before changing anything.

## 2. Look before you change

Run `list_tables` (schema `public`) and `list_migrations`, and read the files in
`supabase/migrations/`, so you build on what is there instead of making duplicates.

## 3. Make the change as a migration file, then apply it

1. `supabase migration new <short_name>` (snake_case, for example `create_recipes`)
   makes an empty, timestamped file in `supabase/migrations/`.
2. Write the SQL into that file with `write_file`.
3. Apply it to the running database with `supabase migration up`. (Never `supabase db
   reset` to apply a change: it wipes the local data; use it only when they ask for a
   clean start, and say so.)

Use `execute_sql` for reading, for trying a query before you save it, and for one-off
data fixes the person asks for; never for structure, so the files stay the truth.

Every table gets:

- `id uuid primary key default gen_random_uuid()` and `created_at timestamptz not null
  default now()`, lowercase snake_case names, and `text` rather than `varchar`.
- A foreign key for every relationship, with an index on that column.
- **Row Level Security switched on** (`alter table … enable row level security`) and
  policies that match the answer to "who can see what":
  - everyone reads: `for select to anon, authenticated using (true)`
  - only the owner changes: `for insert … with check ((select auth.uid()) = user_id)`,
    and `for update … using (…) with check (…)`, and `for delete … using (…)`
  - only the person themselves: the same, with `select` limited too.

  Never write `using (true)` on insert, update or delete, and never use
  `auth.role()` or anything from `user_metadata` in a policy.

Destructive changes (dropping a table or column, changing a type that loses data) need a
clear sentence about what is lost and a yes from the person before you apply them.

## 4. Check your work

1. `get_advisors` with type `security`, then `performance` (or `supabase db lint`).
   Fix what is reported with another migration, and explain each fix in one line.
2. Insert and read a test row through `execute_sql` only if the table is new and empty,
   and delete it afterwards. Never add test rows to a table that has real data.
3. If the app is built in Sovra's Code workspace, run
   `supabase gen types typescript --local > src/types/supabase.ts` (or where the
   project keeps types) and use those types in the code.
4. Sample data the app should always start with goes in `supabase/seed.sql`.

## 5. Finish: say what the app can now remember

This is required, and it is your last message. In plain words, list each table and
who can see and change it, in one line each, and that the change is saved as a file in
the project. Then list what they can do next:

- **Put information in:** say "add my first three recipes"
- **Let people sign in:** say "add sign-in to my app"
- **Ask about the data:** say "how many recipes are there?"
- **See the tables:** `http://127.0.0.1:54323` → Table Editor

Never end the turn on a tool's output with no words.
