# Wire Payment Initiation: what changed in the definition, and what is still open

The definition is `bank-wire-rail-ii-api.yaml` (OpenAPI 3.0.3, 8 operations, 28 schemas).

## 1. The three big changes

| | Before | Now |
|---|---|---|
| Request body | The whole payment object: 36 schemas, with card, ACH, RTP, return, letter and clearing-event fields | Only what a wire carries: the fields of the request-to-payment-object mapping for wires, plus the bank of the payer, the instruction id and the UETR |
| Envelope | The payment object alone | `paymentLifecycleId`, `exchangeObjectId`, `sagaType`, `sagaStartTimestamp`, and the payment object as `exchangeObject` |
| Operations | One: initiate | Eight: initiate, read status, acquire lease, record outcome, mark reported, request dispatch, record a path check, set a breaker |

Anything not listed is rejected (`additionalProperties: false` on every request schema).

## 2. Mandatory, optional and conditional

Required in the payment object: `clientTransactionId`, `endToEndId`, `paymentTypeCode`, `paymentType`, `payer` (with `accountName`), `payee` (with `address`), `payeeBank`, `optionalHeaderInfo.senderMemberId`. In every address: `city` and `countryCode`.

Optional: `valueDate`, `chargedTo`, `initiatingParty`, `ultimateDebtor`, `ultimateCreditor`, the intermediary banks, `bankToBank`, `remitterInfo`, `supplementaryData`, `domesticPayment.relatedReference`. An initiating or ultimate party, when sent, needs `accountName` and `address`.

Conditional, described in the definition and checked in code:

- `transactionAmount` (greater than zero) with `currencyCode`, or `exchangeRate.instructedAmount` with `foreignExchangeCurrencyCode`.
- A bank needs a BIC, or a clearing system with a code; a `USABA` code has nine digits.
- A party has a person identification or an organization identification, never both, each with its type.
- `payer` and `payee` need an account number with its type, unless an identification or a BIC is given.

Compared with the earlier definition, `currencyCode`, `transactionAmount`, `valueDate` and `initiatingParty` are no longer always required, and `paymentType` and `optionalHeaderInfo.senderMemberId` are. That follows the mapping.

## 3. Review comments: what was done

| Comment | Done |
|---|---|
| Title must not contain "API" and should say the business purpose | Title and first tag are "Wire Payment Initiation" |
| Two message versions named (`.05` and `.11`) | Only `pain.001.001.11` is named |
| Path says "update status", text says "initiate"; summary too long; no `operationId` | Path `/wire-payments`, short summary, detail in the description, `operationId` on all eight |
| Request `application/json`, responses `application/json;v=1` | `application/json;v=1` everywhere |
| `Location` on a 200 has no meaning | Initiate answers `202` with `Location` to the status of the wire |
| 500 and 503 must say whether a retry is safe | Said on both; 503 has `Retry-After` |
| No schema declares `type: object` | Every schema does |
| `domesticPayment` and `internationalPayment` both required | Neither is required. `internationalPayment` is gone; `domesticPayment` is optional. No `oneOf` is needed |
| `relatedReference` has a pasted description; `DomesticPayment` has none | Both rewritten |
| Bounded values without `enum` | `paymentTypeCode`, `paymentType`, `chargedTo`, the clearing systems, both identification types, and every status and decision have one |
| Dates without `format` | `valueDate` is `date`; every timestamp is `date-time` with an RFC 3339 note |
| No examples | Every property has one; initiate has a full request example |
| Amounts are strings in some places, numbers in others | `transactionAmount` and `instructedAmount` are numbers with bounds. `contractedDebitAmount` stays a string because the payment object holds it as one |
| Unqualified names, abbreviations, "Info" and "Data" in names, nesting, most typo and rename comments | The fields they name are no longer in the definition (card, ACH, clearing events, returns, letters, channel context) |

Three comments were answered differently, on purpose:

1. **`Idempotency-Key` header: not added.** The wire is already idempotent on `clientTransactionId`: the same wire again returns the first answer, the same id with other content is a `409`. The definition says so on the operation. A second key would be a second identity that can disagree with the first.
2. **`currencyCode` as an enum of six currencies: a pattern instead.** Three capital letters. A list of six would reject valid wires.
3. **Renames inside the payment object (`serviceLevelCd`, `supplementaryData`, `remitterInfo`, `optionalHeaderInfo`, `sorId`, a flat address): not done.** The payment object keeps the names Payment Exchange uses, so the same object goes to the mapping library and back with the status unchanged. Renaming would need a translation in both directions. The description of the schema says this. If the review insists, the renames are a decision for the owners of the payment object, not for this definition.

One addition to the error structure: an optional `errorDetails` list, one entry per finding with the property and the rule. It should be checked against the common error structure before registration.

## 4. Open points

1. **Drawdowns.** `paymentTypeCode` allows `CTRC`, `BTRC`, `DRC` and `DRB`. Only the first two are in the wire mapping today. The definition does not yet reflect the drawdown and corporate mappings or their extra rules (the payer's bank).
2. **Character sets.** The patterns for names, references and free text are to be confirmed against the payment object schema for outbound wires, character by character. Address lines and bank names carry a length only until their pattern is copied from that schema.
3. **`sagaType`, `paymentLifecycleId`, `exchangeObjectId`:** length only; the exact formats are not known.
4. **The identifier of a wire.** The definition returns a `wireTransactionId` (a UUID) and uses it in every path. Whether that is the UETR, and who creates the UETR, is still to be decided.
5. **The six internal operations** follow the design proposal and have not been reviewed: names, answer codes, the lease refusal reasons and the breaker fields.
6. **`201` or `202`.** The earlier definition answered `201`. This one answers `202`, because the wire is stored and sent later.
7. **OpenAPI version.** 3.0.3, as before. The rules between properties are in words for that reason.

## 5. What was checked

- The definition goes through the code generator without a warning that stops it.
- The project builds and its 14 tests pass: a valid wire, a missing required property, a pattern breach, an amount out of bounds, an unknown property, an unknown code, the amount rule, the bank rule, the missing header, the same wire twice, a changed wire, a wire from lease to reported, an unknown wire, the breaker operations.
- Not checked: the build on the company network with Artifactory, the registration review, and a call from Postman itself (the tests call the running application over HTTP in the same way).
