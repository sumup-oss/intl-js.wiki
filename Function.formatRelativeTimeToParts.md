[@sumup-oss/intl](../wiki/Home) / formatRelativeTimeToParts

# Function: formatRelativeTimeToParts()

> **formatRelativeTimeToParts**(`value`, `unit`, `locales`?, `options`?): `RelativeTimeFormatPart`[]

Formats a relative time to parts with support for various [styles](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/RelativeTimeFormat/RelativeTimeFormat#style).

## Parameters

| Parameter | Type |
| ------ | ------ |
| `value` | `number` |
| `unit` | `RelativeTimeFormatUnit` |
| `locales`? | `string` \| `string`[] |
| `options`? | `RelativeTimeFormatOptions` |

## Returns

`RelativeTimeFormatPart`[]

## Example

```ts
import { formatRelativeTimeToParts } from '@sumup-oss/intl';

formatRelativeTimeToParts(1, 'day', 'de-DE');
// [
//  { "type": "literal", "value": "in " },
//  { "type": "integer", "unit": "day", "value": "1" },
//  { "type": "literal", "value": " Tag" }
// ]
formatRelativeTimeToParts(7, 'years', ['pt-BR', 'pt']);
// [
//   { "type": "literal", "value": "em " },
//   { "type": "integer", "unit": "year", "value": "7" },
//   { "type": "literal", "value": " anos" }
// ]
formatRelativeTimeToParts(-5, 'months', 'en-GB', {
  style: 'narrow',
});
// [
//   { "type": "integer", "unit": "month", "value": "5" },
//   { "type": "literal", "value": " mo ago" }
// ]
```

## Remarks

In runtimes that don't support the `Intl.RelativeTimeFormat` API,
the relative time is formatted using the `Intl.NumberFormat` API instead.

## Defined in

[lib/relative-time-format/index.ts:97](https://github.com/sumup-oss/intl-js/blob/8cba2e2bf0b7c53bae8efcd9e7d2d9367a78402a/src/lib/relative-time-format/index.ts#L97)
