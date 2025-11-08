[@sumup-oss/intl](../wiki/Home) / resolveRelativeTimeFormat

# Variable: resolveRelativeTimeFormat()

> `const` **resolveRelativeTimeFormat**: (`locales?`, `options?`) => `ResolvedRelativeTimeFormatOptions` \| `null`

Defined in: [lib/relative-time-format/index.ts:171](https://github.com/sumup-oss/intl-js/blob/e9138d35c1e4dd83a8c98a35cb4331844962b57a/src/lib/relative-time-format/index.ts#L171)

Resolves the locale and collation options that are used to format a relative time.

## Parameters

| Parameter | Type |
| ------ | ------ |
| `locales?` | `string` \| `string`[] |
| `options?` | `RelativeTimeFormatOptions` |

## Returns

`ResolvedRelativeTimeFormatOptions` \| `null`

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
