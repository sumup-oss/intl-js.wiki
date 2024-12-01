[@sumup-oss/intl](../wiki/Home) / formatNumberToParts

# Function: formatNumberToParts()

> **formatNumberToParts**(`value`, `locales`?, `options`?): `NumberFormatPart`[]

Formats a number with support for various
[styles, units](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat#Using_style_and_unit),
and [notations](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat#Using_notation).

## Parameters

| Parameter | Type |
| ------ | ------ |
| `value` | `number` |
| `locales`? | `string` \| `string`[] |
| `options`? | `NumberFormatOptions` |

## Returns

`NumberFormatPart`[]

## Example

```ts
import { formatNumberToParts } from '@sumup-oss/intl';

formatNumberToParts(12345.67, 'de-DE');
// [
//   { type: "integer", value: "12" },
//   { type: "group", value: "." },
//   { type: "integer", value: "345" },
//   { type: "decimal", value: "," },
//   { type: "fraction", value: "67" },
// ]

formatNumberToParts(-0.89, ['ban', 'id']);
// [
//   { type: "minusSign", value: "-" },
//   { type: "integer", value: "0" },
//   { type: "decimal", value: "," },
//   { type: "fraction", value: "89" },
// ]

formatNumberToParts(16, 'en-GB', {
  style: 'unit',
  unit: 'liter',
  unitDisplay: 'long',
});
// [
//   { type: "integer", value: "16" },
//   { type: "literal", value: " " },
//   { type: "unit", value: "litres" },
// ]
```

## Remarks

In runtimes that don't support the `Intl.NumberFormat.formatToParts` API,
the number is localized and returned as a single integer part.

## Defined in

[lib/number-format/index.ts:153](https://github.com/sumup-oss/intl-js/blob/fd78c09839a31a0d88329f5751d3fa9a0556bb58/src/lib/number-format/index.ts#L153)
