[@sumup-oss/intl](../wiki/Home) / resolveDateTimeFormat

# Function: resolveDateTimeFormat()

> **resolveDateTimeFormat**(`locales`?, `options`?): `null` \| `ResolvedDateTimeFormatOptions`

Resolves the locale and collation options that are used to format a `Date`.

## Parameters

| Parameter | Type |
| ------ | ------ |
| `locales`? | `string` \| `string`[] |
| `options`? | `DateTimeFormatOptions` |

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

## Defined in

[lib/date-time-format/index.ts:283](https://github.com/sumup-oss/intl-js/blob/90a10461a6ec5a0bf3c221104f57abd69e48769a/src/lib/date-time-format/index.ts#L283)
