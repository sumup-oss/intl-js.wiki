[@sumup-oss/intl](../wiki/Home) / formatNumber

# Variable: formatNumber()

> `const` **formatNumber**: (`value`, `locales?`, `options?`) => `string`

Defined in: [lib/number-format/index.ts:62](https://github.com/sumup-oss/intl-js/blob/4002f9f3bf9003c7176ceba03f4a5b520c90437d/src/lib/number-format/index.ts#L62)

Formats a number with support for various
[styles, units](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat#Using_style_and_unit),
and [notations](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat#Using_notation).

## Parameters

| Parameter | Type |
| ------ | ------ |
| `value` | `number` |
| `locales?` | `string` \| `string`[] |
| `options?` | `NumberFormatOptions` |

## Returns

`string`

## Example

```ts
import { formatNumber } from '@sumup-oss/intl';

formatNumber(12345.67, 'de-DE'); // '12.345,67'
formatNumber(-0.89, ['ban', 'id']); // '-0,89'
formatNumber(16, 'en-GB', {
  style: 'unit',
  unit: 'liter',
  unitDisplay: 'long',
}); // 16 litres
```

## Remarks

In runtimes that don't support the `Intl.NumberFormat` API, the number is
formatted using the `Number.toLocaleString` API.
