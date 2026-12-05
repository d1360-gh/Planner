# Planner sync setup (about 10 minutes, free)

Your planner data stays on each device and is also copied to your own free Supabase project. Only you can read it.

## 1. Create the Supabase project
1. Go to https://supabase.com and click **Start your project**. Sign up with your usual email. (Use this same email later to sign in to the planner, because the free plan only sends sign-in emails to your own account's address.)
2. Click **New project**. Name it `planner`, set a database password (keep it somewhere safe, the planner doesn't need it), pick the region closest to you (e.g. *Central EU (Frankfurt)*), and click **Create new project**. Wait about a minute.

## 2. Create the table (copy and paste)
1. In the left sidebar, open **SQL Editor**, then click **New query**.
2. Paste everything below and click **Run**. You should see "Success. No rows returned".

```sql
create table public.planner (
  user_id uuid primary key default auth.uid() references auth.users on delete cascade,
  data jsonb not null,
  updated_at timestamptz not null default now()
);
alter table public.planner enable row level security;
create policy "read own"   on public.planner for select to authenticated using (auth.uid() = user_id);
create policy "insert own" on public.planner for insert to authenticated with check (auth.uid() = user_id);
create policy "update own" on public.planner for update to authenticated using (auth.uid() = user_id) with check (auth.uid() = user_id);
grant select, insert, update on public.planner to authenticated;
```

## 3. Set the sign-in address
You don't need to change the email itself, because the default "Sign in" email works.
1. Sidebar: **Authentication**, then **URL Configuration**.
2. Set **Site URL** to `https://d1360-gh.github.io/Planner/`, then click **Save changes**.
3. Under **Redirect URLs**, click **Add URL**, enter the same address, and save.

## 4. Copy two values
Sidebar: **Project Settings** (gear icon), then **API** (or **Data API** / **API Keys**). Copy:
- the **Project URL** (looks like `https://abcdxyz.supabase.co`)
- the **anon public** key, or the **publishable** key (starts with `sb_publishable_`). Never use the `service_role` or secret key.

These values go only into the planner app. Don't send them to Claude.

## 5. Connect each device (iPad first, then Mac)
1. Open the planner from its icon and tap **Réglages**.
2. Under **Synchronisation**, paste the Project URL and the key, type your email, and tap **Recevoir un code**.
3. Open the email in Mail. **Don't tap "Sign in".** Instead:
   - On the iPad, **long-press** "Sign in" and choose **Copy Link**.
   - On the Mac, **right-click** "Sign in" and choose **Copy Link**.
4. Go back to the planner, paste the link into **Lien de l'e-mail**, and tap **Valider**.

If you tapped the link by mistake, the page opens in Safari. Copy that page's full address from the address bar and paste it into the planner instead. Each link works only once and expires after about an hour. If it's refused, ask for a new email.

On the first sync, whatever is already on the device is uploaded and combined with the cloud copy, not overwritten. The device also keeps a copy of its pre-sync data.

**Installing on the Mac:** open https://d1360-gh.github.io/Planner/ in Safari, then choose **File > Add to Dock**. In Chrome, use the install icon in the address bar.

## Good to know
- The planner works offline and syncs when you're back online: when you open it, after each change, and every 2 minutes while it's open.
- If both devices change the same day while one is offline, the two versions are combined. The catch is that something you deleted on one device can come back.
- Free Supabase projects pause after about a week with no activity. Daily use keeps it awake. If it pauses, click **Restore** in Supabase.
- Keep a backup file now and then (**Réglages > Enregistrer une sauvegarde**).
