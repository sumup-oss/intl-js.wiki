[@sumup-oss/intl](../wiki/Home) / formatDateTime

# Function: formatDateTime()

> **formatDateTime**(`date`, `locales`?, `options`?): `string`

Formats a `Date` with support for various
[date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#datestyle)
and [time](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#timestyle) styles.

## Parameters

| Parameter | Type |
| ------ | ------ |
| `date` | `Date` |
| `locales`? | `string` \| `string`[] |
| `options`? | `DateTimeFormatOptions` |

## Returns

`string`

## Example

```ts
import { formatDateTime } from '@sumup-oss/intl';

formatDateTime(new Date(2000, 1, 1), 'de-DE'); // '1.2.2000'
formatDateTime(new Date(2000, 1, 1), ['ban', 'id']); // '1/2/2000'
formatDateTime(new Date(2000, 1, 1, 12, 30), 'en-GB', {
  year: 'numeric',
  month: 'short',
  day: 'numeric',
  hour: '2-digit',
  minute: '2-digit',
}); // 1 Feb 2000, 12:30
```

## Remarks

In runtimes that don't support the `Intl.DateTimeFormat` API, the date is
formatted using the `Date.toLocale(Date|Time)String` API.

In runtimes that don't support the `dateStyle` and `timeStyle` options, the
styles are approximated using fallback options.

## Defined in

[lib/date-time-format/index.ts:55](https://github.com/sumup-oss/intl-js/blob/68a6392f4264a5249c58aab236b71b6dbcd539a4/src/lib/date-time-format/index.ts#L55)
