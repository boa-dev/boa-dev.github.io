---
layout: post
tags: [post]
title: "Temporal v0.3: temporal_rs is now temporal"
description: "Temporal v0.3 is out, with a new crate name, UTF-16 parsing, faster ZonedDateTime getters and more accurate time zones"
authors: temporal-dev
---

Version 0.3 of our Temporal library is out, and it has a new name: `temporal_rs` is now
[`temporal`][crate]. The release also adds UTF-16 parsing, makes reading fields from a
`ZonedDateTime` faster, and fixes a number of time zone bugs.

If you're new here, `temporal` is a calendar and time zone aware date/time library for Rust, based
on ECMAScript's [Temporal API][mdn]. It can be used from Rust directly, or embedded in a JavaScript
engine through its C and C++ bindings. Our [first release post](../2025-09-24-temporal-release/index.md)
covers the background and design.

This post covers what has changed since v0.2.6. You can also read the [full list of changes][compare].

<!-- truncate -->

## `temporal_rs` is now `temporal`

To upgrade, change the dependency in your `Cargo.toml`:

```diff
- temporal_rs = "0.2"
+ temporal = "0.3"
```

Then replace `temporal_rs::` with `temporal::` in your code. The feature names are the same.

If you aren't ready to rename, we have also published `temporal_rs` 0.3. It re-exports everything
from `temporal` and has the same features, but it is deprecated, so we recommend moving over when you
can.

The C and C++ bindings are still published as `temporal_capi`, but the names inside them have changed:

|               | v0.2.6                      | v0.3                     |
| ------------- | --------------------------- | ------------------------ |
| C symbols     | `temporal_rs_PlainDate_*`   | `temporal_PlainDate_*`   |
| C++ namespace | `temporal_rs::`             | `temporal::`             |
| C++ includes  | `temporal_rs/PlainDate.hpp` | `temporal/PlainDate.hpp` |

## API changes

### Parsing UTF-16

JavaScript strings are often stored as UTF-16, which previously meant converting them before parsing.
The main types now have a `from_utf16` method next to `from_utf8`:

```rust
use temporal::PlainDate;

let source: Vec<u16> = "2026-12-19[u-ca=hebrew]".encode_utf16().collect();
let date = PlainDate::from_utf16(&source).unwrap();
```

`TimeZone` and `Calendar` have `try_from_utf16`.

### `TemporalParser`

The specification lets a JavaScript engine run user code between parsing a string and creating the
final value, so engines need those to be separate steps. The new `TemporalParser` does this for both
UTF-8 and UTF-16:

```rust
use temporal::{parsers::TemporalParser, PlainDate};

let parsed = TemporalParser::from_utf8(b"2026-12-19[u-ca=hebrew]")
    .parse_date()
    .unwrap();
// An engine would read its options here.
let date = PlainDate::from_parsed(parsed).unwrap();
```

### Time zone names from ICU4X

`timezone_provider` has a new `icu4x_normalizer` feature, which looks up time zone names using
[ICU4X][icu4x] data instead of the data built into our crate. Engines that already ship ICU4X can then
update their time zone data without waiting for a release from us. In `temporal_capi`, the feature is
called `zoneinfo64_with_icu4x_normalizer`.

### Other changes to know about

- The minimum supported Rust version is now 1.95 (previously 1.86).
- `parsed_intermediates` is deprecated. Its types are now in `parsers::intermediates`.
- `parsers::parse_allowed_calendar_formats` has been removed. `TemporalParser::parse_calendar_identifier`
  is the closest replacement.
- The date calculations shared by our crates now live in a new crate, `temporal_utils`.

## Performance

Reading a field such as `hour` or `year` from a `ZonedDateTime` used to work out the local date and time
from scratch on every call. That value is now calculated once, when the `ZonedDateTime` is created.

The trade-off is that creating a `ZonedDateTime` now does that work up front, so parsing, adding a duration
and changing time zone are slower. Formatting as a string is also slower in this release:

| Operation on a `ZonedDateTime`          | v0.2.6 | v0.3   |
| --------------------------------------- | ------ | ------ |
| Read seven fields (year to millisecond) | 284 ns | 6 ns   |
| Read the year                           | 42 ns  | 1.6 ns |
| Parse from a string                     | 351 ns | 420 ns |
| Add a duration                          | 185 ns | 246 ns |
| Change time zone                        | 37 ns  | 108 ns |
| Format as a string                      | 207 ns | 264 ns |

Code that reads several fields from each value should be faster overall. Code that mostly creates values
and reads few fields may be slower.

_Average time per operation, measured with the repository's `zoned_date_time` benchmark on an AMD Ryzen 9
7950X3D. Both versions include their own time zone data._

## Closer to the specification

Some inputs now give a different result:

- **Changing a field on a `ZonedDateTime`:** `with` now defaults to `prefer` for the offset, as the
  specification requires. Changing `2024-03-01T12:00:00-05:00[America/New_York]` to June used to return
  an error, and now gives `2024-06-01T12:00:00-04:00[America/New_York]`.
- **Very large durations:** `PT18446744073709551615S` used to overflow and parse as minus one second. It
  is now an error.
- **The `islamic` calendar:** strings with `[u-ca=islamic]` are now rejected. Use a specific calendar,
  such as `islamic-civil`.
- **Time zone strings:** `12:00Z` is no longer accepted as a time zone, and neither is a date-time string
  with more than nine fractional second digits.

We also fixed rounding in non-ISO calendars near the edge of the supported date range, and
`epoch_ms_for_utc` in the C API being a millisecond late for some dates before 1970.

## Time zones

The built-in time zone data moves from the 2025c release of the IANA database to 2026e, the same version
used by ICU4X 2.4.

We also fixed several bugs in how daylight saving rules are applied to dates beyond the transitions
listed in the data. These affected weeks when the clocks change, and zones that change at or around
midnight, such as `Africa/Cairo` and `America/Santiago`.

:::note

With the default `compiled_data` feature, transitions come from the `jiff-tzdb` crate, and Cargo may pick
a version with newer data than 2026e. If you need time zone data that matches ICU4X 2.4 exactly, run:

```bash
cargo update -p jiff-tzdb --precise 0.1.9
```

:::

## Thank you

A special thank you to [@morugetsm](https://github.com/morugetsm), who donated the `temporal` name on
crates.io and made the rename possible.

Thank you also to everyone who contributed code to this release:

- [@conao3](https://github.com/conao3) (first contribution!)
- [@jasonwilliams](https://github.com/jasonwilliams)
- [@jedel1043](https://github.com/jedel1043)
- [@Manishearth](https://github.com/Manishearth)
- [@nekevss](https://github.com/nekevss)
- [@riya-amemiya](https://github.com/riya-amemiya) (first contribution!)

Thanks as well to everyone who reported issues and reviewed changes, and to the ICU4X and
[Diplomat][diplomat] projects, which we build on.

If you'd like to get involved, take a look at our [open issues][issues] or come and say hello on
[Matrix][matrix].

[crate]: https://crates.io/crates/temporal
[mdn]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Temporal
[compare]: https://github.com/boa-dev/temporal/compare/v0.2.6...v0.3.0
[icu4x]: https://github.com/unicode-org/icu4x
[diplomat]: https://github.com/rust-diplomat/diplomat
[issues]: https://github.com/boa-dev/temporal/issues
[matrix]: https://matrix.to/#/#boa:matrix.org
