# FIS UAPI mapping document: what it is and what our analysis found

## 1. In short

- FIS sent a mapping workbook and two sample requests. Together they describe the request the Discover channels must send to OPF through the UAPI once the flat files stop: one for a customer transfer (CTR) and one for a customer drawdown (DRC).
- The workbook is built from what OPF does with the flat file today. Every value OPF used to fill in by itself now has to come from the caller.
- Our mapper already produces the right message type and most of the structure. It differs in **who is named as debtor and creditor**, in **where three blocks sit**, and in a handful of fixed values.
- We compared the document field by field with our mapper. Result: 57 fields compared: 14 the same, 15 different, 20 to confirm, 8 that only one side has.
- 57 questions go back to FIS, 31 of them needed before we build. They are in `fis-mapping-open-questions.md` and in the workbook `fis-mapping-open-questions.xlsx`.

## 2. What FIS sent

| Item | What it holds |
|---|---|
| Read_Me_First tab | The colour legend and the conventions for customer transfers and drawdowns |
| FIS - HWI_UAPI_Mapping tab | 546 rows: every field of the request with its JSON path, requirement, expected usage, format, sample values and the path inside OPF |
| Error Codes tab | 24 error sub codes: 13 for the message header, 4 for supplementary data, 4 for counts, 3 generic |
| HTTP Status Codes tab | Eight statuses with the retry policy for each |
| UEAPI Request Validation tab | Four example answers: structural refusal, business-rule refusal, refusal by the engine, engine down |
| Sample customer transfer request | A complete JSON request with local instrument CTR |
| Sample customer drawdown request | A complete JSON request with local instrument DRC |

How to read the mapping tab:

| Colour | Meaning | What it means for us |
|---|---|---|
| Blue text | The channel sent this value in the flat file | We must send it |
| Purple text | OPF filled this value in for flat-file payments | We must now send it |
| Peach | Custom mapping for Discover | Optional; meaning still to be explained |
| Light blue row | Not in FIS's product mapping, but the schema allows it | Optional |
| Black text, usage "Yes" | Available, not used by the flat-file channels | Optional (to be confirmed) |
| Greyed sample columns | Book transfer, tax and international samples | Out of scope |

Of the 546 rows, 68 are in blue and 12 in purple. Those 80 rows are the core of the request we have to build.

## 3. The request, block by block

| Block | What FIS expects |
|---|---|
| HTTP headers | `uuid` new on every attempt; `Idempotency-Key` the same when a payment is resent; `organization-id` fixed to `DFS` in UAT and production |
| Message header | Who sends: the channel identifier (ACSS, EPP, PULSE, SCIFI, WP) and core bank `DFS`. Who receives: `OPF`, `DFS` and the end point `EC_` plus the channel. A message identifier that is a UUID without dashes. Message type `pain.001.001.11`. Fixed market practice values. Creation time |
| Group header | Channel unique id, creation time, number of transactions fixed to 1, initiating party fixed to "Discover Financial Services" |
| Payment information | Channel unique id, method `TRF`, the payment type (CTR or DRC), the value date, debtor, debtor account, debtor agent, ultimate debtor |
| Transaction | End-to-end id, amount and currency, charge bearer, receiver's bank (intermediary agent 1), beneficiary's bank, beneficiary, beneficiary's account, ultimate creditor on drawdowns, bank-to-bank text, remittance text |
| Supplement on the transaction | A trace id with the channel identifier in front; six optional custom fields |
| Supplement on the payment information | Two more ids, and four mandatory flags: international payment, instruction method, account type, waive fees |

Both samples carry one value in every identifier field. Neither sample has a UETR, a control sum or a batch flag.

## 4. The convention behind it

This is the part that differs most from a plain reading of ISO 20022.

**Customer transfer (CTR):**

| Field | Holds |
|---|---|
| Debtor | "CapitalOne" with a fixed address. OPF used to fill this in |
| Debtor account | The account at the partner bank |
| Debtor agent | The partner bank |
| Ultimate debtor | The real originator, with name and address. The partner bank needs this for the travel rule |
| Intermediary agent 1 | The receiver's bank |
| Creditor agent, creditor, creditor account | The beneficiary's bank, the beneficiary and the beneficiary's account |

**Customer drawdown (DRC):** the mirror image, still sent as a credit transfer initiation.

| Field | Holds |
|---|---|
| Debtor, debtor account, debtor agent | The party to be debited, its account and its bank |
| Creditor | "CapitalOne" with the fixed address |
| Creditor account | Our account at the partner bank |
| Creditor agent | The partner bank |
| Ultimate creditor | The Discover party that is credited |

Other rules stated in the document or in the sessions:

- Addresses use address lines together with post code, town, state and country. Town and country are mandatory once an address is present.
- OPF never adds details to a party. It does complete bank details from its directories.
- OPF converts the request to pain.001 version 9 internally and sends pain.001 or pain.008 to the partner bank.
- The UETR is not sent to the partner banks. The bank sees OPF's own transaction id as the sender's reference.
- A value date in the past is refused. A future date is passed on unchanged. Nothing is held.
- The domestic submission window to the banks is 8 am to 6 pm Central. The API itself has no cut-off.

## 5. Answers and errors

| Situation | Answer |
|---|---|
| Accepted | HTTP 202 with no body |
| Structure wrong | HTTP 400, code UE-0101, sub code EX.FF, with the path of the field |
| Business rule broken | HTTP 400, code UE-0102, with a sub code per rule (for example AH.NA for a header field that is not allowed) |
| Engine refuses the payment | HTTP 400, code UE-0103, sub code EX.PMRT |
| Engine is down | The same: HTTP 400, UE-0103, EX.PMRT. Only the message text differs |
| Same key and same body sent again | HTTP 202, no second payment |

Retry policy in the status table: 500 is "park", 503 is "retry or park", everything else is not retried. The table has no 422.

The outcome after the 202 does not come back today for the channels in scope. A pain.002 over MQ exists but is switched off; switching it on is new set-up and a decision FIS is waiting for.

## 6. Where our mapper differs today

| Topic | FIS expects | We send today | What it means |
|---|---|---|---|
| Debtor on a customer transfer | "CapitalOne" and the partner bank's account and bank | The paying customer, their account and their bank | The largest change: our party mapping turns around, and we need a source for the partner bank account |
| Originator | Ultimate debtor, at payment information level | Debtor; an ultimate debtor only when given, on the transaction | Move and refill the block |
| Drawdown roles | Creditor is "CapitalOne"; the credited party is the ultimate creditor | No change of roles by wire type | A rule per wire type |
| Payment type | At payment information level | On each transaction, with priority, service level and category purpose | Move it up; drop what FIS does not list |
| Initiating party | Fixed "Discover Financial Services" | The paying customer | One fixed value |
| Charge bearer | Mandatory | Only when the payment has one | We need a default |
| UETR | Not in the document | Required and written | Stop requiring it |
| Message header identifier | A UUID without dashes | Our message identification | New rule |
| Header field characterSet | Refused | Optional setting | Switch off |
| Debtor account type | CACC or OTHR, where OTHR means a GL account | OTHR as default | Remove the default |
| Account type flag | corporate, consumer or generalledger, lower case | "Consumer" | Pick the right value |
| Trace id | Channel identifier in front | No prefix | Add once the format is known |
| Counts and totals | One count, at the top | Counts, control sums and batch flag at two levels | Drop what is refused |
| Addresses | Lines plus town and country, both mandatory | Whatever we receive | Some addresses may fail |
| Intermediary agent 1 | The receiver's bank | Our first intermediary bank | Meaning to confirm |
| Wire types | CTR and DRC | CTR, BTR, DRC, DRB | Hold bank transfers and bank drawdowns until scope is settled |
| Channel | One of five channel identifiers | One configured value | We need a table from our nine source names to FIS's channels |

Nothing in this table is changed in the mapper yet. Each line waits for the answer to its question.

## 7. What the material settles

Nineteen of our earlier questions are addressed: seven in full, eleven in part, and one is still with FIS. The points that matter most:

- The organisation id is `DFS` everywhere.
- The source channel travels in the message header, not in the payment.
- The header field characterSet is not allowed.
- There is no sandbox. FIS can run our sample requests in a lower environment until the API is in UAT.
- A resend with the same key and body creates no second payment.
- The UETR does not reach the partner banks.
- Customer drawdowns are in scope, with a sample.
- Past value dates are refused; future ones are passed on.

The full list is in the question document and on the sheet "Earlier questions" of the workbook.

## 8. What stays open

| Group | Questions | Needed before we build |
|---|---|---|
| 1. Channel identity and message header | 8 | 6 |
| 2. Identifiers and duplicates | 8 | 5 |
| 3. Parties and accounts | 9 | 7 |
| 4. Banks in the chain | 3 | 1 |
| 5. Addresses | 2 | 1 |
| 6. Payment type, dates, amount, charges | 6 | 4 |
| 7. Free text and rarely used blocks | 3 | 1 |
| 8. Supplementary data | 6 | 4 |
| 9. Responses, errors and status | 7 | 2 |
| 10. Scope, samples and the document | 5 | 0 |

The ten that decide most: 1.1 (one channel or five), 3.1 (the fixed debtor), 3.3 (partner bank account and bank), 3.5 (level of the ultimate debtor), 3.9 (drawdown roles), 6.1 (level of the payment type), 6.4 (charge bearer default), 8.4 (account type value), 9.1 (outage or refusal), 2.7 (UETR).

The workbook also lists 24 places where the document contradicts itself or the samples, for FIS to confirm or correct.

## 9. Ours to settle, not FIS's

- **Where the partner bank account comes from.** FIS expects it on every customer transfer. We have to find it in the payment we receive, or keep a table by channel and partner bank.
- **Who applies the "CapitalOne as debtor" convention:** the mapper, or the step before it that already applies overrides.
- **The table from our nine source names to FIS's channel identifiers,** agreed with the team that owns the source names.
- **pain.002 over MQ: switch on or stay without.** FIS has asked for this decision.
- **Our own cut-off.** FIS suggested stopping about two hours before the window closes, or dating later payments to the next business day.
- **The UETR.** With no use for it at the partner banks, the plan to derive one loses its purpose for this route.
- **Bank transfers, bank drawdowns and same-currency international wires.** They depend on the scope discussion with FIS; until then our mapper should not send them.

## 10. Scope notes

- The document covers customer transfers and customer drawdowns in USD.
- BPM and NetOxygen are out of scope for the API.
- Wires keyed in FIS's Payment Origination screens stay there for now. Moving further wire types to the API is under discussion as a change.
- Cross-currency wires from the channels are a later phase on FIS's side.
