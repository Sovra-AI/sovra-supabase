---
name: store-files-in-supabase
description: Use when someone wants their app to keep files — profile photos, pictures, documents, PDFs, audio, uploads of any kind — in Supabase Storage, decide who may see them, or show them in the app.
metadata:
  sovra-title: Store files and photos
  sovra-example: Let people in my app upload a profile photo that only they can change
---

# Store files and photos

Supabase Storage keeps files in **buckets** (folders with their own rules). A bucket is
either **public** (anyone with the link can view, good for profile pictures and product
photos) or **private** (only people the rules allow, good for documents and receipts).

If you have no Supabase tools, use the **Connect my Supabase account** skill first.
Read the security checklist in the **Supabase know-how (from Supabase)** skill before
writing storage rules, and use `search_docs` ("storage access control") for the exact
policy shapes.

## 1. Ask the little that matters

- What kind of files, and roughly how big? (Free projects include 1 GB of storage and a
  50 MB limit per file; say so if they plan large videos.)
- Who may see them: everyone with the link, only signed-in people, or only the owner?
- Who may upload and replace them? Usually "the signed-in owner".

Suggest one bucket per kind of file, named plainly (`avatars`, `documents`).

## 2. Create the bucket and its rules with a migration

The connection's storage tools are limited, so do this in SQL through
`apply_migration` (name it `create_avatars_bucket`):

- Create the bucket: `insert into storage.buckets (id, name, public) values
  ('avatars', 'avatars', true) on conflict do nothing;` and set
  `file_size_limit` and `allowed_mime_types` when they gave a size or kind.
- Policies on `storage.objects` for that `bucket_id`:
  - public viewing: `for select to anon, authenticated using (bucket_id = 'avatars')`
  - owner uploads into their own folder: `for insert to authenticated with check
    (bucket_id = 'avatars' and (storage.foldername(name))[1] = (select
    auth.uid())::text)`
  - owner replaces and deletes: the same condition on `for update` (both `using` and
    `with check`) and `for delete`. Replacing a file (upsert) needs select, insert
    **and** update, so grant all three to the owner.

Run `get_advisors` (security) afterwards and fix anything it flags.

## 3. Put it in the app

If the person is building the app in Sovra's Code workspace, add the upload and display
code with `write_file`, using the project's existing Supabase client:

- Upload: `supabase.storage.from('avatars').upload(`${user.id}/avatar.png`, file, { upsert: true })`
- Show a public file: `supabase.storage.from('avatars').getPublicUrl(path).data.publicUrl`
- Show a private file: `createSignedUrl(path, 3600)` and explain that the link stops
  working after an hour on purpose.
- Keep the file's path in the owner's row (for example `profiles.avatar_url`) with a
  migration if the column does not exist.

Resize images in the browser before upload when they will be shown small; say so if you
add it.

## 4. Finish: say where files go and who can see them

This is required, and it is your last message. In plain words, name each bucket, whether
it is public or private, who can upload, and the size limit. Then list what they can do
next:

- **Try it:** say "upload a test photo" (then delete it again)
- **See the files:** `https://supabase.com/dashboard/project/<ref>/storage/buckets`
- **Serve big images faster:** say "resize images on the fly" (a paid feature; say so)

Never end the turn on a tool's output with no words.
