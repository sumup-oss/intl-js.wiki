[@sumup-oss/intl](../wiki/Home) / formatDateTimeRangeToParts

# Variable: formatDateTimeRangeToParts()

> `const` **formatDateTimeRangeToParts**: (`startDate`, `endDate`, `locales?`, `options?`) => (`DateTimeFormatPart` \| \{ `type`: `"date"`; `value`: `string`; \})[]

Defined in: [lib/date-time-format/index.ts:339](https://github.com/sumup-oss/intl-js/blob/e9138d35c1e4dd83a8c98a35cb4331844962b57a/src/lib/date-time-format/index.ts#L339)

Formats a datetime range to parts with support for various
[date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#datestyle)
and [time](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#timestyle) styles.

## Parameters

| Parameter | Type |
| ------ | ------ |
| `startDate` | `FormattableDateTime` |
| `endDate` | `FormattableDateTime` |
| `locales?` | `string` \| `string`[] |
| `options?` | `DateTimeFormatOptions` |

## Returns

(`DateTimeFormatPart` \| \{ `type`: `"date"`; `value`: `string`; \})[]

## Example

```ts
import { formatDateTimeRangeToParts } from '@sumup-oss/intl';

const startDate = new Temporal.PlainDate(2000, 2, 1);
const endDate = new Temporal.PlainDate(2000, 2, 29);

formatDateTimeRangeToParts(startDate, endDate, 'de-DE');
// [
//   {
//     "source": "startRange",
//     "type": "day",
//     "value": "01",
//   },
//   {
//     "source": "shared",
//     "type": "literal",
//     "value": ".–",
//   },
//   {
//     "source": "endRange",
//     "type": "day",
//     "value": "29",
//   },
//   {
//     "source": "shared",
//     "type": "literal",
//     "value": ".",
//   },
//   {
//     "source": "shared",
//     "type": "month",
//     "value": "02",
//   },
//   {
//     "source": "shared",
//     "type": "literal",
//     "value": ".",
//   },
//   {
//     "source": "shared",
//     "type": "year",
//     "value": "2000",
//   },
// ]
```

## Remarks

In runtimes that don't support the `Intl.DateTimeFormat.formatDateTimeRangeToParts` API,
the start and end dates are localized individually and joined using an en dash.
