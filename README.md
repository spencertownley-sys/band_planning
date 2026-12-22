# Spotted Zebra 2027 booking board

A static dashboard for planning Spotted Zebra's 2027 shows: venues, festivals and events, a month-by-month plan with the band's open dates, a checklist and the band's gig plan.

- `index.html` is the page. `data.json` holds the research, the gig plan, and the starting song list and sets.
- Shared band updates (statuses, notes, removed places, checklist ticks, dates out, song and set changes) live in a Supabase project named `spotted-zebra-booking`, not in this repo.

## How the shared updates work

Each bandmate opens the site, picks their name and enters the band passcode once per device. Every change is saved as its own row with the author and time, and the board shows the latest state. The Activity tab lists every change.

The page talks to two database functions, `get_updates` and `add_update`, which both check the passcode. The tables themselves are closed to the public key in the page. Only a hash of the passcode is stored.

Songs and sets start from `data.json`, and the band's changes are layered on top:

- `song` updates use the item `s-<song id>` and a small JSON value: `{"on":false}`, `{"sec":240}`, `{"title":"…","artist":"…","link":"…"}` for a new song, or `{"del":true}` to remove a song the band added.
- `set` updates use the item `set-1`, `set-2` or `set-3`, and the value is the song ids in order, separated by spaces.

## Upkeep

Free Supabase projects pause after about a week without activity. If joining fails with a message about waking the board, open the Supabase dashboard and restore the project.
