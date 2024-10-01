[@sumup-oss/intl](../wiki/Home) / formatDateTimeToParts

# Function: formatDateTimeToParts()

> **formatDateTimeToParts**(`date`, `locales`?, `options`?): (`DateTimeFormatPart` \| `object`)[]

Formats a `Date` to parts with support for various
[date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#datestyle)
and [time](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#timestyle) styles.

## Parameters

| Parameter | Type |
| ------ | ------ |
| `date` | `Date` |
| `locales`? | `string` \| `string`[] |
| `options`? | `DateTimeFormatOptions` |

## Returns

(`DateTimeFormatPart` \| `object`)[]

## Example

```ts
import { formatDateTimeToParts } from '@sumup-oss/intl';

const time = new Date(2000, 1, 1, 9, 55);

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
the date is localized and returned as a single string literal part.

## Defined in

[lib/date-time-format/index.ts:208](https://github.com/sumup-oss/intl-js/blob/9b82a6fb286ec47abd1dc11b6fb94f3e9d8aed0f/src/lib/date-time-format/index.ts#L208)
