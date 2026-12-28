# moon

Friendly dates for [Blood](https://blood-lang.org/), in the spirit of PHP's Carbon.

```blood
let due = moon.parse("2027-01-05T09:30")?.add(1, .Month).end_of(.Month)

due.format("%A, %e %B %Y")                    // "Sunday, 28 February 2027"
due.is_weekend()                              // true
due.relative_to(moon.date(2027, 1, 5)?)       // "in 1 month"
```

Blood is pre-alpha and changes between releases. This version is tested with Blood 0.0.25.

## Install

```sh
blood pkg add github:griggsjared/moon-blood --branch main --name moon
```

## Dates

A `Moment` is a date and time without a time zone. Its methods are fluent: each one that moves it
returns a new `Moment`, so calls chain and read in order, and the original never changes.

```blood
let start = moon.date(2027, 1, 5)?

let review = start
    .add(1, .Quarter)
    .start_of(.Month)
    .next(.Mon)

review.format("%F")    // "2027-04-05"
start.format("%F")     // "2027-01-05"
```

Compare moments with `<`, `==` and the other operators.

| To do this | Write |
|---|---|
| Get the current time | `moon.now()?`, `moon.today()?`, `moon.now_utc()` |
| Make one | `moon.date(2027, 1, 5)?`, `moon.datetime(2027, 1, 5, 9, 30, 0)?`, `moon.parse("2027-01-05 09:30")?` |
| Read UTC text or a timestamp | `moon.parse_utc("2027-01-05T09:30:00-05:00")?`, `moon.Moment.from_timestamp(t)` |
| Get a UTC timestamp | `m.timestamp()?` |
| Read a part | `m.year()`, `m.month()`, `m.day()`, `m.hour()`, `m.minute()`, `m.second()`, `m.nanosecond()` |
| Set the time | `m.with_time(9, 30)?` |
| Move | `m.add(3, .Day)`, `m.add(-1, .Year)`, `m.add_weekdays(5)` |
| Find an edge | `m.start_of(.Week)`, `m.end_of(.Quarter)` |
| Find a weekday | `m.next(.Fri)`, `m.previous(.Mon)` |
| Get the ISO week | `m.iso_week()`, `m.iso_year()` |
| Count whole units | `born.until(now, .Year)` |
| Compare by unit | `a.is_same(b, .Month)` |
| Check a range | `m.is_between(start, end)` |
| Step through a range | `start.every(2, .Week, end)` |
| Say it in words | `m.from_now()?`, `m.relative_to(other)` |
| Format | `m.format("%F %T")` |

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

`parse_utc` needs a `Z` or an offset at the end of the text, and converts the time to UTC:

```blood
let sent = moon.parse_utc("2027-01-05T09:30:00-05:00")?
sent.format("%F %T")    // "2027-01-05 14:30:00"
```

`timestamp` treats a `Moment` as UTC, so call it on `moon.now_utc()`, not `moon.now()`. It gives a
`std.time.Timestamp`, and fails for dates outside its range, about 1677 to 2262.

An impossible date or time, or text that `parse` cannot read, fails with a `moon.Error` that says
what is wrong:

```blood
let refused = try { moon.date(2027, 2, 30)?.format("%F") } catch { e => "$e" }
// "February 2027 has no day 30"
```

Functions that read the clock say so with `needs { std.sys.Clock }`, so a test can provide its own.

## Limits

- No named time zones. `parse` refuses text with a `Z` or an offset; use `parse_utc` for that.
- Words and names are in English only.

## License

[MIT](LICENSE)
