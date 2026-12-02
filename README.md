# Gym Plan

A four-day machine programme on one page, with a weights log that shows whether each lift is
getting stronger.

Live at **https://alirghase.github.io/gym-plan/**.

## The week

| Day | Session |
|---|---|
| Mon | Rest |
| Tue | Rest |
| Wed | Full body |
| Thu | Rest |
| Fri | Pull |
| Sat | Legs |
| Sun | Push |

Each session is five machine or Smith machine lifts, about 30 minutes, then 30 minutes on the
stairmaster. No cable stations. Wednesday's full body keeps its legs light, so Saturday's leg day is the
hard one.

## The app

Four tabs along the bottom:

- **Train:** this week (ticked days are done), then today's session, or the next one on a rest day. A
  banner offers any session missed earlier in the week. Each session shows its warm-up, its lifts with
  last time's numbers, and **Start**.
- **Progress:** sessions this week, the week streak (weeks in a row with all four done), and a chart per
  lift, filterable by session.
- **History:** every session by month, with **Edit** and **Delete** (tap twice).
- **You:** sign-in, Copy for Claude, backup, and how the plan works.

## The workout

**Start** opens a set table for each lift: last time's set, kg, reps and a tick. The kg and reps start as
grey numbers from last time; tap the tick to take them as they are, or type what you did first. A new kg
on a set carries down to the sets below it. Then the page:

- fills in next time's weight. When every set reaches the top of the rep range, it adds the smallest
  step (double progression);
- charts each lift's heaviest set per session (least assistance on the assisted chin-up, plotted so up
  is stronger);
- labels each lift **Stronger** when its latest session beats every one before it (more weight, or
  more reps at the same weight), and **Stalled** after three sessions without that.

**Swap:** every lift has one to three alternatives (easier, machine or dumbbell), listed under it on Train
and behind **Swap** on its card in the workout. A swap keeps the slot's sets and reps but is logged under its
own name, with its own history and chart, so dumbbell weights never mix into a machine lift's line. Editing a
session puts its swaps back.

**Goals:** each main lift shows where a fit, athletic 78 kg man would be: the Intermediate one-rep max for
men on [Strength Level](https://strengthlevel.com/strength-standards) (stronger than half the lifts its
users log), read between its 75 kg and 80 kg rows in December 2026. It's shown as a set in the lift's own
rep range, using Epley's formula (1RM = kg × (1 + reps / 30)), and Progress shows how close your best set
ever is. The chin-up goal is no assistance, then 13 in a row; the push-up check is 39. Strength Level has no
standard for the rear-delt, incline, pullover, back extension or crunch, so those have none. The standards
come from users' own logs, and machines differ from gym to gym, so treat machine goals as rough.

**Finish** saves every set that's ticked or has reps typed, and shows a summary: sets, kg lifted,
minutes, and any lift that's stronger than ever. Finishing with sets not done asks once first.

The workout in progress is kept in the browser as you go, so a reload, a locked phone or a closed tab
doesn't lose it. The screen stays on during a workout where the browser allows it.

**Rest timer:** ticking a set starts the rest, 90 s after a main lift and 60 s after the others, in a bar
above the tabs with what's next, **−15**, **+30** and **Skip**. When it's up the phone buzzes (Android) and
beeps. It carries on after a reload.

**Signed in** (email and password), the log is saved online in Supabase, one row per session, and
shows up on any device you sign in on. Row-level security means each account can only read and
write its own rows. The key in `index.html` is Supabase's publishable key, which is public by
design. The first sign-in on a browser moves any log saved there into the account.

**Signed out**, the page still works, but the log is saved only in that browser's local storage,
and clearing the browser deletes it.

**No signal at the gym:** the page is cached (`sw.js`), so it still opens, showing your log as last loaded
with last time's weights. Signed in, a session saved offline waits on the phone (marked "not uploaded
yet") and uploads on the next load, when the signal returns, or when you reopen the page. Add it to your
home screen for an app icon (`manifest.webmanifest`).

**Export** (under Backup on the You tab) writes the log to a JSON file; **Import** merges one back in.

**Copy for Claude** (on the You tab) copies the last 28 days as plain text: the plan, each session
logged, and every lift's first and latest sets with its Stronger/Stalled label. Paste it into Claude or
another AI for a summary. Sessions start at your first log if that's later, so earlier weeks don't count
as missed. Nothing is sent anywhere; it only goes to the clipboard.

## Development

One `index.html`: plain HTML, CSS and JavaScript, no build step. `supabase-js` and the fonts load
from CDNs.

The database lives in `supabase/`: the table and its row rules in `migrations/`, the auth settings
in `config.toml`. The same project also holds the tables for
[Protein Log](https://github.com/alirghase/protein-log), so one account signs in to both. With the [Supabase CLI](https://supabase.com/docs/guides/cli) linked to the
project, `supabase db push` applies new migrations and `supabase config push` applies the auth
settings.
