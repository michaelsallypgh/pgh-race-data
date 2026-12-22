# pgh-race-data

Hand-verified race list for the [PittsburghRunning.com race calendar](https://pittsburghrunning.com/races.html).

`featured-races.json` holds Pittsburgh-area races that the site's automatic RunSignUp feed misses: events on UltraSignup, Race Roster and organizers' own sites, plus trail races the feed skips. Every entry was checked against the organizer's page or registration platform on the date in its `source` line.

The site downloads this file once a day, checks it, and rebuilds the calendar. A file that fails the checks is ignored and the previous version stays live.

## Entry format

| Field | Required | Notes |
|---|---|---|
| `name` | yes | Race name as shown on the calendar |
| `url` | yes | Official registration or event page; must start with `https://` |
| `date` | yes | `YYYY-MM-DD`, or `null` to list the race under "Dates to be announced" with its `note` |
| `city`, `state` | dated entries | Venue or town |
| `distances` | dated entries | e.g. `"5K"`, `"13.1 Mi"`, `"50K"`, `"50 Mi"` |
| `match` | no | Text that identifies the same race in the RunSignUp feed, to prevent duplicates |
| `source` | yes | Where and when the date and link were verified |
| `spotlight` | no | Featured block at the top of the calendar (used for the Pittsburgh Marathon) |
| `facts` | no | Race-day facts taken from the registration page: `terrain`, `elevation_gain`, `start_time`, `field_size`, `cutoff`, `parking`. Each holds `value` (short text, or `null` if the page doesn't publish it), `source` (the page read) and `checked` (the date of the page copy, `YYYY-MM-DD`) |

The Pittsburgh Marathon entry must always be present.
