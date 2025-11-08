[@sumup-oss/intl](../wiki/Home) / resolveNumberFormat

# Variable: resolveNumberFormat()

> `const` **resolveNumberFormat**: (`locales?`, `options?`) => `NumberFormat` \| `null`

Defined in: [lib/number-format/index.ts:287](https://github.com/sumup-oss/intl-js/blob/29cf3508cf716024da3873215496e39b399b50d5/src/lib/number-format/index.ts#L287)

Resolves the locale and collation options that are used to format a number.

## Parameters

| Parameter | Type |
| ------ | ------ |
| `locales?` | `string` \| `string`[] |
| `options?` | `NumberFormatOptions` |

## Returns

`NumberFormat` \| `null`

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
