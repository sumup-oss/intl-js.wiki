[@sumup-oss/intl](../wiki/Home) / formatTime

# Function: formatTime()

> **formatTime**(`date`, `locales`?, `timeStyle`?): `string`

Formats a `Date` with support for various
[time styles](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#datestyle).

## Parameters

| Parameter | Type | Default value |
| ------ | ------ | ------ |
| `date` | `FormattableTime` | `undefined` |
| `locales`? | `string` \| `string`[] | `undefined` |
| `timeStyle`? | `undefined` \| `"short"` \| `"long"` \| `"full"` \| `"medium"` | `'short'` |

## Returns

`string`

## Example

```ts
import { formatTime } from '@sumup-oss/intl';

const time = new Date(2000, 1, 1, 9, 55);
const locale = 'en-GB';

formatTime(time, locale, 'short'); // '09:55'
formatTime(time, locale, 'medium'); // '09:55:00'
formatTime(time, locale, 'long'); // '09:55:00 CET'
formatTime(time, locale, 'full'); // '09:55:00 Central European Standard Time'
```

## Remarks

In runtimes that don't support the `Intl.DateTimeFormat` API, the date is
formatted using the `Date.toLocale(Date|Time)String` API.

In runtimes that don't support the `timeStyle` option, the styles are
approximated using fallback options.

## Defined in

[lib/date-time-format/index.ts:118](https://github.com/sumup-oss/intl-js/blob/136cc6a941795dd5029e2c7d1a251a45324051f9/src/lib/date-time-format/index.ts#L118)
