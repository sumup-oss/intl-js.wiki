[@sumup-oss/intl](../wiki/Home) / resolveDateTimeFormat

# Variable: resolveDateTimeFormat()

> `const` **resolveDateTimeFormat**: (`locales?`, `options?`) => `null` \| `ResolvedDateTimeFormatOptions`

Defined in: [lib/date-time-format/index.ts:283](https://github.com/sumup-oss/intl-js/blob/c82259b59eef1c53940765809aea753ef95fcc03/src/lib/date-time-format/index.ts#L283)

Resolves the locale and collation options that are used to format a `Date`.

## Parameters

| Parameter | Type |
| ------ | ------ |
| `locales?` | `string` \| `string`[] |
| `options?` | `DateTimeFormatOptions` |

## Returns

`null` \| `ResolvedDateTimeFormatOptions`

## Example

```ts
import { resolveDateTimeFormat } from '@sumup-oss/intl';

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

## Remarks

In runtimes that don't support the `Intl.DateTimeFormat.resolvedOptions` API,
`null` is returned.
