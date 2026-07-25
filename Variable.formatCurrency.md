[@sumup-oss/intl](../wiki/Home) / formatCurrency

# Variable: formatCurrency

> `const` **formatCurrency**: (`value`, ...`args`) => `string`

Defined in: [lib/number-format/index.ts:82](https://github.com/sumup-oss/intl-js/blob/b301a746729786738481d3c83d9bd61f265f851b/src/lib/number-format/index.ts#L82)

Formats a number in the country's official currency
with support for various [notations](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat#Using_notation).

## Parameters

| Parameter | Type |
| ------ | ------ |
| `value` | `number` |
| ...`args` | \[`string` \| `string`[], `string`, `NumberFormatOptions`\] |

## Returns

`string`

## Example

```ts
import { formatCurrency } from '@sumup-oss/intl';

formatCurrency(12345.67, 'de-DE'); // '12.345,67 €'
formatCurrency(89, 'ja-JP', 'JPY'); // '￥89'
formatCurrency(16, 'en-GB', null, { currencyDisplay: 'name' }); // '16.00 British pounds'
```

## Remarks

In runtimes that don't support the `Intl.NumberFormat` API, the currency is
formatted using the `Number.toLocaleString` API.

The COP and HUF currencies are formatted without decimals.
