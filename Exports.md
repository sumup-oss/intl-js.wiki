# @sumup/intl

## Table of contents

### Variables

- [CURRENCIES](../wiki/Exports#currencies)
- [isDateTimeFormatSupported](../wiki/Exports#isdatetimeformatsupported)
- [isDateTimeFormatToPartsSupported](../wiki/Exports#isdatetimeformattopartssupported)
- [isNumberFormatSupported](../wiki/Exports#isnumberformatsupported)
- [isNumberFormatToPartsSupported](../wiki/Exports#isnumberformattopartssupported)

### Functions

- [formatDateTime](../wiki/Exports#formatdatetime)
- [formatDate](../wiki/Exports#formatdate)
- [formatTime](../wiki/Exports#formattime)
- [formatDateTimeToParts](../wiki/Exports#formatdatetimetoparts)
- [resolveDateTimeFormat](../wiki/Exports#resolvedatetimeformat)
- [formatNumber](../wiki/Exports#formatnumber)
- [formatCurrency](../wiki/Exports#formatcurrency)
- [formatNumberToParts](../wiki/Exports#formatnumbertoparts)
- [formatCurrencyToParts](../wiki/Exports#formatcurrencytoparts)
- [resolveNumberFormat](../wiki/Exports#resolvenumberformat)
- [resolveCurrencyFormat](../wiki/Exports#resolvecurrencyformat)

## Number

### formatNumber

▸ **formatNumber**(`value`, `locales?`, `options?`): `string`

Formats a number with support for various
[styles, units](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat#Using_style_and_unit),
and [notations](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat#Using_notation).

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |
| `locales?` | `string` \| `string`[] |
| `options?` | `NumberFormatOptions` |

#### Returns

`string`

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

**`Remarks`**

In runtimes that don't support the `Intl.NumberFormat` API, the number is
formatted using the `Number.toLocaleString` API.

#### Defined in

[lib/number-format/index.ts:67](https://github.com/sumup-oss/intl-js/blob/d7e560e3ffd385b9a635ccd2ddaa3beb7423b367/src/lib/number-format/index.ts#L67)

___

### formatNumberToParts

▸ **formatNumberToParts**(`value`, `locales?`, `options?`): `NumberFormatPart`[]

Formats a number with support for various
[styles, units](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat#Using_style_and_unit),
and [notations](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat#Using_notation).

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |
| `locales?` | `string` \| `string`[] |
| `options?` | `NumberFormatOptions` |

#### Returns

`NumberFormatPart`[]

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

**`Remarks`**

In runtimes that don't support the `Intl.NumberFormat.formatToParts` API,
the number is localized and returned as a single integer part.

#### Defined in

[lib/number-format/index.ts:164](https://github.com/sumup-oss/intl-js/blob/d7e560e3ffd385b9a635ccd2ddaa3beb7423b367/src/lib/number-format/index.ts#L164)

___

### resolveNumberFormat

▸ **resolveNumberFormat**(`locales?`, `options?`): ``null`` \| `NumberFormat`

Resolves the locale and collation options that are used to format a number.

#### Parameters

| Name | Type |
| :------ | :------ |
| `locales?` | `string` \| `string`[] |
| `options?` | `NumberFormatOptions` |

#### Returns

``null`` \| `NumberFormat`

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

**`Remarks`**

For convenience, `groupDelimiter` and`decimalDelimiter` are returned in
 addition to the `Intl.ResolvedNumberFormatOptions`.

In runtimes that don't support the `Intl.NumberFormat.resolvedOptions` API,
`null` is returned.

#### Defined in

[lib/number-format/index.ts:310](https://github.com/sumup-oss/intl-js/blob/d7e560e3ffd385b9a635ccd2ddaa3beb7423b367/src/lib/number-format/index.ts#L310)

## Currency

### formatCurrency

▸ **formatCurrency**(`value`, `locales?`, `currency?`, `options?`): `string`

Formats a number in the country's official currency
with support for various [notations](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat#Using_notation).

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |
| `locales?` | `string` \| `string`[] |
| `currency?` | `string` |
| `options?` | `NumberFormatOptions` |

#### Returns

`string`

**`Example`**

```ts
import { formatCurrency } from '@sumup/intl';

formatCurrency(12345.67, 'de-DE'); // '12.345,67 €'
formatCurrency(89, 'ja-JP', 'JPY'); // '￥89'
formatCurrency(16, 'en-GB', null, { currencyDisplay: 'name' }); // '16.00 British pounds'
```

**`Remarks`**

In runtimes that don't support the `Intl.NumberFormat` API, the currency is
formatted using the `Number.toLocaleString` API.

The COP and HUF currencies are formatted without decimals.

#### Defined in

[lib/number-format/index.ts:98](https://github.com/sumup-oss/intl-js/blob/d7e560e3ffd385b9a635ccd2ddaa3beb7423b367/src/lib/number-format/index.ts#L98)

___

### formatCurrencyToParts

▸ **formatCurrencyToParts**(`value`, `locales?`, `currency?`, `options?`): `NumberFormatPart`[]

Formats a number in the country's official currency
with support for various [notations](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat#Using_notation).

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |
| `locales?` | `string` \| `string`[] |
| `currency?` | `string` |
| `options?` | `NumberFormatOptions` |

#### Returns

`NumberFormatPart`[]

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

**`Remarks`**

In runtimes that don't support the `Intl.NumberFormat.formatToParts` API,
the currency is localized and returned as a single integer part.

The COP and HUF currencies are formatted without decimals.

#### Defined in

[lib/number-format/index.ts:221](https://github.com/sumup-oss/intl-js/blob/d7e560e3ffd385b9a635ccd2ddaa3beb7423b367/src/lib/number-format/index.ts#L221)

___

### resolveCurrencyFormat

▸ **resolveCurrencyFormat**(`locales?`, `currency?`, `options?`): ``null`` \| `NumberFormat`

Resolves the locale and collation options that are used to format a number
in the country's official currency.

#### Parameters

| Name | Type |
| :------ | :------ |
| `locales?` | `string` \| `string`[] |
| `currency?` | `string` |
| `options?` | `NumberFormatOptions` |

#### Returns

``null`` \| `NumberFormat`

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

**`Remarks`**

For convenience, `groupDelimiter`,`decimalDelimiter`, `currencySymbol`, and
`currencyPosition` are returned in addition to the
`Intl.ResolvedNumberFormatOptions`.

In runtimes that don't support the `Intl.NumberFormat.resolvedOptions` API,
`null` is returned.

The COP and HUF currencies are formatted without decimals.

#### Defined in

[lib/number-format/index.ts:393](https://github.com/sumup-oss/intl-js/blob/d7e560e3ffd385b9a635ccd2ddaa3beb7423b367/src/lib/number-format/index.ts#L393)

## Date &amp; Time

### formatDateTime

▸ **formatDateTime**(`date`, `locales?`, `options?`): `string`

Formats a `Date` with support for various
[date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#datestyle)
and [time](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#timestyle) styles.

#### Parameters

| Name | Type |
| :------ | :------ |
| `date` | `Date` |
| `locales?` | `string` \| `string`[] |
| `options?` | `DateTimeFormatOptions` |

#### Returns

`string`

**`Example`**

```ts
import { formatDateTime } from '@sumup/intl';

formatDateTime(new Date(2000, 1, 1), 'de-DE'); // '1.2.2000'
formatDateTime(new Date(2000, 1, 1), ['ban', 'id']); // '1/2/2000'
formatDateTime(new Date(2000, 1, 1, 12, 30), 'en-GB', {
  year: 'numeric',
  month: 'short',
  day: 'numeric',
  hour: '2-digit',
  minute: '2-digit',
}); // 1 Feb 2000, 12:30
```

**`Remarks`**

In runtimes that don't support the `Intl.DateTimeFormat` API, the date is
formatted using the `Date.toLocale(Date|Time)String` API.

In runtimes that don't support the `dateStyle` and `timeStyle` options, the
styles are approximated using fallback options.

#### Defined in

[lib/date-time-format/index.ts:55](https://github.com/sumup-oss/intl-js/blob/d7e560e3ffd385b9a635ccd2ddaa3beb7423b367/src/lib/date-time-format/index.ts#L55)

___

### formatDate

▸ **formatDate**(`date`, `locales?`, `dateStyle?`): `string`

Formats a `Date` with support for various
[date styles](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#datestyle).

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `date` | `Date` | `undefined` |
| `locales?` | `string` \| `string`[] | `undefined` |
| `dateStyle` | `undefined` \| ``"short"`` \| ``"long"`` \| ``"full"`` \| ``"medium"`` | `'short'` |

#### Returns

`string`

**`Example`**

```ts
import { formatDate } from '@sumup/intl';

const date = new Date(2000, 1, 1);
const locale = 'en-GB';

formatDate(date, locale, 'short'); // '01/02/2000'
formatDate(date, locale, 'medium'); // '1 Feb 2000'
formatDate(date, locale, 'long'); // '1 February 2000'
formatDate(date, locale, 'full'); // 'Tuesday, 1 February 2000'
```

**`Remarks`**

In runtimes that don't support the `Intl.DateTimeFormat` API, the date is
formatted using the `Date.toLocale(Date|Time)String` API.

In runtimes that don't support the `dateStyle` option, the styles are
approximated using fallback options.

#### Defined in

[lib/date-time-format/index.ts:81](https://github.com/sumup-oss/intl-js/blob/d7e560e3ffd385b9a635ccd2ddaa3beb7423b367/src/lib/date-time-format/index.ts#L81)

___

### formatTime

▸ **formatTime**(`date`, `locales?`, `timeStyle?`): `string`

Formats a `Date` with support for various
[time styles](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#datestyle).

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `date` | `Date` | `undefined` |
| `locales?` | `string` \| `string`[] | `undefined` |
| `timeStyle` | `undefined` \| ``"short"`` \| ``"long"`` \| ``"full"`` \| ``"medium"`` | `'short'` |

#### Returns

`string`

**`Example`**

```ts
import { formatTime } from '@sumup/intl';

const time = new Date(2000, 1, 1, 9, 55);
const locale = 'en-GB';

formatTime(time, locale, 'short'); // '09:55'
formatTime(time, locale, 'medium'); // '09:55:00'
formatTime(time, locale, 'long'); // '09:55:00 CET'
formatTime(time, locale, 'full'); // '09:55:00 Central European Standard Time'
```

**`Remarks`**

In runtimes that don't support the `Intl.DateTimeFormat` API, the date is
formatted using the `Date.toLocale(Date|Time)String` API.

In runtimes that don't support the `timeStyle` option, the styles are
approximated using fallback options.

#### Defined in

[lib/date-time-format/index.ts:113](https://github.com/sumup-oss/intl-js/blob/d7e560e3ffd385b9a635ccd2ddaa3beb7423b367/src/lib/date-time-format/index.ts#L113)

___

### formatDateTimeToParts

▸ **formatDateTimeToParts**(`date`, `locales?`, `options?`): (`DateTimeFormatPart` \| \{ `type`: ``"date"`` ; `value`: `string`  })[]

Formats a `Date` to parts with support for various
[date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#datestyle)
and [time](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#timestyle) styles.

#### Parameters

| Name | Type |
| :------ | :------ |
| `date` | `Date` |
| `locales?` | `string` \| `string`[] |
| `options?` | `DateTimeFormatOptions` |

#### Returns

(`DateTimeFormatPart` \| \{ `type`: ``"date"`` ; `value`: `string`  })[]

**`Example`**

```ts
import { formatDateTimeToParts } from '@sumup/intl';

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

**`Remarks`**

In runtimes that don't support the `Intl.DateTimeFormat.formatToParts` API,
the date is localized and returned as a single string literal part.

#### Defined in

[lib/date-time-format/index.ts:208](https://github.com/sumup-oss/intl-js/blob/d7e560e3ffd385b9a635ccd2ddaa3beb7423b367/src/lib/date-time-format/index.ts#L208)

___

### resolveDateTimeFormat

▸ **resolveDateTimeFormat**(`locales?`, `options?`): ``null`` \| `ResolvedDateTimeFormatOptions`

Resolves the locale and collation options that are used to format a `Date`.

#### Parameters

| Name | Type |
| :------ | :------ |
| `locales?` | `string` \| `string`[] |
| `options?` | `DateTimeFormatOptions` |

#### Returns

``null`` \| `ResolvedDateTimeFormatOptions`

**`Example`**

```ts
import { resolveDateTimeFormat } from '@sumup/intl';

resolveDateTimeFormat();
// {
//   'locale': 'en-DE',
//   'calendar': 'gregory',
//   'numberingSystem': 'latn',
//   'timeZone': 'Europe/Berlin',
//   'year': 'numeric',
//   'month': '2-digit',
//   'day': '2-digit'
// }
resolveDateTimeFormat(['ban', 'id']);
// {
//   'locale': 'id',
//   'calendar': 'gregory',
//   'numberingSystem': 'latn',
//   'timeZone': 'Europe/Berlin',
//   'year': 'numeric',
//   'month': 'numeric',
//   'day': 'numeric'
// }
resolveDateTimeFormat('en-GB', {
  year: 'numeric',
  month: 'short',
  day: 'numeric',
});
// {
//   'locale': 'en-GB',
//   'calendar': 'gregory',
//   'numberingSystem': 'latn',
//   'timeZone': 'Europe/Berlin',
//   'year': 'numeric',
//   'month': 'short',
//   'day': 'numeric'
// }
```

**`Remarks`**

In runtimes that don't support the `Intl.DateTimeFormat.resolvedOptions` API,
`null` is returned.

#### Defined in

[lib/date-time-format/index.ts:278](https://github.com/sumup-oss/intl-js/blob/d7e560e3ffd385b9a635ccd2ddaa3beb7423b367/src/lib/date-time-format/index.ts#L278)

## Other

### CURRENCIES

• `Const` **CURRENCIES**: `Object`

An object that maps a 2 char country code to its official 3 char currency code.
[View all supported countries](https://github.com/sumup-oss/intl-js/blob/main/src/data/currencies.ts).

#### Index signature

▪ [country: `string`]: `Currency`

#### Defined in

[data/currencies.ts:22](https://github.com/sumup-oss/intl-js/blob/d7e560e3ffd385b9a635ccd2ddaa3beb7423b367/src/data/currencies.ts#L22)

___

### isDateTimeFormatSupported

• `Const` **isDateTimeFormatSupported**: `boolean`

Whether the `Intl` and `Intl.DateTimeFormat` APIs
are supported by the runtime.

#### Defined in

[lib/date-time-format/intl.ts:24](https://github.com/sumup-oss/intl-js/blob/d7e560e3ffd385b9a635ccd2ddaa3beb7423b367/src/lib/date-time-format/intl.ts#L24)

___

### isDateTimeFormatToPartsSupported

• `Const` **isDateTimeFormatToPartsSupported**: `boolean`

Whether the `Intl`, `Intl.DateTimeFormat`, and
`Intl.DateTimeFormat.formatToParts` APIs are supported by the runtime.

#### Defined in

[lib/date-time-format/intl.ts:38](https://github.com/sumup-oss/intl-js/blob/d7e560e3ffd385b9a635ccd2ddaa3beb7423b367/src/lib/date-time-format/intl.ts#L38)

___

### isNumberFormatSupported

• `Const` **isNumberFormatSupported**: `boolean`

Whether the `Intl` and `Intl.NumberFormat` APIs
are supported by the runtime.

#### Defined in

[lib/number-format/intl.ts:24](https://github.com/sumup-oss/intl-js/blob/d7e560e3ffd385b9a635ccd2ddaa3beb7423b367/src/lib/number-format/intl.ts#L24)

___

### isNumberFormatToPartsSupported

• `Const` **isNumberFormatToPartsSupported**: `boolean`

Whether the `Intl`, `Intl.NumberFormat`, and
`Intl.NumberFormat.formatToParts` APIs are supported by the runtime.

#### Defined in

[lib/number-format/intl.ts:38](https://github.com/sumup-oss/intl-js/blob/d7e560e3ffd385b9a635ccd2ddaa3beb7423b367/src/lib/number-format/intl.ts#L38)
