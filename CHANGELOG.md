## v0.34.1 — Dec 11, 2026: the action read reaches the dashboard

- The main dashboard gains an Action column immediately
  right of the Call: ACCUMULATE (green), HOLD (amber),
  TRIM (red) chips from action_published, sortable
  (Accumulate > Hold > Trim). Names whose call governs
  show a muted 'call governs'; the one no-map name shows
  'no map'. The two layers now sit side by side at board
  scale, so the board can be scanned by what needs
  attention: 47 Accumulates and 8 Trims tonight.


## v0.34.2 — Dec 11, 2026 — anchor factor guard

The mid-cycle anchor's normalization factor (ten-year
median net margin / latest net margin) is now bounded:
outside 0.25x to 4x the variant no longer headlines. The
trailing anchor leads and the block says why the
normalized figure was withheld, with the factor printed.
Found by the Dec 11 impact scans: near-zero current
margins made the factor explode (HPE 29x, anchor $1,820
on a $42 stock; ANET's factor ~195,600x, anchor
$8,533,952). 28 of 140 mid-cycle decks change headline
(HPE $62, WDC $328, ANET $44 now lead); 112 keep their
mid-cycle headline (MU factor 0.38x, NVDA 0.60x,
unaffected). Same guard on the Action pages via the
shared anchor_block. Glossary's Z4 Anchor entry states
the band.
