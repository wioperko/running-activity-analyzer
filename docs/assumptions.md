# Running Activity Analyzer — Project Assumptions

**Document:** `docs/assumptions.md`
**Status:** Draft for review (agreed functional decisions; identified technical verification tasks remain)  
**Date:** 2026-12-02  
**Scope:** Version 1, Stages 1–4

> This document describes the intended behavior of the complete application. Stage 1 is complete; Stages 2–4 remain to be implemented. Unless explicitly marked as existing, interfaces and behaviors below are **requirements**, not claims about implemented code. Stage 1 decisions are documented in [`adr/decisions-stage-1.md`](adr/decisions-stage-1.md). If an older implementation-status note in that ADR conflicts with the completed Stage 1, its status must be updated (OQ-04).

## 1. Goal and Scope

### 1.1. Goal

The application reads participant and sports activity records from two JSON files, validates the records, retains accepted records, optionally filters activities by an inclusive date range, and aggregates the duration in minutes per participant and activity type. It displays a text report in the terminal and reports invalid records without interrupting processing of otherwise usable data. Fatal input or CLI errors prevent report generation.

### 1.2. In scope

- Read participant and activity JSON arrays from specified files.
- Validate required fields, field values, identifier uniqueness and participant references.
- Skip and report invalid records; continue processing accepted records (no strict mode).
- Aggregate minutes per `participant_id` and `ActivityType`, with totals per participant.
- Filter accepted activities using an optional inclusive start/end date range.
- Include accepted participants with no qualifying activities (`TOTAL: 0 min`).
- Sort participants and activity types according to FR-07.
- Display a text report and a separate error report in the terminal.
- Run through a command-line interface based on `argparse`.

### 1.3. Out of scope for version 1

GUI, database persistence, modifying or saving source JSON files, exporting reports to CSV/Excel/JSON, charts, advanced sports statistics, external APIs, asynchronous or parallel processing, filtering by activity type, strict validation mode, and age-based participation limits. Activity dates are **not** cross-checked against the participant's date of birth.

### 1.4. Development stages and acceptance criteria

| Stage | Scope | Acceptance criteria |
|---|---|---|
| **1 — Domain and input foundations (complete)** | Domain models (`Participant`, `Activity`, `ActivityType`), JSON reader, record validators, converters, tests. | Valid sample data is read, validated and converted; validators return structured errors; automated checks pass. Mentor accepted Stage 1 (110 tests, 99% coverage in the last review). |
| **2 — In-memory repositories** | Import valid records, enforce uniqueness and referential integrity, retain `LoadResult` with accepted records, errors and rejected counts. | VR-11–VR-13 and EH-03–EH-05 pass tests, including the first-*fully*-valid occurrence rule. |
| **3 — Aggregation** | Optional date filter, totals by participant/type, participant summaries, sorting. | FR-04–FR-07 and related acceptance scenarios pass tests; participants with zero activity appear. |
| **4 — CLI and reporting** | `argparse`, text formatting, stdout/stderr, exit codes, integration tests and performance measurement. | FR-01, FR-08–FR-09, EH-01–EH-06, SC-01–SC-10 and NFR checks pass; no output files are written. |

A reviewed `docs/specification.md` follows this assumptions document before implementation of later stages.

## 2. Glossary

| Term | Definition |
|---|---|
| **Participant** | Person whose activities are analyzed; identified by `participant_id`. The only person term used in domain code. |
| **Activity** | One sports event belonging to a participant, with date, type and integer duration. |
| **ActivityType** | Closed `StrEnum`: `RUNNING`, `CYCLING`, `SWIMMING`, `STRENGTH`, `PILATES` (in this enum order). |
| **Record** | One JSON object from an input array before validation and conversion. |
| **Duration** | Whole number of minutes for a single activity. |
| **Validation** | Checking raw field and dataset constraints; yields structured `ValidationError` entries. |
| **Conversion** | Transforming a validated raw JSON record into a domain object. |
| **Aggregation** | Summing duration by `(participant_id, ActivityType)` and deriving participant totals. |
| **Accepted record** | A record that has passed every required check, including dataset-level integrity rules. |
| **Rejected record** | An input record excluded from accepted data due to one or more errors. One record can have multiple errors. |
| **Error report** | Terminal section describing rejected records and validation/processing errors. |
| **Date range** | Optional inclusive pair of start and end dates filtering activities. |
| **LoadResult** | Outcome of a data-loading operation: accepted records, detailed errors, and count of rejected records. |

## 3. Data Model

### 3.1. Participant

| JSON field | JSON type | Required | Rule | Example |
|---|---|---|---|---|
| `participant_id` | string | Yes | Full match `P\d{3,}`; unique among accepted participants | `"P001"` |
| `first_name` | string | Yes | Non-empty after trimming whitespace | `"Anna"` |
| `last_name` | string | Yes | Non-empty after trimming whitespace | `"Kowalska"` |
| `birth_date` | string | Yes | Real calendar date in exact `YYYY-MM-DD` form, not in the future | `"1994-06-15"` |
| `email` | string | Yes | Valid email address under the project's `email-validator` validation | `"anna@example.com"` |

The `Participant` domain model stores `birth_date` as `datetime.date`; `Participant` is a frozen, slotted dataclass. No minimum participant age is required.

### 3.2. Activity

| JSON field | JSON type | Required | Rule | Example |
|---|---|---|---|---|
| `activity_id` | string | Yes | Full match `A\d{3,}`; unique among accepted activities | `"A001"` |
| `participant_id` | string | Yes | Valid participant identifier referencing an **accepted** participant | `"P001"` |
| `date` | string | Yes | Real calendar date in exact `YYYY-MM-DD` form, not in the future | `"2026-09-15"` |
| `activity_type` | string | Yes | One of five case-sensitive `ActivityType` values | `"RUNNING"` |
| `duration_minutes` | integer | Yes | Integer 1–1440 inclusive; booleans are invalid | `45` |

The `Activity` domain model stores the JSON `date` field as `performed_on: datetime.date` and stores `activity_type` as an `ActivityType` enum. It is a frozen, slotted dataclass. All identifiers refer to raw strings; matching is case-sensitive. Python regex `\d` recognizes Unicode decimal digits as well as ASCII digits (accepted Stage 1 behavior); this is not silently narrowed to `[0-9]`.

**Schema boundary:** The accepted Stage 1 validators enforce the defined required fields. Whether unspecified *extra* JSON keys are ignored or rejected must be checked against the final implementation before the reviewed specification is signed off (OQ-05); no new rejection rule is implied here.

## 4. Input and Output Formats

### 4.1. Input files

- `participants.json`: UTF-8 encoded JSON array of participant objects.
- `activities.json`: UTF-8 encoded JSON array of activity objects.
- Each top-level value must be an array; each element must be a JSON object.
- `[]` is a valid, empty dataset. An empty file (zero bytes), malformed JSON, or a non-array top-level value is a fatal input error (EH-02).
- Input paths are provided through CLI parameters; no hard-coded paths are assumed.

**Example `participants.json`:**

```json
[
  {"participant_id":"P001","first_name":"Anna","last_name":"Kowalska","birth_date":"1994-06-15","email":"anna@example.com"},
  {"participant_id":"P002","first_name":"Jan","last_name":"Nowak","birth_date":"1992-03-10","email":"jan@example.com"},
  {"participant_id":"P003","first_name":"Ewa","last_name":"Zielińska","birth_date":"1995-08-21","email":"ewa@example.com"}
]
```

**Example `activities.json`:**

```json
[
  {"activity_id":"A001","participant_id":"P001","date":"2026-09-15","activity_type":"RUNNING","duration_minutes":45},
  {"activity_id":"A002","participant_id":"P001","date":"2026-09-16","activity_type":"RUNNING","duration_minutes":60},
  {"activity_id":"A003","participant_id":"P001","date":"2026-09-17","activity_type":"PILATES","duration_minutes":30},
  {"activity_id":"A004","participant_id":"P002","date":"2026-09-17","activity_type":"CYCLING","duration_minutes":90}
]
```

### 4.2. Standard text output

The report is printed to `stdout`. Participants are shown in FR-07 order. Each participant has a heading of the form `<first_name> <last_name> (<participant_id>)`, then indented nonzero activity-type totals (`  <TYPE>: <minutes> min`) and finally `  TOTAL: <minutes> min`. Empty lines separate participant blocks. Activity types with zero total do not appear. For the input above:

```text
Anna Kowalska (P001)
  RUNNING: 105 min
  PILATES: 30 min
  TOTAL: 135 min

Jan Nowak (P002)
  CYCLING: 90 min
  TOTAL: 90 min

Ewa Zielińska (P003)
  TOTAL: 0 min
```

If no participants are accepted, stdout contains exactly:

```text
No participants found.
```

### Error Report Format

Validation and dataset integrity errors are printed to stderr
using the following format:

```text
ERROR REPORT
------------
Rejected records: {rejected_count}
Validation errors: {error_count}

[{record_id}] {field_name}: {message}
```

Each error occupies a separate line.

If the record identifier is missing or invalid, display
`unknown` instead of the identifier.

Errors are displayed in processing order:
participants first, activities second.

The error report is omitted when no records are rejected.

Fatal input errors are printed to stderr as:
`ERROR: {message}`.

CLI argument errors use the default argparse error format.
No aggregation report is generated after a fatal error.

### 4.3. Error output

When errors exist, a separate `ERROR REPORT` is printed to `stderr` with the number of rejected records, number of detailed errors and one entry per error including record identifier (or an indication that it is unavailable), field and message. A **provisional** presentation contract is:

```text
ERROR REPORT
------------
Rejected records: 1
Validation errors: 2
A002 | date | Invalid activity date
A002 | duration_minutes | Duration must be between 1 and 1440 minutes
```

The example is illustrative of the layout; final exact separators, unavailable-ID rendering and error order are still OQ-01. The rejection/error counters are distinct. No errors section is displayed if there are no rejected records or detailed errors. Fatal errors also go to `stderr` and suppress the aggregation report. Neither results nor logs are saved to disk.

## 5. Validation Rules (VR)

Errors for an individually invalid record may contain more than one `ValidationError`. The existing validation error structure contains `record_id: str | None`, `field_name: str`, and `message: str`. The specified messages below reflect available Stage 1 evidence or documented target behavior; messages marked **TBD** require implementation/verification before specification approval (OQ-01/OQ-05).

### 5.1. Required fields and identifiers

- **VR-01 — Required fields.** Each participant record must contain `participant_id`, `first_name`, `last_name`, `birth_date`, `email`. Each activity record must contain `activity_id`, `participant_id`, `date`, `activity_type`, `duration_minutes`. A missing field produces `Missing required key: {field_name}`. Valid: all keys present. Invalid: participant without `email`. Missing field errors are ordered by field name.
- **VR-02 — Participant ID.** `participant_id` must be a string fully matching `P\d{3,}`. Valid: `"P001"`; invalid: `"P01"`. Message: `Invalid participant ID format` (**verify exact current string, OQ-05**).
- **VR-03 — Activity ID.** `activity_id` must be a string fully matching `A\d{3,}`. Valid: `"A001"`; invalid: `"A01"`. Message: `Invalid activity ID format` (**verify exact current string, OQ-05**).

### 5.2. Participant fields
- **VR-04 — First name.** `first_name` must be a non-empty string after stripping whitespace. Valid: `"Anna"`; invalid: `"   "`. Exact error message: `first_name must be a non-empty string`.
- **VR-05 — Last name.** `last_name` must be a non-empty string after stripping whitespace. Valid: `"Kowalska"`; invalid: `""`. Exact error message: `last_name must be a non-empty string`.
- **VR-06 — Email.** `email` must pass the project's email validator; this does not prove that the mailbox exists. Valid: `"anna@example.com"`; invalid: `"anna.example.com"`. Exact error message: `Invalid email address`.
- **VR-07 — Birth date.** `birth_date` must be a real calendar date expressed in exact `YYYY-MM-DD` form and no later than the date of validation. Valid: `"1994-06-15"`; invalid format: `"1994-02-30"`, `"19940615"`; invalid future date: tomorrow's date.
  - Invalid format error: `Invalid birth date; expected YYYY-MM-DD`
  - Future date error: `Birth date cannot be in the future`

### 5.3. Activity fields

- **VR-08 — Activity date.** `date` must be a real calendar date in exact `YYYY-MM-DD` form, no later than the date of validation. Valid: `"2026-09-15"`; invalid: `"2026-02-30"`, `"20260915"`, `"2099-01-01"`. Messages: `Invalid activity date`, `Activity date cannot be in the future`.
- **VR-09 — Activity type.** `activity_type` must be a string exactly equal to one of `RUNNING`, `CYCLING`, `SWIMMING`, `STRENGTH`, `PILATES`. Values are case-sensitive. Valid: `"RUNNING"`; invalid: `"Running"`. Message: `Invalid activity_type`.
- **VR-10 — Activity duration.** `duration_minutes` must be an integer within `[1, 1440]`, excluding booleans. Valid: `1`, `45`, `1440`; invalid: `0`, `-10`, `1441`, `52.5`, `true`, `"45"`. Message: `Duration must be between 1 and 1440 minutes`.

### 5.4. Dataset rules

- **VR-11 — Unique participant ID.** Among individually valid participant records, the first occurrence of each `participant_id` is accepted; each later valid candidate with that ID is rejected and reported. Invalid records do not reserve IDs. Valid: `P001, P002`; invalid: two individually valid `P001` records. Exact error message: `Duplicate participant_id: {value}`.
- **VR-12 — Unique activity ID.** The first activity record that passes **both** individual validation and participant-reference validation reserves its `activity_id`. Later fully valid candidates with that ID are rejected as duplicates. An activity rejected for an unknown/unaccepted participant does **not** reserve its ID. Valid: `A001, A002`; invalid: repeated fully valid `A001`.  Exact error message: `Duplicate activity_id: {value}`.
- **VR-13 — Participant reference integrity.** An activity can be accepted only if its `participant_id` refers to an **accepted** participant. Valid: accepted `P001` referenced by `A001`; invalid: missing or rejected `P999` referenced by `A002`. Exact error message: `Unknown participant_id: {value}`.

**Processing order:** Validate and accept participants first; process activities in source order. For each activity, perform individual validation, then participant-reference validation, then duplicate acceptance check. Add IDs to the accepted-ID set only after all applicable checks pass. Apply date-range filtering to already accepted activities, **after** validation and integrity checks but **before** aggregation. Out-of-range records are not validation errors.

## 6. Error Handling (EH)

| ID | Condition | Required behavior |
|---|---|---|
| **EH-01** | Input file absent, unreadable or inaccessible | Print a fatal error to stderr, no aggregation report, exit `1`. |
| **EH-02** | Invalid JSON, empty file, top-level non-array or a structurally unusable file | Print a fatal error to stderr, no aggregation report, exit `1`. An array containing non-object elements is treated as structurally invalid input (exit `1`). Invalid fields within an object are handled through EH-03 without aborting the entire file. |
| **EH-03** | Invalid individual record | Skip record, retain every applicable validation error, continue processing other records, exit `3` if reporting completes. |
| **EH-04** | Duplicate identifier after an accepted occurrence | Reject the later eligible record, report duplicate, continue; do not overwrite the accepted record. |
| **EH-05** | Activity references missing or rejected participant | Reject activity, report reference error, continue; it does not reserve its activity ID. |
| **EH-06** | Missing/invalid CLI argument, malformed range date, only one range endpoint or start later than end | Show a meaningful error on stderr, no aggregation report, exit `2` (`argparse` convention). |

**Exit code contract:** `0` = successful report, zero rejected records; `1` = fatal input/read/structure error; `2` = invalid CLI arguments; `3` = report generated with at least one rejected record. When multiple conditions exist, fatal input or CLI failures suppress the report and take precedence over partial success. If no participants exist, valid `[]` is not a fatal error; rejected activities still lead to exit `3`. CLI arguments are validated before input files are read.
Invalid CLI arguments therefore take precedence over
file-reading errors.

**Counters:** `rejected_count` counts input records excluded for errors (not valid records excluded solely by the date filter). `len(errors)` counts detailed errors; a rejected record may yield more than one error. Records missing valid IDs must still be counted as rejected. Fatal input failures are not counted as rejected data records.

## 7. Functional Requirements (FR)

- **FR-01 — Input.** Read UTF-8 JSON arrays from two user-specified file paths, one for participants and one for activities.
- **FR-02 — Record validation.** Apply VR-01–VR-10, skip invalid records and report all applicable validation errors while continuing with valid records. Each invalid record is counted as rejected once, regardless of the number of validation errors.
- **FR-03 — Dataset integrity.** Apply VR-11–VR-13; retain first fully valid record per ID, with an activity ID reserved only after reference integrity succeeds.
- **FR-04 — Date filtering.** Accept either neither or both inclusive endpoints `start_date` and `end_date`. Require `start_date <= end_date`. With no endpoints, use all accepted activities. Validate and deduplicate before filtering.
- **FR-05 — Aggregation.** Sum `duration_minutes` per `participant_id` and `ActivityType` and calculate each participant's total across activity types. Do not mix participants' times.
- **FR-06 — Zero-activity participants.** Include every accepted participant, including those with no accepted/in-range activities, with `TOTAL: 0 min`. When no participants are accepted, output `No participants found.`.
- **FR-07 — Sorting.** Sort participants ascending by `(last_name.casefold(), first_name.casefold(), participant_id)`; this is **not** Polish locale collation. Sort activity types descending by aggregated minutes, using the order of the `ActivityType` enum as tie-breaker. Omit activity types with zero duration.
- **FR-08 — Text report.** Render per-participant blocks as defined in §4.2 on stdout. Print detailed errors and distinct counts on stderr when present. Do not save an output file.
- **FR-09 — CLI.** Invoke with `uv run python main.py --participants PATH --activities PATH` and optionally `--from YYYY-MM-DD --to YYYY-MM-DD`; implement using `argparse`. No package-installed command is required.

## 8. Non-functional Requirements (NFR)

- **NFR-01 — Runtime.** Python 3.13; dependency management by `uv`.
- **NFR-02 — Typing.** Strict static type checking must pass with `mypy --strict`.
- **NFR-03 — Code quality.** `ruff check .` and `ruff format --check .` must pass without errors.
- **NFR-04 — Automated tests.** Use `pytest`; overall measured code coverage must be at least **90%**. Stage 1's previously reported coverage is not a guarantee of later-stage coverage.
- **NFR-05 — Performance.** Support input datasets of **up to 1,000 participant records and 10,000 activity records**, including invalid and duplicate records. The target processing time is **no more than 5 seconds** for reading, validating, accepting, filtering, aggregating and preparing the text report (excluding `uv` environment startup). Measure performance on a documented reference machine using representative local JSON files. Record the OS, CPU, Python version, dataset size, measurement method and result. This target has not yet been verified (OQ-03). No parallelism is required.
- **NFR-06 — Output and logging.** Normal report on stdout; errors on stderr. No log or report files. No requirement for configurable DEBUG/INFO logging.

## 9. Architecture and Contracts

### 9.1. Layers and dependency direction

1. `main.py` (CLI/composition): parse arguments, call loaders, aggregation and presentation, determine exit status.
2. Loading/repository layer (new): coordinate existing `JsonFileReader`, field validators, converters and in-memory repositories; preserve errors and rejected counts.
3. Domain/validation foundations (existing): `model.py`, `json_reader.py`, `validator.py`, `converter.py`; do not duplicate their responsibilities.
4. Aggregation service (new): perform date filtering, calculate activity durations and return summaries sorted according to FR-07. Independent of printing and file reading.
5. Report formatter (new): format summaries; CLI writes formatted results to stdout and errors to stderr.

**Dependency rule:** The aggregation service consumes accepted domain objects, not raw JSON, repository implementations, command-line argument objects, or terminal streams. The formatter consumes summaries and error records and does not perform validation. The CLI composes these operations. This is a data-flow description; a repository must not depend on the CLI or formatter.

### 9.2. Proposed Python contracts

The following signatures are **design targets**; they have not been implemented as part of Stage 1. No standalone `Protocol` interfaces are required.

```python
from dataclasses import dataclass
from datetime import date
from typing import Generic, TypeVar

T = TypeVar("T")

@dataclass(slots=True)
class LoadResult(Generic[T]):
    records: list[T]
    errors: list[ValidationError]
    rejected_count: int

class ParticipantRepository:
    def get_all(self) -> list[Participant]: ...
    def get_by_id(self, participant_id: str) -> Participant | None: ...

class ActivityRepository:
    def get_all(self) -> list[Activity]: ...
    def get_by_participant(self, participant_id: str) -> list[Activity]: ...

@dataclass(frozen=True, slots=True)
class ParticipantSummary:
    participant: Participant
    minutes_by_type: dict[ActivityType, int]
    total_minutes: int

def load_participants(path: str) -> LoadResult[Participant]: ...

def load_activities(
    path: str,
    accepted_participants: ParticipantRepository,
) -> LoadResult[Activity]: ...

def aggregate_activities(
    participants: list[Participant],
    activities: list[Activity],
    start_date: date | None = None,
    end_date: date | None = None,
) -> list[ParticipantSummary]: ...

def format_report(summaries: list[ParticipantSummary]) -> str: ...
```

The rejected_count includes records rejected because of field validation errors, duplicate identifiers or invalid participant references. 
Each rejected input record is counted exactly once, regardless of the number of errors. 

The signatures are schematic and presume imports of existing `Participant`, `Activity`, `ActivityType` and `ValidationError`. An implementation may prefer `Path` in loader signatures while preserving CLI behavior; this is a type-level choice, not a feature change. Repository storage may use dictionaries internally. Loading functions return accepted objects plus errors; they can construct repositories from accepted objects. `format_report([])` must yield `No participants found.`. A separate error formatter may receive errors and rejected counts; exact signature remains OQ-01.

### 9.3. Processing pipeline

```text
CLI arguments -> input JSON arrays -> participant field checks -> participant ID acceptance
              -> activity field checks -> accepted-participant references
              -> activity ID acceptance -> date filter -> aggregation by participant_id
              -> participant summaries -> sorting -> stdout report
              \-> accumulated detailed errors + rejected counts -> stderr error report
```

Fatal file or CLI errors halt before aggregation; no partially produced report is printed. The enum tie-breaker is its declared iteration order: `RUNNING`, `CYCLING`, `SWIMMING`, `STRENGTH`, `PILATES`; confirm this against the final model as OQ-02.

## 10. Acceptance Scenarios (SC)

Each scenario has explicit inputs, action and expected observable outcome. Except where stated otherwise, records have valid remaining fields, unique IDs and valid dates, and referenced participants exist. Every FR is referenced by at least one SC.

### SC-01 — Valid files and ordinary execution (FR-01)

**Given:** A UTF-8 participant JSON array containing P001 and P002, and an activity JSON array containing three valid activities referencing them. **When:** The CLI is run with both paths. **Then:** Two participants and three activities are accepted; a report is printed on stdout; no error report appears; exit code is `0`.

### SC-02 — Invalid record does not stop analysis (FR-02, EH-03)

**Given:** Accepted participant P001; three otherwise valid activities `A001` (RUNNING, 45 min), `A002` (RUNNING, -10 min), `A003` (RUNNING, 30 min). **When:** Both files are processed. **Then:** `A002` is rejected; P001 has `RUNNING: 75 min` and `TOTAL: 75 min`; rejected count is 1, detailed error count is 1, exit code is `3`.

### SC-03 — References and duplicate IDs (FR-03, VR-11–VR-13)

**Given:** Accepted participants P001 (Anna Kowalska) and P002 (Jan Nowak); the following otherwise valid activities in input order: `A001/P999/45`, `A001/P001/60`, `A001/P002/30`, `A002/P002/40` (all RUNNING). **When:** The activity dataset is processed. **Then:** First `A001` is rejected for unknown participant and does not reserve `A001`; second is accepted; third rejected as duplicate; `A002` accepted. P001 total = 60 min, P002 total = 40 min. There are exactly 2 rejected records, 2 detailed errors, exit code `3`.

### SC-04 — Inclusive date filtering (FR-04)

**Given:** P001 with five otherwise valid activities: `2026-09-09 RUNNING 30`, `2026-09-10 RUNNING 45`, `2026-09-15 RUNNING 60`, `2026-09-20 PILATES 30`, `2026-09-21 RUNNING 40`. **When:** Run with `--from 2026-09-10 --to 2026-09-20`. **Then:** `RUNNING: 105 min`, `PILATES: 30 min`, `TOTAL: 135 min`; the out-of-range activities are not counted as rejected. When neither date argument is provided, all accepted activities are included and TOTAL = 205 min. Providing only one endpoint
is a CLI error (EH-06, exit code `2`).

### SC-05 — Aggregation per participant and type (FR-05)

**Given:** P001 RUNNING 45 + RUNNING 60 + PILATES 30; P002 RUNNING 25. **When:** Aggregate all accepted activities. **Then:** P001 RUNNING = 105, PILATES = 30, TOTAL = 135; P002 RUNNING = 25, TOTAL = 25. Times of different participants are not combined.

### SC-06 — Participants without activities and empty datasets (FR-06)

**Given:** P001 and P002 have activities, P003 has none. **When:** Report is generated. **Then:** P003 appears with `TOTAL: 0 min`. If P003 has only out-of-range activities, the result stays zero. For `participants=[]`, `activities=[]`, stdout is `No participants found.`, exit `0`. For valid participants with `activities=[]`, each has zero total, exit `0`. For `participants=[]` and an individually valid activity referencing P001, stdout is `No participants found.`, the activity is rejected and reported on stderr, exit `3`.

### SC-07 — Sort participants and types (FR-07)

**Given:** Participants P003 Jan Nowak, P001 Anna Kowalska, P002 Adam Nowak, P004 Anna nowak. A participant has RUNNING 90, CYCLING 30, PILATES 30. **When:** The report is sorted. **Then:** Participant order is P001, P002, P004, P003; type order is RUNNING, CYCLING, PILATES (enum order breaks 30-minute tie). Case-insensitive ordering uses `casefold()`; it is not Polish-locale collation.

### SC-08 — Separate text and error outputs (FR-08)

**Given:** One valid participant, at least one valid activity and
one invalid activity with an impossible date and negative duration.
**When:** A report is generated.
**Then:**
- Aggregation results appear only on stdout.
- The error report appears on stderr.
- The error report contains `Rejected records: 1`
  and `Validation errors: 2`.
- Each error includes the record ID, field name and exact message.
- The application exits with code `3`.
- No report or log file is created.

### SC-09 — CLI parameters (FR-09)

**Given:** Two valid input files. **When:** Run `uv run python main.py --participants data/participants.json --activities data/activities.json`. **Then:** All accepted activities are considered. **When:** Both `--from` and `--to` are supplied as valid ordered dates. **Then:** Only accepted activities in that inclusive range contribute to totals.

### SC-10 — Invalid arguments and fatal input (FR-01, FR-09, EH-01, EH-02, EH-06)

| Given / when | Then |
|---|---|
| Missing `--participants` | CLI error on stderr, no aggregation report, exit `2`. |
| `--from` without `--to` | CLI error on stderr, no report, exit `2`. |
| `--from 2026-09-31` | Invalid date argument, exit `2`. |
| `--from 2026-09-21 --to 2026-09-20` | Invalid range order, exit `2`. |
| Nonexistent input file | Fatal file error on stderr, no report, exit `1`. |
| Invalid JSON or zero-byte input file | Fatal parsing error on stderr, no report, exit `1`. |
| Top-level JSON object instead of array | Fatal structure error, no report, exit `1`. |
| JSON array containing a non-object element (e.g. `[{"participant_id": "P001"}, 42]`) | Fatal structure error on stderr, no report, exit `1`. |

## 11. Project Decisions and Open Questions

### 11.1. Stage 1 decisions and rationale

The original, detailed rationale for decisions **D1–D7 and D16–D18** is recorded in [`adr/decisions-stage-1.md`](adr/decisions-stage-1.md). The decision content is summarized here; obsolete *implementation statuses* in the old ADR are tracked under OQ-04, not adopted as current status.

| ID | Decision and rationale |
|---|---|
| **D1** | Uppercase `ActivityType` values in JSON; avoids ambiguous spellings. |
| **D2** | Exactly five sport types; closed enum makes validation deterministic. |
| **D3** | Whole minutes as `int`; sufficient for required reporting, avoids fractional-minute semantics. |
| **D4** | Inclusive 1–1440-minute limit; excludes zero/negative and caps a single activity at one day. |
| **D5** | Store `birth_date`, not age; date is stable over time. |
| **D6** | `P\d{3,}` and `A\d{3,}` IDs, unique in respective accepted datasets; distinguishes entities. |
| **D7** | Exact ISO calendar date, no future activity; avoids ambiguous or not-yet-performed activities. |
| **D16** | No writing source records or exported reports in version 1; there is no corresponding use case. |
| **D17** | Custom validators, converters and `ValidationResult`; supports learning typing, validation and testing. |
| **D18** | Use `Participant` consistently; avoids inconsistent domain terminology. |

### 11.2. Decisions for Stages 2–4

| ID | Decision and rationale |
|---|---|
| **D8** | Skip invalid records and report errors; preserves usable data without strict-mode complexity. |
| **D9** | Reject activities referencing participants who were not accepted; prevents orphaned totals. |
| **D10** | First fully valid record wins; invalid records, including failed references, do not reserve IDs; preserves valid later data. |
| **D11** | Aggregate by `participant_id`, then attach participant information to summary; separates grouping key and presentation. |
| **D12** | Participants sorted by `casefold()` surname/first name/ID; activity types descending by minutes with enum tie-break; include zero-activity participants; yields stable readable output. |
| **D13** | Optional inclusive date range with both endpoints; a small, testable filter. |
| **D14** | Terminal-only text report and separate error output; no export feature needed. |
| **D15** | `argparse` CLI run using `uv run python main.py`; simple entry point without package console scripts. |

**Additional approved choices:** Concrete repository classes without `Protocol`; `LoadResult` conveys `records`, `errors` and `rejected_count`; no minimum age; no activity/birth-date cross-check; stdout for results and stderr for errors; exit codes 0/1/2/3 (EH); NFR-05 data limits and five-second target.

### 11.3. Open questions and verification tasks

These do **not** reopen settled product decisions. Owners and due milestones are explicit.

| ID | Required follow-up | Owner | Due |
|---|---|---|---|
| **OQ-01** | **RESOLVED** — Error-report format, missing-ID display and fatal-error presentation have been defined in §4.2. | Project author | Completed |
| **OQ-02** | Confirm `ActivityType` declaration order in final `model.py`; ensure tests use that tie-break order. | Project author | Before Stage 3 implementation |
| **OQ-03** | Define reference computer and measurement command; benchmark NFR-05 against 1,000 participants and 10,000 activities. | Project author | Before Stage 4 acceptance |
| **OQ-04** | Verify that the updated Stage 1 ADR is saved in the repository and reconcile README and sample filenames with the accepted implementation. | Project author | Before specification approval |
| **OQ-05** | Verify final validation behavior against tests, including extra-field handling and error ordering. Confirm consistency with VR-01–VR-13. | Project author | Before specification approval |

### 11.4. Consistency checklist for review

- [x] All required fields have type, requirement, constraints and examples (§3).
- [x] VR-01–VR-13, EH-01–EH-06, FR-01–FR-09, NFR-01–NFR-06 and SC-01–SC-10 are defined.
- [x] Every FR maps to at least one SC.
- [x] Partial success and fatal failures have distinct exit codes.
- [x] Rejected record count is separate from detailed error count.
- [x] Stage scope and acceptance criteria are stated.
- [x] Empty arrays, missing data, zero duration, booleans, unknown participants and duplicates are covered.
- [x] The sample report includes a participant with no activities.
- [x] Finalize exact error-report presentation (OQ-01).
- [ ] Verify remaining validation behavior against tests (OQ-05).
- [ ] Synchronize ADR, README and actual sample files (OQ-04).
- [ ] Confirm enum order and performance benchmark (OQ-02, OQ-03).

**Review conclusion:** This is the consolidated assumptions draft agreed during requirements review. Items marked TBD or OQ must be resolved before treating it as the formally approved implementation specification. The next documentation artifact is `docs/specification.md` after review.
