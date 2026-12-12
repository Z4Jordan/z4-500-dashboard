## v0.34 — Dec 11, 2026: the action read (Accumulate / Hold / Trim)

- The Action page gains its price layer (Jordan-approved,
  built the same evening as the page itself): a published
  Accumulate / Hold / Trim read under the Call, computed
  mechanically from four printed inputs (migration 021,
  src/calc/action_read.py, wired into the nightly chain
  after verdicts): the simple target's gap, price's cone
  position, the cone's remaining asymmetry, and map
  momentum (the street's median target, Dec 1 vs Dec 7
  snapshots tonight; weekly from here).
- TRIM requires all three keys (Jordan's two-key guard,
  operationalized): price at or above the street's base
  case; the map not being redrawn higher (median target
  up <= +2% between snapshots; unknown momentum blocks
  Trim, the guard must be verifiable); our own target
  leaving <= +15%. ACCUMULATE is the mirror: gap >= +25%,
  cone position <= 50%, asymmetry >= 2:1. When the Call
  is Sell or Strong Sell the page prints no action word
  ('The call governs'): the thesis layer outranks the
  price layer and is never double-counted.
- Publishing mirrors the verdicts: nightly snapshots, a
  changed read publishes only after two consecutive
  nights, first read immediate. Board tonight: Accumulate
  47, Hold 240, Trim 8 (ADP, AMGN, CBOE, CLX, DGX, GEN,
  MAS, REGN), thesis-governed 204, no-map 1. NVDA reads
  Accumulate (gap +72%, price at the bear target); MU
  reads Hold (gap +17% misses the +25% bar, driver says
  so). Glossary gains 'Action read' (39 terms); QA audits
  the card's presence.

