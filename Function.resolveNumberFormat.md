[@sumup-oss/intl](../wiki/Home) / resolveNumberFormat

# Function: resolveNumberFormat()

> **resolveNumberFormat**(`locales`?, `options`?): `null` \| `NumberFormat`

Resolves the locale and collation options that are used to format a number.

## Parameters

| Parameter | Type |
| ------ | ------ |
| `locales`? | `string` \| `string`[] |
| `options`? | `NumberFormatOptions` |

## Returns

`null` \| `NumberFormat`

## Example

```ts
import { resolveNumberFormat } from '@sumup-oss/intl';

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

## Remarks

For convenience, `groupDelimiter` and`decimalDelimiter` are returned in
 addition to the `Intl.ResolvedNumberFormatOptions`.

In runtimes that don't support the `Intl.NumberFormat.resolvedOptions` API,
`null` is returned.

## Defined in

[lib/number-format/index.ts:293](https://github.com/sumup-oss/intl-js/blob/b72d7529ed2db7f8da0418629115b21991c1d2e3/src/lib/number-format/index.ts#L293)
