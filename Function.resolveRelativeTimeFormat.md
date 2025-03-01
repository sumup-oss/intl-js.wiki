[@sumup-oss/intl](../wiki/Home) / resolveRelativeTimeFormat

# Function: resolveRelativeTimeFormat()

> **resolveRelativeTimeFormat**(`locales`?, `options`?): `null` \| `ResolvedRelativeTimeFormatOptions`

Defined in: [lib/relative-time-format/index.ts:171](https://github.com/sumup-oss/intl-js/blob/084e0effb91733090b7f8a5a87f5da975a253905/src/lib/relative-time-format/index.ts#L171)

Resolves the locale and collation options that are used to format a relative time.

## Parameters

| Parameter | Type |
| ------ | ------ |
| `locales`? | `string` \| `string`[] |
| `options`? | `RelativeTimeFormatOptions` |

## Returns

`null` \| `ResolvedRelativeTimeFormatOptions`

## Example

```ts
import { resolveRelativeTimeFormat } from '@sumup-oss/intl';

resolveRelativeTimeFormat('de-DE');
// {
//   "locale": "de-DE",
//   "numberingSystem": "latn",
//   "numeric": "always",
//   "style": "long",
// }
resolveRelativeTimeFormat(['pt-BR', 'pt']);
// {
//   "locale": "pt-BR",
//   "numberingSystem": "latn",
//   "numeric": "always",
//   "style": "long",
// }
resolveRelativeTimeFormat('en-GB', {
  style: 'narrow',
});
// {
//   "locale": "en-GB",
//   "numberingSystem": "latn",
//   "numeric": "always",
//   "style": "narrow",
// }
```

## Remarks

In runtimes that don't support the `Intl.RelativeTimeFormat.resolvedOptions` API,
`null` is returned.
