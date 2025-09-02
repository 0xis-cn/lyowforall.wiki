| Property | Description | Example |
| - | - | - |
| name | Name of the calendar | 'Awesome Calendar' |
| weekOffset | The day of week for JD 0, zero-indexed | 1 |
| weekdays | Name of weekdays | ['S', 'M', 'T', 'W', 'T', 'F', 'S'] |
| yearRange | First and last year the calendar supports | [-123, 123] |
| day(day) | Convert Julian day to date | day(2451545) = [2000, 0, 1] |
| julian(year, month, date) | Convert date to Julian day | julian(2000, 0, 1) = 2451545 |
| yearAlias(year) | Display name of year | yearAlias(-4003) = "4004 BC" |
| monthLengths(year) | Length of each month | monthLengths(2000) = [31, 29, ..., 31] |
| monthAliases(year) | Display name of month | monthAliases() = ["January", "February", ..., "December"] |
| dayCaptions(start, count) | As a secondary calendar, generate `count` days since the Julian day of `start` | dayCaptions(2451575, 3) = [31, "February", 2] |
| appointedDays(year, month) | Display name of days in a month<br>(Distinction to dayAliases may be changed) | |