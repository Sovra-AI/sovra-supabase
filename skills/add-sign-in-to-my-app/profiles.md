# A profile for every account

Supabase keeps accounts in `auth.users`, which the app should not change directly. A
`public.profiles` table holds what the app wants to show about a person, and a trigger
creates the row when an account is created. From the Supabase guide
"Managing user data" (fetch
`https://supabase.com/docs/guides/auth/managing-user-data.md` to check for changes).

Apply as one migration: `supabase migration new create_profiles`, write this into the new
file in `supabase/migrations/`, then `supabase migration up`. Change the fields to what
the person asked for, keeping `id`.

```sql
create table public.profiles (
  id uuid not null references auth.users on delete cascade,
  display_name text,
  avatar_url text,
  created_at timestamptz not null default now(),

  primary key (id)
);

-- Grant the privileges the roles need
grant select on public.profiles to anon;
grant select, insert, update, delete on public.profiles to authenticated;
grant select, insert, update, delete on public.profiles to service_role;

-- Enable row level security for the table
alter table public.profiles enable row level security;

-- Each user can read their own profile
create policy "Users can view their own profile"
on public.profiles for select
to authenticated
using ( (select auth.uid()) = id );

-- Each user can update their own profile
create policy "Users can update their own profile"
on public.profiles for update
to authenticated
using ( (select auth.uid()) = id )
with check ( (select auth.uid()) = id );

-- inserts a row into public.profiles when an account is created
create function public.handle_new_user()
returns trigger
language plpgsql
security definer set search_path = ''
as $$
begin
  insert into public.profiles (id, display_name, avatar_url)
  values (
    new.id,
    new.raw_user_meta_data ->> 'display_name',
    new.raw_user_meta_data ->> 'avatar_url'
  );
  return new;
end;
$$;

create trigger on_auth_user_created
  after insert on auth.users
  for each row execute procedure public.handle_new_user();
```

Notes that matter:

- With `search_path = ''`, every table in the function needs its schema
  (`public.profiles`). Otherwise every sign-up fails with "Database error saving new
  user".
- Do not insert the profile from the app after sign-up; the trigger does it, and the
  table has no insert policy on purpose.
- Values given at sign-up (`options.data` in `signUp`) land in `raw_user_meta_data`,
  which the person can edit themselves. Never use them in a policy or to decide what
  someone may do. Roles and flags that people must not change go in `app_metadata`,
  set from a server with the secret key.
- If profiles should be visible to everyone (a public display name), add
  `create policy "Profiles are public" on public.profiles for select to anon,
  authenticated using (true);` and remove the owner-only select policy.
