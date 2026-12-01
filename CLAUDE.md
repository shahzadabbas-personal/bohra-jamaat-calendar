# Project rules

Read `HANDOFF.md` first for current state and decisions.

- **mumineen.org decides a miqaat's canonical Hijri day; ABNJ's emails decide
  which evening the jamaat holds it.** The second is what `observed_offset`
  records. mumineen.org lists many urus with no programme, so check only
  miqaats the jamaat holds in person.
- **Change the live calendar by importing only the affected events.** Never
  re-import the full `jamaats/nj-burhani/nj-burhani.ics`: re-import matches by
  UID, so it resets every time the sweep has promoted back to its generated
  default.
- **A catalog `day` is the canonical day, never the date in ABNJ's email.**
  The email gives the daylight Hijri date of the evening it is held. For a
  miqaat held the evening before, the catalog `day` is one day later than that
  date, with `observed_offset: -1`. Storing the email's date with −1 shifts it
  twice (five urus were wrong this way until 1 Dec 2026).
- **If the project folder moves, repoint the "Bohra miqaat sweep" scheduled
  task** (action and start-in). It fails silently and the calendar stops
  updating.
