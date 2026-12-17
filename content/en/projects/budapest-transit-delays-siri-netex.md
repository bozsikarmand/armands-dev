---
title: "Budapest Transit Delays: GTFS to NeTEx and SIRI"
type: projects
url: /en/projects/budapest-transit-delays-siri-netex/
---
A Python command-line tool that converts Budapest's GTFS and GTFS Realtime
feeds to the European public transport standards: the static timetable to
NeTEx, trip updates to SIRI Estimated Timetable (ET) and alerts to SIRI
Situation Exchange (SX). Every output is validated against the official XSDs.

## Why

The EU's MMTIS regulation (2017/1926, as amended by 2024/490) names NeTEx for
timetable data and SIRI for realtime data on the national access points.
Another format is accepted if it can be proven fully compatible and
interoperable with them, for example through automatic converters and
validators. Many operators, BKK among them, publish
GTFS and GTFS Realtime. The tool shows the mapping between the two on real
data, with each decision written down.

## Mapping decisions

- **Stops → `StopPlace` and `Quay`.** A stop with a parent station becomes a
  quay of that station. A stop without one gets its own stop place: grouping
  the two sides of a street by name would be a guess.
- **Trips → `ServiceJourney` and `ServiceJourneyPattern`.** One pattern per
  line, direction and stop sequence. Times after midnight get a day offset.
- **`calendar_dates.txt` → dated `DayTypeAssignment`.** The full Budapest
  feed has no `calendar.txt`, only dated exceptions.
- **Trip updates → `EstimatedVehicleJourney`.** Aimed times come from the
  timetable, expected times from the feed. BKK sends absolute times and leaves
  `delay` empty. GTFS counts times from noon minus 12 hours, which matters
  when the clocks change.
- **Alerts → `PtSituationElement`.** GTFS causes and effects map to SIRI
  values, and BKK's HTML descriptions become plain text. Routes and stops that
  the timetable does not know are reported, not dropped.

## Validation

The SIRI 2.2.1 and NeTEx 1.3.2 schemas are downloaded from the standards'
repositories, not copied into the project. Validation includes NeTEx's key
and reference constraints, so a reference to a missing day type fails. A test
checks this.

## On the full Budapest feeds

| Run | Result | Time |
|---|---|---|
| NeTEx, 4 lines | 12,050 journeys, 214,946 passing times, valid | 132 s |
| NeTEx, 1 line | valid | 22 s |
| SIRI ET | 4,280 journeys, valid | 24 s |
| SIRI SX | valid | 1 s |

The timetable has a 543 MB `stop_times.txt`, so the loader streams the files
and keeps only the selected lines or trips. The full feed showed one bug that
the reduced test data could not: trips with a headsign put an element in the
wrong place. It is fixed and covered by a test.

## Limits

One file with all frames, valid against the base schema but not checked
against a national profile. No shapes, fares, transfers or vehicle positions.
The SIRI output is a document, not a request/response service.

## AI-assisted work

Built with Claude Code. The agent wrote the converter and the tests. The
schema validation caught its mistakes, and so did the run on the full feed.
I reviewed the mapping decisions and the published repository.
