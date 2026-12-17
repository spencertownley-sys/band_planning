# Spotted Zebra 2027 booking board

A static dashboard for planning Spotted Zebra's 2027 shows: venues, festivals and events, a month-by-month plan with the band's open dates, a checklist and the band's gig plan.

- `index.html` is the page. `data.json` holds the research and the gig plan.
- Shared band updates (statuses, notes, removed places, checklist ticks, dates out) live in a Supabase project named `spotted-zebra-booking`, not in this repo.

## How the shared updates work

Each bandmate opens the site, picks their name and enters the band passcode once per device. Every change is saved as its own row with the author and time, and the board shows the latest state. The Activity tab lists every change.

The page talks to two database functions, `get_updates` and `add_update`, which both check the passcode. The tables themselves are closed to the public key in the page. Only a hash of the passcode is stored.

## Upkeep

Free Supabase projects pause after about a week without activity. If joining fails with a message about waking the board, open the Supabase dashboard and restore the project.
