## Translation and i18n Guide

To translate mist wallet to a new language, say `foo`, make sure you modify the following files:

1. Make sure you can find your language code `foo` in [this list](https://github.com/TAPevents/tap-i18n/blob/master/lib/plugin/etc/language_names.js).
1. Translate `app.foo.i18n.json` and `mist.foo.i18n.json` in [interface/i18n directory in mist project](https://github.com/ethereum/mist/tree/master/interface/i18n)
1. Add language code `foo` in [interface/project-tap.i18n](https://github.com/ethereum/mist/blob/master/interface/project-tap.i18n)
1. Add language code and its native name in [interface/i18n/mist.en.i18n.json](https://github.com/ethereum/mist/blob/develop/interface/i18n/mist.en.i18n.json#L27-L37)
1. Translate `app.foo.i18n.json` and `wallet.foo.i18n.json` in [app/i18n in meteor-dapp-wallet project](https://github.com/ethereum/meteor-dapp-wallet/tree/master/app/i18n)
1. Add language code `foo` in [app/project-tap.i18n]
1. Run the project again, the following files might be automatically changed. Commit these changes if any. 
  - `mist/interface/public/i18n/tap-i18n.json`
  - `mist/interface/public/i18n/foo.json`
  - `meteor-dapp-wallet/app/public/i18n/tap-i18n.json`
  - `meteor-dapp-wallet/app/public/i18n/foo.json`
1. Make sure you send Pull Requests for both `mist` and `meteor-dapp-wallet` projects.
1. Add the language to the list below when your PR is merged

---

**Currently supported languages:**

| language    | RFC4646 code | mist | meteor-dapp-wallet |
|-------------|--------------|------|--------------------|
| Albanian    | sq           | yes  | no                 |
| Chinese     | zh           | yes  | no                 |
| Chinese (Taiwan) | zh-TW   | yes  | yes                |
| Dutch       | nl           | yes  | no                 |
| English     | en           | yes  | yes                |
| Farsi	      | fa           | yes  | no                 |
| French      | fr           | yes  | yes                |
| German      | de           | yes  | yes                |
| Italian     | it           | yes  | no                 |
| Japanese    | ja           | yes  | no                 |
| Korean      | ko           | yes  | yes                |
| Norwegian   | nb           | yes  | no                 |
| Portuguese  | pt           | yes  | yes                |
| Romanian    | ro           | no   | yes                |
| Russian     | ru           | yes  | yes                |
| Spanish     | es           | yes  | yes                |
| Ukrainian   | ua           | no   | yes                |