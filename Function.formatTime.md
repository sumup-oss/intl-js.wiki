[@sumup-oss/intl](../wiki/Home) / formatTime

# Function: formatTime()

> **formatTime**(`date`, `locales?`, `timeStyle?`): `string`

Defined in: [lib/date-time-format/index.ts:123](https://github.com/sumup-oss/intl-js/blob/e5130778f817df70e1b24a4f385cc12f5f01c92f/src/lib/date-time-format/index.ts#L123)

Formats a time with support for various
[time styles](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#datestyle).

## Parameters

| Parameter | Type | Default value |
| ------ | ------ | ------ |
| `date` | `FormattableTime` | `undefined` |
| `locales?` | `string` \| `string`[] | `undefined` |
| `timeStyle?` | `"full"` \| `"long"` \| `"medium"` \| `"short"` \| `undefined` | `'short'` |

## Returns

`string`

## Example

```ts
import { formatTime } from '@sumup-oss/intl';

const time = new Temporal.PlainTime(9, 55);
const locale = 'en-GB';

formatTime(time, locale, 'short'); // '09:55'
formatTime(time, locale, 'medium'); // '09:55:00'
formatTime(time, locale, 'long'); // '09:55:00 UTC'
formatTime(time, locale, 'full'); // '09:55:00 Coordinated Universal Time'
```

## Remarks

In runtimes that don't support the `Intl.DateTimeFormat` API, the time is
formatted using the `Date.toLocale(Date|Time)String` API.

In runtimes that don't support the `timeStyle` option, the styles are
approximated using fallback options.
