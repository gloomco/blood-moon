# moon

Friendly dates, in the spirit of PHP's Carbon, written in [Blood](https://blood-lang.org/).

```blood
let due = moon.parse("2027-01-05T09:30")?.add(1, .Month)?.end_of(.Month)?

due.format("%A, %e %B %Y")                    // "Sunday, 28 February 2027"
due.is_weekend()                              // true
due.relative_to(moon.date(2027, 1, 5)?)       // "in 1 month"
```

Blood is pre-alpha and changes between releases. This version is tested with Blood 0.0.27.

## Install

```sh
blood pkg add time --caps Fs

# The newest version:
blood pkg add github:gloomco/blood-moon --branch main --name moon --caps Clock,Fs

# Or one release:
blood pkg add github:gloomco/blood-moon@v0.2.0 --name moon --caps Clock,Fs
```

With `--branch main`, your copy changes only when you run `blood pkg update`.

`moon` reads the clock and your computer's time zone files, so Blood asks you to approve both. If
your package has its own `caps`, it needs `.Clock` and `.Fs` too.

[`examples/meeting`](examples/meeting/main.blood) is a small program that shows a weekly meeting in
several time zones. From a copy of this repository, run:

```sh
blood run meeting.main -- 2027-03-02T09:00 America/New_York Europe/London Asia/Tokyo
```

## Dates

A `Moment` is a date and time without a time zone. Its methods are fluent: each one that moves it
returns a new `Moment`, so calls chain and read in order, and the original never changes.

```blood
let start = moon.date(2027, 1, 5)?

let review = start
    .add(1, .Quarter)?
    .start_of(.Month)?
    .next(.Mon)?

review.format("%F")    // "2027-04-05"
start.format("%F")     // "2027-01-05"
```

Compare moments with `<`, `==` and the other operators.

| To do this | Write |
|---|---|
| Get the current time | `moon.now()?`, `moon.today()?` |
| Make one | `moon.date(2027, 1, 5)?`, `moon.datetime(2027, 1, 5, 9, 30, 0)?`, `moon.parse("2027-01-05 09:30")?` |
| Read a part | `m.year()`, `m.month()`, `m.day()`, `m.hour()`, `m.minute()`, `m.second()`, `m.nanosecond()` |
| Set the time | `m.with_time(9, 30)?` |
| Move | `m.add(3, .Day)?`, `m.add(-1, .Year)?`, `m.add_weekdays(5)?` |
| Find an edge | `m.start_of(.Week)?`, `m.end_of(.Quarter)?` |
| Find a weekday | `m.next(.Fri)?`, `m.previous(.Mon)?` |
| Get the ISO week | `m.iso_week()?`, `m.iso_year()?` |
| Count whole units | `born.until(now, .Year)` |
| Compare by unit | `a.is_same(b, .Month)?` |
| Check a range | `m.is_between(start, end)` |
| Step through a range | `start.every(2, .Week, end)` |
| Say it in words | `m.from_now()?`, `m.relative_to(other)` |
| Format | `m.format("%F %T")` |

`relative_to` and `from_now` give words such as `just now`, `in 3 hours`, `tomorrow`, `last week` or
`2 months ago`. They count whole units, so 09:00 tomorrow seen from 20:00 today is `in 13 hours`.

`with_time` takes optional seconds and nanoseconds: `m.with_time(9, 30, 15, 250_000_000)?`.

The units are `Second`, `Minute`, `Hour`, `Day`, `Week`, `Month`, `Quarter` and `Year`. Weeks start
on Monday. Adding a month to January 31 gives the last day of February.

`every` works in a `for` loop and never goes past the end:

```blood
for m in moon.date(2027, 1, 31)?.every(1, .Month, moon.date(2027, 4, 30)?) {
    m.format("%F")    // "2027-01-31", "2027-02-28", "2027-03-31", "2027-04-30"
}
```

`parse` also reads fractions of a second, such as `2027-01-05T09:30:15.250`. Show them with
`%N` in `format`, which always gives nine digits.

An impossible date or time, text that `parse` cannot read, or a move outside the supported range
fails with a `moon.Error` that says what is wrong:

```blood
let refused = try { moon.date(2027, 2, 30)?.format("%F") } catch { e => "$e" }
// "February 2027 has no day 30"
```

Functions that read the clock say so with `needs { std.sys.Clock }`, so a test can provide its own.

## Time zones

Load a zone once, then use it for as many times as you like:

```blood
let new_york = moon.zone("America/New_York")?
let london = moon.zone("Europe/London")?

let call = moon.parse("2027-01-05T09:00")?.in_zone(new_york)?
call.to_zone(london).format("%F %T")?    // "2027-01-05 14:00:00"
```

`in_zone` says which zone a clock time belongs to, and gives a `Zoned`. `to_zone` shows the same
instant somewhere else.

A `Zoned` has the methods of a `Moment`, and they use its zone's clocks:

```blood
call.weekday()?                            // .Tue
call.next(.Fri)?.format("%F %T")?          // "2027-01-08 09:00:00"
call.is_same(call.to_zone(london), .Day)?  // true
"$call"                                    // "2027-01-05T09:00:00-05:00"
call.offset_seconds()                      // -18000, five hours behind UTC
```

Almost all of them need `?`, because the local time can fall outside the supported range.

These give a `Zoned` directly:

| To do this | Write |
|---|---|
| Get the current time in a zone | `moon.now_in(new_york)` |
| Get the start of today, or this month, in a zone | `moon.now_in(new_york).start_of(.Day)?`, or `.Month` |
| Read text with a `Z` or an offset | `moon.parse_offset("2027-01-05T09:30:00-05:00", new_york)?` |
| Make one from a timestamp | `moon.Zoned.from_timestamp(t, new_york)` |

`parse_offset` and `from_timestamp` use UTC when you leave the zone out, so `start_of(.Day)` gives
the start of the UTC day. The offset in the text does not change that:

```blood
let sent = moon.parse_offset("2027-01-05T09:30:00-05:00")?
sent.format("%F %T")?                    // "2027-01-05 14:30:00"
sent.start_of(.Day)?.format("%F %T")?    // "2027-01-05 00:00:00"
```

To store an instant, use `call.timestamp()?`. It gives a `std.time.Timestamp`, and fails for dates
outside its range, about 1677 to 2262.

When clocks go forward, some times are skipped: `in_zone` moves them later by the skipped
amount, so 02:30 in New York becomes 03:30. When clocks go back, some times happen twice, and it
uses the first. `in_zone_strict` fails for both.

In a zone, days and longer keep the clock time, while hours and shorter count real time. The two
differ when clocks change:

```blood
// New York's clocks go forward early on March 14, 2027.
let saturday = moon.parse("2027-03-13T09:00")?.in_zone(new_york)?
saturday.add(1, .Day)?.format("%F %T")?      // "2027-03-14 09:00:00"
saturday.add(24, .Hour)?.format("%F %T")?    // "2027-03-14 10:00:00"
```

`every` steps the same way, and gives a `Vec<Zoned>`:

```blood
for call in saturday.every(1, .Week, saturday.add(2, .Week)?)? {
    call.format("%F %H:%M")?    // "2027-03-13 09:00", "2027-03-20 09:00", "2027-03-27 09:00"
}
```

`with_time`, `next`, `previous` and `add_weekdays` treat skipped and repeated times as
`in_zone` does.

Comparing with `<` and `==` compares instants, so 09:00 in New York equals 14:00 in London when they
are the same instant.

A `Zoned` borrows its zone, so the zone has to stay in scope for as long as you use it. To
return a `Zoned` from a function, take the zone, or another `Zoned`, as a parameter, even for UTC.
To name a zone's type, for example to keep several in a list, write `Vec<time.TimeZone>`.

## Limits

- A few zones in and around the Pacific once skipped a whole day. A move that lands on one goes to
  the day after.
- In ordinary years, someone born on February 29 turns a year older on February 28.
- Zones come from `/usr/share/zoneinfo`, which Windows and some small containers do not have.
- `parse` refuses text with a `Z` or an offset; use `parse_offset` for that.
- Words and names are in English only.

## License

[MIT](LICENSE)
