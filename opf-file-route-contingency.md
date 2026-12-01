# Wire II to OPF by file: the contingency route

Status: proposal for review, 1 December 2026. High level on purpose: enough to judge the idea, compare the effort and see what must be answered first.

## 1. The answer in short

**The idea works, and it costs us more, not less: x + y.**

- **What it is.** Everything up to Wire II stays as designed. Only the last hop changes: instead of one API call per wire to FIS, Wire II builds one flat file per source at set times, in the format OPF receives from MTA today, and sends it by file transfer. FIS processes it with the batch component it already runs in production.
- **Effort for us.** About 62 points of new work, against about 41 points of API-only work that would be parked. That is roughly 20 points more, one extra sprint for the team (range: half a sprint to two). About 15 points of finished API work is set aside.
- **Date for us.** The build ends in early March 2027 instead of mid February 2027, if the file work starts in the first sprint of January.
- **What it buys.** Independence from the two FIS code drops for the API (February and March 2027). FIS needs one build or none, depending on the screening decision.
- **What decides it.** Not our build. Three things outside the team: the exact file layout and rules MTA applies today, the file routes (Capital One to Discover is not approved yet), and FIS agreeing to take the same files from a new sender, more than once a day, plus a file for manual wires.

Recommendation: keep the API as the plan of record, spend one small story now to close the three unknowns, and decide by mid December. Every sprint the decision waits after 7 January moves the end date by a sprint.

## 2. Why this is on the table

| Date | Event |
|---|---|
| Not signed yet | FIS statement of work; legal is reviewing the sanctions-screening wording |
| Early to mid February 2027 | FIS code drop 1: API for non-FX wires, sanctions screening removed. A week later for every week the signature slips |
| Early March 2027 | FIS code drop 2: FX |
| 1 March 2027 | Our end-to-end testing with the banks is planned to start |
| 31 March 2027 | FIS UAT support ends |
| 16 April 2027 | Cutover |
| 17 May 2027 | Every Discover application, MTA included, must be off Discover infrastructure |

The second code drop lands after end-to-end testing is meant to begin, and there is no buffer. The file route is one way to take the FIS API out of the critical path. The other contingency named is to skip Phase 1 and go straight to the direct bank connections of Phase 2.

## 3. The same wire, three ways

**Today.** A channel (Pulse, EPP, WorldPay and others) sends a fixed-width file to MTA over Discover's file transfer. MTA validates it, picks the settlement account, and builds one flat file in one format, whatever the channel. The file goes PGP-encrypted to FIS. FIS checks the MD5 hash and the control totals, its batch adapter converts each record to pain.001 version 9, and OPF processes and settles it. An acknowledgement comes back to MTA. Manual wires are not in any file: they are keyed directly in OPF's own screen.

**Plan of record (API).** The channel file enters the payment network gateway, which turns it into single wires. PayX screens and routes each one and calls Wire II. Wire II stores it, builds pain.001 version 11 and sends one request per wire to the FIS OPF API. Manual wires are keyed in OnePay and take the same path.

**Contingency (file).** Identical up to Wire II storing the wire. Then Wire II does MTA's last job: at the cut time of a source it gathers that source's wires, writes the flat file and sends it to FIS over file transfer. FIS sees the file it sees today.

## 4. The contingency step by step

1. A source channel sends its file as today. The payment network gateway turns it into single wires and calls the external payments API. *Unchanged.*
2. PayX processes each wire and calls `POST /wires` on the Wire II API, one call per wire. *Unchanged.*
3. The Wire II API stores the payment object as received, with its source and business date, status RECEIVED, and answers 202. *Unchanged, plus two attributes.*
4. At the cut time of a source, a schedule puts one cut message on a queue: source, business date, cut id.
5. The File Builder asks the Wire II API to close the batch. The API moves every RECEIVED wire of that source into one batch. Each wire can be taken once only, so a wire is in exactly one file.
6. The File Builder gets the account numbers from Turing, maps each payment object to one detail record, and writes the file: header, details, trailer with counts and totals. It computes the hash, encrypts and signs the file, and stores it in the outbound bucket.
7. Capital One's file gateway (EFG) picks the file up and delivers it to Discover's file transfer (DFTP), which forwards it to FIS on the route MTA uses today.
8. FIS checks the hash and the control totals. The batch adapter converts each record to pain.001 version 9 and hands it to OPF. No FIS code change.
9. OPF processes and settles through the correspondent banks and the Fed, as today. Under the proposed screening option (section 9) this includes OPF's own sanctions screening, and PayX does not screen on this route.
10. The acknowledgement comes back the same way in reverse and lands in the inbound bucket.
11. The File Builder records it. The batch is ACKNOWLEDGED and its wires are SENT. Each wire is then reported to the PayX status API.
12. A sweeper watches for three things: a file not acknowledged in time, wires that arrive after the last cut of the day, and a cut that did not run. It raises an alarm and changes nothing by itself.

Wire statuses: RECEIVED, BATCHED, SENT, and REJECTED or FAILED. Batch statuses: OPEN, CLOSED, WRITTEN, DELIVERED, ACKNOWLEDGED, and REJECTED.

### What is known about the file

- Fixed-length records of 1,200 characters, three kinds: one header, one detail per wire, one trailer.
- Header: date, time, file id.
- Detail: a transaction code (invoice, Fedwire, drawdown, net item), a sequence number, amount and currency, the client's name, address and id, the effective date, and three bank blocks (beneficiary bank, intermediary bank, correspondent bank) with routing number, account, SWIFT code, IBAN and sort code.
- Trailer: number and amount of credits and of debits, net amount, a window id.
- The record is much thinner than a pain.001. FIS fills the rest from its own mapping.
- **Caution:** the layout looked at so far is one channel's version. It is not yet confirmed as the layout MTA sends to OPF. This is the first thing to confirm.

### What MTA does today that Wire II would take over

- Validates the incoming wires.
- Picks the settlement account.
- Writes one output format for every channel, and sets the source code from a parameter file.
- Checks for a duplicate file and checks the trailer totals.
- Encrypts the file and sends it.
- Raises an alert at 9:00 ET when an expected file or acknowledgement is missing.

## 5. Design decisions

| # | Question | Options | Pick | Why |
|---|---|---|---|---|
| 1 | What does Wire II store at intake? | The payment object as received; or a finished flat record per wire | **The payment object** | The layout is not confirmed. Header and trailer only exist at the cut. A wrong mapping can be corrected and the file rebuilt without PayX resending. Intake stays identical to the API design |
| 2 | Where is the file built? | PayX; Wire II | **Wire II** | PayX stays the same for both routes. The switch between API and file is then one step inside Wire II |
| 3 | Some wires of a source file have not arrived at the cut. Wait or send? | Wait for all; send what is there | **Send what is there** | A wire can sit in screening for hours. Waiting holds 85 good wires for 5. The late ones go in the next cut |
| 4 | How is "no wire lost, no wire twice" guaranteed? | Rely on the schedule; a conditional write per wire when the batch closes | **Conditional write** | A wire is in exactly one batch even if a cut runs twice or in two regions |
| 5 | How are files grouped? | One file a day for everything; one per source | **One per source** | It is what FIS receives today, and each source has its own bank cut-off |
| 6 | Which way to FIS? | EFG to DFTP to FIS (the last leg exists); EFG straight to FIS (new for FIS) | **Through DFTP** | FIS sees the sender, route and keys it knows, so no FIS change. The straight route is the fallback if DFTP cannot stay after 17 May 2027 |
| 7 | When are account numbers in the clear? | In the table; only while the file is built | **Only while the file is built** | The table keeps tokens. The file is encrypted before it is stored |
| 8 | Which service builds the file? | A new service; the Submitter with a different job | **The Submitter** | Repository, pipeline, Turing access and the queue-worker pattern are reused |
| 9 | Is the API design thrown away? | Delete; park | **Park** | If FIS delivers the API after all, or for one wire type, the per-wire path can be switched back on |

## 6. The AWS design

| Component | Service | Job | New? |
|---|---|---|---|
| Wire II API | ECS Fargate | Takes `POST /wires`, stores the wire, owns every write to the tables, offers the batch endpoints to the File Builder | Kept, three endpoints added |
| Transactions | DynamoDB, global table | One row per wire: the payment object, source, business date, status, batch id | Kept, attributes added |
| Batches | DynamoDB, global table | One row per file: source, cut, count, total, file name, hash, status | New |
| Cut schedule | EventBridge Scheduler | One schedule per source and cut time, with the holiday calendar | New |
| Cut queue | SQS with a dead-letter queue | Carries the cut message, retries a failed build | New |
| File Builder | ECS Fargate worker | Closes the batch, calls Turing, writes the file, records the result; also reads the acknowledgements | The Submitter, new job |
| Outbound files | S3, KMS encryption, versioning | Where EFG picks up the file. Short retention | New |
| Inbound files | S3, KMS encryption | Where EFG delivers acknowledgements | New |
| Return queue | SQS with a dead-letter queue | One message per file that arrives in the inbound bucket | New |
| PGP keys | Secrets Manager | Our signing key and the receiver's public key | New |
| Sweeper | Lambda on a schedule | Finds missing acknowledgements, late wires, missed cuts | Kept, new checks |
| Alarms | CloudWatch | Pages the operator | Kept |

### The calls, in order

| # | From, to | Call | Result |
|---|---|---|---|
| 1 | PayX to Wire II API | `POST /wires` | `202`; the wire is stored as RECEIVED |
| 2 | Cut schedule to Cut queue | SQS message: `source`, `businessDate`, `cutId` | One message per source and cut |
| 3 | File Builder to Wire II API | `POST /internal/batches` with `source`, `businessDate`, `cutId` | `201` with `batchId`, `wireCount`, `totalAmount`. The wires are now BATCHED. The same `cutId` again returns the same batch |
| 4 | File Builder to Wire II API | `GET /internal/batches/{batchId}/wires?limit=100&cursor=…` | Up to 100 payment objects and a cursor; repeated until no cursor. The total is checked against `wireCount` |
| 5 | File Builder to Turing | Detokenize | Account numbers for the file |
| 6 | File Builder to Outbound files | S3 put, encrypted | The file is stored |
| 7 | File Builder to Wire II API | `PUT /internal/batches/{batchId}` with status WRITTEN, file name, count, total, hash | Batch WRITTEN; later the same call sets DELIVERED |
| 8 | Inbound files to Return queue | S3 event | One message per acknowledgement file |
| 9 | File Builder to Wire II API | `PUT /internal/batches/{batchId}/acknowledgement` | Batch ACKNOWLEDGED, its wires SENT |
| 10 | File Builder to PayX status API | One call per wire: the message PayX sent, plus the rail status | PayX knows the outcome |
| 11 | File Builder to Wire II API | `PATCH /internal/wires/{uetr}` with `reported: true` | The wire is closed |
| | Operator to Wire II API | `POST /internal/batches/{batchId}/resends` | The same file is sent again, same name and hash |

The wires are read in pages, not in one answer. A large source has about 400 wires a day, which is four or five pages.

### Technology

- **Wire II API:** Java 21 and Spring Boot on ECS Fargate. It is the only component that reads or writes the two tables.
- **File Builder:** the same stack, as a worker with an SQS listener and no database. It is not a Spring Batch application: the largest file is about 400 wires, a failed build is retried from the queue, and the batch row records how far it got. It uses the mapping library with a new fixed-width writer, and a PGP library for encryption and signing.
- **Tables:** DynamoDB global tables with conditional writes; an index by source and status, and one by batch id.
- **Schedule and queues:** EventBridge Scheduler, one schedule per source and cut time; SQS standard queues, each with a dead-letter queue.

Second region: the same stack on standby. Both tables are global. A cut is taken by one region only, because closing a batch is a conditional write on the batch row.

Parked, not deleted: the per-wire pipe and submit queue, the circuit breaker and its table, the path check, the FIS OPF API client and the conversion to the FIS JSON.

## 7. What each party has to do

| Party | What changes |
|---|---|
| Wire II | The new work of section 8 |
| PayX | Sends the source of every wire and its business date. Optional but useful: the id and the count of the source file, so a cut can report "85 of 90". Nothing else |
| Payment network gateway, external payments API | Nothing |
| MTA owners | Hand over the output layout, the parameter files, the settlement-account rules, the file names and schedule, one day of real files and acknowledgements. After cutover MTA is retired as planned |
| EFG | One route out to DFTP, one route back, key exchange |
| DFTP | Accepts the files from EFG, forwards them to FIS on the existing route, returns the acknowledgements, and stays available until OPF is left |
| FIS | Confirms the same files are accepted from the new sender; more than one file per source per day; a batch environment in UAT to test against; a file pattern for manual wires if they move to the file; one build or none for screening and FX, per the decision in section 9 |
| Operations | Takes over MTA's watch on files and acknowledgements; a resend procedure |
| Compliance and legal | Approval to move payment data from Capital One to Discover; the screening decision |

## 8. Estimate

High level, plus or minus 30 percent. Three developers, about 24 points a sprint, 5 points about one developer-week.

| # | New work for the file route | Points |
|---|---|---|
| F1 | Confirm the layout, file names, schedule and acknowledgements with the MTA owners and FIS; get sample files | 3 |
| F2 | Flat-file writer in the mapping library: the detail record for each wire type, header, trailer, fixed-width rules, tests against real files | 10 |
| F3 | What MTA adds today: settlement account, source codes, sequence numbers, window id | 5 |
| F4 | Batches table and batch endpoints in the Wire II API; a wire in exactly one file | 8 |
| F5 | File Builder: cut message, Turing, build, hash, encryption, outbound bucket | 8 |
| F6 | Cut schedule per source, holidays, the late-wire rule | 3 |
| F7 | File routes out and back: buckets, keys, EFG and DFTP routes, approvals. Our part only; the waiting time is outside the team | 5 |
| F8 | Return path: acknowledgement and reject reader, status to PayX | 5 |
| F9 | Reconciliation report, alarms, resend, runbook | 5 |
| F10 | Manual wires as a file source: their own file pattern and frequent cuts | 5 |
| F11 | Tests with the FIS batch component in UAT; cutover rehearsal per source | 5 |
| | **Total new work** | **62** |

| | API route | File route |
|---|---|---|
| Work common to both: intake, tables, Turing, status to PayX, Sweeper, environments, second region | same | same |
| Work only this route needs, still to build | about 41 points | about 62 points |
| Finished work set aside | none | about 15 points: FIS JSON conversion, FIS client, FIS stub |
| Build ends with the same team | mid February 2027 | early March 2027 |
| FIS code drops needed | two | one or none |
| What sets the date | The statement of work and both code drops | The file layout, the two file routes, FIS accepting a new sender and a manual-wire file |

Reading it:

- The file route is **more build, about one sprint**. It is not a shortcut for us.
- The biggest single unknown is F2 and F3. If the output layout has several record versions, or MTA applies rules nobody has written down, those 15 points can double.
- F10 falls away (minus 5) if manual wires stay keyed in OPF during the contingency.
- The waiting time for routes and approvals is usually longer than the work. It should start the day the decision is taken, before any code.
- What the file route gets for free: drawdowns, which are about a third of the daily volume, already work on the batch path. No end-to-end reference has to be invented, because FIS creates it for batch wires.
- What it loses: an answer per wire within seconds. The status is per file, minutes later.

Volumes for sizing: about 1,000 network wires a day in about nine files; Pulse and EPP are the large ones. Banks expect Pulse by 9:00 ET and the other network wires by 10:00 ET.

## 9. Sanctions (OFAC) screening and manual wires: the options

"Sanctions screening" and "OFAC screening" mean the same check here. FIS calls its step sanctions screening; PayX calls its stage OFAC.

These two belong together. If OPF no longer screens, nobody may key a wire in OPF, and manual wires need another way in.

**How OPF screens today.**

- Screening is OPF's last check before the bank. It comes after data validation, the risk filters and the duplicate check, so that a wire edited in OPF is screened after the edit.
- OPF sends each wire to its sanctions service (FSIS with the Acuity adapter, both at FIS). That service calls Compliance Link, Discover's screening system.
- A clear answer lets the wire go. An alert holds the wire in OPF until compliance decides in Compliance Link. The decision comes back to OPF, and a released wire may need its value date repaired.
- Held wires sit on the OPF work list, where the operations team sees them.
- Drawdown requests are not screened today.

**In the plan of record** PayX screens each wire before it reaches Wire II, and an FIS code drop removes the screening from OPF.

| Option | Screening | Manual wires | FIS work | For us | Catch |
|---|---|---|---|---|---|
| A | OPF keeps screening, as today | Stay keyed in OPF | None for screening | Smallest. No manual-wire file (minus 5 points) | Only possible if the screening behind OPF may keep running until OPF is left. The roles in OPF stay as they are |
| B | PayX screens. OPF screening removed | Keyed in OnePay, sent by file | One build to remove screening; a new file pattern for manual wires | As estimated | The flat record may not carry what a manual wire needs. Manual wires wait for the next cut, so cuts every 15 minutes or so. Access to OPF's own screen must be closed |
| C | Both screen during the contingency | Stay keyed in OPF | None | As A | Two places to work screening hits for network wires |

Pick: **A** for the contingency if it is allowed, with PayX skipping its own check on this route.

- One check instead of two, so a wire cannot stop for screening twice.
- Nothing is needed from FIS for screening.
- Wires no longer wait in PayX for screening, so fewer arrive late for a cut.
- Manual wires stay on a path that works today, and the new work drops from about 62 to about 57 points.

What A needs:

- Compliance Link and the Discover service in front of it stay until OPF is left. They are Discover-hosted. One plan retires them by May 2027; the platform they run on is said to stay to the end of 2027. This has to be settled first.
- PayX can skip its screening stage for these wires, and compliance agrees to rely on OPF's screening for them.
- Everyone accepts that a wire held for screening is held inside OPF, after its file was acknowledged. Wire II shows it as sent; the hold is seen on the OPF work list, as today.

If screening must leave OPF, **B**, and then the manual-wire file is the riskiest part of the whole route. The estimate in section 8 assumes B, the larger case.

## 10. Open risks and questions

**File and format (MTA owners)**

1. What is the exact layout of the file MTA sends to OPF, for each wire type? Is it the same record for credits, drawdowns, invoices and net items?
2. Which values does MTA add or change: settlement account, source code, sequence numbers, effective date, window id? Where are those rules written down?
3. Which characters and number formats does the file use (character set, signed amounts, padding)?
4. What are the file names and the file id in the header, and must they follow a sequence?
5. Can we have one day of real files and their acknowledgements for every source, to test against?

**FIS**

6. Does the batch component take more than one file per source per day? "Send 85 now, 5 later" depends on it.
7. What comes back, when, and in which form: one acknowledgement per file, a second one when OPF has the instructions, and anything per wire? Today a single rejected record is visible only on OPF's screens.
8. How does FIS detect a file sent twice: by name, by hash, by file id? What should a resend look like?
9. Is the same file accepted from a new sender with no change, or does that need a change request or a second statement of work? Is UAT support for the batch path included?
10. Can a file pattern be set up for manual wires, and does the flat record carry what a manual wire needs (free-text beneficiary details, charges, FX)?
11. Can the batch path start the FX step for a cross-currency wire?
12. Was the batch component due to be switched off after cutover? If yes, it must stay until OPF is left.

**Routes and approvals**

13. Moving payment data from Capital One to Discover is not approved today; only the other direction is. Who approves it, and how long does it take?
14. May DFTP keep running after 17 May 2027 for this one route? If not, the straight route from Capital One to FIS has to be set up, and that is new work for FIS.
15. How long do the two file hops take end to end? With bank cut-offs at 9:00 and 10:00 ET the cut times move earlier by that amount.
16. Who holds the PGP keys on each leg, and does FIS need a new key if the sender changes?

**Screening and manual wires**

17. Which option of section 9 applies? It decides the FIS build, the manual-wire file and the access to OPF's screen.
18. May Compliance Link and the Discover service in front of it keep running until OPF is left, including after 17 May 2027? And can PayX skip its screening stage for the wires of this route, with compliance agreeing to rely on OPF's screening for them?

**PayX and reconciliation**

19. Does every wire arrive with its source and business date? The source is an open point for the API route as well.
20. Can PayX pass the id and count of the source file? Without it Wire II cannot know that wires are missing; it only knows what arrived.
21. What happens to a wire that arrives after the last cut of the day: next business day, a late file, or a manual step?

**Operations and program**

22. Who watches files and acknowledgements each morning once MTA is gone, and who may trigger a resend?
23. Status to PayX becomes "sent in a file and acknowledged", minutes later, not an answer per wire. Is that enough for PayX and for the channels?
24. The route lives from cutover until OPF is left. Is one extra sprint of build plus the route approvals worth it for that period, compared with going straight to Phase 2?

## 11. Next steps

1. Ask the MTA owners for the output layout, the parameter files and one day of files and acknowledgements. This closes questions 1 to 5 and makes F2 and F3 a real number.
2. Send FIS questions 6 to 12 with the next round of questions.
3. Raise the two approvals now: data from Capital One to Discover, and DFTP after 17 May 2027.
4. Get the screening decision of section 9.
5. Keep building what both routes share. Do not start file-only work before items 1 to 3 have an answer.
6. Decide by mid December. If the file route is chosen, its work starts in the first sprint of January.
