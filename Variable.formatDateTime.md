[@sumup-oss/intl](../wiki/Home) / formatDateTime

# Variable: formatDateTime

> `const` **formatDateTime**: (`date`, `locales?`, `options?`) => `string`

Defined in: [lib/date-time-format/index.ts:73](https://github.com/sumup-oss/intl-js/blob/5c6b8b376b602efdca46ea4a1a4ff77e6c2e7f84/src/lib/date-time-format/index.ts#L73)

Formats a datetime with support for various
[date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#datestyle)
and [time](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#timestyle) styles.

## Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `date` | `FormattableDateTime` | - |
| `locales?` | `string` \| `string`[] | Formatting locale. Omitting this is deprecated and will become required in a future major version. When omitted, formatting uses the runtime default (browser or server locale), which may not match your user. |
| `options?` | `DateTimeFormatOptions` | - |

## Returns

`string`

## Example

```ts
import { formatDateTime } from '@sumup-oss/intl';

formatDateTime(new Temporal.PlainDate(2000, 2, 1), 'de-DE'); // '1.2.2000'
formatDateTime(new Temporal.PlainDate(2000, 2, 1), ['ban', 'id']); // '1/2/2000'
formatDateTime(new Temporal.PlainDate(2000, 2, 1, 12, 30), 'en-GB', {
  year: 'numeric',
  month: 'short',
  day: 'numeric',
  hour: '2-digit',
  minute: '2-digit',
}); // 1 Feb 2000, 12:30
```

## Remarks

In runtimes that don't support the `Intl.DateTimeFormat` API, the datetime is
formatted using the `Date.toLocale(Date|Time)String` API.

In runtimes that don't support the `dateStyle` and `timeStyle` options, the
styles are approximated using fallback options.
