# Vilnius public transport: raw data

Live positions of all Vilnius buses and trolleybuses, saved once a minute,
for the student project *How Reliable Is Vilnius Public Transport?*
(`Jokubas_Jurgaitis/` in
[2026_FF_Student_Projects](https://github.com/MindaugasSarpis/2026_FF_Student_Projects)).

## How it is collected

A GitHub Actions workflow (`.github/workflows/collect.yml`) runs
`scripts/collect.py`, which downloads
<https://www.stops.lt/vilnius/gps_full.txt> once a minute for 55 minutes, and
commits the result. At the end each run starts the next one; an hourly
schedule restarts the chain if it ever stops. Collection ends after 14 December 2026. The GTFS timetable
(<https://www.stops.lt/vilnius/vilnius/gtfs.zip>) is saved whenever it changes.

## Files

- `data/raw/gps/gps_YYYY-MM-DD_HHMM.txt.gz`: one file per hourly run, named
  by its start time (Vilnius time). Each snapshot starts with a line
  `#FETCHED_AT_UTC=<time of download>`, followed by the feed exactly as
  received.
- `data/raw/gtfs/gtfs_YYYY-MM-DD.zip`: the timetable, as downloaded.

Files are never edited after they are written. Gaps of a few minutes between
runs are expected (GitHub may start scheduled runs late).

## Source and terms of use

**Data source: JUDU (SĮ „Susisiekimo paslaugos“), [judu.lt](https://judu.lt/), via
[stops.lt](https://www.stops.lt/vilnius/).** Published free of charge on JUDU's open
data page ([judu.lt/atviri-duomenys](https://judu.lt/atviri-duomenys/)) under the
publisher's [terms of use](https://judu.lt/wp-content/uploads/2022/03/Duomenu-naudojimo-salygos-lt.pdf),
which allow publishing the data, also online (point 4.4), on condition that the
publisher is named as the source (4.3.2). The data is republished here unchanged, as
received; this repository is not endorsed by the publisher.
