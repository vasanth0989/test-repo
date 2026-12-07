# Wire Payment Initiation 1.0: what changed and what is open

Files:

| File | What it is |
|---|---|
| `bank-wire-rail-ii-api.yaml` | The OpenAPI 3.0.3 definition: 8 operations, 37 schemas |
| `post-field-validation-and-error-mapping.md` | Every field of the POST by wire type, the validation steps and rules, the error codes |
| this file | The changes against the earlier definition and against the hand-over contract draft, and the open points |

Only `initiateWirePayment` (the POST) changed in substance. The other seven operations are as they were, apart from the three changes that apply to every operation (section 3).

## 1. Changes to the POST

| # | Earlier definition | Now | Why |
|---|---|---|---|
| 1 | Body: `paymentLifecycleId`, `exchangeObjectId`, `sagaType`, `sagaStartTimestamp` and `exchangeObject` at the top level | Body: one `payment` block with `exchangeObjectId`, `paymentLifecycleId`, `sagaType`, `sagaStageCompletedName`, `sagaStartTimestamp`, `exchangeObject`, `addendum` | The names and nesting of the Payment Exchange domain payload: stored, mapped and returned without renaming |
| 2 | `sagaStartTimestamp` required at the top level | Required inside `payment` | Unchanged in meaning: it becomes the creation time of the `pain.001` |
| 3 | No stage | `sagaStageCompletedName`, required, `CLEARINGDATE` | The wire rail takes a wire only at the expected stage |
| 4 | One saga type | `WIRE-OUTBOUND-GPN`, `WIRE-OUTBOUND-CORP`, `WIRE-OUTBOUND-DRAWDOWN` | One shape of exchange object per kind of wire |
| 5 | One shape of wire | Three: GPN, Corporate, drawdown, chosen by `sagaType` | Drawdowns need the payer bank and other payment type codes; GPN and Corporate can now change separately |
| 6 | Addendum applied by the caller before the call | `addendum` in the request, optional, 29 listed override keys; the wire rail applies them | The exchange object cannot be changed inside Payment Exchange once it is fixed |
| 7 | Duplicate check on `exchangeObject.clientTransactionId`; `200` for a repeat of a wire that is already final; `409` for the same identifier with different content | The duplicate-check key is `exchangeObjectId`; a repeat gets the first answer again; no `200`, no `409` on the POST | The hand-over contract |
| 8 | `202` with `wireTransactionId` and a `Location` header | `202` with `exchangeObjectId`, `receivedAt`, `requestId`, `wireTransactionId`; no `Location` | The hand-over contract; `wireTransactionId` kept because the processing operations need it |
| 9 | Refusals: `400` only | `400` for a broken request, `422` for a wire that is well formed but cannot be taken | The hand-over contract separates the two |
| 10 | Error `id` as numbers (`400`, `101`, `102`, `103`) | Named codes; four `REFUSED_` codes on the POST | Payment Exchange stops or retries by the code |
| 11 | `errorDetails` entries with `id` and `developerText` | Each entry also has `field`, the path of the property | So a finding can be acted on without reading text |
| 12 | Conditional rules as prose in descriptions | Rules R01 to R09 and M01, M02, numbered, in the operation description and on each field they touch | They cannot be stated in OpenAPI 3.0; a validation class in the service checks them |
| 13 | Amounts: minimum 0.01 | Minimum 0; "greater than zero" moved to rule R01 | A wire instructed by exchange rate may carry a transaction amount of zero |
| 14 | `initiatingParty`, `ultimateDebtor`, `ultimateCreditor` accepted `accountNumber` and `accountIdType` | Not accepted on those three | The mapping has no account for them |
| 15 | `payerBank` accepted on every wire | Drawdowns only, and required there | The mapping |
| 16 | `instructionId`, `swiftEndToEndTransactionReference` accepted | Removed | Not part of the registered exchange object shapes |
| 17 | Unknown properties refused everywhere | Refused inside `exchangeObject`; ignored in the `payment` block | Both sides ignore unknown fields of the block, so a new field does not break the other side |

## 2. Where the definition goes beyond the hand-over contract draft

The draft from the Payment Exchange side was the starting point for the POST. These are the places where this definition says more or something different.

| # | Draft | This definition | Why |
|---|---|---|---|
| 1 | Shapes of the exchange object as `anyOf` | `oneOf` with `sagaType` as discriminator | Exactly one shape applies; the generator produces one class per shape. The JSON on the wire is the same |
| 2 | Few lengths and patterns | Length, pattern or value list on every field, from the mapping | The request validation is generated from the definition |
| 3 | Examples with `chargedTo` values `OUR`, `SHA` | `DEBT`, `CRED`, `SHAR`, `SLEV` | The values the `pain.001` mapping accepts |
| 4 | An example whose addendum names a bank the wire does not carry | Rule R08: such a key is kept and not applied | Otherwise a harmless extra key would refuse a wire |
| 5 | Nothing on the state after the override keys | Rule R09: the result must still be valid | An override can remove what an address needs |
| 6 | Three refusal codes | A fourth, `REFUSED_SAGA_STAGE_UNEXPECTED` | The stage gate needs its own code |
| 7 | `202` with three fields | A fourth, `wireTransactionId` | Section 1, row 8 |
| 8 | A top-level code only | `errorDetails` with a code per finding | Several findings are returned at once |
| 9 | A placeholder asset id in the path | The registered path | |
| 10 | No mapping preconditions | M01, M02, answered with `422 REFUSED_DATA_NOT_REPRESENTABLE` | Nothing accepted should fail later in the mapping |

## 3. Changes that apply to every operation

| # | Earlier | Now |
|---|---|---|
| 1 | Header `Client-Session-Id` and an API-key security scheme | Optional header `Client-Correlation-Id` (UUID) and a bearer access token from the gateway |
| 2 | Error `id` as numbers | Named codes: `REQUEST_INVALID`, `UNAUTHORIZED`, `FORBIDDEN`, `NOT_FOUND`, `CONFLICT`, `INTERNAL_SERVER_ERROR`, `SERVICE_UNAVAILABLE` |
| 3 | `401`, `403` not retryable | Retryable: only a `REFUSED_` code is final for the caller |

The status read by `getWirePayment` now also returns `exchangeObjectId` and `paymentLifecycleId`.

## 4. Open points

Each point states the rule as the definition has it today, the question to settle, and a suggested answer. Section 4.1 lists the rules in full so this section can be read on its own.

### 4.1 The rules the points refer to

Validation runs in four steps: 1 the saga gate, 2 the definition (required, type, length, pattern, value list), 3 the rules between fields, 4 the mapping preconditions. Steps 3 and 4 run on the exchange object after the override keys of the addendum are applied.

| Rule | Step | Applies to | What it says | Answer when broken |
|---|---|---|---|---|
| R01 | 3 | `exchangeObject` | Either `transactionAmount` greater than zero together with `currencyCode`, or `exchangeRate.instructedAmount` greater than zero together with `exchangeRate.foreignExchangeCurrencyCode` | `400 REFUSED_SCHEMA_INVALID`, finding `RULE_AMOUNT_OR_EXCHANGE_RATE` |
| R02 | 3 | every bank that is sent | The bank has `swiftBankIdentifierCode`, or `bankSystemIdentifier` together with `bankCode` | `400`, `RULE_BANK_IDENTIFIER` |
| R03 | 3 | every bank that is sent | When `bankSystemIdentifier` is `USABA`, `bankCode` is exactly nine digits | `400`, `RULE_BANK_CODE_USABA` |
| R04 | 3 | `payer`, `payee` | The party has at least one of: `accountNumber` with `accountIdType`; `identificationNumber` with `identificationNumberType`; `organizationIdentificationNumber` with `organizationIdentificationNumberType`; `bankIdentifierCode` | `400`, `RULE_PARTY_IDENTIFIER` |
| R05 | 3 | `payer`, `payee` | `accountNumber` and `accountIdType` are sent together or not at all | `400`, `RULE_ACCOUNT_NUMBER_TYPE_PAIR` |
| R06 | 3 | `payer`, `payee` | An identification number is sent with its type, and a type with its number | `400`, `RULE_IDENTIFICATION_TYPE_PAIR` |
| R07 | 3 | all five parties | `identificationNumber` and `organizationIdentificationNumber` are never sent together | `400`, `RULE_PARTY_IDENTIFICATION_EXCLUSIVE` |
| R08 | 3 | `addendum` | An override key is applied only when its bank is present in the exchange object. A key for a bank that is not sent is kept, not applied, and returned unchanged | Not a refusal |
| R09 | 3 | `addendum` | After the override keys are applied, the exchange object must still pass step 2 and R01 to R07 | `400`, `RULE_ADDENDUM_RESULT_INVALID` |
| M01 | 4 | `payment` | A value date is present: `addendum.valueDate`, or else `exchangeObject.valueDate` | `422 REFUSED_DATA_NOT_REPRESENTABLE`, finding `MESSAGE_VALUE_DATE_MISSING` |
| M02 | 4 | `payer`, `payee` | Each carries an `accountNumber` and an `accountName` | `422`, `MESSAGE_PARTY_ACCOUNT_MISSING` |

### 4.2 The points

| # | Point | What the definition does today | Question to settle | Suggested answer, and what changes otherwise |
|---|---|---|---|---|
| 1 | Duplicate-check key | The key is `payment.exchangeObjectId` (64 lower-case hexadecimal characters). The same value again returns the first answer: the first `202` with the same `receivedAt`, `requestId` and `wireTransactionId`, or the first refusal. No `Idempotency-Key`, no `409`. The addendum is not part of the key, so the same `exchangeObjectId` with a different addendum also gets the first answer | Is `exchangeObjectId` confirmed as the only key? Can a replay carry a different addendum, for example a later value date, under the same `exchangeObjectId`? | Confirm the key. A replay of an accepted wire keeps the first addendum. If a replay must be able to bring a new addendum, the key has to cover the addendum as well |
| 2 | A payer or payee without an account number | R04 accepts a party identified by an identification number or a BIC alone. M02 then refuses it, because the `pain.001` mapping needs an account number and a name on both. Such a wire passes step 3 and is refused in step 4 with `422` | Does any wire carry a payer or payee without an account number, for example a bank as payee identified by its BIC? | If no: R04 becomes "`accountNumber` with `accountIdType` is required" and the wire is refused earlier with `400`; M02 keeps only the name. If yes: M02 is dropped and the mapping is changed to build the party from the other identifier |
| 3 | Length of `accountNumber` | Text of 1 to 35 characters, no pattern, always a token. The `pain.001` allows 34 characters for the clear number. The clear number is not known at the POST | Can a token be longer than the clear number it stands for? Where is the token resolved? | Keep 1 to 35 at the POST. The 34-character check runs where the token is resolved; a wire that fails there was already accepted and is reported as rejected by the rail |
| 4 | Override key for a bank the wire does not carry | R08: the key is kept, not applied and returned unchanged; the wire is accepted. Example: `firstIntermediaryBank.bankName` in the addendum and no `firstIntermediaryBank` in the exchange object | Should such a key be ignored, or is it a sign of a fault that should refuse the wire? | Ignore it, as today. Refusing would add a finding `RULE_ADDENDUM_BANK_MISSING` under `400` and stop wires for a harmless extra key |
| 5 | Address form | Every address, on a party or a bank, requires `city` and `countryCode`. Everything else is optional, and address lines (`addressLine1`, `addressLine2`) may be sent together with the structured fields (`streetName`, `buildingNumber` and so on). There is no rule per network. The override keys cover `addressLine1`, `addressLine2`, `city`, `stateCode`, `postalCode`, `countryCode` only | Does one network refuse address lines? Does the payment engine accept lines and structured fields on one address? Is town and country alone enough for the travel rule? | No change until the payment engine's owner answers. Then, if needed: a rule per network ("no address lines when ..."), and override keys for the structured fields |
| 6 | Corporate wires in a foreign currency | R01 accepts a wire that has only `exchangeRate.instructedAmount` and `exchangeRate.foreignExchangeCurrencyCode`; `transactionAmount` may be absent or zero. When `transactionAmount` is greater than zero, `currencyCode` is required | Do these wires always carry `transactionAmount` and `currencyCode` as well as the exchange rate? | Keep R01. If both are always sent, R01 can require amount and currency on every wire and treat the exchange rate as an addition |
| 7 | Stage name | `sagaStageCompletedName` must be exactly `CLEARINGDATE`. Any other value is refused in step 1 with `422 REFUSED_SAGA_STAGE_UNEXPECTED` | Is `CLEARINGDATE` the final name of the stage after which a wire is handed over? Can a wire be handed over from more than one stage? | Keep the one value. A second value is added to the list without breaking anyone |
| 8 | What the wire rail sends back with the outcome | The POST stores the `payment` block as received, the addendum with all its keys included. As defined today, the outcome notification returns the whole block with the override keys applied to the exchange object. Payment Exchange has said the addendum need not come back. Under discussion is a lighter arrangement, "pause and release": Payment Exchange pauses the payment when it hands the wire over (an event such as `WIRECLEARING.PAUSE`) and keeps the payload itself; when the wire rail has finished, the pause is released through the Kharon API (`/enterprise/payment-processing/payments/{paymentId}/acknowledge-event`) with the new status. The wire rail then sends back only the identifiers it was given (`exchangeObjectId` and `paymentLifecycleId`) and a status: no exchange object and no addendum. What each arrangement costs: when the whole block comes back, the returned object is no longer the one that was sealed, so Payment Exchange computes a second `exchangeObjectId` for it and ties the two with `paymentLifecycleId`. One payment then has two identifiers, with the events before the wire rail under the first and the events after it under the second, and Payment Exchange relies on the wire rail having applied the override keys correctly. With pause and release no changed exchange object comes back, so there is one `exchangeObjectId` from start to end; the overridden values then exist only in the addendum | (a) Is pause and release chosen? (b) Who calls the release: the wire rail directly, or Payment Exchange's own notification endpoint on its behalf? (c) Which identifier is `paymentId`, and does the POST already carry it? (d) What goes with the release: the status, the rejection reason, the end-to-end reference, an updated addendum? (e) Unchanged by this: does the POST carry the full addendum or only the fields to override? (f) How do the stages after the wire rail see the values that were overridden? The exchange object in Payment Exchange stays as it was, so the overrides exist only in the addendum that travels with each event. Does every later stage and every consumer that needs the wire as it was sent apply the addendum itself, by the same rules as the wire rail? And do values only the wire rail knows (outcome time, end-to-end reference, rejection reason) enter the addendum at the release? (g) The question that decides between the two: does any stage after the wire rail, or any consumer of its events, need the values as the wire was sent inside the exchange object itself? That is the only thing the return of the whole block gives. | The POST stays as it is in every case: the wire rail still needs the exchange object and the addendum to build its message. Suggested: the wire rail keeps calling one notification endpoint owned by Payment Exchange, with the identifiers and the outcome only, and Payment Exchange releases the pause behind it. The wire rail then does not depend on the Kharon API. If the wire rail must call the release itself, the POST may need `paymentId` as a new field. On (g): if nobody needs the values inside the object, choose pause and release; the outcome notification of the definition then shrinks to the identifiers and the outcome |
| 9 | `paymentType` on drawdowns | GPN and Corporate: one of `NOS`, `FRB`. Drawdown: 1 to 35 letters, no value list | Which values do drawdowns send? | Replace the pattern with the value list once it is known |
| 10 | Error `id` and the HTTP status | `id` is a named text code (`REFUSED_SCHEMA_INVALID`, `UNAUTHORIZED` and so on). The standard error structure allows an integer or a text. Payment Exchange stops or retries by this code | Does the API standards review require `id` to equal the HTTP status? | Keep the names. If the review insists on numbers, the named code moves to a second field and the hand-over contract has to name that field |
| 11 | The name `receivedAt` | The `202` returns `receivedAt`, the name the hand-over contract uses. The other timestamps of the contract end in `Timestamp` (`sagaStartTimestamp`, `railOutcomeTimestamp`), and the standards review has asked for that ending on timestamp fields before | Rename now, on both sides, or keep it and ask for an exception? | Rename to `receivedTimestamp` now, while neither side has built against it. Later it is a breaking change |
| 12 | Where the UETR comes from | No field of the exchange object carries a UETR, and the two fields that could (`instructionId`, `swiftEndToEndTransactionReference`) are no longer accepted because the registered shapes do not have them. The payment engine does not require a UETR. The `pain.001` mapping can run with the UETR required or not required; when required it reads it from `swiftEndToEndTransactionReference`. The outcome notification has a field `uniqueEndToEndTransactionReference` | Who creates the UETR: the sender, in a field of the exchange object, or the wire rail when it stores the wire? What goes into `uniqueEndToEndTransactionReference` until then? | Run the mapping with the UETR not required until this is decided. Then either one field is added to all three shapes, or the wire rail creates one UUID per stored wire and returns it on the notification |
| 13 | Anchored patterns | Every pattern is written with `^` and `$`, so the whole value must match. The registered shapes write the same patterns without anchors, where a validator that searches would accept a value that only contains a match | Does Payment Exchange validate with the unanchored patterns before it calls? | Keep the anchors. A value with a character outside the set would pass there and be refused here with `400`; aligning the registered shapes removes that difference |
| 14 | Repeats and replays when the wire rail does not answer | Any answer that is not one of the four `REFUSED_` codes, and any time-out, counts as temporary (`isRetryable` true). The same `exchangeObjectId` sent again returns the first answer, so a repeat can never store a wire twice. The hand-over contract says Payment Exchange repeats the call a few times straight away; if `WIRERAIL` has still not been published within the time allowed for the stage, the previous event is published again and the call is made anew, up to the replay limit of the stage; after the last replay the payment is parked as `WIRERAIL.SNAG` until an operator replays it | (a) How many immediate repeats does the caller make, and how far apart? (b) What replay limit and replay time will the `WIRERAIL` stage have for the three saga types? Limit times time is how long a wire waits before it is parked. (c) Who is told when wires are parked, and who replays them once the wire rail is back? | Nothing changes in the definition. Suggested: set limit times time longer than the longest planned outage of the wire rail, so a deployment or a restart never parks a wire; keep the immediate repeats few and short |

## 5. What was checked

- The definition parses, and the OpenAPI Generator (the `spring` generator the service uses) produces models and interfaces from it that compile.
- All 217 examples in the definition are valid against their own schemas.
- Each of the three request examples matches exactly one of the three shapes.
- 27 accept and refuse cases behave as the mapping document says, for example a GPN wire with a payer bank is refused and a drawdown without one is refused.

Not done:

- The service project is not changed: it still implements the earlier definition. The validation class for steps 1, 3 and 4 is to be built.
- The definition has not been through the API standards review and has not been reviewed by Payment Exchange.
- It has not been opened in Swagger Editor.
