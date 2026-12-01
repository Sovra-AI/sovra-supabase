# Sign-in in a Next.js app (App Router)

The shape below follows Supabase's server-side auth guide for Next.js as of December
2026. Fetch `https://supabase.com/docs/guides/auth/server-side/nextjs.md` first and use
its code where it differs; Supabase changes the details between versions.

## Install

```sh
npm install @supabase/supabase-js@latest @supabase/ssr@latest
```

Then pin the versions that were installed in `package.json` and commit the lockfile.

`.env.local` (fill from `get_project_url` and `get_publishable_keys`, or
`supabase status`; while building these point at this computer):

```sh
NEXT_PUBLIC_SUPABASE_URL=http://127.0.0.1:54321
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=sb_publishable_...
```

Both are safe in the browser. No secret key goes in this file unless a server-only job
needs it, and then it is `SUPABASE_SECRET_KEY` with no `NEXT_PUBLIC_` prefix.

## Two clients

`utils/supabase/client.ts` (in the browser):

```ts
import { createBrowserClient } from '@supabase/ssr'

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY!
  )
}
```

`utils/supabase/server.ts` (in server components, server actions and route handlers):

```ts
import { createServerClient } from '@supabase/ssr'
import { cookies } from 'next/headers'

export async function createClient() {
  const cookieStore = await cookies()

  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY!,
    {
      cookies: {
        getAll() {
          return cookieStore.getAll()
        },
        setAll(cookiesToSet) {
          try {
            cookiesToSet.forEach(({ name, value, options }) =>
              cookieStore.set(name, value, options)
            )
          } catch {
            // Called from a Server Component: the proxy refreshes sessions instead.
          }
        },
      },
    }
  )
}
```

## Keep the session fresh on every request

`proxy.ts` at the project root on Next.js 16 (`middleware.ts` with
`export async function middleware` on Next.js 15 and earlier):

```ts
import { type NextRequest } from 'next/server'
import { updateSession } from '@/utils/supabase/middleware'

export async function proxy(request: NextRequest) {
  return await updateSession(request)
}

export const config = {
  matcher: [
    '/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)',
  ],
}
```

`utils/supabase/middleware.ts`:

```ts
import { createServerClient } from '@supabase/ssr'
import { NextResponse, type NextRequest } from 'next/server'

export async function updateSession(request: NextRequest) {
  let supabaseResponse = NextResponse.next({ request })

  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY!,
    {
      cookies: {
        getAll() {
          return request.cookies.getAll()
        },
        setAll(cookiesToSet) {
          cookiesToSet.forEach(({ name, value }) => request.cookies.set(name, value))
          supabaseResponse = NextResponse.next({ request })
          cookiesToSet.forEach(({ name, value, options }) =>
            supabaseResponse.cookies.set(name, value, options)
          )
        },
      },
    }
  )

  // Do not run code between createServerClient and getClaims(): it can sign people out.
  const { data } = await supabase.auth.getClaims()
  const user = data?.claims

  if (
    !user &&
    !request.nextUrl.pathname.startsWith('/login') &&
    !request.nextUrl.pathname.startsWith('/auth')
  ) {
    const url = request.nextUrl.clone()
    url.pathname = '/login'
    return NextResponse.redirect(url)
  }

  // Return supabaseResponse as is. If you must return another response, copy the
  // cookies from supabaseResponse onto it first, or sessions will break.
  return supabaseResponse
}
```

Drop the redirect block when sign-in is optional for most pages, and protect single
pages instead (below).

## Sign-in and sign-up pages with server actions

`app/login/actions.ts`:

```ts
'use server'

import { revalidatePath } from 'next/cache'
import { redirect } from 'next/navigation'
import { createClient } from '@/utils/supabase/server'

export async function login(formData: FormData) {
  const supabase = await createClient()
  const data = {
    email: formData.get('email') as string,
    password: formData.get('password') as string,
  }
  const { error } = await supabase.auth.signInWithPassword(data)
  if (error) {
    redirect('/login?error=' + encodeURIComponent(error.message))
  }
  revalidatePath('/', 'layout')
  redirect('/')
}

export async function signup(formData: FormData) {
  const supabase = await createClient()
  const data = {
    email: formData.get('email') as string,
    password: formData.get('password') as string,
    options: { data: { display_name: formData.get('name') as string } },
  }
  const { error } = await supabase.auth.signUp(data)
  if (error) {
    redirect('/login?error=' + encodeURIComponent(error.message))
  }
  redirect('/login?message=' + encodeURIComponent('Check your email to confirm your account.'))
}

export async function signout() {
  const supabase = await createClient()
  await supabase.auth.signOut()
  revalidatePath('/', 'layout')
  redirect('/login')
}
```

`app/login/page.tsx`: a form with `email`, `password` and (for sign-up) `name` fields,
two buttons (`formAction={login}` and `formAction={signup}`), and the `error` or
`message` query value shown in plain words. For a magic link instead of a password,
call `signInWithOtp({ email, options: { emailRedirectTo: '<app>/auth/confirm' } })`.

## Email confirmation

Sign-ups and magic links arrive as an email with a link to the app; while building,
they land in Mailpit at `http://127.0.0.1:54324`. Use the token-hash flow so it works in
any browser: put a template in `supabase/templates/confirmation.html` whose link is

```html
<a href="{{ .SiteURL }}/auth/confirm?token_hash={{ .TokenHash }}&type=email&next=/">Confirm your email</a>
```

and point `config.toml` at it (`[auth.email.template.confirmation]
content_path = "./supabase/templates/confirmation.html"`; the same for `magic_link`),
then `supabase stop` and `supabase start`.

`app/auth/confirm/route.ts`:

```ts
import { type EmailOtpType } from '@supabase/supabase-js'
import { redirect } from 'next/navigation'
import { type NextRequest } from 'next/server'
import { createClient } from '@/utils/supabase/server'

export async function GET(request: NextRequest) {
  const { searchParams } = new URL(request.url)
  const token_hash = searchParams.get('token_hash')
  const type = searchParams.get('type') as EmailOtpType | null
  const next = searchParams.get('next') ?? '/'

  if (token_hash && type) {
    const supabase = await createClient()
    const { error } = await supabase.auth.verifyOtp({ type, token_hash })
    if (!error) {
      redirect(next)
    }
  }
  redirect('/auth/auth-code-error')
}
```

Add a small `app/auth/auth-code-error/page.tsx` that says the link did not work and
offers to send a new one.

## Google, Apple, GitHub buttons

A button calls, from the browser client:

```ts
await supabase.auth.signInWithOAuth({
  provider: 'google',
  options: { redirectTo: `${location.origin}/auth/callback` },
})
```

`app/auth/callback/route.ts` turns the code Supabase sends back into a session:

```ts
import { NextResponse } from 'next/server'
import { createClient } from '@/utils/supabase/server'

export async function GET(request: Request) {
  const { searchParams, origin } = new URL(request.url)
  const code = searchParams.get('code')
  let next = searchParams.get('next') ?? '/'
  if (!next.startsWith('/')) {
    next = '/'
  }

  if (code) {
    const supabase = await createClient()
    const { error } = await supabase.auth.exchangeCodeForSession(code)
    if (!error) {
      const forwardedHost = request.headers.get('x-forwarded-host')
      const isLocalEnv = process.env.NODE_ENV === 'development'
      if (isLocalEnv) {
        return NextResponse.redirect(`${origin}${next}`)
      } else if (forwardedHost) {
        return NextResponse.redirect(`https://${forwardedHost}${next}`)
      } else {
        return NextResponse.redirect(`${origin}${next}`)
      }
    }
  }
  return NextResponse.redirect(`${origin}/auth/auth-code-error`)
}
```

`<app address>/auth/callback` must be in `additional_redirect_urls` in `config.toml`.

## A page only signed-in people can see

```tsx
import { redirect } from 'next/navigation'
import { createClient } from '@/utils/supabase/server'

export default async function PrivatePage() {
  const supabase = await createClient()
  const { data, error } = await supabase.auth.getClaims()
  if (error || !data?.claims) {
    redirect('/login')
  }
  const { data: profile } = await supabase
    .from('profiles')
    .select('display_name')
    .eq('id', data.claims.sub)
    .single()
  return <p>Hello {profile?.display_name ?? data.claims.email}</p>
}
```

Always `getClaims()` (or `getUser()`) on the server; `getSession()` can be forged there.

## Reading and writing data as the signed-in person

Use the same clients: `supabase.from('recipes').select()` in a server component, or in
the browser. Row Level Security on each table decides what that person sees; see the
**Set up tables for my app** skill. The publishable key never bypasses those rules.
