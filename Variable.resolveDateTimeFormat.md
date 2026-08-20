[@sumup-oss/intl](../wiki/Home) / resolveDateTimeFormat

# Variable: resolveDateTimeFormat

> `const` **resolveDateTimeFormat**: (`locales?`, `options?`) => `ResolvedDateTimeFormatOptions` \| `null`

Defined in: [lib/date-time-format/index.ts:466](https://github.com/sumup-oss/intl-js/blob/1f4636cc3b0846283f873bd4bb088d9e751395f1/src/lib/date-time-format/index.ts#L466)

Resolves the locale and collation options that are used to format a datetime.

## Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `locales?` | `string` \| `string`[] | Formatting locale. Omitting this is deprecated and will become required in a future major version. When omitted, formatting uses the runtime default (browser or server locale), which may not match your user. |
| `options?` | `DateTimeFormatOptions` | - |

## Returns

`ResolvedDateTimeFormatOptions` \| `null`

## Example

```ts
import { resolveDateTimeFormat } from '@sumup-oss/intl';

resolveDateTimeFormat('en-DE');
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
