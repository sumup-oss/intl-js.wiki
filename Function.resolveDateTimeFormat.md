[@sumup/intl](../wiki/Home) / resolveDateTimeFormat

# Function: resolveDateTimeFormat()

> **resolveDateTimeFormat**(`locales`?, `options`?): `null` \| `ResolvedDateTimeFormatOptions`

Resolves the locale and collation options that are used to format a `Date`.

## Parameters

| Parameter | Type |
| :------ | :------ |
| `locales`? | `string` \| `string`[] |
| `options`? | `DateTimeFormatOptions` |

## Returns

`null` \| `ResolvedDateTimeFormatOptions`

## Example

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

## Remarks

In runtimes that don't support the `Intl.DateTimeFormat.resolvedOptions` API,
`null` is returned.

## Source

[lib/date-time-format/index.ts:278](https://github.com/sumup-oss/intl-js/blob/191148d455d7d59e2464faa645541f1b8bdcf0ab/src/lib/date-time-format/index.ts#L278)
