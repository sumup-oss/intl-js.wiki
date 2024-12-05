# @sumup-oss/intl

## Number

| Function | Description |
| ------ | ------ |
| [formatNumber](../wiki/Function.formatNumber) | Formats a number with support for various [styles, units](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat#Using_style_and_unit), and [notations](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat#Using_notation). |
| [formatNumberToParts](../wiki/Function.formatNumberToParts) | Formats a number with support for various [styles, units](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat#Using_style_and_unit), and [notations](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat#Using_notation). |
| [resolveNumberFormat](../wiki/Function.resolveNumberFormat) | Resolves the locale and collation options that are used to format a number. |

## Currency

| Function | Description |
| ------ | ------ |
| [formatCurrency](../wiki/Function.formatCurrency) | Formats a number in the country's official currency with support for various [notations](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat#Using_notation). |
| [formatCurrencyToParts](../wiki/Function.formatCurrencyToParts) | Formats a number in the country's official currency with support for various [notations](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat#Using_notation). |
| [resolveCurrencyFormat](../wiki/Function.resolveCurrencyFormat) | Resolves the locale and collation options that are used to format a number in the country's official currency. |

## Date & Time

| Function | Description |
| ------ | ------ |
| [formatDateTime](../wiki/Function.formatDateTime) | Formats a `Date` with support for various [date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#datestyle) and [time](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#timestyle) styles. |
| [formatDate](../wiki/Function.formatDate) | Formats a `Date` with support for various [date styles](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#datestyle). |
| [formatTime](../wiki/Function.formatTime) | Formats a `Date` with support for various [time styles](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#datestyle). |
| [formatDateTimeToParts](../wiki/Function.formatDateTimeToParts) | Formats a `Date` to parts with support for various [date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#datestyle) and [time](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#timestyle) styles. |
| [resolveDateTimeFormat](../wiki/Function.resolveDateTimeFormat) | Resolves the locale and collation options that are used to format a `Date`. |
| [formatRelativeTime](../wiki/Function.formatRelativeTime) | Formats a relative time with support for various [styles](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/RelativeTimeFormat/RelativeTimeFormat#style). |
| [formatRelativeTimeToParts](../wiki/Function.formatRelativeTimeToParts) | Formats a relative time to parts with support for various [styles](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/RelativeTimeFormat/RelativeTimeFormat#style). |
| [resolveRelativeTimeFormat](../wiki/Function.resolveRelativeTimeFormat) | Resolves the locale and collation options that are used to format a relative time. |

## Other

| Variable | Description |
| ------ | ------ |
| [CURRENCIES](../wiki/Variable.CURRENCIES) | An object that maps a 2 char country code to its official 3 char currency code. [View all supported countries](https://github.com/sumup-oss/intl-js/blob/main/src/data/currencies.ts). |
| [isDateTimeFormatSupported](../wiki/Variable.isDateTimeFormatSupported) | Whether the `Intl` and `Intl.DateTimeFormat` APIs are supported by the runtime. |
| [isDateTimeFormatToPartsSupported](../wiki/Variable.isDateTimeFormatToPartsSupported) | Whether the `Intl`, `Intl.DateTimeFormat`, and `Intl.DateTimeFormat.formatToParts` APIs are supported by the runtime. |
| [isNumberFormatSupported](../wiki/Variable.isNumberFormatSupported) | Whether the `Intl` and `Intl.NumberFormat` APIs are supported by the runtime. |
| [isNumberFormatToPartsSupported](../wiki/Variable.isNumberFormatToPartsSupported) | Whether the `Intl`, `Intl.NumberFormat`, and `Intl.NumberFormat.formatToParts` APIs are supported by the runtime. |
| [isRelativeTimeFormatSupported](../wiki/Variable.isRelativeTimeFormatSupported) | Whether the `Intl` and `Intl.RelativeTimeFormat` APIs are supported by the runtime. |
