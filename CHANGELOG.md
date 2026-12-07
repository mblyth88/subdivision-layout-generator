# Changelog

## v1.3.2 – 7 Dec 2026

- Existing structures now come from the state's LiDAR building outlines, with the aerial colour trace as a fallback. The colour trace read green and grey-green roofs as grass: on 34-36 Collard St it found 45 m² of patio and missed the house and shed. Every existing crossover is now reported, not just the longest, and warm-toned concrete is no longer mistaken for grass. Bearing/distance labels sit a little further off their lines so they clear the dashes at 1:300, and the street name is 0.6× its old size.

## v1.3.1 – 5 Dec 2026

- Progress panel: a blinking yellow dot beside "Progress" while a run is working, removed when it finishes; the RUN COMPLETE line is green when there is at least one compliant option and stays red when there are none.

## v1.3 – 4 Dec 2026

- **4 lots: two front lots and two rear lots on a central easement** (the Shanahan Rd layout). Four lots used to get only a splitter or a tandem (one front lot with rear lots in a column), so wide, deep sites like 70-72 Jones Rd, Bellbird Park returned just a non-compliant 4 lot splitter. Front lots follow prompt 3b (held at the minimum by default, or equal areas), and both rear lots meet the easement.

## v1.2 – 18 Nov 2026

- **Through lots and access restriction strips.** A site with streets at both ends is now called a through lot, not a corner lot, and gets layouts with lots facing both streets, including the 6-lot layout with 2 lots facing each street and 2 middle lots on a central easement. A strip 1.0 m wide or less between the site and a road is labelled ARS on the drawing and still counts as frontage, and every lot relying on it for access gets a note: no vehicle access unless Council consents or the strip is dedicated as road. Each street is now named at its own frontage, so Marlborough St options no longer read "MORGAN STREET". Also fixed a frame bug that dropped a triangle of land when a frontage carried straight on past the road before turning (120 m² on 10-12 Morgan St, Bellbird Park).

## v1.1 – 28 Oct 2026

First build with a version stamp. Everything before this shipped as an unstamped "v1" — about thirty changes under one label, which is why the stamp now exists. It shows in the page header (`v1.1 · 28 Oct 2026`) and in every option JSON under `generator`.

- Version stamp in the header and the JSON.
- First build published to GitHub Pages.

## Before the stamp

Reconstructed from the project record. Dates are when the change was made.

### 23 Oct 2026

- **`rules.json` is now generated** by the `mce-planning-rules` skill instead of being maintained by hand. Two new councils came with it: **Moreton Bay** and **Sunshine Coast**, both marked unverified until someone checks them against the current scheme.
- **Moreton Bay's rear-lot cap** — Council allows only one rear lot behind a frontage lot, so tandem and two-front-one-rear arrangements are flagged there. Silent on schemes that set no cap.
- **Logan's three frontage minimums** — 12.5 m standard, 10 m on a cul-de-sac head, 15 m on a corner, instead of one flat number. A Logan corner lot between 12.5 m and 15 m used to pass when it should fail.
- **Brisbane slope** — Subdivision code AO2.2 and AO2.3 now tested against the LiDAR the tool has always read. A small lot on a steep fall used to pass every check.

### 3 Oct 2026

- **Address matching rewritten.** "19 Rice Rd" ran as "19 Price Close" — a SQL `LIKE` matched RICE inside PRICE and the scorer tied. Words now match whole, the street type is a ranking signal, and an unclear match **halts** with the candidates listed rather than guessing.
- **Maximum yield** — removes the 10-lot cap for workshopping larger sites.
- **Amalgamation** — "152-156 Cedar Rd" or two addresses joined with `+` are read as one site. Two 3,800 m² lots will carry an internal road neither carries alone.

### 2 Oct 2026

- **Future internal road** — a centreline entered on a form, run through to the far boundary or closed with a cul-de-sac bulb, with lots laid out either side. Sets `extra.new_road` true, which flips shared detention in the CER.
- **Access easements are no longer deducted from lot area.** An easement is a right over another allotment, not a reduction of it — accepted by Brisbane City Council in an RFI. Arrangements that were being wrongly rejected now pass.
- **Uncovered councils halt the run.** The lookup used to fall through to Brisbane for any LGA it did not carry, so a Moreton Bay site came back assessed against the Brisbane scheme with nothing on the sheet to say so.
- Forced front-lot area, and an explicit easement / access handle choice.

### 30 Sep 2026

- **Per-lot driveway and crossover position**, so kerb outlets can be placed clear of the crossing.

### Late Sep 2026

- Corner-lot handling: multiple frontages, chain frontage measurement, corner-split and parallel-split arrangements.
- Building-envelope floor — an arrangement no house fits on is not offered.
- Meliora-only lock on the JSON and DXF outputs.
- Options summary sheet, partner logo, planning-scheme rules summary.
