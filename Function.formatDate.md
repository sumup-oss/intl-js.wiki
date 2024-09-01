[@sumup-oss/intl](../wiki/Home) / formatDate

# Function: formatDate()

> **formatDate**(`date`, `locales`?, `dateStyle`?): `string`

Formats a `Date` with support for various
[date styles](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#datestyle).

## Parameters

| Parameter | Type | Default value |
| ------ | ------ | ------ |
| `date` | `Date` | `undefined` |
| `locales`? | `string` \| `string`[] | `undefined` |
| `dateStyle`? | `undefined` \| `"short"` \| `"long"` \| `"full"` \| `"medium"` | `'short'` |

## Returns

`string`

## Example

```ts
import { formatDate } from '@sumup-oss/intl';

const date = new Date(2000, 1, 1);
const locale = 'en-GB';

formatDate(date, locale, 'short'); // '01/02/2000'
formatDate(date, locale, 'medium'); // '1 Feb 2000'
formatDate(date, locale, 'long'); // '1 February 2000'
formatDate(date, locale, 'full'); // 'Tuesday, 1 February 2000'
```

## Remarks

In runtimes that don't support the `Intl.DateTimeFormat` API, the date is
formatted using the `Date.toLocale(Date|Time)String` API.

In runtimes that don't support the `dateStyle` option, the styles are
approximated using fallback options.

## Defined in

[lib/date-time-format/index.ts:81](https://github.com/sumup-oss/intl-js/blob/9f95ac2481b7c2cd66d0d3dab1b40d41b2af7354/src/lib/date-time-format/index.ts#L81)
