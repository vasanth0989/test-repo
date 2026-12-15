# Open questions for FIS: UAPI mapping for customer transfers and customer drawdowns

These questions come from our review of the UAPI mapping document and the two sample requests (customer transfer and customer drawdown), compared with the request our own mapper builds today. The workbook `fis-mapping-open-questions.xlsx` holds the same list as a tracker.

**57 questions in 10 groups.** 31 are needed before we build, 22 before UAT, and 4 only confirm our reading.

How each question is laid out:

- **The question.**
- **About:** the field or topic.
- **Document:** what the mapping document and the samples show.
- **Ours:** what we would send today.
- **Why:** what depends on the answer.

## The questions that decide most

- **1.1** Are we one new channel, or do we send each payment under its original channel identifier?
- **3.1** Is the debtor of every customer transfer the fixed 'CapitalOne' name and address?
- **3.3** Which partner bank account and bank identifier go in the debtor account and debtor agent, per channel?
- **3.5** Does the real originator go in the ultimate debtor at payment information level only?
- **3.9** Which party and bank goes where on a customer drawdown?
- **6.1** Does the payment type block belong at payment information level, and what happens to the elements we add?
- **6.4** Which charge bearer value did OPF apply to flat-file payments?
- **8.4** Which account type value applies to these wires, and is it case-sensitive?
- **9.1** How do we tell an engine outage from a final refusal when both come back as the same 400?
- **2.7** What happens to a UETR if we send one?

## 1. Channel identity and message header

**1.1** Our requests come from one Capital One service that carries wires for several Discover source applications. Should each request name the original channel (ACSS, EPP, PULSE, SCIFI, WP) in the from PaymentSystemId with the matching EC_ end point, or will we be set up as one new channel with its own identifier and end point?
- About: businessApplicationHeader: from PaymentSystemId, to endPointName
- Document: Seven channel identifiers and seven end point names are listed, one pair per channel. Both samples use ACSS and EC_ACSS.
- Ours: Both values come from configuration. There is no rule yet that picks them per payment.
- Why: Decides what FIS configures and whether we must carry the channel from each payment into the header.
- Needed: before we build

**1.2** We receive nine source names: Make Payments Acquirer, Make Payments Issuer, Pulse Wires, Pulse Drawdowns, ACSS International Acquirers, SCIFI Apple Fee, Treasury Automation Funds, Retained Merchants, Retained Merchants Manual. Which channel identifier does each belong to, and does any of them have no channel today?
- About: businessApplicationHeader: from PaymentSystemId
- Document: Channel identifiers: ACSS, BPM, EPP, NETOXYGEN, PULSE, SCIFI, WorldPay (code WP). BPM and NETOXYGEN are out of scope.
- Ours: Our reading: the two Pulse names are PULSE, ACSS International Acquirers is ACSS, SCIFI Apple Fee is SCIFI. We cannot place the other five.
- Why: Without the table we cannot fill the header for five of the nine sources.
- Needed: before we build

**1.3** Please confirm the exact spelling and case of every header value. Is the WorldPay identifier 'WP' or 'WorldPay'? Is the scheme name 'endPointName' (samples) or 'EndPointName' (mapping tab)? Are identifiers and scheme names compared case-sensitively?
- About: businessApplicationHeader: identifiers and scheme names
- Document: The mapping tab shows the channel as WorldPay with code WP and end point EC_WP, and the scheme name as EndPointName. The samples write endPointName, PaymentSystemId and CoreBankIdentifier.
- Ours: We will copy the samples exactly unless told otherwise.
- Why: A wrong case would be refused as an unknown identifier (AH.UNK... codes).
- Needed: before we build

**1.4** Must this value be new on every HTTP attempt, or stay the same when we resend the same payment? May it be the uuid header without the dashes? Is it checked for duplicates?
- About: businessApplicationHeader.businessMessageIdentifier
- Document: 'Channel to pass UUID without any delimiter or special...'. The samples carry 32 hexadecimal characters.
- Ours: Today we reuse the message identification of the group header, which is not a UUID. We will change this.
- Why: We need one rule for the uuid header, this identifier and the Idempotency-Key on a resend.
- Needed: before we build

**1.5** The mapping tab gives the fixed value {#:2022 Edition 3}; both samples send {#:2022 Edition 3,SuppressCallBack:Test}. What does SuppressCallBack do, and which value do we send in UAT and in production?
- About: businessApplicationHeader.marketPractice.identification
- Document: Mapping tab: fixed '{#:2022 Edition 3}'. Samples: '{#:2022 Edition 3,SuppressCallBack:Test}'.
- Ours: The value comes from configuration; we will set whatever FIS confirms.
- Why: An unknown value is refused (AH.UNKPRACID), and a callback switch may change behaviour between environments.
- Needed: before uat

**1.6** Which date-time forms are accepted in these two fields: UTC with 'Z', an offset, no zone at all, three or six decimals of a second? Which time zone is assumed when none is given? Is either value used for a cut-off or duplicate decision?
- About: businessApplicationHeader.creationDate; groupHeader.creationDateTime
- Document: Samples: UTC with six decimals and 'Z'. Mapping tab sample for the group header: '2020-08-21T11:09:00' with no zone. The note on creationDate begins 'Although the field tag indicates Date as a format, this...'.
- Ours: UTC with milliseconds and 'Z' in both fields. The time is when the payment started on our side, not when the request was sent.
- Why: A format refusal would stop every payment.
- Needed: before uat

**1.7** Please list the business application header fields that are allowed for this practice. Are characterSet and businessService never allowed?
- About: businessApplicationHeader: optional fields
- Document: The validation example refuses characterSet with UE-0102 / AH.NA (not allowed header field). businessService is in neither the mapping tab nor the samples.
- Ours: Both are optional settings in our converter. We will switch both off.
- Why: We met the AH.NA refusal on characterSet earlier; we want the full list instead of finding the next one by trial.
- Needed: before we build

**1.8** Besides the authorization, are uuid, Idempotency-Key and organization-id the complete list of headers? What format and length does each take (a UUID with dashes?), and is the 'environment' header of the API contract still needed?
- About: HTTP headers: uuid, Idempotency-Key, organization-id
- Document: uuid: unique per request. Idempotency-Key: listed. organization-id: fixed 'DFS', the same in UAT and production.
- Ours: We send all three; uuid is new on every attempt, the Idempotency-Key stays the same for a payment.
- Why: Closes the header list for the first call.
- Needed: before we build

## 2. Identifiers and duplicates

**2.1** May all six carry the same value for a payment, as in the samples? What is the maximum length of each, and what is each one used for inside OPF (search in the operator screens, duplicate check, reference to the bank)?
- About: messageIdentification, paymentInformationIdentification, instructionIdentification, transactionTraceIdentification, firstInstructionReceiptIdentification, firstInstructionTraceIdentification
- Document: Both samples put one value in all six places. The mapping tab calls the first 'channel unique id for the payment system' and the second 'channel unique id for the instruction'.
- Ours: One value in all six: our own transaction id, at most 35 characters.
- Why: Confirms our simplest rule, or tells us which of them must differ.
- Needed: before we build

**2.2** The note asks the channel to put its channel identifier in front of the value. What exactly is the prefix for each channel, is there a separator, and does it count toward the maximum length? Do the other identifiers of 2.1 need the same prefix?
- About: supplementaryData: transactionTraceIdentification
- Document: 'Initiating channel should prefix channel identifier with the value. This is to make the value unique.' The samples show no visible prefix rule.
- Ours: No prefix today.
- Why: Our identifier is already 35 characters at most; a prefix may not fit.
- Needed: before we build

**2.3** Which of the identifiers of 2.1 does OPF check for duplicates, across which channels and for how long? What comes back when the check fires: which HTTP status and which error code?
- About: Duplicate check on business identifiers
- Document: No duplicate rule and no duplicate error code appear in the document.
- Ours: A resend after a timeout repeats every identifier and the Idempotency-Key.
- Why: We must know whether a second payment can ever be created, and how a refused duplicate looks.
- Needed: before uat

**2.4** For how long is a key remembered? What is the answer to the same key (a) with a different body, (b) after the first attempt was refused with 400, (c) while the first attempt is still being processed?
- About: Idempotency-Key
- Document: Said in the elaboration session: same key and same body returns 202 and creates no second payment; the uuid header changes on each attempt.
- Ours: Same key and same body on every resend; new uuid per attempt.
- Why: These three cases decide our resend rules.
- Needed: before uat

**2.5** The mapping tab marks this field as not used, but both samples send it. Should we send it or leave it out, and is it ignored or stored when present?
- About: paymentIdentification.instructionIdentification
- Document: Mapping tab: optional, expected usage 'No', no POM path. Samples: present, equal to the other identifiers.
- Ours: Always written: the instruction id of the payment, else our transaction id.
- Why: Avoids sending a field that is dropped, or dropping one the samples expect.
- Needed: before we build

**2.6** When a payment has no end-to-end reference, do we send the literal NOTPROVIDED or leave the field out? Which length and characters reach the beneficiary's bank for a Fedwire payment?
- About: paymentIdentification.endToEndIdentification
- Document: Mapping tab: 'Reference to Beneficiary', optional but one occurrence. Said in the session: expected from the channel, otherwise NOTPROVIDED.
- Ours: The end-to-end id of the payment; when there is none we fall back to our own transaction id.
- Why: Our fallback would show an internal id to the beneficiary. We would rather follow FIS's rule.
- Needed: before we build

**2.7** The mapping tab and the samples have no UETR. If we send one, is it refused, ignored or stored? Does the UETR that OPF creates come back to us anywhere?
- About: paymentIdentification.UETR
- Document: No UETR row and no UETR in the samples. Said in the session: OPF creates its own and it is not sent to the partner banks.
- Ours: Our mapper requires a UETR and writes it.
- Why: We will stop requiring it if it has no effect; we need to know whether sending it does harm.
- Needed: before we build

**2.8** The 202 answer has no body. How do we learn the OPF transaction id of a payment we sent (the sender's reference the bank sees), and by which of our identifiers can operations find the payment in the operator screens?
- About: OPF transaction id
- Document: 'For success case i.e. when HTTP 202 there is no message back to channel in body of the response.' Said in the session: the OPF transaction id is the sender's reference to the banks.
- Ours: We keep our own identifiers only.
- Why: Support and reconciliation need a shared key between our records and OPF's.
- Needed: before uat

## 3. Parties and accounts

**3.1** Must every customer transfer carry the debtor name 'CapitalOne' with the address 1680 Capital One Drive, Mclean VA 22102 US, for every channel and partner bank? Is the name compared with anything in OPF, and is this the name the partner bank receives as account holder? The note on the row speaks of Discover's name: which is right?
- About: paymentInformation.debtor (customer transfer)
- Document: Sample value 'CapitalOne' with that address, marked as defaulted in OPF for flat files, now to be sent by the channel. The note on the name row begins 'DFS Bulk Initiation: Enriched with Discover's name...'.
- Ours: We send the paying customer as debtor.
- Why: This turns our party mapping around; we need the exact literal values before we change it.
- Needed: before we build

**3.2** Is the initiating party name fixed to 'Discover Financial Services' for every channel, and does it stay that after the move to Capital One? Is it used or checked anywhere?
- About: groupHeader.initiatingParty.name
- Document: Fixed value 'Discover Financial Services', marked as defaulted in OPF for flat files.
- Ours: We send the paying customer as initiating party by default.
- Why: A one-line change for us once the literal is confirmed.
- Needed: before we build

**3.3** The debtor account is the partner bank's account and the debtor agent is the partner bank. Please give us the valid account and bank identifier (BIC or ABA) for each channel and partner bank, in UAT and production. Is the pair checked against OPF set-up, and with which error when unknown? Does this pair decide which partner bank receives the payment, or does another rule decide?
- About: paymentInformation.debtorAccount, debtorAgent (customer transfer)
- Document: Debtor account: 'DFS Bulk Initiation: Partner Bank's account#', received in the flat file. Debtor agent: BIC or USABA with member id, conditional, value type 'Fixed'.
- Ours: We send the paying customer's account number, and the payer's bank only when the payment names one.
- Why: We must find where these two values come from on our side; the payment as we receive it may not hold them.
- Needed: before we build

**3.4** When is the account type required, and what does it change in OPF? The table reads CACC for DDA accounts and OTHR for GL accounts. When is the currency required?
- About: paymentInformation.debtorAccount.type.code, currency
- Document: Type: conditional, CACC = DDA accounts, OTHR = GL accounts. Currency: conditional. The customer transfer sample has no type; the drawdown sample has CACC.
- Ours: We write OTHR when the payment gives no type, which by this table would mean a GL account. No currency.
- Why: Our default may give the wrong meaning; we will remove it unless FIS needs a value.
- Needed: before we build

**3.5** Please confirm that the real originator goes in ultimateDebtor at payment information level and never at transaction level. What happens if it arrives at transaction level: refused or ignored? What does the note 'FIS does not map ultimate Debtor' on the ultimate creditor block mean?
- About: ultimateDebtor
- Document: The block exists at both levels; the fields received in the flat file are marked at payment information level, and the sample has it there. A note on each block refers to the other level.
- Ours: At transaction level, and only when the payment names an ultimate debtor.
- Why: Wrong level could lose the originator's details, which the partner bank needs for the travel rule.
- Needed: before we build

**3.6** Which value is expected in ultimateDebtor.identification.organisationIdentification.other.identification (a customer number, the originator's account number?), is it passed to the partner bank, and when is the private identification with code CUST used instead? Is debtor.identification (CIF number) unused?
- About: ultimateDebtor.identification; debtor.identification
- Document: The sample sends an organisation identification on the ultimate debtor. The debtor identification rows (CIF number) have no POM path.
- Ours: We write the payer's identification on the debtor.
- Why: The originator's account number has no obvious place once the debtor account is the partner bank's.
- Needed: before we build

**3.7** When should the scheme name 'Proprietary' be sent on the beneficiary's account? The drawdown sample has it, the customer transfer sample does not. Is it checked?
- About: creditorAccount.identification.other.schemeName.proprietary
- Document: Optional, fixed value 'Proprietary'. Present in the drawdown sample only.
- Ours: Always written.
- Why: Small, but we want the same output as the samples.
- Needed: before uat

**3.8** These fields were needed for sanctions screening in the flat file. With screening leaving OPF, are they still needed? Are they passed to the partner bank when sent, and is anything lost when they are left out?
- About: creditorAccount.name; intermediaryAgent1Account (identification, name)
- Document: Notes: 'DFS Flat file Initiation: This was needed for Sanctions screening'. Both are in the customer transfer sample.
- Ours: Not written.
- Why: Decides whether we add three fields or leave them out for good.
- Needed: before uat

**3.9** Please confirm each role on a customer drawdown: debtor and debtor account = the party and account to be debited; debtor agent = the bank that is asked to pay; creditor = 'CapitalOne' with the fixed address; creditor account = our account at the partner bank; creditor agent = the partner bank; ultimate creditor = the Discover party that is credited. Which bank is intermediaryAgent1 on a drawdown? Is the partner bank given by ABA, as the note says, or by BIC, as in the sample?
- About: Drawdown (DRC): every party and agent
- Document: The drawdown sample still uses customerCreditTransferInitiation, with the roles as listed and intermediaryAgent1 given by ABA. Note on the creditor agent: 'DFS Bulk Initiation: Partner Bank's ABA for DRC'; the sample uses a BIC.
- Ours: No change of roles by wire type: payer is debtor, payee is creditor, the payer's bank is debtor agent.
- Why: We must know which of our parties goes where before we build the drawdown rule.
- Needed: before we build

## 4. Banks in the chain

**4.1** The mapping tab calls intermediaryAgent1 the 'receiver's bank' and agents 2 and 3 'intermediary bank'. On a customer transfer, when must the receiver's bank be given and when may it be left out? Where does a true intermediary bank go: agent 2?
- About: intermediaryAgent1, intermediaryAgent2, intermediaryAgent3
- Document: intermediaryAgent1 = Receiver's Bank Information, received in the flat file. intermediaryAgent2 and 3 = Intermediary Bank.
- Ours: Our first intermediary bank goes to agent 1 and the second to agent 2. Agent 3 is not written.
- Why: If agent 1 means the receiving bank, our intermediary banks are one place too early.
- Needed: before we build

**4.2** When we hold both a BIC and an ABA for a bank, do we send both or one, and which one wins? Which clearing system codes are accepted (USABA, USPID)? What is the rule in the note on CHIPS participants?
- About: Agents: BIC, clearing system code, member id
- Document: BIC or clearing code with member id, each conditional. Codes listed: USABA (Fed routing number), USPID (CHIPS participant), with the note 'Chips Participant cannot be receiver DI and can only be...'.
- Ours: We write whichever identifiers the payment carries.
- Why: Avoids a refusal or a wrong route when two identifiers disagree.
- Needed: before uat

**4.3** Are the name and address of a bank used when we send them, or always taken from OPF's bank directories? Is the identifier alone enough?
- About: Agents: name and postal address
- Document: Name and address of each agent are optional. Said in the session: parties are never enriched, agents are enriched from directories.
- Ours: We send name and address when the payment carries them.
- Why: If they are overwritten we can stop sending them.
- Needed: clarification

## 5. Addresses

**5.1** (a) Is an address with address lines only refused, since town and country are mandatory once an address is present? (b) May street name and building number be sent together with address lines? (c) How many address lines and how many characters per line are kept: line 3 is struck through in the document. (d) Which parts of the address reach the partner bank? (e) Is an address required for the ultimate debtor?
- About: postalAddress of every party
- Document: The fields used are address lines 1 and 2, post code, town, state and country. 'When postal address is included for payments, it is...' marks town and country as mandatory. Line 3 is struck through.
- Ours: Structured fields and address lines as we receive them. Town and country are not guaranteed.
- Why: Some of our addresses arrive as free lines only; they would fail if town and country are enforced.
- Needed: before we build

**5.2** Is the state sent as the two-letter code (VA) or in another form, and is it checked? Is the country always the two-letter ISO code?
- About: postalAddress.countrySubDivision, country
- Document: Samples: 'VA', 'NC', 'ON' and, in one place, a region name in full. Country: two capital letters.
- Ours: As received.
- Why: We need the rule to clean the value before sending.
- Needed: before uat

## 6. Payment type, dates, amount, charges

**6.1** Please confirm that paymentTypeInformation with the local instrument code belongs at payment information level. What happens when it arrives at transaction level instead? Are instructionPriority, serviceLevel and categoryPurpose refused or ignored? The service level 'proprietary' is marked as used but has no value: what goes there?
- About: paymentInformation.paymentTypeInformation
- Document: Listed at payment information level only: local instrument code mandatory (CTR or DRC); service level proprietary marked as used, no value given. Both samples follow this.
- Ours: Written on each transaction, with instruction priority HIGH, a service level and a category purpose.
- Why: We will move it up one level; we need to know which of the extra elements to drop.
- Needed: before we build

**6.2** What does the API answer today when the code is not CTR or DRC, for example a bank transfer or a bank drawdown: which status and error code?
- About: paymentTypeInformation.localInstrument.code
- Document: 'CTR - Customer Transfers, DRC: Customer Drawdown...'.
- Ours: CTR, BTR, DRC and DRB, depending on the payment.
- Why: We must refuse or hold these ourselves if OPF does not take them.
- Needed: before uat

**6.3** Which time zone defines 'today' for this date? What happens to a payment dated today that arrives after the submission window, on a weekend or on a bank holiday: refused (with which code), held, or moved to the next business day? Is a future-dated payment sent to the bank at once with its future date?
- About: paymentInformation.requestedExecutionDate.date
- Document: Mandatory, date only. Said in the session: a past date is refused, a future date is passed on as it is, nothing is held; the domestic submission window is 8 am to 6 pm Central.
- Ours: The value date of the payment, unchanged.
- Why: We need to decide our own cut-off and whether we re-date payments before sending.
- Needed: before we build

**6.4** The field is mandatory, but the flat file never carried it. Which value did OPF apply to flat-file payments, per channel if it differs? Does the value change what the partner bank receives or what is charged?
- About: creditTransferTransactionInformation.chargeBearer
- Document: Mandatory; CRED, DEBT and SHAR allowed. The mapping tab sample says SHAR, both sample requests say DEBT.
- Ours: Written only when the payment carries a value. No default.
- Why: We need one default so that no payment is refused for a missing value, and it must match today's behaviour.
- Needed: before we build

**6.5** Which amount format is accepted (decimal point, at most two decimals, largest value)? Is USD the only currency for now? Are equivalentAmount and exchangeRateInformation refused when present?
- About: amount.instructedAmount; equivalentAmount; exchangeRateInformation
- Document: Instructed amount and currency are mandatory. Equivalent amount and exchange rate are marked as not used.
- Ours: Amount as text with a decimal point; equivalent amount for a foreign-currency payment.
- Why: Lets us refuse foreign-currency payments ourselves with a clear reason.
- Needed: before uat

**6.6** Is a request always one payment information block with one transaction? Are controlSum (both levels), batchBooking and numberOfTransactions at payment information level accepted, required or refused? The error list has a code for a missing count at payment information level, but the samples have no such count.
- About: numberOfTransactions, controlSum, batchBooking
- Document: Group header numberOfTransactions fixed '1'; none of the other four appear in the mapping tab or the samples. Error codes FF.NBPMTINFREC (count at payment information level invalid or missing) and FF.NAPMTINFREC (more than one payment information).
- Ours: We write all of them: the count at both levels, the control sum at both levels and batchBooking false.
- Why: We will drop what is not wanted; the error code suggests one of them may be required.
- Needed: before we build

## 7. Free text and rarely used blocks

**7.1** The mapping tab describes two occurrences: 'lines 1 - 4' and 'lines 5 - 6'. What is the exact rule: how many characters per line and per occurrence, how are lines separated, and what happens to longer text? Is this text passed to the partner bank unchanged?
- About: instructionForCreditorAgent.instructionInformation
- Document: Two rows: first occurrence lines 1 to 4, second occurrence lines 5 to 6. Said in the session: it is passed to the partner banks.
- Ours: The bank-to-bank text cut into pieces of 140 characters, as many as needed.
- Why: Our pieces may not match the line layout OPF expects.
- Needed: before we build

**7.2** How many occurrences and how many characters are kept, and is longer text cut or refused? Which characters are allowed in names and free text, and what happens to the others?
- About: remittanceInformation.unstructured; text fields in general
- Document: Used; one occurrence in each sample.
- Ours: The text cut into pieces of 140 characters.
- Why: Cut or refused text is the most common late surprise in a wire mapping.
- Needed: before uat

**7.3** Does any channel in scope send tax payments, garnishment or invoice details, or a purpose today? If none does, we leave these blocks out.
- About: creditor tax identification; structured remittance (garnishment, invoicer, invoicee); purpose
- Document: All are listed as optional. The tax identification note says the block is for Fedwire payments only.
- Ours: Only the identifiers of invoicer and invoicee, when present.
- Why: Keeps about a hundred rows of the document out of our build.
- Needed: clarification

## 8. Supplementary data

**8.1** Please confirm the placement in the samples: the payment information supplement at message level with placeAndName '$.businessDocument.customerCreditTransferInitiation.paymentInformation[0]', and the transaction supplement inside the transaction with no placeAndName. The mapping tab shows the value without the leading '$.businessDocument.': which is checked?
- About: supplementaryData: placement and placeAndName
- Document: Samples as described. Mapping tab sample: 'customerCreditTransferInitiation.paymentInformation[0]'. Error codes SD.NAPLCNM and SD.TOPPLCNM cover a wrong placeAndName.
- Ours: The same as the samples.
- Why: A wrong path is refused.
- Needed: before we build

**8.2** What is the rule for Y: beneficiary bank outside the United States, beneficiary outside the United States, or a currency other than USD? Is it always N while only domestic USD wires are in scope? The customer transfer sample says N with a beneficiary in Canada.
- About: extension.internationalPayment
- Document: Mandatory, Y or N. Both samples send N.
- Ours: Y or N, worked out from the payment.
- Why: We need the same rule as OPF.
- Needed: before we build

**8.3** Both are mandatory but were described as not used for Discover. Which value do we send for a wire that a system initiates (Person or NotInPerson; Y or N), and does either value change anything in OPF?
- About: extension.instMethod, extension.waiveFees
- Document: instMethod: Person or NotInPerson. waiveFees: Y or N. Samples: Person and N.
- Ours: Person and N, fixed.
- Why: Confirms two fixed values.
- Needed: before we build

**8.4** Which value applies to these wires: corporate, consumer or generalledger? Is the value case-sensitive: the mapping tab says lower case, one sample sends 'Consumer' and the other 'consumer'. What does it drive in OPF, and how does it relate to the debtor account type (CACC, OTHR)?
- About: extension.accountType
- Document: Mandatory; 'Enum, must be low...' with the values corporate, consumer, generalledger; POM path debitAccountType.
- Ours: 'Consumer', fixed.
- Why: Our fixed value is probably wrong for corporate and network wires.
- Needed: before we build

**8.5** With the values we will send for instMethod and accountType, is any of these three required? Is the setting mandatoryForNonPhoneCorporateAcct switched on for Discover? For templateName, do we leave the field out or send N?
- About: extension.templateName, branchCustomerName, branchCustomerIdExpirationDate
- Document: templateName: conditional, 'If not templated no value to be passed or N can...'. branchCustomerName: conditional, 'If mandatoryForNonPhoneCorporateAcct is true, and the debit account/originator...'. The expiration date is optional.
- Ours: None of the three is written.
- Why: A wrong combination could make a field mandatory that we cannot fill.
- Needed: before uat

**8.6** What does each of these six fields hold, which channel sends them today, and where do they end up (the bank message, reports, the operator screens)? Does any channel in scope need them?
- About: extension.SubDealAnalyse01, 02, 09, 10; Approver01, Approver02
- Document: Optional, marked as custom Discover mapping. Both samples send SubDealAnalyse01, SubDealAnalyse09, Approver01 and Approver02.
- Ours: Not written.
- Why: We cannot map them without knowing what they mean and where the values come from.
- Needed: before uat

## 9. Responses, errors and status

**9.1** A refusal by the execution engine and an outage of the engine both come back as HTTP 400 with UE-0103 and EX.PMRT; only the message text differs. How should we tell them apart? Can an outage come back as 503, or with its own sub code? The status table says a 400 is never retried.
- About: HTTP 400 with UE-0103 / EX.PMRT
- Document: Two examples with the same status, code and sub code. Messages: 'Payment Request was rejected by payment system' and '...unable to process by payment system, please try after sometime'.
- Ours: We treat 400 as final and do not resend.
- Why: Treating an outage as a final refusal would fail good payments.
- Needed: before we build

**9.2** Please give the full wording of the 'park' policy: how long to pause and who sends again. In which cases do 404 and 501 occur? The table has no 422, which the API contract defines: is it used, and for what?
- About: HTTP status table: retry, park, 422, 404, 501
- Document: 202, 400, 401, 403, 404, 501: no retry. 500: park. 503: retry or park. We need the full explanation of 'park'.
- Ours: Resend on 503 and on no answer; hold and alert on 500.
- Why: Fixes our resend table.
- Needed: before uat

**9.3** Which response time should we expect, which timeout should we set, and after a timeout is a resend with the same Idempotency-Key always safe?
- About: Response time and timeouts
- Document: Not in the document.
- Ours: Resend with the same key and body.
- Why: Sets our timeout and resend spacing.
- Needed: before uat

**9.4** The examples show two shapes of error body, one with an outer 'errorResponse' and one without. Which applies when? Does a refusal list every broken rule or only the first? Is the list of 24 sub codes complete: we see none for an unknown account, a past date, a closed window or a duplicate?
- About: Error body and code list
- Document: UE-0101 (structure) and UE-0102 (business rule) examples start at 'type'; the UE-0103 examples are wrapped in 'errorResponse'. 24 sub codes: 13 for the header, 4 for supplementary data, 4 for counts, 3 generic.
- Ours: We read 'details' at either level.
- Why: We turn each refusal into a reason for the sender; we need every code.
- Needed: before uat

**9.5** A payment can still be refused after the 202. If pain.002 over MQ stays switched off, how does a channel learn the outcome? If it is switched on: which statuses are sent, when, and which of our identifiers does the message carry? Please share a sample.
- About: Outcome after the 202
- Document: Said in the session: pain.002 goes by file to one channel today; over MQ it is available but switched off for the channels in scope, and it would be new set-up.
- Ours: No status path from OPF is built.
- Why: Capital One owes FIS the decision on pain.002; the answer shapes it.
- Needed: before uat

**9.6** Is there a call that proves the path to OPF without creating a payment? This was being checked with the gateway team.
- About: Health endpoint
- Document: Not in the document.
- Ours: None known; we would otherwise test the path with a token request.
- Why: Our failover check needs it.
- Needed: before uat

**9.7** FIS offered to run sample requests in a lower environment until UAT is open. How do we hand them over, what comes back (the HTTP answer, and the resulting pain.001 and bank message), and how quickly?
- About: Trial run of our requests
- Document: Said at the kickoff: no sandbox; UAT with the API later; FIS can run our samples and share the result.
- Ours: We can supply a customer transfer and a drawdown built by our mapper.
- Why: The fastest way to prove the mapping before UAT.
- Needed: before we build

## 10. Scope, samples and the document

**10.1** For the wire types under discussion as additions, which local instrument codes and which extra fields would apply, so that we keep our mapping ready? Does the product API accept them technically today?
- About: Bank transfer, bank drawdown, same-currency international
- Document: The document covers CTR and DRC. FIS's mail says validation of further payment types stays outside the current scope even where the product supports them.
- Ours: Our mapper already produces BTR and DRB.
- Why: We must switch these off or keep them, depending on the outcome of the scope discussion.
- Needed: before uat

**10.2** Please share, for one payment per channel: the pain.001 that OPF builds from the flat file today, and the message that goes to the partner bank for the same payment (pain.001 or pain.008).
- About: Sample messages per channel
- Document: Offered in the elaboration session.
- Ours: We will compare them field by field with our output.
- Why: Shows the real values per channel, which the generic samples do not.
- Needed: before uat

**10.3** Which version of the API contract and JSON schema will UAT run, and does the planned minor version upgrade change it? Please share the schema file that matches this mapping document.
- About: API contract and schema version
- Document: The legend marks some fields as 'unavailable in the product mapping document but supported by the schema'.
- Ours: We validate against the contract version we received earlier.
- Why: Lets us check every request against the schema automatically.
- Needed: before uat

**10.4** Please confirm our reading: a field with black text and expected usage 'Yes' is available but was not used by the flat-file channels, so it is optional for us; the greyed sample columns (book transfer, tax, international USD) do not apply; 'Mandatory*' and 'Optional*' point to the Additional Information column.
- About: How to read the mapping tab
- Document: Legend: blue = received in the flat file; purple = defaulted in OPF for the flat file; peach = custom Discover mapping; light blue = supported by the schema; grey columns out of scope.
- Ours: We build the blue and purple fields first.
- Why: Fixes the minimum set of fields.
- Needed: clarification

**10.5** We noted places where the document seems inconsistent (listed on the sheet 'Document corrections' and at the end of the question document). Please confirm or correct them.
- About: Corrections to the document
- Document: Mostly POM paths that point to another field, and spellings that differ between the mapping tab and the samples.
- Ours: Until corrected we follow the samples for names and the JSON Path column for positions.
- Why: Removes guesswork from the reference we all use.
- Needed: clarification

## Document corrections (question 10.5)

Row numbers are those of the tab 'FIS - HWI_UAPI_Mapping'.

| No. | Where | What is shown | What we expected |
|---|---|---|---|
| 1 | Mapping tab, row 5 (organization-id) | The POM path reads 'Idempotency-Key'. | A path of its own, or 'Not Mapped'. |
| 2 | Mapping tab, row 85 | Scheme name 'EndPointName'. | Samples send 'endPointName'. |
| 3 | Mapping tab, row 127 (debtor name) | The note speaks of Discover's name; the sample value is 'CapitalOne'. | One of the two. |
| 4 | Mapping tab, rows 134 and 184 | JSON path has a double slash before townName. | One slash. |
| 5 | Mapping tab, rows 189 and 344 | Address line 3 is struck through. | Confirm that a third address line is not supported. |
| 6 | Mapping tab, rows 196 to 198 (ultimate debtor organisation id) | POM path points to ultimateCreditor under the transaction. | ultimateDebtor at payment information level. |
| 7 | Mapping tab, row 217 (chargeBearer) | POM path ends in 'Charge Bearer'. | chargeBearer. |
| 8 | Mapping tab, rows 232 and 273 (country) | POM path ends in countrySubDivision. | country. |
| 9 | Mapping tab, rows 257, 264, 265, 285, 287 | POM path leaves out creditTransferTransactionInformation. | The transaction level, as in the JSON path. |
| 10 | Mapping tab, rows 281 to 283 (creditor agent account) | JSON path leaves out 'identification'. | creditorAgentAccount/identification/other/... |
| 11 | Mapping tab, rows 295 and 328 (clearing code of intermediary agents 1 and 2) | POM path is under creditorAgent. | intermediaryAgent1 and intermediaryAgent2. |
| 12 | Mapping tab, rows 324 to 332 (intermediary agent 2) | Several POM paths stop one level early; the name path sits under memberIdentification. | Paths that match the JSON path. |
| 13 | Mapping tab, rows 365 to 375 (intermediary agent 3 address) | POM paths say intermediaryAgent2. | intermediaryAgent3. |
| 14 | Mapping tab, row 395 (ultimate creditor) | Note: 'FIS does not map ultimate Debtor.' | Unclear which block the note belongs to. |
| 15 | Mapping tab, row 401 | Path reads 'ultimateCreditorpostalAddress'. | A slash between the two names. |
| 16 | Mapping tab, rows 459 and 460 | Both rows are named schemeName. | The second is probably the code under schemeName. |
| 17 | Mapping tab, rows 508 to 543 | POM paths spell 'suplementaryData'. | supplementaryData. |
| 18 | Mapping tab, several rows | JSON paths write UltimateDebtor, Name, PostalAddress, AddressLine, Identification, Purpose with a capital. | Lower camel case, as in the samples. |
| 19 | Mapping tab, rows 538 to 541 and the samples (accountType) | Lower-case values in the tab; 'Consumer' in one sample, 'consumer' in the other. | One spelling. |
| 20 | UEAPI Request Validation tab | The sentence says sub code 'EX.EF'; the example shows 'EX.FF'. | EX.FF. |
| 21 | UEAPI Request Validation tab | Engine down is answered with HTTP 400. | See question 9.1. |
| 22 | HTTP Status Codes tab | No row for 422; column title 'Eternal Retry'. | See question 9.2. |
| 23 | Customer transfer sample | internationalPayment N with a beneficiary and beneficiary bank in Canada; a receiver's bank with a Spanish town and country US. | Confirm the sample is for shape only. |
| 24 | Drawdown sample | The partner bank (creditor agent) is given by BIC; the note on the tab says ABA. | See question 3.9. |

## Earlier questions that are now answered

The number is the one in our earlier list.

| Earlier ID | Question, in short | What we know now | State |
|---|---|---|---|
| 1.2 | Which organization-id identifies Discover? | 'DFS', the same in UAT and production. | Answered |
| 1.3 | Which from and to identifiers in the message header? | from: channel identifier and core bank 'DFS'; to: 'OPF', 'DFS' and end point 'EC_' plus channel. Which channel we are: new questions 1.1 to 1.3. | Answered in part |
| 1.4 | Why is characterSet refused? | It is not allowed for this practice; FIS uses it as the example of that refusal. Full list of allowed fields: new question 1.7. | Answered |
| 1.5 | Which environments do we get? | No sandbox. The API comes to UAT; until then FIS can run our sample requests in a lower environment. | Answered |
| 1.7 | Sample failure responses. | Four examples are in the document (structure, business rule, engine refusal, engine down). | Answered |
| 2.1 | Agenda of the mapping sessions; mandatory supplementary fields. | Sessions are running. Mandatory: internationalPayment, instMethod, accountType, waiveFees and the trace identification. | Answered |
| 2.3 | Address lines and structured fields together? | The form in use is address lines with post code, town, state and country; town and country are mandatory when an address is present. Details: new question 5.1. | Answered in part |
| 2.6 | Are drawdowns accepted, and what is the exact request? | Customer drawdown (DRC) is in scope with a sample that has an end-to-end id. Bank drawdown is not in scope. Roles: new question 3.9. | Answered in part |
| 2.7 | Meaning and values of instMethod, accountType, templateName, waiveFees. | Value lists are in the document. Which value applies to our wires: new questions 8.3 to 8.5. | Answered in part |
| 2.8 | Which fields carry the source channel? | The from PaymentSystemId and the end point name in the message header. | Answered |
| 2.9 | Foreign currency and the internationalPayment flag. | Cross-currency from the channels is a later phase; the flag is Y or N. The rule for Y: new question 8.2. | Answered in part |
| 2.10 | Bank-to-bank instructions. | instructionForCreditorAgent is the place and it is passed to the partner banks. Line rule: new question 7.1. | Answered in part |
| 2.11 | Value date on a past or future date. | A past date is refused; a future date is passed on as it is; nothing is held. Weekend, holiday and after the window: new question 6.3. | Answered in part |
| 3.1 | How does the idempotency key behave? | Same key and same body: 202 and no second payment; the uuid header changes per attempt. Remaining cases: new question 2.4. | Answered in part |
| 3.3 | Is a UETR carried to the network? | No. OPF creates its own and it is not sent to the partner banks. What happens to ours: new question 2.7. | Answered |
| 3.4 | Complete list of statuses and error codes. | Status table and 24 sub codes received. Gaps: new questions 9.1, 9.2, 9.4. | Answered in part |
| 3.7 | Health check call. | FIS is checking with the gateway team: new question 9.6. | Open at FIS |
| 3.8 | Which pain.002 statuses, and how? | Over MQ, switched off for the channels in scope; Capital One is asked to decide: new question 9.5. | Answered in part |
| 4.6 | Cut-off times for wires sent by API. | The API has no cut-off; the domestic submission window to the banks is 8 am to 6 pm Central. Behaviour after the window: new question 6.3. | Answered in part |
