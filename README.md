# nuni/cron

When something is due that is done again and again, in [nuni](https://github.com/nuni-lang/nuni), written as `crontab` has it.

```sh
nuni add github.com/nuni-lang/cron
```

```nuni
module Main exposing (main)

import Cron exposing (Cron)
import Instant
import Zone


nightly : Cron
nightly =
    Cron.mustCompile "30 2 * * *"


main : String
main =
    case Instant.fromIso "2026-12-29T18:00:00Z" |> Maybe.andThen (Cron.next Zone.utc nightly) of
        Just due ->
            "the next backup is at " ++ Instant.toIso due

        Nothing ->
            "there is no next one"
```

```
the next backup is at 2026-12-30T02:30:00Z
```

A program that runs all the time does something with each as it comes:

```elm
Cron.stream zone nightly |> Stream.forEach backup
```

- **Five parts**: minute, hour, day of the month, month, day of the week, with `*`, `1-5`, `1,15`, `*/15`, `8-18/2`, `MON` and `JAN`, or `@daily` and its like.
- **What other programs read in different ways is an error**, with what to write instead. Above all a day of the month together with a day of the week: `0 0 13 * 5` is Friday the 13th for some, and each 13th and each Friday for `crontab`.
- **When clocks are changed**, a schedule for all 24 hours goes on as before, and one for certain times is due once for each: 02:30 is 03:30 on the day when it is not there, and the first one on the day when it is there twice.
- **What was missed is not made up for**, if it is a minute late or more: a stream goes on with the next one. With `Stream.forEach` two never run at once.
- **Two servers with the same program both do it.**

All of it: `nuni doc Cron`.

## Status

nuni is an alpha version, so both the language and this package may change.

It is under the [MIT licence](LICENSE).
