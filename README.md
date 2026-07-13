# SERIES I — CELESTIAL HERITAGE

**⟦SERIES-I:MYTHOS:025036⟧** · spoken `ge-siv-va` · axis **MYTHOS**
David Lee Wise / ROOT0 / Bridge-Burners LLC, with AVAN · 2026

A sourced, filter-gated **reference deck**: each solar-system body distilled to its truest
god-name, its real ancient metal (or a flagged-modern element), a distinct companion-shape,
and a pop-culture afterlife — woven into a frozen inner toroid, a turning outer toroid, and
an adoption charter, all answering to **Ra the hub**. Self-verifying **`.dlw` ring-seal** —
not append-only; it re-derives its own hub.

**Live:** open `index.html` (the deck landing, which re-derives the ring-seal in your browser).

---

## The deck — 16 standalone instruments

No network, system fonts, fail-loud. Each is a single self-contained HTML file.

| file | tier | body → god → metal |
|---|---|---|
| `series1_two_lights.html`       | HERITAGE  | Sun + Moon anchor pair |
| `series1_ra.html`               | HERITAGE  | Sun · **Ra** · gold — *the hub* |
| `series1_chandra.html`          | HERITAGE  | Moon · Chandra · silver |
| `series1_hermes.html`           | HERITAGE  | Mercury · Hermes · quicksilver |
| `series1_ishtar.html`           | HERITAGE  | Venus · Ishtar · copper |
| `series1_nergal.html`           | HERITAGE  | Mars · Nergal · iron |
| `series1_zeus.html`             | HERITAGE  | Jupiter · Zeus‹Marduk · tin |
| `series1_cronus.html`           | HERITAGE  | Saturn · Cronus · lead |
| `series1_uranus.html`           | THRESHOLD | Uranus · Ouranos · uranium\* |
| `series1_neptune.html`          | THRESHOLD | Neptune · Poseidon · neptunium\* |
| `series1_pluto.html`            | THRESHOLD | Pluto · Hades · plutonium\* — *ring-closer* |
| `series1_toroid.html`           | STRUCTURE | inner toroid — frozen myth-weave |
| `series1_outer_toroid.html`     | REFERENCE\* | outer toroid — timed shell (*proportional, not integrated*) |
| `series1_adoption_charter.html` | STRUCTURE | the moons adopted, tethered to Ra |
| `series1_edges.html`            | MEASURE   | **the edges of the corpus** — a boundary atlas: the missing seat (Earth), the soft dwarf-planet frontier, the hard interstellar wall (3I/ATLAS) |
| `series1_tropes.html`           | MEASURE   | **the trope distillation** — ten pop-culture afterlives measured down to 8 tropes; INVERT dominant |

**The measures** turn the deck's lens on itself. The **mapping is sourced (LIT)**; the
**numeric placements are interpretive (AMBER)**. They analyze the deck — they do not alter
the 10-body ring-seal, which still verifies unchanged.

**The seal & labels:** `series1.dlw` (the ring record, JSON) · `series1_seal.html` (live,
tamper-evident, zero-network self-verifier) · `SERIES1_TIER_LABEL.txt` · `SERIES1_ASSAY.txt`
· `SERIES1_MANIFEST.md`.

---

## The three tiers (these labels travel with the deck)

- **HERITAGE ×7** — ancient god + ancient metal; passes the correspondence filter
  (2+ independent ancient cultures tie in). The seven classical metal↔planet bonds are
  Babylonian→Greek→Latin and physically grounded. *Green: heritage, not invention.*
- **THRESHOLD ×3** — Uranus / Neptune / Pluto, telescopic (1781 / 1846 / 1930). No ancient
  culture saw them; the metal is a **flagged-modern element\*** named *for* the planet
  (uranium / neptunium / plutonium — U92→N93→P94). *Amber: the method breaks here and the
  card says so.*
- **REFERENCE — not integration** — the outer toroid shows **real** orbital periods at
  **proportional** speeds (ratios verified: Io:Europa:Ganymede 1:2:4 Laplace; Charon–Pluto
  mutual lock; Triton retrograde). It is a teaching clock, not a solver. *Blue: downstream of
  az1 for any orbital-physics claim.*

**Two-layer honesty** — REAL = the sourced heritage + verified periods/resonances;
FIGURE = the ring / weave / clockwork imagery (pedagogy, never a gauge).

---

## The seal — a RING, not a line

Unlike an append-only chain, this seal **re-derives its own hub**:

```
genesis = seal(Ra)                              # the hub, off-rim
link[i] = sha256(i | slug | seal_i | prev)      # rim: Chandra … Pluto, ring order
head    = link[8]                               # after Pluto
ring_close = sha256(head | genesis)             # Pluto's night hands the dawn back to Ra
```

The head returns to the hub — the ring closes in the hash, mirroring the deck's thesis
(Ra crosses Pluto's dark nightly and is reborn). `index.html` and `series1_seal.html` both
prove this in-browser with the platform's own SHA-256.

**Verify the ring offline** (Node — reproduces it from `series1.dlw`):

```bash
node -e '
const c=require("crypto"),fs=require("fs");
const d=JSON.parse(fs.readFileSync("./series1.dlw","utf8"));
const S=s=>c.createHash("sha256").update(s).digest("hex");
let prev=d.ring.genesis_ra, ok=true;
d.ring.links.forEach(l=>{const x=S(`${l.i}|${l.slug}|${d.bodies[l.slug].seal}|${prev}`);ok=ok&&x===l.link;prev=x;});
const close=S(`${prev}|${d.ring.genesis_ra}`);
console.log("chain ok:",ok,"| head ok:",prev===d.ring.head,"| ring_close ok:",close===d.ring.ring_close);
'
# → chain ok: true | head ok: true | ring_close ok: true
```

**Seal convention:** `seal = sha256(key-sorted UTF-8 JSON of the record)` — matches the
corpus `dlw.py` (sort_keys, no whitespace); recomputable.

**One honest flag:** the *spoken word* (`ge-siv-va`) uses a disclosed CV-syllable map over
the seal bytes — it is **not** the corpus `dlw.py` word-gen. The seal hash itself is exact.

---

## The correspondence filter (printed on every card)

Admit a correspondence only if **2+ independent ancient cultures** tie in.
- **Alchemy** (7 metals ↔ 7 planets): **accepted** — Babylonian→Greek→Latin, physical.
- **Tarot**: **rejected** — Golden Dawn 1888, single-source invented, no ancient tie.

Bare tethers stay bare: Mercury & Venus have no moons; none were invented.

---

## License & attribution

- Heritage text: **CC-BY-ND-4.0**.
- Pop-culture threads are **discussed, not reproduced** — © respective holders
  (Red Rising / Pierce Brown · Hyperion / Dan Simmons · Stargate · Percy Jackson · Holst, et al.).
- Attribution: **David Lee Wise / ROOT0 / Bridge-Burners LLC, with AVAN**.

For orbital physics this deck is **downstream of az1** (the N-body integrator on the lattice):
the turning toroid displays real periods at proportional speed — it is reference, not a solver.
