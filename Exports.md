# @sumup/intl

## Table of contents

### Variables

- [CURRENCIES](../wiki/Exports#currencies)
- [isNumberFormatSupported](../wiki/Exports#isnumberformatsupported)
- [isNumberFormatToPartsSupported](../wiki/Exports#isnumberformattopartssupported)

### Number Functions

- [formatNumber](../wiki/Exports#formatnumber)
- [formatNumberToParts](../wiki/Exports#formatnumbertoparts)
- [resolveNumberFormat](../wiki/Exports#resolvenumberformat)

### Currency Functions

- [formatCurrency](../wiki/Exports#formatcurrency)
- [formatCurrencyToParts](../wiki/Exports#formatcurrencytoparts)
- [resolveCurrencyFormat](../wiki/Exports#resolvecurrencyformat)

## Variables

### CURRENCIES

• `Const` **CURRENCIES**: `Object`

An object that maps a 2 char country code to its official 3 char currency code.
[View all supported countries](https://github.com/sumup-oss/intl-js/blob/main/src/data/currencies.ts).

#### Index signature

▪ [country: `string`]: `Currency`

#### Defined in

[data/currencies.ts:22](https://github.com/sumup-oss/intl-js/blob/abb6480/src/data/currencies.ts#L22)

___

### isNumberFormatSupported

• `Const` **isNumberFormatSupported**: `boolean`

Whether the `Intl` and `Intl.NumberFormat` APIs
are supported by the runtime.

#### Defined in

[lib/number-format/intl.ts:24](https://github.com/sumup-oss/intl-js/blob/abb6480/src/lib/number-format/intl.ts#L24)

___

### isNumberFormatToPartsSupported

• `Const` **isNumberFormatToPartsSupported**: `boolean`

Whether the `Intl`, `Intl.NumberFormat`, and
`Intl.NumberFormat.formatToParts` APIs are supported by the runtime.

#### Defined in

[lib/number-format/intl.ts:38](https://github.com/sumup-oss/intl-js/blob/abb6480/src/lib/number-format/intl.ts#L38)

## Number Functions

### formatNumber

▸ **formatNumber**(`value`, `locales?`, `options?`): `string`

Formats a number with support for various
[styles, units](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat#Using_style_and_unit),
and [notations](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat#Using_notation).

**`Example`**

```ts
import { formatNumber } from '@sumup/intl';

formatNumber(12345.67, 'de-DE'); // '12.345,67'
formatNumber(-0.89, ['ban', 'id']); // '-0,89'
formatNumber(16, 'en-GB', {
  style: 'unit',
  unit: 'liter',
  unitDisplay: 'long',
}); // 16 litres
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |
| `locales?` | `string` \| `string`[] |
| `options?` | `NumberFormatOptions` |

#### Returns

`string`

#### Defined in

[lib/number-format/index.ts:63](https://github.com/sumup-oss/intl-js/blob/abb6480/src/lib/number-format/index.ts#L63)

___

### formatNumberToParts

▸ **formatNumberToParts**(`value`, `locales?`, `options?`): `NumberFormatPart`[]

Formats a number with support for various
[styles, units](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat#Using_style_and_unit),
and [notations](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat#Using_notation).

**`Example`**

```ts
import { formatNumberToParts } from '@sumup/intl';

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

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |
| `locales?` | `string` \| `string`[] |
| `options?` | `NumberFormatOptions` |

#### Returns

`NumberFormatPart`[]

#### Defined in

[lib/number-format/index.ts:150](https://github.com/sumup-oss/intl-js/blob/abb6480/src/lib/number-format/index.ts#L150)

___

### resolveNumberFormat

▸ **resolveNumberFormat**(`locales?`, `options?`): ``null`` \| `NumberFormat`

Resolves the locale and collation options that are used to format a number.

**`Example`**

```ts
import { resolveNumberFormat } from '@sumup/intl';

resolveNumberFormat();
// {
//   'locale': 'en-US',
//   'numberingSystem': 'latn',
//   'style': 'decimal',
//   'minimumIntegerDigits': 1,
//   'minimumFractionDigits': 0,
//   'maximumFractionDigits': 3,
//   'useGrouping': true,
//   'groupDelimiter': ',',
//   'decimalDelimiter': '.',
// }

resolveNumberFormat(['ban', 'id']);
// {
//   'locale': 'id',
//   'numberingSystem': 'latn',
//   'style': 'decimal',
//   'minimumIntegerDigits': 1,
//   'minimumFractionDigits': 0,
//   'maximumFractionDigits': 3,
//   'useGrouping': true,
//   'groupDelimiter': '.',
//   'decimalDelimiter': ',',
// }

resolveNumberFormat('en-GB', {
  style: 'unit',
  unit: 'liter',
  unitDisplay: 'long',
});
// {
//   'locale': 'en-GB',
//   'numberingSystem': 'latn',
//   'style': 'unit',
//   'unit': 'liter',
//   'unitDisplay': 'long',
//   'minimumIntegerDigits': 1,
//   'minimumFractionDigits': 0,
//   'maximumFractionDigits': 3,
//   'useGrouping': true,
//   'notation': 'standard',
//   'signDisplay': 'auto',
//   'groupDelimiter': ',',
//   'decimalDelimiter': '.',
// }
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `locales?` | `string` \| `string`[] |
| `options?` | `NumberFormatOptions` |

#### Returns

``null`` \| `NumberFormat`

#### Defined in

[lib/number-format/index.ts:283](https://github.com/sumup-oss/intl-js/blob/abb6480/src/lib/number-format/index.ts#L283)

___

## Currency Functions

### formatCurrency

▸ **formatCurrency**(`value`, `locales?`, `currency?`, `options?`): `string`

Formats a number in the country's official currency
with support for various [notations](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat#Using_notation).

**`Example`**

```ts
import { formatCurrency } from '@sumup/intl';

formatCurrency(12345.67, 'de-DE'); // '12.345,67 €'
formatCurrency(89, 'ja-JP', 'JPY'); // '￥89'
formatCurrency(16, 'en-GB', null, { currencyDisplay: 'name' }); // '16.00 British pounds'
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |
| `locales?` | `string` \| `string`[] |
| `currency?` | `string` |
| `options?` | `NumberFormatOptions` |

#### Returns

`string`

#### Defined in

[lib/number-format/index.ts:88](https://github.com/sumup-oss/intl-js/blob/abb6480/src/lib/number-format/index.ts#L88)

___

### formatCurrencyToParts

▸ **formatCurrencyToParts**(`value`, `locales?`, `currency?`, `options?`): `NumberFormatPart`[]

Formats a number in the country's official currency
with support for various [notations](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat#Using_notation).

**`Example`**

```ts
import { formatCurrencyToParts } from '@sumup/intl';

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

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |
| `locales?` | `string` \| `string`[] |
| `currency?` | `string` |
| `options?` | `NumberFormatOptions` |

#### Returns

`NumberFormatPart`[]

#### Defined in

[lib/number-format/index.ts:201](https://github.com/sumup-oss/intl-js/blob/abb6480/src/lib/number-format/index.ts#L201)

___

### resolveCurrencyFormat

▸ **resolveCurrencyFormat**(`locales?`, `currency?`, `options?`): ``null`` \| `NumberFormat`

Resolves the locale and collation options that are used to format a number
in the country's official currency.

**`Example`**

```ts
import { resolveCurrencyFormat } from '@sumup/intl';

resolveCurrencyFormat();
// {
//   'locale': 'en-US',
//   'numberingSystem': 'latn',
//   'style': 'currency',
//   'currency': 'USD',
//   'currencyDisplay': 'symbol',
//   'minimumIntegerDigits': 1,
//   'minimumFractionDigits': 2,
//   'maximumFractionDigits': 2,
//   'useGrouping': true,
//   'groupDelimiter': '.',
//   'decimalDelimiter': ',',
//   'currencySymbol': '$',
//   'currencyPosition': 'prefix',
// }

resolveCurrencyFormat('ja-JP');
// {
//   'locale': 'ja-JP',
//   'numberingSystem': 'latn',
//   'style': 'currency',
//   'currency': 'JPY',
//   'currencyDisplay': 'symbol',
//   'minimumIntegerDigits': 1,
//   'minimumFractionDigits': 0,
//   'maximumFractionDigits': 0,
//   'useGrouping': true,
//   'groupDelimiter': ',',
//   'decimalDelimiter': undefined,
//   'currencySymbol': '￥',
//   'currencyPosition': 'prefix',
// }

resolveCurrencyFormat('en-GB', { currencyDisplay: 'name' });
// {
//   'locale': 'en-GB',
//   'numberingSystem': 'latn',
//   'style': 'currency',
//   'currency': 'GBP',
//   'currencyDisplay': 'symbol',
//   'minimumIntegerDigits': 1,
//   'minimumFractionDigits': 2,
//   'maximumFractionDigits': 2,
//   'useGrouping': true,
//   'groupDelimiter': ',',
//   'decimalDelimiter': '.',
//   'currencySymbol': 'British pounds',
//   'currencyPosition': 'suffix',
// }
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `locales?` | `string` \| `string`[] |
| `currency?` | `string` |
| `options?` | `NumberFormatOptions` |

#### Returns

``null`` \| `NumberFormat`

#### Defined in

[lib/number-format/index.ts:356](https://github.com/sumup-oss/intl-js/blob/abb6480/src/lib/number-format/index.ts#L356)
