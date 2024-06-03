[@sumup/intl](../wiki/globals) / formatCurrency

# Function: formatCurrency()

> **formatCurrency**(`value`, `locales`?, `currency`?, `options`?): `string`

Formats a number in the country's official currency
with support for various [notations](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat#Using_notation).

## Parameters

• **value**: `number`

• **locales?**: `string` \| `string`[]

• **currency?**: `string`

• **options?**: `NumberFormatOptions`

## Returns

`string`

## Example

```ts
import { formatCurrency } from '@sumup/intl';

formatCurrency(12345.67, 'de-DE'); // '12.345,67 €'
formatCurrency(89, 'ja-JP', 'JPY'); // '￥89'
formatCurrency(16, 'en-GB', null, { currencyDisplay: 'name' }); // '16.00 British pounds'
```

## Remarks

In runtimes that don't support the `Intl.NumberFormat` API, the currency is
formatted using the `Number.toLocaleString` API.

The COP and HUF currencies are formatted without decimals.

## Source

[lib/number-format/index.ts:98](https://github.com/sumup-oss/intl-js/blob/77d64401512829a1bd955f815298a6743497158c/src/lib/number-format/index.ts#L98)
