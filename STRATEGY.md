# Strategy — The Friday Ship Lie-Off

## The line

> Marcus swore the Friday 4:47 p.m. deploy was safe, then spent six hours
> rolling back 14 services while you refreshed the status page.

133 characters, one sentence, inside the 1–140 gate.

## Why this angle

- **Micro-anecdote, not a slogan.** A named person (Marcus), a specific hour
  (4:47 p.m.), and concrete numbers (six hours, 14 services) — the kind of
  detail a real Friday war story has, which makes the lie feel lived-in.
- **The lie is the first clause.** "Swore the deploy was safe" is exactly the
  self-deception a tired shipper tells themselves at 4:47 p.m. on a Friday:
  confidence stated as fact, minutes before the weekend.
- **Second-person sting at the end.** "While you refreshed the status page"
  puts the judge in the room — the reader is the one watching it burn, which
  is the judge-feel the brief rewards.
- **Fresh angle.** It avoids the usual off-by-one / works-on-my-machine
  material and instead lands on the rollback — the part everyone who has
  shipped on a Friday actually dreads.
- **Tight ending.** The punch arrives in the last clause; every word earns
  its place, no filler.

## Gate compliance

- Output: `$MAKEFUN_OUTPUT_DIR/entry.txt`, UTF-8, 133 chars, non-whitespace.
- `main.ts` validates the 1–140 length itself before writing.
- Entry fee: none (verified in kit: no "Entry fee" in RULES.txt, no
  `entry_fee` in competition.yaml).
