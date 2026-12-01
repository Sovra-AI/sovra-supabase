---
name: store-files-in-supabase
description: Use when someone wants their app to keep files — profile photos, pictures, documents, PDFs, audio, uploads of any kind — in Supabase Storage on their own computer, decide who may see them, or show them in the app.
metadata:
  sovra-title: Store files and photos
  sovra-example: Let people in my app upload a profile photo that only they can change
---

# Store files and photos

Supabase Storage keeps files in **buckets** (folders with their own rules), on this
computer, inside Docker's storage. A bucket is either **public** (anyone with the link
can view, good for profile pictures and product photos) or **private** (only people the
rules allow, good for documents and receipts).

If you have no Supabase tools, use the **Connect to my Supabase** skill first. Read the
security checklist in the **Supabase know-how (from Supabase)** skill before writing
storage rules, and use `search_docs` ("storage access control") for the exact policy
shapes.

## 1. Ask the little that matters

- What kind of files, and roughly how big? (Local Supabase allows 50 MB per file
  unless they change `file_size_limit`; the disk is the only other limit.)
- Who may see them: everyone with the link, only signed-in people, or only the owner?
- Who may upload and replace them? Usually "the signed-in owner".

Suggest one bucket per kind of file, named plainly (`avatars`, `documents`).

## 2. Declare the bucket in the project, and its rules as a migration

Buckets belong in the project's settings file (`supabase/config.jsonc`, or `config.toml` in
older projects; the keys are the same, shown here the TOML way), so they exist on every
computer the project runs on. Add, with `write_file`:

```toml
[storage.buckets.avatars]
public = true
file_size_limit = "5MiB"
allowed_mime_types = ["image/png", "image/jpeg", "image/webp"]
```

Then `supabase stop` and `supabase start` so the bucket is made (data stays).

The rules are SQL on `storage.objects`, saved as a migration (`supabase migration new
avatars_policies`, then `supabase migration up`):

- public viewing: `for select to anon, authenticated using (bucket_id = 'avatars')`
- owner uploads into their own folder: `for insert to authenticated with check
  (bucket_id = 'avatars' and (storage.foldername(name))[1] = (select
  auth.uid())::text)`
- owner replaces and deletes: the same condition on `for update` (both `using` and
  `with check`) and `for delete`. Replacing a file (upsert) needs select, insert
  **and** update, so grant all three to the owner.

Run `get_advisors` (security) afterwards and fix anything it flags.

## 3. Put it in the app

If the app is built in Sovra's Code workspace, add the upload and display code with
`write_file`, using the project's existing Supabase client:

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
it is public or private, who can upload, the size limit, and that the files are on this
computer. Then list what they can do next:

- **Try it:** say "upload a test photo" (then delete it again)
- **See the files:** `http://127.0.0.1:54323` → Storage
- **Keep a copy:** say "back up my files" (they live in Docker's storage; the
  **Remove Supabase from this computer** skill shows the copy command)

Never end the turn on a tool's output with no words.
