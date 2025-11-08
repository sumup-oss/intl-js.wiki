[@sumup-oss/intl](../wiki/Home) / resolveDateTimeFormat

# Variable: resolveDateTimeFormat()

> `const` **resolveDateTimeFormat**: (`locales?`, `options?`) => `ResolvedDateTimeFormatOptions` \| `null`

Defined in: [lib/date-time-format/index.ts:410](https://github.com/sumup-oss/intl-js/blob/e9138d35c1e4dd83a8c98a35cb4331844962b57a/src/lib/date-time-format/index.ts#L410)

Resolves the locale and collation options that are used to format a datetime.

## Parameters

| Parameter | Type |
| ------ | ------ |
| `locales?` | `string` \| `string`[] |
| `options?` | `DateTimeFormatOptions` |

## Returns

`ResolvedDateTimeFormatOptions` \| `null`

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
