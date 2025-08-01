[@sumup-oss/intl](../wiki/Home) / formatCurrencyToParts

# Variable: formatCurrencyToParts()

> `const` **formatCurrencyToParts**: (`value`, `locales?`, `currency?`, `options?`) => `NumberFormatPart`[]

Defined in: [lib/number-format/index.ts:202](https://github.com/sumup-oss/intl-js/blob/214e1c420e2808e511f31894c058b8e4cb3d4f7d/src/lib/number-format/index.ts#L202)

Formats a number in the country's official currency
with support for various [notations](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat#Using_notation).

## Parameters

| Parameter | Type |
| ------ | ------ |
| `value` | `number` |
| `locales?` | `string` \| `string`[] |
| `currency?` | `string` |
| `options?` | `NumberFormatOptions` |

## Returns

`NumberFormatPart`[]

## Example

```ts
import { formatCurrencyToParts } from '@sumup-oss/intl';

formatCurrencyToParts(12345.67, 'de-DE');
// [
//   { type: "integer", value: "12" },
//   { type: "group", value: "." },
//   { type: "integer", value: "345" },
//   { type: "decimal", value: "," },
//   { type: "fraction", value: "67" },
//   { type: "literal", value: " " },
//   { type: "currency", value: "€" },
// ]

formatCurrencyToParts(-89, 'ja-JP', 'JPY');
// [
//   { type: "minusSign", value: "-" },
//   { type: "currency", value: "￥" },
//   { type: "integer", value: "89" },
// ]

formatCurrencyToParts(16, 'en-GB', null, { currencyDisplay: 'name' });
// [
//   { type: "integer", value: "16" },
//   { type: "decimal", value: "." },
//   { type: "fraction", value: "00" },
//   { type: "literal", value: " " },
//   { type: "currency", value: "British pounds" },
// ]
```

## Remarks

In runtimes that don't support the `Intl.NumberFormat.formatToParts` API,
the currency is localized and returned as a single integer part.

The COP and HUF currencies are formatted without decimals.
