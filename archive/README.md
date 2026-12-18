# Story archive

`stories.json` lists every story the Deck has ever used: card, title, place, year and status.

- `live`: currently shown on the site.
- `retired`: replaced by a newer story. Its full text is kept in `retired/<card>-<year>-<slug>.json`.

The 12-day research task reads this file first and never picks an event that is already listed, live or retired. When it replaces a story, it marks the old entry as retired, saves its text here, and adds the new story as live.
