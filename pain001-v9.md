# pain.001 version 9 (pain.001.001.09)

How bank-wire-object-mapper writes a payment as pain.001.001.09: the mapping, the elements it writes, and the code.

Contents:

1. What it is
2. How to call it
3. The mapping
4. What is different from version 11
5. Element tree: what the library writes
6. Implementation
7. Tests and golden files
8. How to change it
9. Open points

The whole pain.001.001.09 schema as a tree is in `pain001-v9-element-tree.md`.

## 1. What it is

- Version 9 is the same payment, from the same `SDPPayload`, written as pain.001.001.09 instead of pain.001.001.11.
- It is for the sanctions screening (Bridger). It is XML, and it ends there.
- It is never converted to the FIS JSON. FIS takes version 11 only, and the conversion refuses anything else (section 6.8).
- The version is an argument. With no argument the library writes version 11, as it always did.
- The mapping rules are not written a second time. Version 9 is made from the version 11 message, so both versions always carry the same content.

## 2. How to call it

```java
var pain001 = new WirePaymentPain001(context);                 // the same MappingContext as for version 11

String v11 = pain001.toXml(payload);                           // no version: pain.001.001.11
String v9  = pain001.toXml(payload, Pain001Version.V9);        // pain.001.001.09
String any = pain001.toXml(payload, Pain001Version.of(text));  // the version as text
```

`Pain001Version.of(text)` reads the argument as a caller has it, for example from configuration. Upper and lower case are the same.

| Argument | Version |
|---|---|
| nothing, or blank | 11 (the default) |
| `11`, `v11`, `pain.001.001.11` | 11 |
| `9`, `09`, `v9`, `v09`, `pain.001.001.09` | 9 |
| anything else | refused with `IllegalArgumentException`: "Unknown pain.001 version '10'. Use 11 (the default) or 9." |

A caller that needs the message in memory and not the XML:

```java
var mapper = new Pain001V9Mapper(context);
Document document = mapper.map(payload);      // generated.pain001v09.Document
String xml = mapper.mapToXml(payload);        // the same as pain001.toXml(payload, Pain001Version.V9)
```

The XML is always validated against `pain.001.001.09.xsd` before it is returned.

## 3. The mapping

The mapping is the version 11 mapping. This table is the same content as the mapping summary of the main README, without the two elements version 9 does not carry (section 4).

| pain.001.001.09 | Source in the payment object | Rule |
|---|---|---|
| GrpHdr/MsgId | clientTransactionId | copy |
| GrpHdr/CreDtTm | clock | UTC, milliseconds |
| GrpHdr/NbOfTxs, PmtInf/NbOfTxs | constant | 1 |
| GrpHdr/CtrlSum, PmtInf/CtrlSum | the amount written | equals InstdAmt or EqvtAmt/Amt |
| GrpHdr/InitgPty | initiatingParty, else the payer | party rule, on the initiating party when the payment object names one, otherwise on the payer. `header.initiatingPartyFallback` can ask for the fixed party of the context instead |
| PmtInf/PmtInfId | clientTransactionId | copy |
| PmtInf/PmtMtd, BtchBookg | constants | TRF, false |
| PmtInf/ReqdExctnDt/Dt | valueDate | strict yyyy-MM-dd, date only |
| PmtInf/Dbtr | payer | party rule |
| PmtInf/DbtrAcct | payer | IBAN when accountIdType is IBAN; else Othr/Id with no scheme; Tp/Cd from accountIdType (DDA to CACC, savings to SVGS, else OTHR); Ccy only when the account carries a currency |
| PmtInf/DbtrAgt | payerBank | agent rule, as received; when absent, the fixed agent of the context if configured, else an empty FinInstnId (the schema requires the element) |
| PmtInf/DbtrAgtAcct | payerBank.bankAccountNumber | Othr/Id, no scheme; written only when the payer bank carries an account number |
| CdtTrfTxInf/PmtId/InstrId | instructionId, else clientTransactionId | copy |
| CdtTrfTxInf/PmtId/EndToEndId | endToEndId, else clientTransactionId | copy |
| CdtTrfTxInf/PmtId/UETR | the field `identifiers.uetrSource` names: swiftEndToEndTransactionReference by default, or transactionId or traceNumber | lower-case UUID v4 |
| CdtTrfTxInf/PmtTpInf/InstrPrty | constant | HIGH |
| CdtTrfTxInf/PmtTpInf/LclInstrm | paymentTypeCode | BTRC to BTR, CTRC to CTR; BTR, CTR, DRC pass through; written as Cd |
| CdtTrfTxInf/PmtTpInf/SvcLvl, CtgyPurp | serviceLevelCd, categoryPurpose | ISO external code to Cd, otherwise Prtry |
| CdtTrfTxInf/Amt, XchgRateInf | transactionAmount, currencyCode, exchangeRate | see "Amount and FX" |
| CdtTrfTxInf/ChrgBr | chargedTo | as received: DEBT, CRED, SHAR, SLEV and the usual words for them; not written when absent; unknown rejected |
| CdtTrfTxInf/UltmtDbtr | ultimateDebtor | party rule |
| CdtTrfTxInf/IntrmyAgt1, IntrmyAgt2 (+Acct) | firstIntermediaryBank, secondaryIntermediaryBank | agent rule; account from bankAccountNumber |
| CdtTrfTxInf/CdtrAgt (+Acct) | payeeBank | agent rule, as received; omitted when absent; account from bankAccountNumber |
| CdtTrfTxInf/CdtrAgt/FinInstnId/BICFI | payeeBank.swiftBankIdentifierCode | 8 or 11 characters |
| CdtTrfTxInf/CdtrAgt/FinInstnId/ClrSysMmbId | payeeBank.bankSystemIdentifier, payeeBank.bankCode | ClrSysId/Cd and MmbId |
| CdtTrfTxInf/CdtrAgt/FinInstnId/LEI, Nm | payeeBank.legalEntityIdentifier, payeeBank.bankName | optional |
| CdtTrfTxInf/CdtrAgt/FinInstnId/PstlAdr | payeeBank.address | postal address rule; optional, written only when the address carries a value |
| CdtTrfTxInf/Cdtr | payee | party rule |
| CdtTrfTxInf/CdtrAcct | payee | IBAN, or Othr/Id with SchmeNm/Prtry "Proprietary" and no type; Ccy only when the account carries a currency |
| CdtTrfTxInf/UltmtCdtr | ultimateCreditor | party rule |
| CdtTrfTxInf/InstrForCdtrAgt | bankToBank | one InstrInf per line, each split at 140 |
| CdtTrfTxInf/Purp | transactionReasonCd | ISO external code to Cd, otherwise Prtry |
| CdtTrfTxInf/RmtInf/Ustrd | remitterInfo.unstructuredInfo | one per line; split at 140 by default |
| CdtTrfTxInf/RmtInf/Strd/Invcr, Invcee | remitterInfo.invoicerIdentification, invoiceeIdentification | Id/OrgId/Othr/Id |

Reusable types, the same in both versions:

| Type | Mapping |
|---|---|
| Party (Dbtr, Cdtr, UltmtDbtr, UltmtCdtr, InitgPty) | Nm from accountName, else accountHolderFullName, else the name parts; PstlAdr from address; Id as OrgId (organisation id number, LEI, BIC) or else PrvtId (identification number, date and place of birth), never both |
| Postal address (every party and every agent) | structured fields one to one (Dept, SubDept, StrtNm, BldgNb, BldgNm, Flr, PstBx, Room, PstCd, TwnNm, TwnLctnNm, DstrctNm, CtrySubDvsn, Ctry); addressLine1 to 4 as AdrLine; an address with no values is not written |
| Agent | BICFI from swiftBankIdentifierCode; ClrSysMmbId from bankCode with bankSystemIdentifier (a nine-digit code without one is USABA); LEI; Nm from bankName; PstlAdr from address |

Text rules, checks before mapping (`PayloadPreconditions`) and the named rules (`MappingRules`) are those of version 11. A payment that is rejected is rejected with the same reasons in both versions.

## 4. What is different from version 11

The two official schemas were compared element by element. Apart from type names (for example `GroupHeader95` is `GroupHeader85` in version 9), they differ in seven places. The first row of the table is not a schema difference: the supplementary data exists in both versions and is left out of version 9 by decision.

| Element | Version 11 | Version 9 | What the library does |
|---|---|---|---|
| `SplmtryData` (message and transaction) | the supplement FIS asks for | exists, but FIS reads version 11 only | left out |
| `GrpHdr/InitnSrc` | optional | does not exist | left out; it names the software, not the payment |
| `Id` of an account (8 places) | optional | required | written as it is; an account without a number is reported |
| `PmtInf/ReqdAdvcTp` | optional | does not exist | reported if present |
| `CdtTrfTxInf/MndtRltdInf` | optional | does not exist | reported if present |
| `InstrForCdtrAgt/Cd` | any code of 1 to 4 characters | CHQB, HOLD, PHOB or TELB | one of the four is kept; another code is reported |
| `CdtTrfTxInf/InstrForDbtrAgt` | `Cd` and `InstrInf` | text of up to 140 characters | `InstrInf` becomes the text; a `Cd` is reported |
| `Prd/Yr` in tax data (4 places) | a year | a date | reported if present |

- **Left out** means the element is not written and nothing is reported. These two are deliberate.
- **Reported** means a `MappingException` that names the place in the message, with every such place at once and never the value. Nothing is dropped unseen.
- The wires this library builds never reach the "reported" rows: the mapper writes `InstrInf` only, and no advice type, mandate or tax data. They can only arise when a version 11 message built elsewhere is passed to `Pain001V9Mapper.fromVersion11(...)`.

So for our wires: **the version 9 message is the version 11 message without the supplementary data.** A test holds exactly that for every sample.

## 5. Element tree: what the library writes

Every element that at least one of the eight sample wires writes, in schema order, with its version 9 type. 220 elements, 141 of them values. Paths start at `Document/CstmrCdtTrfInitn`. The last column shows how common the element is: 8 means every sample has it.

| Element | Type | Cardinality | In how many of the 8 samples |
|---|---|---|---|
| GrpHdr | GroupHeader85 | 1..1 | 8 |
| &nbsp;&nbsp;MsgId | Max35Text | 1..1 | 8 |
| &nbsp;&nbsp;CreDtTm | ISODateTime | 1..1 | 8 |
| &nbsp;&nbsp;NbOfTxs | Max15NumericText | 1..1 | 8 |
| &nbsp;&nbsp;CtrlSum | DecimalNumber | 0..1 | 8 |
| &nbsp;&nbsp;InitgPty | PartyIdentification135 | 1..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;Nm | Max140Text | 0..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;PstlAdr | PostalAddress24 | 0..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Dept | Max70Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SubDept | Max70Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;StrtNm | Max70Text | 0..1 | 4 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BldgNb | Max16Text | 0..1 | 4 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flr | Max70Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PstCd | Max16Text | 0..1 | 4 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TwnNm | Max35Text | 0..1 | 4 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CtrySubDvsn | Max35Text | 0..1 | 4 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ctry | CountryCode | 0..1 | 4 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;AdrLine | Max70Text | 0..7 | 5 |
| &nbsp;&nbsp;&nbsp;&nbsp;Id | Party38Choice | 0..1 | 3 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OrgId | OrganisationIdentification29 | 1..1 | 2 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LEI | LEIIdentifier | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Othr | GenericOrganisationIdentification1 | 0..n | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Id | Max35Text | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SchmeNm | OrganisationIdentificationSchemeName1Choice | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cd | ExternalOrganisationIdentification1Code | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PrvtId | PersonIdentification13 | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DtAndPlcOfBirth | DateAndPlaceOfBirth1 | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BirthDt | ISODate | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CityOfBirth | Max35Text | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CtryOfBirth | CountryCode | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Othr | GenericPersonIdentification1 | 0..n | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Id | Max35Text | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SchmeNm | PersonIdentificationSchemeName1Choice | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cd | ExternalPersonIdentification1Code | 1..1 | 1 |
| PmtInf | PaymentInstruction30 | 1..n | 8 |
| &nbsp;&nbsp;PmtInfId | Max35Text | 1..1 | 8 |
| &nbsp;&nbsp;PmtMtd | PaymentMethod3Code | 1..1 | 8 |
| &nbsp;&nbsp;BtchBookg | BatchBookingIndicator | 0..1 | 8 |
| &nbsp;&nbsp;NbOfTxs | Max15NumericText | 0..1 | 8 |
| &nbsp;&nbsp;CtrlSum | DecimalNumber | 0..1 | 8 |
| &nbsp;&nbsp;ReqdExctnDt | DateAndDateTime2Choice | 1..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;Dt | ISODate | 1..1 | 8 |
| &nbsp;&nbsp;Dbtr | PartyIdentification135 | 1..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;Nm | Max140Text | 0..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;PstlAdr | PostalAddress24 | 0..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Dept | Max70Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SubDept | Max70Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;StrtNm | Max70Text | 0..1 | 4 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BldgNb | Max16Text | 0..1 | 4 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flr | Max70Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PstCd | Max16Text | 0..1 | 4 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TwnNm | Max35Text | 0..1 | 4 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CtrySubDvsn | Max35Text | 0..1 | 4 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ctry | CountryCode | 0..1 | 4 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;AdrLine | Max70Text | 0..7 | 5 |
| &nbsp;&nbsp;&nbsp;&nbsp;Id | Party38Choice | 0..1 | 3 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OrgId | OrganisationIdentification29 | 1..1 | 2 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LEI | LEIIdentifier | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Othr | GenericOrganisationIdentification1 | 0..n | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Id | Max35Text | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SchmeNm | OrganisationIdentificationSchemeName1Choice | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cd | ExternalOrganisationIdentification1Code | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PrvtId | PersonIdentification13 | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DtAndPlcOfBirth | DateAndPlaceOfBirth1 | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BirthDt | ISODate | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CityOfBirth | Max35Text | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CtryOfBirth | CountryCode | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Othr | GenericPersonIdentification1 | 0..n | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Id | Max35Text | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SchmeNm | PersonIdentificationSchemeName1Choice | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cd | ExternalPersonIdentification1Code | 1..1 | 1 |
| &nbsp;&nbsp;DbtrAcct | CashAccount38 | 1..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;Id | AccountIdentification4Choice | 1..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Othr | GenericAccountIdentification1 | 1..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Id | Max34Text | 1..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;Tp | CashAccountType2Choice | 0..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cd | ExternalCashAccountType1Code | 1..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;Ccy | ActiveOrHistoricCurrencyCode | 0..1 | 1 |
| &nbsp;&nbsp;DbtrAgt | BranchAndFinancialInstitutionIdentification6 | 1..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;FinInstnId | FinancialInstitutionIdentification18 | 1..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BICFI | BICFIDec2014Identifier | 0..1 | 4 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ClrSysMmbId | ClearingSystemMemberIdentification2 | 0..1 | 5 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ClrSysId | ClearingSystemIdentification2Choice | 0..1 | 5 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cd | ExternalClearingSystemIdentification1Code | 1..1 | 5 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MmbId | Max35Text | 1..1 | 5 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Nm | Max140Text | 0..1 | 4 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PstlAdr | PostalAddress24 | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Dept | Max70Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SubDept | Max70Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;StrtNm | Max70Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BldgNb | Max16Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PstCd | Max16Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TwnNm | Max35Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CtrySubDvsn | Max35Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ctry | CountryCode | 0..1 | 1 |
| &nbsp;&nbsp;CdtTrfTxInf | CreditTransferTransaction34 | 1..n | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;PmtId | PaymentIdentification6 | 1..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;InstrId | Max35Text | 0..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;EndToEndId | Max35Text | 1..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UETR | UUIDv4Identifier | 0..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;PmtTpInf | PaymentTypeInformation26 | 0..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;InstrPrty | Priority2Code | 0..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SvcLvl | ServiceLevel8Choice | 0..n | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cd | ExternalServiceLevel1Code | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LclInstrm | LocalInstrument2Choice | 0..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cd | ExternalLocalInstrument1Code | 1..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CtgyPurp | CategoryPurpose1Choice | 0..1 | 2 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cd | ExternalCategoryPurpose1Code | 1..1 | 2 |
| &nbsp;&nbsp;&nbsp;&nbsp;Amt | AmountType4Choice | 1..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;InstdAmt | ActiveOrHistoricCurrencyAndAmount | 1..1 | 7 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;EqvtAmt | EquivalentAmount2 | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Amt | ActiveOrHistoricCurrencyAndAmount | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CcyOfTrf | ActiveOrHistoricCurrencyCode | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;XchgRateInf | ExchangeRate1 | 0..1 | 2 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;XchgRate | BaseOneRate | 0..1 | 2 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RateTp | ExchangeRateType1Code | 0..1 | 2 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CtrctId | Max35Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;ChrgBr | ChargeBearerType1Code | 0..1 | 7 |
| &nbsp;&nbsp;&nbsp;&nbsp;UltmtDbtr | PartyIdentification135 | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Nm | Max140Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PstlAdr | PostalAddress24 | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Dept | Max70Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SubDept | Max70Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;StrtNm | Max70Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BldgNb | Max16Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PstCd | Max16Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TwnNm | Max35Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CtrySubDvsn | Max35Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ctry | CountryCode | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;IntrmyAgt1 | BranchAndFinancialInstitutionIdentification6 | 0..1 | 3 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FinInstnId | FinancialInstitutionIdentification18 | 1..1 | 3 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BICFI | BICFIDec2014Identifier | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ClrSysMmbId | ClearingSystemMemberIdentification2 | 0..1 | 2 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ClrSysId | ClearingSystemIdentification2Choice | 0..1 | 2 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cd | ExternalClearingSystemIdentification1Code | 1..1 | 2 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MmbId | Max35Text | 1..1 | 2 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Nm | Max140Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PstlAdr | PostalAddress24 | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Dept | Max70Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SubDept | Max70Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;StrtNm | Max70Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BldgNb | Max16Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PstCd | Max16Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TwnNm | Max35Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CtrySubDvsn | Max35Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ctry | CountryCode | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;IntrmyAgt1Acct | CashAccount38 | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Id | AccountIdentification4Choice | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Othr | GenericAccountIdentification1 | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Id | Max34Text | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;CdtrAgt | BranchAndFinancialInstitutionIdentification6 | 0..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FinInstnId | FinancialInstitutionIdentification18 | 1..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BICFI | BICFIDec2014Identifier | 0..1 | 2 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ClrSysMmbId | ClearingSystemMemberIdentification2 | 0..1 | 6 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ClrSysId | ClearingSystemIdentification2Choice | 0..1 | 6 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cd | ExternalClearingSystemIdentification1Code | 1..1 | 6 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MmbId | Max35Text | 1..1 | 6 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LEI | LEIIdentifier | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Nm | Max140Text | 0..1 | 4 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PstlAdr | PostalAddress24 | 0..1 | 2 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Dept | Max70Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SubDept | Max70Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;StrtNm | Max70Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BldgNb | Max16Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PstCd | Max16Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TwnNm | Max35Text | 0..1 | 2 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CtrySubDvsn | Max35Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ctry | CountryCode | 0..1 | 2 |
| &nbsp;&nbsp;&nbsp;&nbsp;CdtrAgtAcct | CashAccount38 | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Id | AccountIdentification4Choice | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Othr | GenericAccountIdentification1 | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Id | Max34Text | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;Cdtr | PartyIdentification135 | 0..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Nm | Max140Text | 0..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PstlAdr | PostalAddress24 | 0..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Dept | Max70Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SubDept | Max70Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;StrtNm | Max70Text | 0..1 | 4 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BldgNb | Max16Text | 0..1 | 4 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PstCd | Max16Text | 0..1 | 4 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TwnNm | Max35Text | 0..1 | 4 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CtrySubDvsn | Max35Text | 0..1 | 2 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ctry | CountryCode | 0..1 | 4 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;AdrLine | Max70Text | 0..7 | 5 |
| &nbsp;&nbsp;&nbsp;&nbsp;CdtrAcct | CashAccount38 | 0..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Id | AccountIdentification4Choice | 1..1 | 8 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;IBAN | IBAN2007Identifier | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Othr | GenericAccountIdentification1 | 1..1 | 7 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Id | Max34Text | 1..1 | 7 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SchmeNm | AccountSchemeName1Choice | 0..1 | 7 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Prtry | Max35Text | 1..1 | 7 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ccy | ActiveOrHistoricCurrencyCode | 0..1 | 2 |
| &nbsp;&nbsp;&nbsp;&nbsp;UltmtCdtr | PartyIdentification135 | 0..1 | 2 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Nm | Max140Text | 0..1 | 2 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PstlAdr | PostalAddress24 | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Dept | Max70Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SubDept | Max70Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;StrtNm | Max70Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BldgNb | Max16Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PstCd | Max16Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TwnNm | Max35Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CtrySubDvsn | Max35Text | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ctry | CountryCode | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;InstrForCdtrAgt | InstructionForCreditorAgent1 | 0..n | 4 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;InstrInf | Max140Text | 0..1 | 4 |
| &nbsp;&nbsp;&nbsp;&nbsp;Purp | Purpose2Choice | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cd | ExternalPurpose1Code | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;RmtInf | RemittanceInformation16 | 0..1 | 6 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ustrd | Max140Text | 0..n | 5 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Strd | StructuredRemittanceInformation16 | 0..n | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Invcr | PartyIdentification135 | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Id | Party38Choice | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OrgId | OrganisationIdentification29 | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Othr | GenericOrganisationIdentification1 | 0..n | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Id | Max35Text | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Invcee | PartyIdentification135 | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Id | Party38Choice | 0..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OrgId | OrganisationIdentification29 | 1..1 | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Othr | GenericOrganisationIdentification1 | 0..n | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Id | Max35Text | 1..1 | 1 |

Notes on the tree:

- `InstdAmt` and the amount inside `EqvtAmt` carry the currency as the attribute `Ccy`.
- `Amt` holds either `InstdAmt` or `EqvtAmt`, never both. `Id` of a party holds either `OrgId` or `PrvtId`. `Id` of an account holds either `IBAN` or `Othr`.
- An element not in this table is not written for these samples. It may still be written for another payment if its source field is filled; the mapping in section 3 is the full list.
- `PmtInf/DbtrAgtAcct` is one of those: it is mapped from the account number of the payer bank, and none of the eight samples carries one.

## 6. Implementation

All paths are under `src/main/java/com/capitalone/bank/wire/object/mapper/`.

### 6.1 The flow

```
SDPPayload
  -> PayloadPreconditions            checks the payment; every problem at once          (pain001/v11)
  -> WireCreditTransferPain001V11    MapStruct: payment object to the version 11 message (mappers)
  -> WireCreditTransferPain001V9     MapStruct: version 11 message to version 9          (mappers)
       with WireVersion9Rules        what version 9 cannot carry                        (util)
  -> Pain001V9Marshaller             XML, validated against pain.001.001.09.xsd         (pain001/v9)
```

The first two steps are exactly what runs for version 11. Version 9 adds the last two.

### 6.2 The classes

| Class | Package | What it does |
|---|---|---|
| `WirePaymentPain001` | `pain001` | The entry point with the version argument. Holds one mapper per version, both on the same `MappingContext`. |
| `Pain001Version` | `pain001` | The enum `V11`, `V9`. `DEFAULT` is `V11`. `of(text)` reads the argument. Also gives `messageDefinition()` and `namespace()`. |
| `Pain001V9Mapper` | `pain001/v9` | `map(payload)`: runs the version 11 mapper, then `fromVersion11(...)`. `fromVersion11(initiation)`: runs the MapStruct mapper, throws if `Problems` is not empty, wraps the result in a `Document`. `mapToXml(payload)`: the validated XML. |
| `Pain001V9Marshaller` | `pain001/v9` | `toXml(document, validate)`, `validate(xml)`, `schema()`. A thin class over `SchemaCheckedXml`. |
| `WireCreditTransferPain001V9` | `mappers` | The MapStruct interface. Declares only what differs; MapStruct generates the rest. |
| `WireVersion9Rules` | `util` | Static checks called from the interface: version 11 only elements, the creditor agent instruction code, the tax year, the account number. |
| `SchemaCheckedXml<T>` | `common` | JAXB marshalling and schema validation for one document class. Used by the marshallers of both versions. |
| `generated.pain001v09.*` | generated | The JAXB classes of pain.001.001.09, made from the schema at build time. Not in the repository. |

### 6.3 The MapStruct interface

`WireCreditTransferPain001V9` does not read the payment object. Its input is `CustomerCreditTransferInitiationV11` and its output is `CustomerCreditTransferInitiationV09`.

```java
@Mapper(unmappedTargetPolicy = ReportingPolicy.ERROR, unmappedSourcePolicy = ReportingPolicy.ERROR)
public interface WireCreditTransferPain001V9 {

    @BeanMapping(ignoreUnmappedSourceProperties = "splmtryData")
    @Mapping(target = "splmtryData", ignore = true)
    CustomerCreditTransferInitiationV09 toVersion9(CustomerCreditTransferInitiationV11 initiation, @Context Problems problems);

    @BeanMapping(ignoreUnmappedSourceProperties = "initnSrc")
    GroupHeader85 toGroupHeader(GroupHeader95 header, @Context Problems problems);

    @BeanMapping(ignoreUnmappedSourceProperties = "reqdAdvcTp")
    PaymentInstruction30 toPaymentInformation(PaymentInstruction40 paymentInformation, @Context Problems problems);

    @BeanMapping(ignoreUnmappedSourceProperties = {"mndtRltdInf", "splmtryData"})
    @Mapping(target = "instrForDbtrAgt", source = "instrForDbtrAgt.instrInf")
    @Mapping(target = "splmtryData", ignore = true)
    CreditTransferTransaction34 toCreditTransferTransaction(CreditTransferTransaction54 transaction, @Context Problems problems);

    @Mapping(target = "cd", source = "cd", qualifiedByName = "creditorAgentInstructionCode")
    InstructionForCreditorAgent1 toInstructionForCreditorAgent(InstructionForCreditorAgent3 instruction, @Context Problems problems);

    @BeanMapping(ignoreUnmappedSourceProperties = "yr")
    @Mapping(target = "yr", ignore = true)
    TaxPeriod2 toTaxPeriod(TaxPeriod3 period, @Context Problems problems);
}
```

How to read it:

- **Six methods, six places where the versions differ.** Every other type (party, address, agent, account, amount, remittance and so on) has the same element names in both versions, so MapStruct generates its copy. The generated class is `build/generated/sources/annotationProcessor/.../WireCreditTransferPain001V9Impl.java`, ordinary Java that can be read and debugged.
- **Both policies are `ERROR`.** If version 11 has an element version 9 has not, or the other way round, the build stops with "Unmapped source property" or "Unmapped target property" until a line here says what happens to it. That is how we know the list above is complete: the compiler checks it against both schemas on every build.
- **`ignoreUnmappedSourceProperties`** names a version 11 element that is not copied. **`ignore = true`** names a version 9 element that is not filled.
- **`@Context Problems`** travels through every method, generated ones included, and collects what cannot be written.
- Each differing method has an `@AfterMapping` beside it that calls `WireVersion9Rules`. They are left out of the excerpt above.

### 6.4 The checks (`WireVersion9Rules`)

| Method | Called after | What it reports |
|---|---|---|
| `checkPaymentInformation` | `toPaymentInformation` | `PmtInf/ReqdAdvcTp` present; `DbtrAcct`, `DbtrAgtAcct` or `ChrgsAcct` without `Id` |
| `checkCreditTransferTransaction` | `toCreditTransferTransaction` | `MndtRltdInf` present; `InstrForDbtrAgt/Cd` present; `IntrmyAgt1Acct`, `IntrmyAgt2Acct`, `IntrmyAgt3Acct`, `CdtrAgtAcct` or `CdtrAcct` without `Id` |
| `creditorAgentInstructionCode` | used for `InstrForCdtrAgt/Cd` | a code that is not CHQB, HOLD, PHOB or TELB |
| `checkTaxPeriod` | `toTaxPeriod` | `Prd/Yr` present |

A problem is a path and a message, for example:

```
PmtInf/CdtTrfTxInf/CdtrAcct/Id: is required in pain.001.001.09
PmtInf/CdtTrfTxInf/InstrForCdtrAgt/Cd: is not one of the codes pain.001.001.09 allows (CHQB, HOLD, PHOB, TELB)
PmtInf/ReqdAdvcTp: exists in pain.001.001.11 only and cannot be written in pain.001.001.09
```

### 6.5 Generated classes and the build

- The schema is `src/main/resources/xsd/pain.001.001.09.xsd`, the official ISO 20022 file. It is also shipped in the jar, for validation.
- The Gradle task `generatePain001V09` runs the JAXB schema compiler on it and writes the classes to `build/generated/sources/xjc-v09/java/main`, in the package `com.capitalone.bank.wire.object.mapper.generated.pain001v09`.
- `compileJava` and `sourcesJar` depend on it, as they do on `generatePain001V11`. `./gradlew build` does everything.
- Both versions have a class called `Document`, `PartyIdentification135` and so on, in different packages. Code that handles both imports one of them and uses `var` for the other, as `Pain001V9Mapper` does.
- No dependency was added for version 9.

### 6.6 XML and validation

`Pain001V9Marshaller` and `Pain001V11Marshaller` are both built on `SchemaCheckedXml<T>`, which is given the document class, the schema resource, the message name for error texts and the root-element factory. It formats the output, writes UTF-8 and validates against the schema when asked. A schema violation is a `MappingException` on the path `Document` with the text "pain.001.001.09 message is not schema-valid: ...".

### 6.7 Errors

| Situation | Exception |
|---|---|
| The payment cannot be mapped (a required field is missing, a value breaks a rule) | `MappingException`, the same as for version 11, with every reason |
| A version 11 message holds something version 9 cannot carry | `MappingException`, with every place |
| The result breaks the version 9 schema | `MappingException` on `Document` |
| The version argument is not 9 or 11 | `IllegalArgumentException` from `Pain001Version.of` |

Messages name fields and places, never values, so they are safe to log. The library logs nothing itself.

### 6.8 The FIS JSON takes version 11 only

- `FisJsonConverter.toJson(Document)` takes the version 11 `Document` class. A version 9 document does not compile there.
- `FisJsonConverter.toJson(String xml)` and `toPrettyJson(String xml)` look at the first element of the XML before anything else (`fis/MessageVersionGuard`). If it is not in the pain.001.001.11 namespace, the conversion stops with a `FisJsonConversionException`:

```
The message was not converted to FIS JSON (1 problem): the message is pain.001.001.09, and the FIS JSON is made from pain.001.001.11 only
```

- The same holds for any other pain.001 version, another message type such as pacs.008, and XML with no namespace.
- `WirePaymentFisJson` maps with the version 11 mapper only and has no version argument.

## 7. Tests and golden files

| Test class | What it holds |
|---|---|
| `pain001/v9/Pain001V9MapperTest` | Each sample as version 9 equals its version 11 XML without the supplementary data and with the namespace changed. One test for each row of section 4. A rejected payment has the same reasons in both versions. The version 11 message is not changed by the conversion. |
| `pain001/v9/GoldenXmlV9Test` | The full XML of the eight samples against `src/test/resources/golden-v9`, and each golden file against the schema. |
| `pain001/v9/Pain001V9MarshallerTest` | Namespace, schema violation, a version 11 message is not a version 9 message. |
| `pain001/Pain001VersionTest` | Every form of the argument, the default, and the refusal of anything else. |
| `pain001/WirePaymentPain001Test` | No argument gives version 11; the argument gives version 9; each is valid against its own schema. |
| `fis/FisJsonConverterTest` | The version 9 XML of this library, other versions, another message type, a prefixed root and XML with no namespace are each refused by the FIS JSON conversion. |

Commands:

```
./gradlew clean test
```

```
./gradlew renderSamples -Ppain=9
```

The second writes the samples as version 9 into `build/samples/pain-9` and prints one line per sample.

## 8. How to change it

**A new field in the mapping.** Add it in the version 11 interface, `WireCreditTransferPain001V11`, as today. Version 9 follows by itself when the element exists in both versions under the same name, which is the normal case. Then refresh both sets of golden files.

**A new field whose element only version 11 has.** The build stops with "Unmapped source property". Add the element to `ignoreUnmappedSourceProperties` on the matching method of `WireCreditTransferPain001V9`, and decide: leave it out, or report it in `WireVersion9Rules`. Add a row to section 4 and a test.

**Supplementary data wanted in version 9 after all.** Remove the `ignore` lines for `splmtryData` in the two methods that have them. MapStruct then generates the copy.

**Refreshing the golden files.** After a deliberate mapping change:

```
./gradlew renderSamples -Ppain=9 -Pclock=fixed
```

Review the difference, then copy `build/samples/pain-9/*.xml` to `src/test/resources/golden-v9`. A mapping change normally changes the version 11 golden files in the same way.

**Another version.** Add the schema, a generate task, a MapStruct interface from the version 11 message, a mapper and a marshaller on `SchemaCheckedXml`, and a constant in `Pain001Version` with its case in `of(...)` and in `WirePaymentPain001.toXml`.

## 9. Open points

1. The version 9 output has not yet been compared with the existing version 9 mapping for the same payments. Each difference found there is to be listed as accepted or fixed.
2. Whether the users of version 9 want the supplementary data. It is left out today.
