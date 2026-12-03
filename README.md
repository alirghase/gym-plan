# Gym Plan

A daily home calisthenics plan on one page, with no equipment, and a log that shows each move getting
stronger. (It started as a four-day gym plan; those logs are kept.)

Live at **https://alirghase.github.io/gym-plan/**.

## The week

| Day | Session |
|---|---|
| Mon | Strength |
| Tue | Circuit |
| Wed | Strength |
| Thu | Easy day |
| Fri | Strength |
| Sat | Circuit |
| Sun | Easy day |

Everything uses a floor, a wall, a heavy table, a sofa or chair, a door and a towel.

- **Strength** (about 40 min): seven moves, three sets each, in three groups done back and forth:
  A push and pull, B squat and hinge, C shoulders, core and side plank.
- **Circuit** (about 25 min): squat, push-ups, slow mountain climbers, reverse lunges and plank shoulder
  taps, by the clock. Level 1 is four rounds of 40 s on, 20 s off. No jumping.
- **Easy day:** a 45-minute brisk walk and 10 minutes of mobility.
- **Every day:** 5 minutes of hollow holds, wall holds and a deep squat sit (ticked on circuit and easy
  days; strength covers it), and 8,000 to 10,000 steps.

## The app

Four tabs along the bottom:

- **Train:** this week (ticked days are done), then today's session with its warm-up and **Start**. If a
  strength day was missed this week, a banner offers strength instead.
- **Progress:** days trained this week, strength sessions this week, the week streak (weeks in a row with
  all three strength sessions), the milestones, and a card per strength move.
- **History:** every session by month, with **Edit** and **Delete** (tap twice). Old gym sessions can be
  deleted but not edited.
- **You:** sign-in, Copy for Claude, backup, and how the plan works.

## Strength: ladders

Each move is a ladder of rungs from easier to harder; push-ups, for example, go wall, table, sofa,
floor, feet up, diamond, archer, pseudo-planche. The workout has a rung picker on each move, then a set
table: last time's reps, today's reps (or seconds for holds) and a tick. The reps start as grey numbers
from last time; tap the tick to take them, or type what you did first.

- **Moving up:** when every set reaches the top of the rung's range, the next session suggests the next
  rung (marked ▲). Picking another rung yourself is fine; the note says whether it's harder or easier
  than the suggestion.
- **"Each side"** rungs (split squats, archer push-ups and so on) log the reps for one side.
- **Rest:** ticking a set starts the bar above the tabs: 15 s to switch to the next move in the group,
  75 s after each round, with **−15**, **+30** and **Skip**. It buzzes (Android) and beeps when it's up,
  and carries on after a reload.
- **Holds:** **Time the hold** gives 5 s to get into position, counts down the hold, then ticks the set.
- **Stronger** means the latest session beats every one before it (a higher rung, or more reps on the
  rung); **Stalled** means three sessions in a row without that.
- **Milestones**, for a fit, athletic 78 kg man: 39 push-ups in a row (the Intermediate level for men on
  [Strength Level](https://strengthlevel.com/strength-standards), read between its 75 kg and 80 kg rows
  in December 2026), then this plan's own targets: 3 × 15 table rows with feet on a chair, a 30 s wall
  handstand, 3 × 8 pistol squats to a chair, a 60 s hollow hold and 3 × 5 Nordic negatives. Moving past
  a milestone's rung counts as reaching it, except for the push-ups.

## Circuit: the timer

**Start the timer** gives 3 s to get ready, then calls each move: a big countdown, the move and how to
do it, what's next, and the round. It beeps twice when a move starts, once when a rest starts, and on
the last three seconds of each rest. **Pause**, **Skip** and **Start again** (tap twice) are under it.
It works from the clock, so a locked phone or a reload doesn't lose your place. Rounds done fill in from
the timer, or you can type them. Two full circuits in a row at a level suggest the next level: 4 × 45/15,
5 × 45/15, then 5 × 50/10.

## Saving

**Finish** saves the session and shows a summary. On strength it saves every set that's ticked or has
reps typed, and asks once first if some aren't done. The session in progress is kept in the browser as
you go, so a reload, a locked phone or a closed tab doesn't lose it, and the screen stays on where the
browser allows it.

Each session is one row: strength saves `{ move: [{ rung, reps }] }` (seconds for holds), the circuit
`{ circuit: [{ level, rounds }], daily: [{ done, of }] }`, an easy day
`{ walk: [{ mins }], mobility: [{ done, of }], daily: [{ done, of }] }`. Old gym sessions keep their
`{ lift: [{ kg, reps }] }` and show in History and in a short list of best sets on Progress.

**Signed in** (email and password), the log is saved online in Supabase, one row per session, and
shows up on any device you sign in on. Row-level security means each account can only read and
write its own rows. The key in `index.html` is Supabase's publishable key, which is public by
design. The first sign-in on a browser moves any log saved there into the account.

**Signed out**, the page still works, but the log is saved only in that browser's local storage,
and clearing the browser deletes it.

**No signal:** the page is cached (`sw.js`), so it still opens, showing your log as last loaded
with last time's reps. Signed in, a session saved offline waits on the phone (marked "not uploaded
yet") and uploads on the next load, when the signal returns, or when you reopen the page. Add it to your
home screen for an app icon (`manifest.webmanifest`).

**Export** (under Backup on the You tab) writes the log to a JSON file; **Import** merges one back in.

**Copy for Claude** (on the You tab) copies the last 28 days as plain text: the plan, each session
logged, every ladder's first and latest sessions with its Stronger/Stalled label, and the milestones. Paste it into Claude or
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
