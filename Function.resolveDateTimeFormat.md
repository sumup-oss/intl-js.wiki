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

[lib/date-time-format/index.ts:278](https://github.com/sumup-oss/intl-js/blob/9f95ac2481b7c2cd66d0d3dab1b40d41b2af7354/src/lib/date-time-format/index.ts#L278)
