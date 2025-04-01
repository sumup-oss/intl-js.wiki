[@sumup-oss/intl](../wiki/Home) / formatDateTime

# Variable: formatDateTime()

> `const` **formatDateTime**: (`date`, `locales`?, `options`?) => `string`

Defined in: [lib/date-time-format/index.ts:60](https://github.com/sumup-oss/intl-js/blob/3fed01cc7e65c50864868b80e624c6ae3cf6489a/src/lib/date-time-format/index.ts#L60)

Formats a `Date` with support for various
[date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#datestyle)
and [time](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#timestyle) styles.

## Parameters

| Parameter | Type |
| ------ | ------ |
| `date` | `FormattableDateTime` |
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
