# Snow's South London water supply study, 1854

A worked-example repository for [Fieldwork](https://github.com/fieldwork-app/fieldwork).
It carries the figures from John Snow's comparison of two water companies, transcribed from
the 1855 publication, with their provenance and their limits.

**There is no map here, and there is a map in the book.** Snow's Map 2 shows "the boundaries of
the Registrar-General's districts on the south side of the Thames in London, and also the water
supply of those districts" — which is this study, drawn. What this repository carries is the
figures behind it. The 32 sub-districts below are the units that map was drawn on, so these rows
are mappable in principle; doing it needs 1851 registration sub-district boundaries from somewhere
else, under whatever terms that source carries.

The study's power is still not spatial. It is a contrast between populations whose houses were
intermingled street by street, and Snow says so: the companies' mains ran down the same roads, so
the boundary that matters is not one a map can draw.

## The figures

Table IX, the first seven weeks of the epidemic:

| | Number of houses | Deaths from cholera | Deaths in each 10,000 houses |
| --- | ---: | ---: | ---: |
| Southwark and Vauxhall Company | 40,046 | 1,263 | 315 |
| Lambeth Company | 26,107 | 98 | 37 |
| Rest of London | 256,423 | 1,422 | 59 |

### By sub-district

Table IX is three rows because it is a summary. Tables VIII and XII give the 32 sub-districts it
summarises, in `data/table-viii-sub-districts-seven-weeks.csv` and
`data/table-xii-sub-districts-1849-1854.csv`.

| Table | Columns | What it adds |
| --- | --- | --- |
| **VIII** | sub-district, population in 1851, deaths in the seven weeks to 26 August, whether the supply was partly computed | A **population** denominator, so a rate per 1,000 people is possible where Table IX offers only deaths per house |
| **XII** | sub-district, deaths in 1849, deaths in 1854, water supply | The **exposure** per unit, and the **same units measured twice** — Lambeth moved its intake upstream in 1852, so 1849 is before and 1854 is after |

Both tables carry the same 32 sub-districts in the same three groups — the first 12 supplied by
Southwark and Vauxhall only, the next 16 by both companies, the last 4 by Lambeth only — so they
join on `sub_district`. The group is a printed column in Table XII; in Table VIII it is the blank
lines between blocks and Snow's surrounding text, so it is recorded only in the file that prints
it.

The asterisked rows in Table VIII are Snow's: *"The sub-districts in which the supply is partly
founded on computation, are marked with an asterisk."* They are kept as `supply_partly_computed`
because a figure partly computed is not the same kind of number as one counted.

And the first four weeks, where Snow's own reading is that cholera was *"fourteen times as
fatal"* among Southwark and Vauxhall's customers:

| | Number of houses | Fatal attacks | Fatal attacks in each 10,000 houses |
| --- | ---: | ---: | ---: |
| Southwark and Vauxhall Company | 40,046 | 286 | 71 |
| Lambeth Company | 26,107 | 14 | 5 |

The per-10,000 columns are Snow's, not recomputed here, so this transcription can be checked
against the source rather than against arithmetic performed on its behalf.

### A 36-person error, and where it actually came from

Transcribing the 32 rows and adding them up: the deaths column summed to **1,514**, exactly the
printed total, and all six of Table XII's group totals came out exactly. The populations summed to
**486,900** against a printed **486,936** — 36 short.

Three independent sources settle it, and none of them blames Snow:

| Source | Lambeth Church (2nd), population 1851 |
| --- | ---: |
| Project Gutenberg e-text, Table VIII | 26,748 |
| Project Gutenberg e-text, Table VII (same column) | **26,784** |
| Coleman (2019), transcribed from the archive.org scan | **26,784** |
| Center for Spatial Data Science, `subdistricts` dataset | **26,784** |
| Required by the total printed at the foot of both tables | **26,784** |

So the slip is in the **e-text**, not in Snow's book. The figure here is 26,784, and the column now
sums to its printed total.

This is worth recording rather than quietly fixing, because the rule that produced the error was a
good one. "Transcribe as printed, never correct" is what keeps a transcription checkable — and
applied to a *digitisation* rather than to the book, it faithfully reproduced somebody else's typo.
The check that caught it was arithmetic the source itself supplies.

### The whole table, verified against two independent transcriptions

Every figure in `data/table-viii-sub-districts-seven-weeks.csv` has been compared, cell by cell,
with [Coleman's transcription](https://github.com/tscoleman/SnowCholera) (BSD-2-Clause, made from
a different scan) and with the Center for Spatial Data Science's `subdistricts` dataset:

- **224 of 224 cells** — 32 sub-districts across 7 columns — match the CSDS dataset exactly.
- All seven column totals match the totals Snow prints.

What that establishes is that three people reading the same 1855 table got the same numbers. It
does not establish that the numbers are right, because all three read Snow.

### One of the five printed rates does not follow from the columns beside it

Dividing the columns as printed:

| | Quotient per 10,000 houses | Snow printed |
| --- | ---: | ---: |
| Southwark and Vauxhall, seven weeks | 315.39 | 315 |
| Lambeth, seven weeks | 37.54 | 37 |
| Rest of London, seven weeks | 55.46 | **59** |
| Southwark and Vauxhall, four weeks | 71.42 | 71 |
| Lambeth, four weeks | 5.36 | 5 |

Four of the five are the quotient with the fraction dropped. Lambeth's 37.54 is the only one that
distinguishes the rules, and it was printed as 37, so the column reads as truncated rather than
rounded.

Rest of London is not reproduced under either rule. A rate of 59 per 10,000 houses from 1,422
deaths implies about 241,000 houses, not the 256,423 printed next to it. Which of the two cells is
wrong cannot be settled from this table, and this repository does not guess: both are transcribed
as printed, and the discrepancy is recorded here instead of being smoothed away.

This matters for what the figures are used for. 315 against 37 is the contrast Snow drew, and it
survives either reading -- the ratio is about 8.4 whether the rates are truncated or not. The Rest
of London row is a bystander in that comparison, which may be why its arithmetic went unchecked for
as long as the figure has been quoted. Anything computing from this file should divide the first two
columns and say so, not reproduce 59.

## Why this is a separate repository

Because a repository boundary is a licence boundary. Fieldwork is Apache-2.0 and cannot carry
data it may not transform; an example in its own repository carries its own terms and is
imported rather than shipped.

In this case the terms turned out to be none at all. The publication is from 1855 and is in the
public domain, and the figures are facts. The same numbers are available inside HistData (GPL)
and causaldata (MIT), and taking them from either would have adopted that digitisation's terms
for data that is otherwise unencumbered. Transcribing from the original inherits nothing, so
this repository can be used by a project under any licence. The transcription itself is CC0.

**Every input the worked example uses is a file in this repository.** That is the test the
practitioner set on 2026-10-29: *"I should be able to download all the input data, start from a
blank canvas and recreate the example from scratch."* `geo/water-intakes.geojson` was written
that day for that reason -- the three Thames sites the two companies drew from and the tidal
limit at Teddington Lock lived only inside `fieldwork-project.json.gz`, so the one layer a
reader could not download was the one that answers which company's water a sub-district drank.
The file carries the same four features the bundle does, byte for byte.

**One file is an exception, and it is the one that makes the maps work.**
`geo/sub-districts-csds.geojson` carries the 32 sub-district polygons and is redistributed
unmodified under the **BSD 2-Clause Licence**, Copyright (c) 2019 Thomas Coleman. Everything else
here is CC0. The full licence text, the source and the boundary lineage are in `NOTICE.txt`.

That exception is the mechanism working, not a compromise of it. BSD-2 asks for attribution and
nothing more: it does not restrict who may receive a map made from these boundaries, which is
precisely what ruled out the alternatives below. A repository that carries its own terms can
accept a file like this; Fieldwork itself could not.

## The project

`fieldwork-project.json.gz` is a Fieldwork **project document**: an investigation and the
questions asked of it. Import it through Fieldwork's import control, or open it from the Worked
examples section of the Project tab. It carries its own data, so it runs offline with nothing
else fetched.

It lands as a project with eight workflows rather than a loose canvas.

### How many died per 1,000 people in each sub-district?

Table VIII's counts over Table VIII's 1851 population — the thing Table IX cannot give you, whose
denominator is houses, and deaths per house is not a mortality rate. A `table_input`, a `rate`
reading it as a table, a `table_output` ranking the 32 rates, and a `chart_output` drawing them as
bars.

The bars are the rate's own chart rather than a count of rows, so they carry what the rate knows:
the caption states that the numerator and the denominator come from different vintages, and any
sub-district whose denominator fell below the minimum would be named as unreported rather than
drawn at zero. Each bar is the rate itself — 32 sub-districts, 32 distinct values — and the axis
is titled with the unit the table declares, per 1,000 people.

The rate declares what it is a rate of, because Fieldwork refuses to compute one otherwise: the
numerator covers the seven weeks ending 26 August 1854, the denominator is the census of 1851, and
the two are three years apart. No rate is reported below a denominator of 1,000 people.

St. Olave (6.61), St. James Bermondsey (6.51) and St. Saviour (6.34) lead; Brixton (0.62), Putney
(0.19) and Dulwich (0.00) trail. The top four are Southwark and Vauxhall's alone.

### Where are the sub-districts and the river?

**A study area is a frame, and a layer is many attributed features.** This workflow was built the
other way round — the 32 sub-districts *were* the study area — and that made the frame carry 33
parts, 2,182 vertices and a per-part attribution, while the river and the sub-districts could not
be told apart as layers because one of them was the ground itself.

It now reads as what it is. The **study extent** is the bounding box enclosing the sub-districts,
−0.2594, 51.4117 to −0.0313, 51.5086, derived here from their published boundaries and attributed
to nothing: it is a frame. The **32 registration sub-districts** are a polygon layer, 2,182
vertices as published, named by `subdist`, carrying the BSD-2 attribution that belongs to the
boundaries themselves. The **Thames above and below the tidal limit** is a second polygon layer.
Both go to the map on inputs of their own, which draws the larger first so the river shows over the
sub-districts, over the extent with the four points — the three water
intakes and Teddington Lock — on top.

Every part shares a border with another. Fieldwork refused that until 2026-10-24: a study area
would not hold units that touch, which is what administrative units tiling their ground always do.

### Snow's Map 2, 1855, as published

The plate on its own: a `map_image_input` carrying the 12,828 × 10,097 scan from UCLA's John Snow
website (`geo/map2-ucla.jpg`), a `study_area` that is the plate's own georeferenced extent, and a `map_output` drawing
the one under the other. Nothing is computed here and nothing is joined. It exists so the plate
can be read as a figure in its own right rather than only as the ground under the choropleth,
and so a write-up can place it where a reader meets the argument — the washes are what Snow's
design looks like before any number is quoted.

The extent is read off `geo/map2-ucla.jgw` and the image's pixel dimensions, −0.2391, 51.4063 to
−0.0109, 51.5182. It is a frame for drawing the plate whole, not a published boundary, and
nothing is attributed to it. The placement is the one in `geo/map2-georeference.json`, with that
file's control points and both digests; it is **not** independently checked here, and an
alignment error would look exactly like a correct placement.

The blue and the red washes are the two companies' supply territories and the purple is the zone
where both companies' pipes are intermingled, which is the whole of Snow's design. The drawing
says none of that — the figure's subtitle does, and a reader needs it.

**A plate is ink, not measurement.** At 12,828 × 10,097 over this extent one pixel is about 1.2 m
on the ground: the plate's print can be read when zoomed in, and it is still not a basis for
measuring a street. Fieldwork enforces the
distinction by port type rather than by advice — a plate connects to a map's `ground` and cannot
be connected to anything that samples or clips a raster.

The plate is not carried in `fieldwork-project.json.gz`. Both this workflow and the choropleth
name `geo/map2-ucla.jpg` by its digest; Fieldwork fetches it from this repository at the commit it
pins, checks the digest, and keeps one copy on the device. The file is 46,067,475 bytes, so the
first run of either workflow waits for it.

Until 2026-11-28 both workflows carried Project Gutenberg's 1,002 × 788 plate (`geo/map2.jpg`)
inside the bundle. It was blurry when zoomed in and its print could not be read. Both Gutenberg
images, that one and the 5000 × 3934 scan, were removed from this repository the same day; they
remain at Project Gutenberg.


### Snow's Map 2, placed by hand

The same plate, placed by the learner. Configure… offers `geo/map2-ucla.jpg`, fetched from this
repository at the commit Fieldwork pins and checked against its digest, only when asked for. The
plate is placed north-up by matching four features on the plate and today's map, the four in
`geo/map2-georeference.json`: Kennington Oval, Battersea Park, Crystal Palace grounds and Nunhead
Cemetery. Each is a cue with a ring around it, 154 pixels on the plate and 200 m on the map; these
are areas, not street corners, and the recorded Oval point is 144 m from where the published
placement puts it.

The outline is the plate's extent as published, from `geo/map2-ucla.jgw`, so a placement can be set
against it. Needs Fieldwork 0.112.0 or later, which can offer an image from an example's repository.
### How did cholera in 1854 compare with 1849?

Table XII, both years, by sub-district — the before and after across Lambeth moving its intake
upstream in 1852.

**Counts, not rates, and deliberately.** A rate needs a denominator for each year and this
repository holds one population, the 1851 census. Using it for 1849 deaths would assert a frame
two years out and call the result a rate, which is exactly what the rate widget exists to refuse.
Snow compared the counts here; so does this.

### Where were deaths per 1,000 people highest?

The first workflow's rates, put onto the second workflow's boundaries and shaded: the choropleth
this repository argued for in prose until 2026-10-25, when Fieldwork gained a widget that can join
a table to the named parts of a study area.

**A rate and not a count.** A count would mostly show where people lived, which is the map Snow
did not need; the denominator is what makes the figure an argument.

The join matches on the sub-district name, ignoring punctuation and spacing. That is not a
convenience: on the raw published strings only **23 of 32** match, because the table writes
`St. George, Camberwell` where the boundaries write `St. George  Camberwell`. After folding, all
32 match exactly, so nothing here needs a similarity threshold.

The figure draws **33 parts for 32 sub-districts** — Streatham is two polygons and both take its
rate, which is true of a rate and would not be true of a count. Five quantile classes, so each
holds about the same number of sub-districts and the shade shows rank rather than magnitude; the
breaks are printed on the figure and are values that occur in the data.

Dulwich sits in the lowest class at 0.00 and Putney at 0.19. Neither is a quiet place on this map
because cholera spared it; both are small, and a rate over a small denominator is unstable. The
figure does not say that, and a reader should.

### How many died per house supplied by each water company?

Table IX, which is the comparison Snow's argument actually rests on: houses supplied by the
Southwark and Vauxhall Company against houses supplied by the Lambeth Company, in the same
streets, in the same weeks.

**Rate ratio 8.40**, with a 95% interval of **6.84 to 10.32**. A `two_by_two` reads Table IX as
**events and units at risk**: deaths and houses for each company, with Rest of London named as left
out. The interval is a log-normal approximation over the event counts, checked against an
independent implementation (`statsmodels`) in the validation lab — which found, on its first run,
that this application had been using a rounded 1.9600 for the normal quantile instead of
1.959963984540054.

Until Fieldwork 0.25.0 this was a separate `rate_ratio` widget that could read only a `rate`. It
was retired into the two-by-two on 2026-11-05, and the numbers are the same to the last digit.

**The table is the output, not the ratio.** A reader checks a summary against the counts it came
from, so the step emits the four cells — 1,263 deaths among 40,046 houses, 98 among 26,107 — in
the letters $a_1$, $n_1$, $a_0$, $n_0$, with each company's rate, and carries the ratio alongside.
A `rate` beside it gives Snow's scale, **deaths per 10,000 houses**: 315.4, 37.5 and 55.5. The
published `deaths_per_10000_houses` column is deliberately not imported: it is Snow's own
arithmetic, and a workflow that read his answer would be checking nothing.

**The 2×2 is now built in the application, not prepared for it.** Two steps do it, from the same
Table IX already on the canvas: one derives `houses without a death` as `houses` minus `deaths`,
the other selects those two measures and drops `houses`, which is the total the pair partitions.
The grid that falls out is

| | Deaths | Houses without a death |
| --- | ---: | ---: |
| Southwark and Vauxhall Company | 1,263 | 38,783 |
| Lambeth Company | 98 | 26,009 |
| Rest of London | 1,422 | 255,001 |

Each row sums to the published house count — 40,046, 26,107 and 256,423 — and the grid shows
those margins, which is the check worth making and the first thing an epidemiologist reads.

**They are shown because the figure was told they could be, not because the table knows.** Totals
otherwise appear only where a table states a unit, and Table IX states none: as imported it mixes
houses with deaths, and a total across those would be meaningless. Selecting the two outcomes
leaves measures that both count houses, and nothing in the table records that — so the output
carries the claim instead, and says underneath the figure that somebody asserted it. Deaths
beside houses without a death may be added; deaths beside population may not, and nothing here
can tell them apart for you.

**It rests on an assumption, and the step says so in its own name.** Snow's 1,263 are *deaths*,
not houses in which a death occurred, so `houses minus deaths` is `houses without a death` only if
no house lost two people. In an epidemic that killed over a thousand people in 40,046 houses that
is not certain, and the error runs one way: wherever a house lost two, this undercounts the houses
that escaped. The node is labelled **"Houses without a death · at most one per house"** so the
assumption travels with the figure rather than living in a footnote. Snow's own argument does not
need it — his rate is deaths per house, which is why the rate ratio above is a *ratio* of events
per unit rather than a proportion.

**Why the company is the exposure, which has to be said rather than assumed.** Being a Southwark
and Vauxhall customer is not what anybody thinks caused cholera. The exposure is **water drawn
from the reach of the Thames that received London's sewage**, and the company is a *proxy* for
it: by 1854 the two firms took their water from different places, Lambeth having moved its intake
upstream in 1852 to draw above the tidal reach, while Southwark and Vauxhall still drew from the
tidal river into which the city's sewers discharged. Snow's argument is about the water, and the
company is the label the data happens to carry.

The proxy is a good one for a reason that is also about the setting rather than the data: the two
companies' pipes ran **intermingled in the same streets**, so their customers were otherwise
alike — same neighbourhoods, same trades, same houses, often next door to one another. That is
what makes the comparison worth making, and it is not something any interval can tell you.

So the direction of this comparison encodes a hypothesis. Southwark and Vauxhall is the *compared*
group because it is the one believed exposed; Lambeth is the *reference* because it had moved
upstream. Reverse them and the arithmetic gives 0.12, the same finding stated backwards.

*What this repository records, and at what precision.* The `south-london/ground` workflow now
carries the three Thames sites Snow names, as a point layer:

| company | drawn from | when | the point marks |
| --- | --- | --- | --- |
| Southwark and Vauxhall | Thames at Battersea Fields | by 1849, still in 1854 | Vauxhall Bridge; the works stood about half a mile upstream |
| Lambeth | Thames opposite Hungerford Market | until 1852 | Hungerford Bridge, at the market's site |
| Lambeth | Thames at Thames Ditton | from 1852 | Thames Ditton village, the place Snow names |

**These are landmarks, not surveyed works.** Snow locates the intakes by relation — *"about half a
mile above Vauxhall Bridge"*, *"opposite Hungerford Market"* — and each point marks the named
landmark with his sentence recorded beside it. Nothing here claims a precision the source does not
have, and the specific works are still not surveyed in any file.

A fourth point marks **Teddington Lock, the tidal limit**, because that is what the move was for.
Below Teddington the flood tide carries water upstream twice a day, so sewage discharged in London
passes an intake again and again; above it the river runs one way and nothing discharged in London
reaches an intake at all. Battersea and Hungerford are well below the limit; Thames Ditton is above
it. That is what *"quite free from the sewage of London"* means, and Parliament drew the same line
— the Metropolis Water Act 1852 forbade domestic abstraction from the **tidal** Thames after
31 August 1855.

So the exposure is a **threshold, not a distance**: Lambeth crossed a physical boundary in 1852 and
Southwark and Vauxhall did not. Snow states the criterion himself, of a different company — the
East London Company moved to the Lea *"above Lea Bridge, out of the influence of the tide and free
from sewage"*. He does not name Teddington; that this is where the line falls is this repository's
claim, recorded as such on the point.

Thames Ditton sits 6.2 km west of the study area's western edge, which is why it cannot appear on
Map 2 whatever Snow drew: the plate stops at -0.2391. The move upstream is the variable that makes
this a natural experiment, and until now it had no spatial representation at all.

*What still cannot be drawn:* the tidal reach itself. A waterway is a polygon — OpenStreetMap
carries the Thames as water polygons — so this needs the same thing the water-supply zones need: a
polygon layer read from a file, as a layer rather than as the study frame. No widget reads one; see
[experiment 145](https://github.com/fieldwork-app/fieldwork/blob/main/docs/experiments/145-polygons-as-a-source.md).

**Per house, and that matters.** A house can have more than one death, so this is a rate and not
a risk: there is no "house without a death" to count, and the interval is Poisson rather than
binomial. It is also why this ratio (8.40) differs from the per-person one in the choropleth
workflow's supply groups (5.35) over the same outbreak — the denominators count different things,
and both are stated.

One assumption to meet before an audience does: a Poisson interval treats the events as
independent, and cholera is transmitted. Deaths that cluster are over-dispersed, so this interval
is narrower than the data warrants.

### Were deaths more common with one water supply than the other?

The contingency table an epidemiologist reads before anything else — categories across the top
and down the left, totals as a fourth column and a fourth row, **N = 486,936** in the corner.

| supply | died | survived | total |
| --- | ---: | ---: | ---: |
| Southwark and Vauxhall only | 844 | 166,810 | 167,654 |
| both intermingled | 652 | 299,497 | 300,149 |
| Lambeth only | 18 | 19,115 | 19,133 |
| **total** | 1,514 | 485,422 | **486,936** |

The 2×2 is the first and third rows. The middle row is kept rather than discarded: 300,149 people
lived where both companies' pipes ran, and that row is the dose-response middle — 5.03, 2.17 and
0.94 deaths per 1,000, in that order.

**Built in the application, as of 2026-10-26.** Until then this node carried the six counts as
prepared data, with `bytes: 0` and an empty digest, because Fieldwork could not join one table to
another on a shared column. It now derives them from the two CSVs this repository already ships,
in four steps a reader can open:

1. **Relate** Table XII's `water_supply` onto Table VIII's 32 sub-districts, matched on
   `sub_district` — 32 keys, one to one, no unmatched key in either direction.
2. **Total within** `water_supply` and `measure`, collapsing 64 rows into six.
3. **Derive** `survived` as `population_1851` minus `deaths_seven_weeks`.
4. **Select** the two outcome rows, so the totals partition rather than double-count.

The six counts are identical to the figures that were there before. What changed is that the
provenance now reaches the printed tables instead of stopping at a hand computation.

**Why this table exists here and not for Table IX.** Survivors are population minus deaths, which
is a true count only because a person dies at most once. A house can have several deaths, so
"houses without a death" rests on an assumption rather than a count — and the per-house workflow
*does* derive one, with that assumption written into the node's own label. Read the two together:
the people table is a count, the houses table is a count **given** at most one death per house.

**And the difference between 8.40 and 5.35 is the denominator, not the estimand.** It is tempting
to say the per-house figure is a rate ratio and this one a risk ratio. A risk ratio over the same
houses is `8.401853429780243` — the rate ratio's value bit for bit, because deaths per house *is* a
risk under that same assumption, so the two are the same division. Only the intervals differ, and
only in the second decimal. What moves the number to 5.35 is that the subject becomes a person.

### One company against the other, on people

The two-by-two as the application now draws it, with the letters every formula is written in and
every margin — `N` is the two named groups and not the table, which is what the stratum warning
below is about:

| | deaths_seven_weeks | survived | total |
| --- | --- | --- | --- |
| **Southwark and Vauxhall only** | *a* 844 | *b* 166,810 | *a+b* 167,654 |
| **Lambeth only** | *c* 18 | *d* 19,115 | *c+d* 19,133 |
| **total** | *a+c* 862 | *b+d* 185,925 | **N 186,787** |

| | |
| --- | --- |
| Risk, Southwark and Vauxhall only | 5.03 per 1,000 |
| Risk, Lambeth only | 0.94 per 1,000 |
| **Risk ratio** | **5.35** (3.36 to 8.53, Katz log) |
| **Odds ratio** | **5.37** (3.37 to 8.57, Wald log) |
| **Risk difference** | **4.09 per 1,000** (Wald unpooled) |

Every estimate names its interval method, and each carries a field for what Epi Info displays for
the same quantity which is deliberately **empty** — nobody has read those labels off Epi Info, and
filling them from memory is how a wrong label enters a teaching context.

Checked against statsmodels to 1e-9, every estimate and every bound, in validation-lab check 30.
**No agreement with Epi Info is claimed.**

**THE DESIGN IS DECLARED, AND IT IS NOT THE ONE NEXT DOOR.** From 2026-10-31 this workflow carries
a `study_design` node declaring it **ecological**, period 1854, unit of analysis the
**sub-district** — because Tables VIII and XII attach a company to a sub-district and not to a
person, so every measure above is a group-level quantity and a relation between group-level
measures need not hold between individuals. `How many died per house supplied by each water company?` declares a
**cohort** on **houses** over the same period, because Table IX knows the company per house. One
study, two designs, and the application now states which is which on the result itself.

The figure reads `ecological · unit of analysis: sub-district · cells count people` — two
different subjects, both stated. That distinction is what separates the 8.40 on houses from the
5.35 on people; in the letters, one computation takes `a+b` as houses and the other as people, and
until now nothing on either figure said so.

**The middle row is excluded, not controlled for.** The 300,149 people where both companies' pipes
ran are in neither group of the 2×2, and the application says so on the result. That is Snow's own
confounding and the reason he went to the house level rather than settling it here. No estimate
above adjusts for anything.

**The tests are not built.** No chi-square, Mantel-Haenszel, Yates, Fisher exact or mid-P.

### Where did each water company draw from the Thames?

The second workflow's map stops the Thames at the edge of the sub-districts, which is where the
study extent stops. The river does not. This workflow reads it again on a box wide enough to hold
the whole tidal reach the study turns on — Teddington Lock in the west, where the tide stops, and
past Greenwich in the east — and draws the sub-districts and the four points on it.

**Built by hand from the palette, which is the point.** Every worked example here should be
reproducible from an empty canvas with nothing but the widgets, and this one was: a study area,
a polygon layer, two inputs imported from the second workflow, a collection and a map. Six nodes,
six connections, no file authored by anybody.

**The box is a study area, not a setting.** `polygon_input` reads inside whatever area is wired
to it, so the extent is a node you can see on the canvas: −0.34, 51.38 to 0.03, 51.52. It is the
same box the river is cut to, so the frame and the clip cannot disagree.

**What the read returned, and what was done to it.** The Greater London extract of 2026-10-28
yielded **866 water features** inside the box and dropped 2,559 that fell outside it. Of the 866,
**859 were set aside** — ponds, docks, basins, reservoirs, a boating lake, the Lea and the Wandle
— and **seven river reaches were merged into one** polygon of 10,513 vertices, then **cut to the
box**. Which seven is a judgement made by looking at them, which is what the feature viewer is
for: the Thames in OpenStreetMap is not one object and carries no name on its banks, so no
property you could filter on tells you which of 52 `water=river` features is the river you mean.

All four of those are declarations on the node, not edits to the data. The read is kept whole
behind its digest and the set-aside, the merge, the rename and the clip are replayed on every
run — so a reader can undo any of them and see what was there, and the receipt says what was cut
rather than leaving it to have happened quietly on the way in.

**The sub-districts and the intakes are the second workflow's, reused rather than read again.**
Both arrive through the palette's *From this project* group, which keeps one copy of the data for
the project and gives this workflow its own node, label and position.

**The four points are named on the figure**, which no static map in Fieldwork could do until
2026-10-31. The property that names them is nominated rather than guessed — `name` here — and
there is a ceiling: a layer with more than 24 drawn marks is left unnamed, because a figure that
printed two hundred and fifty names is one nobody can read. Overlapping labels are not moved out
of each other's way; this names a handful of marks on a publication figure and is not a
label-placement engine.

**This river is not Snow's river.** OpenStreetMap draws the Thames as it is now, and the banks
below Westminster are not where they were in 1854: the Victoria, Albert and Chelsea Embankments
were built between 1865 and 1874 and took hundreds of feet of foreshore on both sides. The
sub-district boundaries are 1851 and the intakes are 1854. **The river under them is modern**,
and it is here as context — to show where the tidal reach runs and which side of Teddington each
intake sat on — not as the shoreline anybody drew water from. Snow's own Map 2, in the seventh
workflow, is the 1855 drawing.

## The three dates, which do not agree

- **Deaths**: the first seven weeks of the 1854 epidemic (and separately the first four).
- **Houses**: a return made to Parliament covering **1 January to 31 December 1853**.
- **Population**: the census of **1851**, which is what Tables VII and VIII count people by.
- **Publication**: 1855.

So the sub-district tables disagree by three years rather than one: 1854 deaths over an 1851
population. Table XII is the exception and the reason it is worth having — 1849 deaths and 1854
deaths are two measurements of the same units, so a comparison between them does not depend on a
denominator at all.

A rate computed from these states an 1854 numerator over an 1853 denominator. That is a property
of the study, not a flaw in the transcription, and anything computing it should say so. Fieldwork's
`rate` widget refuses to compute at all unless `numeratorPeriod` and `denominatorVintage` are both
stated, and reports whether they agree — this is the data that machinery was written for.

## What this repository does not yet contain

**The supply zones.** `geo/map2-water-supply-zones.geojson` is still for other tools: nothing in
Fieldwork reads it onto a canvas.

The plate is no longer in that position. Until 2026-10-27 this section read "a georeferenced
plate, and the supply zones", and both were true: the repository carried `geo/map2.jgw`,
`geo/map2-large.jgw` and `geo/map2-georeference.json` with nothing able to read them. The plate
now draws as ground under the choropleth and as a figure of its own.

The boundaries are no longer in that position. Until 2026-10-25 this section also said that
`geo/sub-districts-csds.geojson` had no door into the application and that the 32 sub-districts
could not be joined to these figures. Both are now false — the boundaries land as a study area of
33 named parts, and `join_table_to_area` puts the rates onto them. The sentence is recorded here
rather than deleted because the gap it described is what the join was built to close.

The manifest format by which Fieldwork would list example repositories is not defined yet; see
experiment 127 in the Fieldwork repository.

## Limits

Read `provenance.json`. The short version: a rate per 10,000 **houses** is not a rate per person,
"Rest of London" is not a control group, exposure was unascertained in a number of cases, and a
company-level rate is not an individual's risk.

Table VIII answers the first of those and not the rest: it gives a population, so a rate per 1,000
people is available for the 32 sub-districts. It does not make the sub-district an exposure. In
the middle 16, both companies supplied the same sub-district — that is the whole point of Snow's
design, and it means a sub-district-level rate there is a mixture of two exposures and not a
measure of either. The 12 and the 4 at the ends are the ones where the unit and the exposure
coincide.

Snow knew the limit and worked past it by going house to house, which is what Table IX counts and
why it is a different kind of evidence from Table VIII rather than a coarser version of it.

### Independently found, twice

Coleman's transcription carries its own arithmetic check against Table IX, and it flags exactly the
two cells flagged above:

```
#Lambeth Company,37.54,38,37,PROBLEM
#Rest of London,55.46,55,59,PROBLEM
```

Two people working from different scans, who had not seen each other's work, arrived at the same
two numbers and the same two problems. That is as close to confirmation as a transcription gets:
it rules out a reading error here and leaves the discrepancy in the source, where it belongs.

## References

Every figure and every coordinate in this repository came from somewhere. This lists each source,
what it was used **for**, and its terms — including the sources that were examined and *not* used,
because the reason one was rejected is part of the evidence.

### The primary source

- **Snow, J. (1855).** *On the Mode of Communication of Cholera*, second edition. London: John
  Churchill. **Tables VII, VIII, IX and XII**, and **Map 2**.
  Public domain. Everything here is a transcription of, or a measurement taken from, this work.

### The digitisations transcribed from

- **Project Gutenberg eBook 72894**, produced from Google Books scans of the 1855 second edition.
  `https://www.gutenberg.org/ebooks/72894` ·
  text sha256 `8269bfd70fced302b136966707112d455169f2bdb4d5a40229c23c20ecb88669`
  *Used for:* every figure in `data/`. Note that the Table VIII population of Lambeth Church (2nd)
  is mistyped in this e-text; see above.
- **Project Gutenberg 72894, images edition**, `images/i_map2_large.jpg`, 5000 × 3934,
  sha256 `c5dd7255ddab6cebd960f13f9658a2dba6f7cb8397b3d03963c369d2886b985b`.
  *Used for:* the georeference in `geo/` and the supply zones traced from the colour washes.
- **UCLA Department of Epidemiology, Fielding School of Public Health, John Snow website**
  (R. R. Frerichs, 1999–2000, upgraded 2025), `graphics/snowmap2_HR.pdf`, linked from
  `https://epi-snow.ph.ucla.edu/Stream3_GrandExperiment_a.html`, read 2026-11-28. The PDF's one
  JPEG, extracted unchanged: 12,828 × 10,097 at 600 dpi,
  sha256 `644ad3a52b52c8427000db906662293c917af632731ed262da261c47fd11685b`. No terms of use are
  stated and the scan's own source is not stated.
  *Used for:* `geo/map2-ucla.jpg`, the plate every workflow draws. Same plate and framing as the
  Gutenberg large image, so it shares the georeference, scaled.
- **Wellcome Collection L0063432**, the same plate at 6004 × 4896, CC-BY 4.0, via Wikimedia
  Commons. *Examined and not used for the tracing:* it is the higher-resolution scan, but its
  colours are closer to the aged paper and separate less cleanly than Gutenberg's, which appear to
  have been corrected. It remains the better scan for line work.

### Independent verification

- **Coleman, T. (2019).** *Causality in the Time of Cholera: John Snow as a Prototype for Causal
  Inference.* Working paper, SSRN `https://papers.ssrn.com/abstract=3262234`.
  Data: `https://github.com/tscoleman/SnowCholera`, **BSD-2-Clause**, transcribed from the
  Internet Archive scan `b28985266`.
  *Used for:* an independent check of Tables VIII and XII, and corroboration of the two Table IX
  discrepancies, which his own arithmetic check flags.
- **Coleman, T. (2020).** *John Snow, Cholera, and South London Reconsidered.* Working paper,
  SSRN `https://papers.ssrn.com/abstract=3696028`.
- **Falcone, M., Koschinsky, J., Vinten-Johansen, P., Coleman, T., and Anselin, L. (2023).**
  *John Snow & the Cholera Epidemic in Mid-19th Century London: 8 Datasets With Documentation for
  Use in GeoDa*, version 4, 9 March 2023. Center for Spatial Data Science, University of Chicago.
  Dataset 8, `subdistricts`. `https://geodacenter.github.io/data-and-lab/snow8/` · **BSD 2** as
  stated in its documentation.
  *Used for:* the cell-by-cell verification reported above — 224 of 224 — and as an independently
  georeferenced check on this repository's placement of Map 2.
  **Redistributed here** unmodified as `geo/sub-districts-csds.geojson`; see `NOTICE.txt`.

### Geography

- **Koch, T. and Denike, K. (2006).** *Rethinking John Snow's South London study: A Bayesian
  evaluation and recalculation.* Social Science and Medicine 63(1), 271–283.
  The sub-district boundaries in the CSDS dataset originate here, shared by the authors and
  modified by CSDS after georeferencing Map 2 in QGIS with about thirty control points. Koch and
  Denike's own terms are not stated in that documentation.
- **OpenStreetMap contributors**, via the Nominatim geocoder, ODbL.
  *Used for:* the four control-point coordinates in `geo/map2-georeference.json`. Four coordinates
  are not a substantial extract of that database, so no share-alike obligation is asserted; the
  attribution is recorded because the figures came from somewhere.

### Examined and not used

- **Satchell, M., Shaw-Taylor, L.M.W.S., Wrigley, E.A., Kitson, P.K. and Newton, G.H. (2023).**
  *1851 England and Wales census registration subdistricts.* UK Data Archive, SN 852945,
  DOI `10.5255/UKDA-SN-852945`. 3,316 polygons for all 2,182 registration sub-districts of England
  and Wales, derived from Kain and Oliver's parish maps.
  **The right units, and unusable here.** It is released under the UK Data Service End User
  Licence, whose clause 4 forbids giving access to the data *or to any dataset derived from it*
  except to registered users. That reaches a practitioner's own output: a map made by joining
  these figures to those boundaries could not be handed to a response team. The restriction is not
  about commercial use, and a non-commercial project does not escape it.
- **Great Britain Historical GIS Project.** *Great Britain Historical Database: Digital Boundaries
  for Registration Districts of England and Wales, 1851–1911.* UK Data Service SN 9032,
  CC-BY-SA 4.0, open.
  **Permissively licensed, and the wrong units.** It carries registration *districts*, not
  sub-districts. Aggregating the 32 sub-districts to those districts destroys the contrast the
  study is about: the Camberwell registration district alone contains sub-districts from all three
  of Snow's water-supply groups.
