[@sumup-oss/intl](../wiki/Home) / formatDateTimeToParts

# Variable: formatDateTimeToParts()

> `const` **formatDateTimeToParts**: (`date`, `locales?`, `options?`) => (`DateTimeFormatPart` \| \{ `type`: `"date"`; `value`: `string`; \})[]

Defined in: [lib/date-time-format/index.ts:217](https://github.com/sumup-oss/intl-js/blob/3359b0ac24c7fdee82d8b4bfe4bf3d12d6ce8d95/src/lib/date-time-format/index.ts#L217)

Formats a datetime to parts with support for various
[date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#datestyle)
and [time](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#timestyle) styles.

## Parameters

| Parameter | Type |
| ------ | ------ |
| `date` | `FormattableDateTime` |
| `locales?` | `string` \| `string`[] |
| `options?` | `DateTimeFormatOptions` |

## Returns

(`DateTimeFormatPart` \| \{ `type`: `"date"`; `value`: `string`; \})[]

## Example

```ts
import { formatDateTimeToParts } from '@sumup-oss/intl';

const date = new Temporal.PlainDateTime(2000, 2, 1, 9, 55);

formatDateTimeToParts(date, 'de-DE');
// [
//   { type: 'day', value: '1' },
//   { type: 'literal', value: '.' },
//   { type: 'month', value: '2' },
//   { type: 'literal', value: '.' },
//   { type: 'year', value: '2000' },
// ]
formatDateTimeToParts(date, ['ban', 'id']);
// [
//   { type: 'day', value: '1' },
//   { type: 'literal', value: '/' },
//   { type: 'month', value: '2' },
//   { type: 'literal', value: '/' },
//   { type: 'year', value: '2000' },
// ]
formatDateTimeToParts(date, 'en-GB', {
  year: 'numeric',
  month: 'short',
  day: 'numeric',
});
// [
//   ({ type: 'day', value: '1' },
//   { type: 'literal', value: ' ' },
//   { type: 'month', value: 'Feb' },
//   { type: 'literal', value: ' ' },
//   { type: 'year', value: '2000' })
// ]
```

## Remarks

In runtimes that don't support the `Intl.DateTimeFormat.formatToParts` API,
the datetime is localized and returned as a single string literal part.
