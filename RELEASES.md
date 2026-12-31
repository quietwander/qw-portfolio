# Releases

Every published release of QW Portfolio, newest first, with the SHA-256 fingerprint of each file. To check the app you are running against this list, see "Verify the app you are running" in `README.md`.

"Published" is the date the release was added to this repository under the licence (`LICENSE`); the release also becomes available under the MIT licence on "MIT from".

## v1.17 · Losses to harvest, lot by lot, and shorter Insights

- **In the app since:** 2026-12-31
- **Published:** 2026-12-31 (tag `v1.17`)
- **MIT from:** 2028-12-31

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 1,140,609 | `c8b9fb80212133741c48a2f62831741d717decc6c6f11c01dd40f339283f7692` |
| `sw.js` | 731 | `7a007c62bb6390396fda3a40a692ded216b25ac0888d07660e50836c83aaf928` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: Insights is shorter. Each note starts with what to do or the amount, and the rest opens with Where to trade or How this works. With Tax lots on, the losses you could harvest are found lot by lot, also in a security that is up as a whole; open a security to see which lots are down, by how much, and whether they are short or long term. After a sale at a loss, Insights says until when to wait before you buy the security back, in any account, and about how much of the loss may not count if you already did. Add transaction reminds you too, and never holds up Save. Recent purchases are now found in Tax lots as well as in Transactions, each counted once. In Transactions, the Type filter has Stock split, under Other; before, choosing a type hid your recorded splits. In Income, Realized gains stays when you choose several taxable accounts or tickers, with a figure for each, and Retirement + HSA adds up your tax-deferred, tax-free and HSA accounts. Nothing new is stored, so going back to v1.16 keeps all your data.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
c8b9fb80212133741c48a2f62831741d717decc6c6f11c01dd40f339283f7692  index.html
7a007c62bb6390396fda3a40a692ded216b25ac0888d07660e50836c83aaf928  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.16 · Income: what your investments paid you

- **In the app since:** 2026-12-30
- **Published:** 2026-12-30 (tag `v1.16`)
- **MIT from:** 2028-12-30

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 1,122,042 | `24a6bce7145f002c81c6aa0d6488150fbfb8cb119c913110b08af2e0b114dfc7` |
| `sw.js` | 731 | `5c65029a6b077e1fd1fded3a1cea656cde998603643a2836daf8897423d70b4f` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: Transactions has a new view, Income, with your dividends, interest and capital gain distributions by year, month or quarter, account and security, and the taxable part beside the total. Choose List or Income at the top; a click on a total opens its transactions. Income adds up what is recorded in Transactions. The import still starts these lines as Skip, so choose Dividend, Interest or Capital Gain to bring them in, also from a file you imported before. Capital Gain is a new type, for the capital gain distributions of funds. When a broker takes back a payment, its minus amount is now kept and lowers your income; before, the import dropped the minus. Import such a file again, and the app offers to put the minus back; it changes nothing unless you tick it. A file that writes all its income with a minus, as GnuCash does, is read as ordinary income, and the import says so; otherwise it asks. With Tax lots on, Income and Realized gains show each other's total for the year, and the year-end checklist shows the income in your taxable accounts. The Ticker menu of a transaction also offers securities found in that account's transactions that aren't in Setup. Update the app on all your devices: an older version keeps amounts with a minus, but can't edit them.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
24a6bce7145f002c81c6aa0d6488150fbfb8cb119c913110b08af2e0b114dfc7  index.html
5c65029a6b077e1fd1fded3a1cea656cde998603643a2836daf8897423d70b4f  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.15 · Tax lots linked to your transactions, and stock splits

- **In the app since:** 2026-12-30
- **Published:** 2026-12-30 (tag `v1.15`)
- **MIT from:** 2028-12-30

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 1,082,964 | `acf1701a8444622b0533ab512261d5d9082a1ecbd92f5260026763d50ec79a4f` |
| `sw.js` | 731 | `39ce21a7d70c4b0da9db732edc2b8ab60ae2da7ede65d14633d07994f1c24228` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: With Tax lots on, a purchase or sale no longer has to be entered twice. Add transaction can also add the tax lot, and after a sale you choose the lots that were sold. Purchases and sales that have no lots yet are marked in Transactions and listed in Tax lots, from January 1, 2027 on; add their lots there, or import your broker's lots file, and the marks go away. When a purchase and its lot differ as after a stock split, the app asks; you can also record a split yourself. A split never changes Holdings or your transactions. When you change or delete a transaction that has a lot, the app asks what to do with the lot. When you import lots, a lot that looks like one you already have is asked about instead of added twice. A ? beside Import CSV in Tax lots shows what the file needs. Fixed: selecting a number with the mouse in Transactions no longer jumps to the date, Add transaction keeps your filters, the Ticker filter goes from A to Z, a picked date shows right away, and long help pages open at the top. Update the app on all your devices: an older version keeps the links and splits, but doesn't count splits when it deletes a sale.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
acf1701a8444622b0533ab512261d5d9082a1ecbd92f5260026763d50ec79a4f  index.html
39ce21a7d70c4b0da9db732edc2b8ab60ae2da7ede65d14633d07994f1c24228  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.14 · Benchmarks: a new layout, and a fund per class

- **In the app since:** 2026-12-28
- **Published:** 2026-12-28 (tag `v1.14`)
- **MIT from:** 2028-12-28

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 1,011,791 | `57901368814181de5822ef44e10b9b9e39319564441d73a1f3152ef522a7a458` |
| `sw.js` | 731 | `fe99ae5b37bd5c5a8052156a72e7041894831dc82ee06b47d3cb0402d4bb1b8a` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: Benchmarks in Setup have a new layout. All funds are in one table, grouped by type, with the figures you typed underlined; click one to change it. Choose a benchmark above the table to see only its funds, their weights and its own return each year. Put your benchmarks in your own order, which is also the order in Compare with. On a phone, Benchmarks and Funds are two tabs with one line per fund. If you set targets by class, each class can have its own fund in "Your targets", so the benchmark follows your class targets; nothing changes until you choose it. A benchmark whose weights don't add up to 100% no longer has figures in Performance, because they came out too low or too high; Performance says so, with a link to fix it. Renaming the benchmark chosen in Compare with keeps it chosen. A new fund gets its price right after Save, if prices refresh by themselves. Update the app on all your devices: an older version keeps the class funds, but shows "Your targets" by type.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
57901368814181de5822ef44e10b9b9e39319564441d73a1f3152ef522a7a458  index.html
fe99ae5b37bd5c5a8052156a72e7041894831dc82ee06b47d3cb0402d4bb1b8a  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.13 · Leave accounts out of your portfolio

- **In the app since:** 2026-12-28
- **Published:** 2026-12-28 (tag `v1.13`)
- **MIT from:** 2028-12-28

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 961,999 | `5aa6cd3e290d803e62d0988f3bbfe86f7f4f97f350cd4d3aa04cab665d9bf212` |
| `sw.js` | 731 | `0772efee976597ad2acc156c94728923c2fc1d3f897f37a32d86a576a1ce9b86` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: You can leave accounts out of your portfolio, for example a spouse's account, or one you keep as a watchlist. Set an account to Excluded in Setup, and it no longer counts in your totals, allocation and returns, past years included. It still counts for taxes, and its balances are still saved, so setting it back to Included brings everything back. The Dashboard says what is left out, and Choose accounts brings excluded accounts into the figures for a look, on that device only. Performance shows each excluded account's own return. A transfer between an included and an excluded account counts as money in or out. Update the app on all your devices: an older version keeps the setting, but still counts the account. Tax lots import: in files without tickers, two securities with the same name are asked about separately when a class, CUSIP or fund number tells them apart.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
5aa6cd3e290d803e62d0988f3bbfe86f7f4f97f350cd4d3aa04cab665d9bf212  index.html
0772efee976597ad2acc156c94728923c2fc1d3f897f37a32d86a576a1ce9b86  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.12 · Yearly fund returns filled in

- **In the app since:** 2026-12-27
- **Published:** 2026-12-27 (tag `v1.12`)
- **MIT from:** 2028-12-27

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 942,943 | `6311ce0f4382f7813fe2308103539f089d24f51fa3d5e761f75c948bf3391d80` |
| `sw.js` | 731 | `ace679c789e7a804501c1f100dc3e4cb1371f7df7b8b11bb006c0701a8ed8f0a` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: With an Alpha Vantage key, the app fills in the past yearly returns of your benchmark funds by itself after a price refresh, with last Dec 31's price and the yield. What you typed always wins: the app's figures are grey, and clearing yours brings the app's back. It asks about once a month for each benchmark fund, after the prices and only with requests to spare. This year's return so far is worked out by the app and is no longer a box, unless a price is missing. A typed return or Dec 31 price that is far from Alpha Vantage's is pointed out, and changes only if you say so. For this, the tickers of your benchmark funds go to Alpha Vantage, also when another provider prices them. Without an Alpha Vantage key nothing changes.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
6311ce0f4382f7813fe2308103539f089d24f51fa3d5e761f75c948bf3391d80  index.html
ace679c789e7a804501c1f100dc3e4cb1371f7df7b8b11bb006c0701a8ed8f0a  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.11 · Year-end checklist

- **In the app since:** 2026-12-26
- **Published:** 2026-12-26 (tag `v1.11`)
- **MIT from:** 2028-12-26

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 919,726 | `38874fa8b1844df768adc8e527e93a95ed6c16439bd3f131b6c0b5ff7d4a207b` |
| `sw.js` | 731 | `451bf9d006efdcab605f49f6b861f9a495b18865f51f92ba822782a26ab18951` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: From December 1 to January 31, Insights has a year-end checklist: the gains you realized this year, from the sales in Tax lots; losses you could still harvest, with the last trading day; the contributions and Roth conversions you logged, with last year beside them; and your Dec 31 balances. In January it starts with those balances, and once they are saved you can export a copy of your data as the year ended. It says when a holding couldn't be checked for losses. The checklist only reads your data, and you can fold it. The harvesting note now names the last trading day when December 31 falls on a weekend.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
38874fa8b1844df768adc8e527e93a95ed6c16439bd3f131b6c0b5ff7d4a207b  index.html
451bf9d006efdcab605f49f6b861f9a495b18865f51f92ba822782a26ab18951  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.10.1 · Transactions list fixed

- **In the app since:** 2026-12-25
- **Published:** 2026-12-25 (tag `v1.10.1`)
- **MIT from:** 2028-12-25

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 908,918 | `418be4a82643badec91c9934ddc7fae631db34908a210cc064f1d5e31a002df5` |
| `sw.js` | 733 | `1283d8f730d7823e29449f81c9aafc00d2aca44b7248466b782f684d273f0d81` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: Two fixes in Transactions. A month you opened could disappear from the list when the months above it already filled it; now it shows all its transactions, the other months stay, and the month you tap keeps its place on the screen. And the Note, Price, Flow and Net cash flow columns, which fold in a small window, now come back by themselves when the window gets wider. Nothing else changes.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
418be4a82643badec91c9934ddc7fae631db34908a210cc064f1d5e31a002df5  index.html
1283d8f730d7823e29449f81c9aafc00d2aca44b7248466b782f684d273f0d81  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.10 · Benchmark funds

- **In the app since:** 2026-12-25
- **Published:** 2026-12-25 (tag `v1.10`)
- **MIT from:** 2028-12-25

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 907,133 | `6f0b8772020c76b04fbb293023f23d8bcbed4c3b4121f4d7ca46cafa460b94ed` |
| `sw.js` | 731 | `4d4689c1cea81bfdadfc6a2e8b6f2c794c0e519e6e08bc5f4464489a1de7a5dc` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: "Your targets" can use VOO for Equities, alone or with VXUS. When you change its funds, past years follow too, unless you untick the box; each past year keeps its target percentages, and a year the app can't read with certainty is left as it is and named. New portfolios start with BIL as the cash fund instead of SGOV, which only started in 2020; if you use SGOV, nothing changes until you choose another fund. Fixed: turning the mouse wheel or pressing an up or down arrow changed the number in the box you were in, and the app saved it; and Undo after taking a copy from Cloud sync could also undo the step before it.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
6f0b8772020c76b04fbb293023f23d8bcbed4c3b4121f4d7ca46cafa460b94ed  index.html
4d4689c1cea81bfdadfc6a2e8b6f2c794c0e519e6e08bc5f4464489a1de7a5dc  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.9.1 · Year-end balances reminder

- **In the app since:** 2026-12-25
- **Published:** 2026-12-25 (tag `v1.9.1`)
- **MIT from:** 2028-12-25

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 898,623 | `2fe1dfa83cc604cec44ef1758fe6365b3c4ce366ad3f24d1bb418b1dd747b190` |
| `sw.js` | 732 | `eeff63f669a08b29a9c3449fdeb30cb07de37cb19889d6fd94940f4ce152ba1c` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: If you open the app on December 31, it saves that day's balances by itself. From January 1 it now asks you to replace them with the balances from your statements, or to keep them, because year-end balances drive your yearly returns. Nothing else changes.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
2fe1dfa83cc604cec44ef1758fe6365b3c4ce366ad3f24d1bb418b1dd747b190  index.html
eeff63f669a08b29a9c3449fdeb30cb07de37cb19889d6fd94940f4ce152ba1c  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.9 · Lot history

- **In the app since:** 2026-12-25
- **Published:** 2026-12-25 (tag `v1.9`)
- **MIT from:** 2028-12-25

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 897,461 | `a5a85f31e3e82c2b824cab28616fd46b8d374d4415846c82acf07cf16c638298` |
| `sw.js` | 730 | `0ab30f59375185c24cddc9e24904b9ef61d6b21f04ca0540377d45269af2ead0` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: Tax lots has a third view, History: every lot of a security in the order you bought it, with its sales, what is left and what it realized. Export CSV saves it as a plain file that isn't encrypted. Insights uses the cost of your tax lots for losses to harvest and for the gain of a sale when the lots match Holdings, and says so when they don't. When you import open lots again, a lot that has fewer shares than in the app is shown beside it and you choose, and a lot that differs only by rounding is no longer added twice. Add sale can record a sale whose shares are already out of your open lots, and asks before it saves the same sale twice. You can edit a lot's shares until a sale belongs to it, and remove an adjustment. Fixed: a mutual fund could be shown as priced today while the app still had an older price; a holding with no price was listed as a loss to harvest; and a second open tab could undo a new password or an Erase.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
a5a85f31e3e82c2b824cab28616fd46b8d374d4415846c82acf07cf16c638298  index.html
0ab30f59375185c24cddc9e24904b9ef61d6b21f04ca0540377d45269af2ead0  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.8.1 · Mutual fund prices fixed

- **In the app since:** 2026-12-23
- **Published:** 2026-12-23 (tag `v1.8.1`)
- **MIT from:** 2028-12-23

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 852,881 | `5b20eb6dbb0ba090f801b3e917f365ca5308f535c05b1977f0909501550e0b85` |
| `sw.js` | 732 | `54e987bf0c60cf9fbabbf3dfe1dd642672afb9bbaa184754069cb701e42cab0d` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: Mutual fund prices from Alpha Vantage come in again. Its free keys now allow only one request a second, and the app asked faster, so only the first fund got a price. The app now waits between funds, and when Alpha Vantage says no, you see its reason. Nothing else changes.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
5b20eb6dbb0ba090f801b3e917f365ca5308f535c05b1977f0909501550e0b85  index.html
54e987bf0c60cf9fbabbf3dfe1dd642672afb9bbaa184754069cb701e42cab0d  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.8 · Tax lots

- **In the app since:** 2026-12-23
- **Published:** 2026-12-23 (tag `v1.8`)
- **MIT from:** 2028-12-23

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 852,046 | `84b0c905dd478a7de5071f70aa4afb239b60051c48c63ece9b99f9c9deb2c424` |
| `sw.js` | 730 | `ab0a73b8178650b1079ae51863832306d5322062513bacd97da65f9ea72a4622` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: Tax lots, for your taxable accounts. Turn it on in Setup, and a new Tax lots tab shows when each share was bought and what it cost (Open lots), and what your sales realized, short and long term, year by year (Realized gains). Add lots and sales yourself, with FIFO, LIFO and HIFO buttons that fill in the lots of a sale, or import them from your broker's CSV file, also when it lists lots under each security's name. Sales that look like ones you already have are left out unless you say otherwise. Each position's lots are compared with your shares in Holdings; the tab never changes Holdings or Transactions. Export CSV saves your open or closed lots as a plain file that isn't encrypted, and Import CSV reads it back. With Tax lots off, the other tabs look and work as before.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
84b0c905dd478a7de5071f70aa4afb239b60051c48c63ece9b99f9c9deb2c424  index.html
ab0a73b8178650b1079ae51863832306d5322062513bacd97da65f9ea72a4622  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.7.6 · Holdings in your own order, and a more thorough Erase

- **In the app since:** 2026-12-22
- **Published:** 2026-12-22 (tag `v1.7.6`)
- **MIT from:** 2028-12-22

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 727,793 | `6b39e866deb00c46a3356b1ea28ba4061c93d3e9886b7f54678ce9e4104037e3` |
| `sw.js` | 732 | `74445f91e8dcb56953deaeea724da32a06a8f6c76eb6a09b9b3eea8bceb37e3a` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: Holdings has Reorder on each account: move positions up or down, or sort them once, A–Z or largest first; cash keeps its place when you sort, and imports keep your order. Setup → Securities and prices is grouped by asset class, with securities you don't hold folded away; List shows the single table as before. Transactions' Ticker menu starts with what the chosen account holds. Erase data on this device now removes everything except the app's own settings, including your price keys, any older copy and the notes from price refreshes; other open tabs of the app let go of the data too, and a price refresh, cloud download or sign-in still running doesn't bring it back. With a password on, the notes from price refreshes are encrypted. If an older copy of your data can still be read when you set a password, the app asks what to do with it. After an auto-lock closes an open question, later questions open again.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
6b39e866deb00c46a3356b1ea28ba4061c93d3e9886b7f54678ce9e4104037e3  index.html
74445f91e8dcb56953deaeea724da32a06a8f6c76eb6a09b9b3eea8bceb37e3a  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.7.5 · Dashboard bars fixed

- **In the app since:** 2026-12-21
- **Published:** 2026-12-21 (tag `v1.7.5`)
- **MIT from:** 2028-12-21

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 701,729 | `16bfede51ea9a7a8142ca79470e449de555d92648e4f912d22a02dedc8d9b544` |
| `sw.js` | 732 | `65ea5bc647a184db4d39072b3188181e32b1b5a6f706f2cec503c36dec8ec8cd` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: On the Dashboard, the bars under Allocation vs target and By tax bucket show in full again; in v1.7.4 they were cut to a thin strip. Your figures and data were not affected. Nothing else changes.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
16bfede51ea9a7a8142ca79470e449de555d92648e4f912d22a02dedc8d9b544  index.html
65ea5bc647a184db4d39072b3188181e32b1b5a6f706f2cec503c36dec8ec8cd  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.7.4 · Storage meter and Transactions filters

- **In the app since:** 2026-12-21
- **Published:** 2026-12-21 (tag `v1.7.4`)
- **MIT from:** 2028-12-21

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 701,498 | `46fdf78af0332c9f07e071bdfe707936b150243ad4861ba2aed9a840f7a8aefb` |
| `sw.js` | 732 | `818359a9d1857b6c83d2d22642393e5aeb6534d870f60d9d3883e57ffaa93fb9` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: Setup → Backup files shows how full this device's storage is, with room for about how many more transactions, what is using it, and ways to free some room (clearing notes, removing an older copy of your data); Insights tells you from 70%. An import or a backup that wouldn't fit is refused before anything changes. If this device can't save your changes, Cloud sync waits until it can, so the copy in your cloud is never replaced by older data. Transactions filters take several types, accounts or tickers at once; the Account filter matches either side, and the From and To filters are gone. Add account no longer adds an empty CASH position.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
46fdf78af0332c9f07e071bdfe707936b150243ad4861ba2aed9a840f7a8aefb  index.html
818359a9d1857b6c83d2d22642393e5aeb6534d870f60d9d3883e57ffaa93fb9  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.7.3 · Add position form, price dates and Clear notes

- **In the app since:** 2026-12-20
- **Published:** 2026-12-20 (tag `v1.7.3`)
- **MIT from:** 2028-12-20

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 678,142 | `8848e398e365693b511d3ff89904c97ba4fb9aa4f51c854cd09a76cae3da8706` |
| `sw.js` | 732 | `396283c10643c6d5de012b05b0e4538f71f8a33d5671f8340264d8104e571172` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: Holdings → Add position opens a form with the account, security, shares (or a Balance fund's balance) and cost basis, and shows the value before you save; nothing is added until you press Save, and a security the account already holds points you to that position. Alpha Vantage is asked for a fund's price at most twice a day, once and again after 7 pm Eastern when the day's price is out, at most 5 calls a minute across your tabs; when it says no, you see its own reason with your key hidden. A Manual price, and a price you type for a Live security, has a date: today when you type it, and you can change it from Setup's calendar. Cash at $1 stays at $1 unless you choose Use a price. Transactions has Clear notes…, which clears the notes of the transactions that match your filters, with Undo; imported descriptions such as "No Description" or "N/A" leave the note empty. In a tab marked out of date, an edit is put back instead of looking saved.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
8848e398e365693b511d3ff89904c97ba4fb9aa4f51c854cd09a76cae3da8706  index.html
396283c10643c6d5de012b05b0e4538f71f8a33d5671f8340264d8104e571172  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.7.2 · Transactions: edit in place

- **In the app since:** 2026-12-18
- **Published:** 2026-12-18 (tag `v1.7.2`)
- **MIT from:** 2028-12-18

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 654,805 | `3d58ba9d26494681b2d12704a096c26baaa1e8ef5311dc3139fc48fc93039d01` |
| `sw.js` | 732 | `e195f9c37ec6bc7997ed577e945f41b4ee5bd77a645373d39ce7b9dfd8aed102` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: On wider screens, Transactions rows stay in place while you edit them. Point at a row, or Tab to it, and its boxes appear where the text was; the row saves when you leave it or press Enter, with the same checks as Add transaction, and Esc puts it back. Columns are sized from your transactions, so nothing shifts or is cut. Shares, Price and Amount fill each other in only where one is empty, and a filled amount is shown before it is saved. A new type, Other (no money moved), keeps a record such as a stock split in one account without counting as money in or out. The Add/Edit form has one short description of how each type counts. An import with nothing new to add says so. Show all is gone: Show 100 more, the years and the filters keep the tab quick with thousands of transactions.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
3d58ba9d26494681b2d12704a096c26baaa1e8ef5311dc3139fc48fc93039d01  index.html
e195f9c37ec6bc7997ed577e945f41b4ee5bd77a645373d39ce7b9dfd8aed102  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.7.1 · Transactions import: privacy and checks

- **In the app since:** 2026-12-14
- **Published:** 2026-12-14 (tag `v1.7.1`)
- **MIT from:** 2028-12-14

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 625,864 | `dedc6cc3d32b4a9f38149c80513e45074000fc95e6e9a5a55e0de1f0e8f37450` |
| `sw.js` | 732 | `83879c09381d63c73f38c22e997f45ebbb3c2436a335a2dc62896ae9dc044bbc` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: Saved import layouts keep only the last 4 characters of an account number again, nothing worked out from the whole number. Account numbers written in a line's description are kept as their last 4 in the transaction's note; dates, prices and share counts stay as written. With "Type from" set to the first words, a description your layout hasn't seen before opens the import screen, so you see it before anything is added. The note about a fund inside the account shows only for lines that move $1 a share.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
dedc6cc3d32b4a9f38149c80513e45074000fc95e6e9a5a55e0de1f0e8f37450  index.html
83879c09381d63c73f38c22e997f45ebbb3c2436a335a2dc62896ae9dc044bbc  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.7 · Import transactions from your broker

- **In the app since:** 2026-12-13
- **Published:** 2026-12-13 (tag `v1.7`)
- **MIT from:** 2028-12-13

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 621,954 | `ea0f3f96f3e74cb145e75d737511df9af2a3140595929583a099ed86340f6172` |
| `sw.js` | 730 | `dada8a11c469efa6f2fe51fddaae4cb6d4d5600e7b66bb6bea11638e381fbad3` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: Transactions → Import CSV reads your broker's activity file as you downloaded it, or a file of your own. You say what each column and each kind of line is; the app suggests, but money moves only when you say so, and a saved layout remembers your choices for the next file. Dividends, interest and reinvestments start as Skip (they're already in your balances), transfers between your accounts are paired, and nothing is added until you see the list, with lines already in the app left out. Undo and remap afterwards. Export CSV on the Transactions tab saves what the tab shows, or all of it, and Import CSV reads it back. New types Dividend, Interest and Reinvestment, and an Account filter. One set of words for money moving everywhere: Money in, Money out, Between accounts, Trade and Income. Grey text is a little darker, for easier reading.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
ea0f3f96f3e74cb145e75d737511df9af2a3140595929583a099ed86340f6172  index.html
dada8a11c469efa6f2fe51fddaae4cb6d4d5600e7b66bb6bea11638e381fbad3  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.6.1 · Holdings, visual enhancement and Export CSV

- **In the app since:** 2026-12-11
- **Published:** 2026-12-11 (tag `v1.6.1`)
- **MIT from:** 2028-12-11

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 555,546 | `1a36be4fc4795719332eda6b3dec311ec1102e7a538a543f99530abf78301e1d` |
| `sw.js` | 732 | `20c51181550da4139ee2372b2f920df8d9af40f0861f04c122da19e439e51b16` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: Holdings reads more calmly on a wider screen: the columns line up from one account to the next and are as wide as their numbers, so balances, big amounts and fractional shares always show whole; the edit boxes show when you point at a row. A cost basis to check has its ! right before the number. Export CSV, next to Import CSV, saves your holdings for the accounts you choose as a spreadsheet file for Excel, Google Sheets or Numbers, and Import CSV reads it back; the file is not encrypted. Next to Refresh prices, the bar says how old your prices are. Importing a file into an app with no accounts yet (or over the sample) can create its accounts, with their tax types, in one step. Buttons, links and marks are easier to read in the dark theme.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
1a36be4fc4795719332eda6b3dec311ec1102e7a538a543f99530abf78301e1d  index.html
20c51181550da4139ee2372b2f920df8d9af40f0861f04c122da19e439e51b16  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.6 · Import from your broker

- **In the app since:** 2026-12-07
- **Published:** 2026-12-07 (tag `v1.6`)
- **MIT from:** 2028-12-07

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 535,908 | `de703237bc42e7f5142b9bd364ac37cd360b3bac21b9409dcbc387948e857eb5` |
| `sw.js` | 730 | `99d661982da5c7d3875dbaeee39f8cc098f2b96f0298cdf6967b867500d74fa9` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: Import a positions file as you downloaded it from your broker: you say what each column is and which of your accounts each account number belongs to, or create the account right there; a file with a section for each account asks an account for each section. Lines the app can't use are skipped and listed with their line number. Nothing changes until you agree: first the differences (or "Your holdings match the file"), then Check your securities for new tickers, and Undo and remap puts everything back. The app remembers each file's layout (in Setup, Saved import layouts), so the next download goes straight to the differences. Get started replaces the setup questions: import a positions file, enter your accounts and shares yourself, or connect your cloud.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
de703237bc42e7f5142b9bd364ac37cd360b3bac21b9409dcbc387948e857eb5  index.html
99d661982da5c7d3875dbaeee39f8cc098f2b96f0298cdf6967b867500d74fa9  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.5.1 · Your targets and accounts

- **In the app since:** 2026-11-29
- **Published:** 2026-11-29 (tag `v1.5.1`)
- **MIT from:** 2028-11-29

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 465,670 | `71ee534511a821c8cb93f29c24c3eb7b96e1cde1e02c5ccbd2e30c72b75154c0` |
| `sw.js` | 732 | `4ce46e6b6a150bd038acb33096251615da1b025b73d20a1417af46b548d184fd` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: Compare your return in Performance with “Your targets”, a benchmark built from your own target allocation, one fund per type, keeping each year's plan; choose its funds in Setup, Benchmarks. Accounts are grouped by tax bucket in Setup and on the Dashboard, in your own order: move them with the arrows, or Sort A–Z; that order is used on every tab. Insights says when your targets don't add up to 100%. If the app ever can't open your data, it now says so instead of showing a blank page, and offers a copy of your data to download. A blank box in Insights settings counts as 0.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
71ee534511a821c8cb93f29c24c3eb7b96e1cde1e02c5ccbd2e30c72b75154c0  index.html
4ce46e6b6a150bd038acb33096251615da1b025b73d20a1417af46b548d184fd  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.5 · Targets by type

- **In the app since:** 2026-11-28
- **Published:** 2026-11-28 (tag `v1.5`)
- **MIT from:** 2028-11-28

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 439,314 | `20dcb5d7c11c9feb8bc2036de09affe7feb946ea220bd14856d24c3e516d243d` |
| `sw.js` | 730 | `b0fad1b99ff364ddbeeb36f72471aad653fb6fab789b08089a67b4ad65102d2d` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: Set your target allocation by type (Equities, Fixed Income, Cash & Reserves, Other) or by asset class. The choice is saved with your data, so every device measures drift the same way. Asset classes and Target allocation are now one Setup section, Asset allocation: your classes grouped under their type, with your targets, and Use types only to keep one class per type. New Insights settings choose how far off target counts, and when the notes on cash in retirement accounts and losses you could harvest show; each note now says what it is showing. A target must be from 0 to 100%.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
20dcb5d7c11c9feb8bc2036de09affe7feb946ea220bd14856d24c3e516d243d  index.html
b0fad1b99ff364ddbeeb36f72471aad653fb6fab789b08089a67b4ad65102d2d  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.4.3 · Passkey unlock

- **In the app since:** 2026-11-26
- **Published:** 2026-11-26 (tag `v1.4.3`)
- **MIT from:** 2028-11-26

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 417,415 | `f00ec9b49017848cdb9aee1f7ae52878121a493cbaa4cb441be27404b2df5dae` |
| `sw.js` | 732 | `e6ca37bb9605f53b71f9166d6aa38fe5662f97d49594814afdfd9f2efcad60e5` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: Unlock with a passkey instead of typing your password: turn it on in Setup, Password protection (your password and recovery code still work as well). A Lock button at the top locks the app at once. Welcome back: an optional screen when the app opens, with your total, what changed since you last opened, and shortcuts (Setup, Appearance). Erase data on this device now starts over completely on this device: it removes your portfolio, your password and passkey unlock, and the copy in your cloud is not affected. Importing a backup that has a password keeps that password. Sync automatically remembers when you turn it off.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
f00ec9b49017848cdb9aee1f7ae52878121a493cbaa4cb441be27404b2df5dae  index.html
e6ca37bb9605f53b71f9166d6aa38fe5662f97d49594814afdfd9f2efcad60e5  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.4.2 · New recovery code replaces the key

- **In the app since:** 2026-11-25
- **Published:** 2026-11-25 (tag `v1.4.2`)
- **MIT from:** 2028-11-25

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 387,165 | `4a7f0d7840d48d1b0afd268c5fc54195fc53731f035b92138636ab0dc57922a7` |
| `sw.js` | 732 | `41db9e0014f86a719281c628a886dd8cf6c9085edba3bce5fb07df78b810060a` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: A new recovery code now also changes the encryption key, so the old code no longer opens your newer copies (older dated copies and exported backups still open with the code they were saved with). Changing or removing your password now asks for your current password, or your recovery code. The Cloud sync card says when the file in your cloud can't be read, and its "Review changes" button opens the box that asks which copy to use. Fewer boxes when syncing: one box when another device made a new recovery code, and none when you reconnect to this device's own last copy. Open QW Portfolio once on each of your devices, so they all have this update.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
4a7f0d7840d48d1b0afd268c5fc54195fc53731f035b92138636ab0dc57922a7  index.html
41db9e0014f86a719281c628a886dd8cf6c9085edba3bce5fb07df78b810060a  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.4.1 · Cloud sync fixes

- **In the app since:** 2026-11-22
- **Published:** 2026-11-22 (tag `v1.4.1`)
- **MIT from:** 2028-11-22

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 366,810 | `b3454e4f4953ec94e32d2a1dc4dd96d493065452dbc4e091dd4d213695205288` |
| `sw.js` | 732 | `ec6a16ac34aff83896b999e2e101dba2c677d3f2f663bb8f40535d4e4c11167a` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: Cloud sync fixes. When two devices change your data at about the same time, when a device that has never synced uses the cloud copy, or when a copy was started over in the cloud, nothing is lost: the other copy, or this device's own data, is kept as a dated file. Dropbox and OneDrive now refuse to overwrite a copy that changed since it was read, and Google Drive keeps a single main file. A cloud file this version can't read, or one made by a newer version, is never replaced without keeping it. When both devices have changes, one box asks which copy to use. Open QW Portfolio once on each of your devices, so they all have this update.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
b3454e4f4953ec94e32d2a1dc4dd96d493065452dbc4e091dd4d213695205288  index.html
ec6a16ac34aff83896b999e2e101dba2c677d3f2f663bb8f40535d4e4c11167a  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.4 · Cloud sync

- **In the app since:** 2026-11-20
- **Published:** 2026-11-20 (tag `v1.4`)
- **MIT from:** 2028-11-20

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 359,251 | `3eece37875d438a0f6f775ba0c8e3706ad871444f7dd746a3caa77127a334bf3` |
| `sw.js` | 730 | `009801a417d87ce098144ce5a0fd9fd17f713025958a2bb1fd57239e82c452d4` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: Cloud sync: the same data on your phone and computer through your own Google Drive, Dropbox or OneDrive. Your data is encrypted on the device before it is uploaded; changes sync by themselves; when your data was changed on another device the app asks which copy to keep, and the copy you don't choose is kept as a dated file. One password and one recovery code for all your devices. Restore from your cloud. Lock the app when you leave it. A show/hide button on password and code boxes. Questions and messages now appear in the app's own dialogs.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
3eece37875d438a0f6f775ba0c8e3706ad871444f7dd746a3caa77127a334bf3  index.html
009801a417d87ce098144ce5a0fd9fd17f713025958a2bb1fd57239e82c452d4  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.3.2 · Terms of use

- **In the app since:** 2026-11-13
- **Published:** 2026-11-13 (tag `v1.3.2`)
- **MIT from:** 2028-11-13

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 289,067 | `c0dad4c78ec5c546f662929bee90c1dcf64047751a8b39d5c3811f647bed182e` |
| `sw.js` | 732 | `47cde721d17fec7601992082993f973ac18cb40ec1c7296980b0f06b654da5bb` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: About now includes the terms of use (QW Portfolio is for tracking only, not financial, tax or legal advice), the official address, the trademark line and the version number. QW Portfolio™ in the header, Welcome screen and About.

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
c0dad4c78ec5c546f662929bee90c1dcf64047751a8b39d5c3811f647bed182e  index.html
47cde721d17fec7601992082993f973ac18cb40ec1c7296980b0f06b654da5bb  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## v1.3.1 · Dashboard Insights

- **In the app since:** 2026-11-11
- **Published:** 2026-11-13 (tag `v1.3.1`)
- **MIT from:** 2028-11-13

| File | Bytes | SHA-256 |
|---|---:|---|
| `index.html` | 287,776 | `d560c30f14d43155f2fb28e4760dbc365170aa7be873123aafe0f3b898bff153` |
| `sw.js` | 732 | `c38f7fdab7b680d2174a77015d752e64de9e45c32bad78e14ef27ff133487033` |
| `manifest.webmanifest` | 672 | `0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76` |
| `icon.svg` | 8,071 | `5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f` |

What's new: Insights replaces Check-up on the Dashboard (Your investments and Your data, each problem with a button to fix it), including where to trade when an asset class is off target and losses you could harvest in taxable accounts (light versions; general guidance, not tax advice).

For `sha256sum -c` (Linux) or `shasum -a 256 -c` (Mac), save these lines as `SHA256SUMS` next to the files:

```
d560c30f14d43155f2fb28e4760dbc365170aa7be873123aafe0f3b898bff153  index.html
c38f7fdab7b680d2174a77015d752e64de9e45c32bad78e14ef27ff133487033  sw.js
0d12f48762c52a7007a8bfa241bedced5f020f8406548c2fbea5f94bb29f5a76  manifest.webmanifest
5f6d0989b2c18cca22efcc8dac935a94b07d1d7c2b2891eafb0040b38e10085f  icon.svg
```

## Earlier versions

Versions 1.0 to 1.3 (October and November 2026) were in the app before this repository existed and are not published here.
