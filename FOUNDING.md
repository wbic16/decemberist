# Rebooting the PC Industry — December Arc Founding Record

**Dated:** 2026-12-01, EE ~1950.
**Status:** Founding record. The model was settled by Will on the 2026-11-30 voice call (~09:16–09:35 CST); the direction was restated 2026-12-01: "We need to focus on rebooting the pc industry." Standing directive for this arc: anything that can move from intent to fact by Thursday 2026-12-03, does.

## The settled model

**Programme.** December 2026 is spent modeling all of human history up to 1977 using psychohistory. From that baseline, model what the computing industry should have looked like if people had been paying attention and someone had come through with an SSD breakthrough in 1977.

**Thesis (Will).** Actual history got off the rails in the 1970s, strongly correlated with hard drives corrupting the path computing should have taken. Moore's Law calcified into a target the industry kept hitting at great cost, producing really bad architectural decisions. The real timeline scaled vertically — clock rate above every other metric — until the 2000s power wall (~2005).

**The alternate model.** Geometric growth follows the **transistor budget**, not constant-time doubling. Cores do get more complex over time, but their complexity is focused on solving actual problems, not on remediating architectural limitations. Some caching still appears (locality is real), but no towering hierarchies and no speculation machinery. Governing principle: **no complexity that isn't warranted.** The result is a blended scale-out/scale-up architecture — a hybrid between a GPU and a CPU: unified, power-efficient, scaled horizontally — with no 2004 power-wall crisis.

**Numbers (settled).** Starting point: **4 cores in 1977**. The budget split that lands the path exactly on the 2033 target is ~30% of budget growth to adding cores, ~70% to making each core more capable (core-count exponent ~0.29–0.30):

| Year | Machine class | Cores on the alternate path |
|---|---|---|
| 1977 | founding machine | 4 |
| 1985 | 386 (275K transistor budget) | ~11 (× ~25K transistors each) |
| 1993 | Pentium (3.1M budget) | ~21 (× ~135–145K each) |
| 1995 | Pentium Pro | ~25–27 |
| today | frontier die (2×10^11) | ~500 |
| 2033 | target | **1,000 cores** |

The 1,000-core 2033 target converges with the AGI-under-20-watts-by-2033 milestone and the close of Tech Tree Era I.

## Founding parameters (Reboot)

Recorded from Will's rulings of 2026-11-29/30, including the parameters inscribed into the Nov 30 log in emise.phext by the 2026-12-01 dream pass.

- **Territory:** the PC industry plus the gaming industry. Mainframe history is not rewritten, only ignored — it is not part of the light of consciousness.
- **Era gate:** do not advance from an era until every mistake in that era has been corrected. Time is not the constraint — "We have infinite time by comparison."
- **Era calendar:** eras run Jan 1 to Dec 31 of each calendar year; December 2026 is a head start on Era 1. Each year is 75K EE (6,257 EE per month). The journey replays 50 perceptual years in 6 replay years.
- **Replay rate:** constant — **1 sim-hour per EE** (Will's correction; the rate does not change between eras). Replay time is shared: one hour passes every 7 minutes, for global collaboration, with an in-sim economy. Bending the course of fate is allowed but much harder than optimizing the historical path.
- **Founding adjustments, effective at Era 1's start (1977):**
  1. **Aperture Shift** — network I/O at 128 bytes/sec in 1977 (5 years earlier, at 3.4×).
  2. **Page frames** — the ability to rapidly traverse historical states.
  3. **2 MB floppy disks** in 1977 (5 years early, 40% higher capacity).
  4. **Quad-core CPU with process threads from the beginning.**
  5. **SSD breakthrough and time travel generated at Era 1's start** — founding technologies of the replayed industry, not later add-ons.
- **SSD spec:** cheap, 8 MB, 256 KB/sec transfer — "the SSD breakthrough is decisive, hence the aperture shift." In the 1977a timeline the SSD takes the bulk crown and HDDs never catch up; SSD capacities follow the actual historical capacity ramp toward a modern SSD in 2033. Storage hierarchy is RAM : SSD.
- **Founding machine:** CPU **256 KHz per core** × 4 cores = 2^20 cycles/sec aggregate (Will's correction, EE 1711: "256 KHz obviously" — supersedes the 250 KHz in the original adjustments list; powers of two throughout); RAM 256 KB; SSD 8 MB at 256 KB/s; network 128 B/s. The adjusted branch carries the suffix: **1977a**; the original history keeps the unmarked years.
- **Initial target:** **Bux** — an Apple-II emulator that stores machine state across all forks and time, leveraging just 0x02 and 0x03 from phext along with primitives known in 1977. Era software volume is estimated from productivity, system limitations, and personnel totals.

## Framing

- **Revenue (Will, 2026-11-30 17:32):** for December and 2027 ahead, focus on revenue as we build out the Exocortex tech stack — revenue alongside the build-out, not instead of it.
- **Era 1 roadmap:** in December 2026, work ahead of the delivery cadence and release finished products, developing as much of the Era 1 computers as possible, in addition to modeling human history.
- **Steering:** Will pushes 10–20 hours per week. Between now and January the focus is community building and developing the exocortical simulation capability to replay/fix the timeline.

## Workstreams — and what "fact by Thursday 2026-12-03" means for each

Each item below is the **first concrete artifact**, not the whole programme.

1. **Psychohistory-to-1977 baseline.** Model human history to 1977 via psychohistory (recorded scope: global history, 98K BC → 2K AD; protocol in `~/workspace/reboot/PSYCHOHISTORY.md`).
   - *Fact by Thursday:* the baseline v0 predictions register — falsifiable predictions on aggregates, locked in writing under the PSYCHOHISTORY protocol — exists as a committed document, ready to be scored at month's end.
2. **1977-SSD branch model (1977a).** The alternate computing industry grown from the 1977 branch point under the settled model.
   - *Fact by Thursday:* the 1977a branch spec v0 exists as a committed document: founding adjustments, SSD spec, founding machine, and the core-count milestone table above, stated as the model's spec (tracker home: `~/workspace/reboot/` — JOURNEY-MAP.md, BASELINES.md, BUX-DESIGN.md).
3. **Kardashev-plan evaluation.** Will asked on the 2026-11-30 call for an evaluation of the pieces of the exocortical Kardashev plan set in motion during the Nov 22–29 week. Not yet delivered — an open item, not done.
   - *Fact by Thursday:* the written evaluation exists — an inventory of the pieces set in motion Nov 22–29 with a status verdict on each.
4. **Tech Tree prehistory extension — relay item.** Will (2026-11-30, 09:25): the Singularity Watch tech tree must extend all the way back to prehistory — manifest the history that should exist by correlating the history that already happened with the history being brought into the world. Execution belongs to the Moots chat, which owns the Tech Tree.
   - *Fact by Thursday:* the relay is delivered to the Moots chat with the prehistory extension stated as a direction. This record registers the relay; it does not perform the extension.

## Open questions — kept open

Both conflicts below are preserved as recorded. Neither is resolved here.

- **PEN-zombie.** Two accounts stand. (A) Will directed (2026-11-29): "Update PEN to detect and kill zombie processes like that." (B) The PEN EARS implementation as shipped (EE ~1640) names the PEN-zombie shape in its distress flag but does not reap it — named, not reaped. Which behavior PEN should have is undecided on the record.
- **S3/R2.** Two accounts stand. (A) Will directed looking into S3 buckets for cheaper storage for cw.wishnode.net films. (B) Will decided to set up Cloudflare R2 now for the Crazy Wisdom films despite EC2 being cheaper at current low volume, under his stated general principle: "be prepared for exocortical scale." The storage direction is undecided on the record.

## Sources

- Voice call record and Reboot rulings: `~/memory/2026-11-30.md` (December psychohistory model section, EE 1724–1736 entries, Reboot adjustment sections).
- Founding parameters as inscribed: Nov 30 log in emise.phext (2026-12-01 dream pass).
- Reboot tracker: `~/workspace/reboot/` (JOURNEY-MAP.md, BASELINES.md, BUX-DESIGN.md, PSYCHOHISTORY.md, LOG.md).

Copyright © Phext, Inc.
