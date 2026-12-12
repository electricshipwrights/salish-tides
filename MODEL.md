# The model

## How it was made

A SCHISM hydrodynamic model of the Salish Sea on an unstructured mesh of
3.34 million nodes, about 6 m in the passes on both sides of the border and
coarser in open water, with depths from the Canadian Hydrographic Service's
10 m NONNA bathymetry where it exists. The run behind these weights is a homogeneous (unstratified)
three-dimensional one with 13 vertical levels and a k-kl turbulence
closure, forced for 32 days with seven tidal constituents at the ocean and
northern boundaries, the tide-generating potential, and the tidal prisms of
Puget Sound and Samish Bay as prescribed transports where the mesh ends.

The last 30 days of hourly output were fitted, node by node, with a mean
and the six constituents a month can separate (M2 S2 N2 K1 O1 Q1). P1
cannot be separated from K1 in 30 days, so it is carried at the fixed ratio
and lag the region's gauges show (0.283 of K1, 20.8 degrees later). The
fitted constants were then sampled onto the grids here. A few nodes on the
drying ground at Dodd Narrows and Porlier Pass throw single-hour water-level
spikes, or report the bed while dry; any node whose water level left ±5 m
was fitted without those hours.

## The current is exported near the surface

The model computes the depth-mean current. A boat is at the surface, and
the published current tables describe the surface. In a tidal pass the
surface runs faster than the depth mean, and the three-dimensional run's
own vertical profiles put that at 10 to 19% at the ten reference passes.

So every velocity coefficient is scaled, cell by cell, by

    1 + 0.9 * sqrt(g n^2 / max(H, 1)^(1/3)) / 0.41

with `H` the depth and `n` the model's bed roughness there. The factor
runs from 1.05 to 1.25 with a median of 1.12. The coefficient 0.9 is about
60% of the model's full surface excess, a level chosen because it scored
best across the reference passes, ferry tracks and current atlas together.

The cost: the same factor is applied in the deep, stratified straits, where
moored current meters show the upper water running at the depth mean. There
the export is about 10% too strong. `manifest.json` records the factor, so
it can be divided out.

## How it scores

Each figure is observed over modelled, so a value above 1 means the model
is too weak. Timing is model minus observed, in minutes; negative is early.
Each constituent's phase error is converted at its own period, so one
degree is 2.1 minutes for M2 and N2 and 4.0 minutes for K1.

| against | measure | result |
|---|---|---|
| 46 tide gauges | M2 amplitude, median | 0.96 |
| | M2 timing, mean and RMS | +4 and 7 min |
| | N2 timing RMS | 10 min |
| | K1 and O1 amplitude, median | 1.08 and 1.03 |
| | K1 timing RMS | 6 min |
| 10 CHS reference passes | M2 peak current, median | 1.08 |
| | within 0.7 to 1.3 | 8 of 10 |
| | M2 timing at the peak, mean and RMS | −10 and 26 min |
| 25 NOAA current-meter moorings | M2 against the depth average, median | 0.88 |
| | M2 timing RMS | 16 min |
| | K1 against the depth average, median | 0.97 |
| CHS current atlas, 2025, open water | direction error, median | 9.5° |
| | speed, model over the printed band's middle | 0.89 |
| ferry tracks, summer 2023 | observed cross-current against modelled, slope | 0.93 |

By pass, in knots. Each figure comes from a year of the four main
constituents (M2 S2 K1 O1): every flood and ebb between two slacks has a
peak, about 1,400 of them in the year, and the table gives the median peak
and the largest. The published reference station is set against the model's
fastest point on the section through it. Timing is that of the M2 current.

| pass | median peak, observed | model | difference | largest peak, observed | model | difference | timing |
|---|---:|---:|---:|---:|---:|---:|---:|
| Seymour Narrows | 9.1 | 6.5 | −2.5 | 14.5 | 9.9 | −4.6 | −14 min |
| Sechelt Rapids | 7.8 | 6.9 | −0.9 | 15.7 | 14.2 | −1.6 | +6 min |
| Dodd Narrows | 5.3 | 4.9 | −0.4 | 8.7 | 7.6 | −1.1 | −12 min |
| Porlier Pass | 4.8 | 4.5 | −0.4 | 8.5 | 7.2 | −1.3 | −14 min |
| Gabriola Passage | 4.6 | 5.0 | +0.5 | 7.9 | 8.1 | +0.2 | −9 min |
| Tillicum Bridge | 3.5 | 3.2 | −0.3 | 6.7 | 6.7 | 0.0 | −74 min |
| Active Pass | 3.3 | 2.9 | −0.4 | 6.1 | 4.9 | −1.2 | −1 min |
| Second Narrows | 3.0 | 3.1 | +0.2 | 5.4 | 5.6 | +0.2 | +14 min |
| First Narrows | 2.7 | 2.4 | −0.3 | 5.4 | 4.2 | −1.2 | −3 min |
| Calamity Point | 1.9 | 2.2 | +0.3 | 4.0 | 4.3 | +0.3 | +15 min |

On an ordinary tide the model is within half a knot at eight of the ten
passes, and a knot slow at Sechelt. On the year's biggest it is within a
knot and a third at eight, a knot and a half slow at Sechelt, and four and
a half knots slow at Seymour, the one pass whose shortfall grows markedly
with the tide.

## How far to trust it, place by place

`weights/confidence.json` gives every place a class for the tide height and
for the current, with the reason. The evidence is used in order of
authority:

1. **Measured.** Each gauge's or current meter's M2 verdict spreads through
   water only, never across land, fading over 15 km for the 68 tide gauges,
   6 km for the 26 current meters and 1.5 km for the ten pass stations. High
   means amplitude within 7% and timing within 10 minutes for the tide, and
   within 15% and 15 minutes for the current; medium allows twice that.
2. **Agreement between versions** where nothing is measured. The tide is
   compared with the previous release's three-dimensional run and the current
   with a two-dimensional run of the same domain, each at the depth mean.
   Agreement can make a tide high but a current only medium: the versions
   share biases in the currents, so agreeing proves little.
3. **Limits of the mesh**, whatever else is known. A current in a channel
   fewer than four mesh elements wide is low, fewer than eight at most
   medium; water that dries or is under 2 m deep is low for both; a current
   within 15 km of an open boundary is at most medium; and where the tide is
   measured wrong, the current is no better than the tide.

Over the water, the tide is high at 96%, medium at 3% and low under 1%; the
current is high at 3%, medium at 88% and low at 9%. Most currents sit at
medium because nothing has measured them directly. The grid is about 370 m,
so inside the narrow passes the class comes from the pass station there.

## Where it is wrong

- **Seymour Narrows is slow**: 6.5 knots where the tables say 9 on an ordinary
  tide, 10 where they say 15 on the biggest. The model's northern boundary is just
  beyond it, at Brown Bay, and the narrows inherit that.
- **The diurnal tides are slightly small**, K1 by 8% and O1 by 3% at the
  gauges.
- **Haro Strait runs strong and turns early**: a third over the moorings, and
  about 17 minutes early.
- **Admiralty Inlet runs weak**: the two moorings on its sill read half again
  the model's M2 current, and it turns about 20 minutes early.
- **The Strait of Georgia's open-water currents are weak**, about a fifth under
  the current atlas in the southern Strait.
- **Tillicum Bridge (the Gorge) turns over an hour early**, and the Gorge above
  the bridge, narrower in the model's shoreline than in reality, holds only a
  third of the tide its gauges show.
- **Drying ground is crude.** Outside Dodd Narrows, Gabriola Passage, Porlier
  Pass and Active Pass, which carry surveyed drying ground, the coast has no
  intertidal zone: depths are floored 1.5 m below the lowest water the model
  reaches there, 3 to 4.4 m, so flats that bare at low water stay wet. The tide
  on a drying cell is clipped at its bed; read tide heights from water at least
  3 m deep, which is what `TidePack` does by averaging and searching nearby
  nodes.
- **No stratification, wind, river flow or weather.** The Fraser plume's
  surface currents and any storm surge are absent.

## Sources

Bathymetry: Canadian Hydrographic Service NONNA-10; NOAA NCEI and ENC
soundings in US waters. Shoreline: OpenStreetMap. Boundary tides: TPXO and
gauge harmonics. Validation: CHS tide and current predictions and current
atlas; NOAA CO-OPS harmonic constants; NOAA Marine Cadastre AIS.
