# Changelog

All notable changes to moon are documented here.

## 0.2.0 - 2026-12-30

### Added

- Optional seconds and nanoseconds in `Moment.with_time`, and a matching `Zoned.with_time`.
- `moon.Error.OutOfRange`, for a move that would leave the supported range, and
  `moon.Error.InvalidNanosecond`, for a nanosecond outside 0 to 999,999,999. A `match` that lists
  every `moon.Error` needs an arm for each.
- `now_in`, for the current time in a zone.
- On `Zoned`, every `Moment` method it lacked, such as `year`, `next`, `is_same` and `relative_to`.
  `Zoned.every` gives a `Vec<Zoned>` rather than `Steps`. A `Zoned` can also be shown as text, such
  as `2027-01-05T09:30:00-05:00`.
- `Zoned.offset_seconds`, for how far the zone is from UTC at that instant.

### Changed

- **Breaking:** moves that leave the supported range now fail with `OutOfRange` instead of stopping
  the program. These methods now need `?` or a `catch`:
  - `Moment`: `add`, `add_weekdays`, `next`, `previous`, `start_of`, `end_of`, `is_same`,
    `iso_week`, `iso_year` and `in_zone`.
  - `Zoned`: `add`, `start_of`, `end_of`, `until`, `moment` and `format`.
- **Breaking:** a `Moment` no longer stands for a time in UTC. Exact times are always a `Zoned`:
  - `parse_utc` is now `parse_offset`, and `Moment.from_timestamp` is now `Zoned.from_timestamp`.
    Both take an optional zone, which is UTC when left out.
  - `now_utc`, `Moment.to_zone` and `Moment.timestamp` are gone. Use `now_in(zone)`, or `in_zone`
    first to say which zone a `Moment` is in.
- **Breaking:** `relative_to` and `from_now` say `just now` for anything under a minute away, and
  `tomorrow`, `yesterday`, `next week` or `last week` for one whole day or week away when the
  calendar agrees, instead of `in 1 day` and so on.
- Tested with Blood 0.0.27.

### Fixed

- `Zoned.end_of` now returns the last instant of a local day when a clock change splits it, such as
  Newfoundland on 2010-11-06.

## 0.1.0 - 2026-12-28

### Added

- `Moment` and `Zoned` date and time types, with fluent methods that return new values.
- `parse` for ISO dates and times, including fractions of a second, and `parse_utc` for text with
  `Z` or an offset.
- `format` with `strftime` codes, including `%N` for nanoseconds.
- Date parts and setters: `year`, `month`, `day`, `hour`, `minute`, `second`, `nanosecond`, `date`,
  `weekday`, `quarter`, `day_of_year`, `iso_week`, `iso_year`, `is_weekend`, and `with_time`.
- Date math: `add`, `add_weekdays`, `next`, `previous`, `start_of`, `end_of`, `until`, `is_same`,
  `is_between`, and `every` with `Steps`.
- Relative wording: `relative_to` and `from_now`.
- Named time zones: `zone`, `in_zone`, `in_zone_strict`, `to_zone`, and `Zoned` with `moment`,
  `timestamp`, `format`, `add`, `start_of`, `end_of`, and `until`.
- UTC timestamps: `Moment.from_timestamp` and `Moment.timestamp`.
- `moon.Error` with readable messages for invalid dates, times, text, offsets, timestamps, zones,
  skipped times, and repeated times.
- A meeting example and GitHub Actions CI.

### Changed

- Tested with Blood 0.0.25.

### Fixed

- Declared clock access so `moon` can be installed with the required capabilities.
