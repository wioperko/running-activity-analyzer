# Running Activity Analyzer — Project Assumptions

**Document:** `docs/assumptions.md`
**Status:** Draft for review (agreed functional decisions; identified technical verification tasks remain)  
**Date:** 2026-12-02  
**Scope:** Version 1, Stages 1–4

> This document describes the intended behavior of the complete application. Stage 1 is complete; Stages 2–4 remain to be implemented. Unless explicitly marked as existing, interfaces and behaviors below are **requirements**, not claims about implemented code. Stage 1 decisions are documented in [`adr/decisions-stage-1.md`](adr/decisions-stage-1.md). If an older implementation-status note in that ADR conflicts with the completed Stage 1, its status must be updated (OQ-04).

## 1. Goal and Scope

### 1.1. Goal

The application is designed to read participant and sports activity records from JSON files, validate the records, and aggregate activity duration in minutes per participant and activity type.

Stage 1 implements domain models, JSON input handling, record validation, and conversion. The remaining application behavior, including aggregation, reporting, error handling, and CLI operation, will be specified in stage m03.

### 1.2. In scope

- Read participant and activity records from JSON files.
- Validate and convert individual records into domain objects.
- Store accepted records in in-memory repositories.
- Aggregate activity duration per participant and activity type.
- Provide a report of aggregated results.
- Provide a command-line interface for running the application.

### 1.3. Out of scope for version 1

Whether aggregated results can be exported to a file remains an open question for stage m03 (OQ-14).

### 1.4. Development stages and acceptance criteria


| Stage | Scope | Acceptance criteria |
|---|---|---|
| **1 — Domain and input foundations (complete)** | Domain models, JSON reader, record validators, converters and tests. | Accepted by mentor; 110 tests passed, 99% coverage in the last review. |
| **Documentation — Assumptions and specification** | Define requirements, document decisions, review assumptions and prepare specification. | Approved `docs/specification.md`. |
| **2 — In-memory repositories** | Store and retrieve accepted participant and activity records. | To be defined in m03. |
| **3 — Service** | Implement aggregation and other application behavior. | To be defined in m03. |
| **4 — CLI** | Provide command-line execution and report presentation. | To be defined in m03. |


A reviewed `docs/specification.md` follows this assumptions document before implementation of later stages.

## 2. Glossary

| Term | Definition |
|---|---|
| **Participant** | Person whose activities are analyzed; identified by `participant_id`. The only person term used in domain code. |
| **Activity** | One sports event belonging to a participant, with date, type and integer duration. |
| **ActivityType** | Closed `StrEnum`: `RUNNING`, `CYCLING`, `SWIMMING`, `STRENGTH`, `PILATES`. |
| **Record** | One JSON object from an input array before validation and conversion. |
| **Duration** | Whole number of minutes for a single activity. |
| **Validation** | Checking raw field and dataset constraints; yields structured `ValidationError` entries. |
| **Conversion** | Transforming a validated raw JSON record into a domain object. |
| **Aggregation** | Summing duration by `(participant_id, ActivityType)` and deriving participant totals. |
| **Accepted record** | A record that has passed every required check, including dataset-level integrity rules. |
| **Rejected record** | An input record excluded from accepted data due to one or more errors. One record can have multiple errors. |
| **Error report** | Information about invalid records and errors encountered during data processing; presentation format to be defined in m03. |
| **Date range** | Optional inclusive pair of start and end dates filtering activities. |
| **LoadResult** | Outcome of a data-loading operation: accepted records, detailed errors, and count of rejected records. |

## 3. Data Model

### 3.1. Participant

| JSON field | JSON type | Required | Rule | Example |
|---|---|---|---|---|
| `participant_id` | string | Yes | Full match `P[0-9]{3,}`; unique among accepted participants | `"P001"` |
| `first_name` | string | Yes | Non-empty after trimming whitespace | `"Anna"` |
| `last_name` | string | Yes | Non-empty after trimming whitespace | `"Kowalska"` |
| `birth_date` | string | Yes | Real calendar date in exact `YYYY-MM-DD` form, not in the future | `"1994-06-15"` |
| `email` | string | Yes | Valid email address under the project's `email-validator` validation | `"anna@example.com"` |

The `Participant` domain model stores `birth_date` as `datetime.date`; `Participant` is a frozen, slotted dataclass. No minimum participant age is required.

### 3.2. Activity

| JSON field | JSON type | Required | Rule | Example |
|---|---|---|---|---|
| `activity_id` | string | Yes | Full match `A[0-9]{3,}` | `"A001"` |
| `participant_id` | string | Yes | Full match `P[0-9]{3,}` | `"P001"` |
| `date` | string | Yes | Real calendar date in exact `YYYY-MM-DD` form, not in the future | `"2026-09-15"` |
| `activity_type` | string | Yes | One of five case-sensitive `ActivityType` values | `"RUNNING"` |
| `duration_minutes` | integer | Yes | Integer 1–1440 inclusive; booleans are invalid | `45` |

The `Activity` domain model stores the JSON `date` field as `performed_on: datetime.date` and stores `activity_type` as an `ActivityType` enum. It is a frozen, slotted dataclass. 
Identifiers are case-sensitive strings. The target identifier format
uses ASCII digits (`[0-9]`).

**To be implemented:** The current Stage 1 validator uses `\d`,
which also accepts Unicode decimal digits. The validator will be
updated to accept ASCII digits only.

**Additional JSON fields:** The current validators ignore
unrecognized JSON fields. They do not reject records solely
because extra fields are present.

Dataset-level validation rules, including identifier uniqueness
and participant-reference integrity, will be specified in stage m03.


## 4. Input and Output Formats

### 4.1. Input files

- `data/participants.json`: UTF-8 encoded JSON array of participant objects.
- `data/activities.json`: UTF-8 encoded JSON array of activity objects.
- Each top-level value must be an array; each element must be a JSON object.
- `[]` is a valid, empty dataset. An empty file (zero bytes), malformed JSON, or a non-array top-level value is a fatal input error.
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

### 4.2. Output Formats

The output and error-report formats will be defined in stage m03,
after decisions D8–D15 have been finalized.

## 5. Validation Rules (VR)

A single invalid record may produce multiple ValidationError objects. Each error contains a record_id, field_name, and message. The error messages below match the current Stage 1 validators. Missing required field errors are ordered alphabetically by field name.

### 5.1. Required fields and identifiers

- **VR-01 — Required fields.** Each participant record must contain `participant_id`, `first_name`, `last_name`, `birth_date`, `email`. Each activity record must contain `activity_id`, `participant_id`, `date`, `activity_type`, `duration_minutes`. A missing field produces `Missing required key: {field_name}`. Valid: all keys present. Invalid: participant without `email`. Missing field errors are ordered by field name.
- **VR-02 — Participant ID.** `participant_id` must be a string fully matching `P[0-9]{3,}`. Valid: `"P001"`; invalid: `"P01"`. Exact error message: `Invalid participant ID format`.
- **VR-03 — Activity ID.** `activity_id` must be a string fully matching `A[0-9]{3,}`. Valid: `"A001"`; invalid: `"A01"`. Exact error message: `Invalid activity ID format`.

**To be implemented:** The current validator accepts Unicode decimal digits (`\d`). ID validation will be restricted to ASCII digits (`[0-9]`).

### 5.2. Participant fields
- **VR-04 — First name.** `first_name` must be a non-empty string after stripping whitespace. Valid: `"Anna"`; invalid: `"   "`. Exact error message: `first_name must be a non-empty string`.
- **VR-05 — Last name.** `last_name` must be a non-empty string after stripping whitespace. Valid: `"Kowalska"`; invalid: `""`. Exact error message: `last_name must be a non-empty string`.
- **VR-06 — Email.** `email` must pass the project's email validator; this does not prove that the mailbox exists. Valid: `"anna@example.com"`; invalid: `"anna.example.com"`. Exact error message: `Invalid email address`.
- **VR-07 — Birth date.** `birth_date` must be a real calendar date expressed in exact `YYYY-MM-DD` form and no later than the date of validation. Valid: `"1994-06-15"`; invalid format: `"1994-02-30"`, `"19940615"`; invalid future date: tomorrow's date.
  - Invalid format error: `Invalid birth date; expected YYYY-MM-DD`
  - Future date error: `Birth date cannot be in the future`
  - There is no minimum allowed birth date.
  - Birth dates are compared against the current system date.

### 5.3. Activity fields

- **VR-08 — Activity date.** `date` must be a real calendar date in exact `YYYY-MM-DD` form, no later than the date of validation. Valid: `"2026-09-15"`; invalid: `"2026-02-30"`, `"20260915"`, `"2099-01-01"`. Messages: `Invalid activity date`, `Activity date cannot be in the future`.
  - Activity dates are compared against the current system date.
- **VR-09 — Activity type.** `activity_type` must be a string exactly equal to one of `RUNNING`, `CYCLING`, `SWIMMING`, `STRENGTH`, `PILATES`. Values are case-sensitive. Valid: `"RUNNING"`; invalid: `"Running"`. Message: `Invalid activity_type`.
- **VR-10 — Activity duration.** `duration_minutes` must be an integer within `[1, 1440]`, excluding booleans. Valid: `1`, `45`, `1440`; invalid: `0`, `-10`, `1441`, `52.5`, `true`, `"45"`. Message: `Duration must be between 1 and 1440 minutes`.

### 5.4. Dataset-level validation

Dataset-level validation rules will be defined in stage m03,
after decisions D8-D15 have been finalized.

### 5.5 Additional JSON fields

Additional JSON fields are allowed and ignored by the validator.
Only the required fields and their values are validated.

## 6. Error Handling (EH)

This section will be defined in stage m03,
after decisions D8–D15 have been finalized.

## 7. Functional Requirements (FR)

This section will be defined in stage m03,
after decisions D8–D15 have been finalized.

## 8. Non-functional Requirements (NFR)

This section will be defined in stage m03,
after decisions D8–D15 have been finalized.

## 9. Architecture and Contracts

This section will be defined in stage m03,
after decisions D8–D15 have been finalized.

## 10. Acceptance Scenarios (SC)

This section will be defined in stage m03,
after decisions D8–D15 have been finalized.

## 11. Project Decisions and Open Questions

### 11.1. Stage 1 decisions and rationale

The original, detailed rationale for decisions **D1–D7 and D16–D18** is recorded in [adr/decisions-stage-1.md](adr/decisions-stage-1.md).
The decisions are summarized below.

| ID | Decision and rationale |
|---|---|
| **D1** | Uppercase `ActivityType` values in JSON; avoids ambiguous spellings. |
| **D2** | Exactly five sport types; closed enum makes validation deterministic. |
| **D3** | Whole minutes as `int`; sufficient for required reporting, avoids fractional-minute semantics. |
| **D4** | Inclusive 1–1440-minute limit; excludes zero/negative and caps a single activity at one day. |
| **D5** | Store `birth_date`, not age; date is stable over time. |
| **D6** | Participant and activity IDs use `P[0-9]{3,}` and `A[0-9]{3,}`. ASCII digits provide a consistent identifier format. **To be implemented:** replace `\d` in the current validator. |
| **D7** | Exact ISO calendar date, no future activity; avoids ambiguous or not-yet-performed activities. |
| **D16** | No writing participant or activity records back to JSON files in version 1; the application only reads source records. |
| **D17** | Custom validators, converters and `ValidationResult`; supports learning typing, validation and testing. |
| **D18** | Use `Participant` consistently; avoids inconsistent domain terminology. |

**Email validation decision**

The `email-validator` library provides built-in email validation rules
and is easier to maintain than a custom regular expression.
It raises an `EmailNotValidError` exception, which can be caught and handled.

The application uses `check_deliverability=False` because it processes
data from JSON files and does not send emails. DNS checks are therefore
unnecessary and would introduce an additional dependency on network availability.

### 11.2. Open questions for stage m03

| ID | Related decision | Open question | Owner | Stage |
|---|---|---|---|---|
| OQ-06 | D8 | How should invalid records be handled? | Project author | m03 |
| OQ-07 | D9 | How should activities referencing unknown participants be handled? | Project author | m03 |
| OQ-08 | D10 | How should duplicate identifiers be handled? | Project author | m03 |
| OQ-09 | D11 | How should activity durations be aggregated? | Project author | m03 |
| OQ-10 | D12 | How should report results be sorted and presented? | Project author | m03 |
| OQ-11 | D13 | Should the application support date-range filtering? | Project author | m03 |
| OQ-12 | D14 | What report and error-output formats should the application use? | Project author | m03 |
| OQ-13 | D15 | How should the application be launched and configured? | Project author | m03 |
| OQ-14 | D14/D15 | Should the aggregated report be exportable to a file? | Project author | m03 |

### 11.3. Verification tasks for stage m02

| ID | Verification task | Owner | Status |
|---|---|---|---|
| VT-01 | Verify that ADR status reflects approved Stage 1 decisions and that README and sample files are consistent with the implementation. | Project author | Pending |
| VT-02 | Verify validation behavior and error messages against the current code and tests (VR-01–VR-10). | Project author | In progress |

### 11.4. Review status

This document contains the assumptions prepared for stage m02.
Decisions D8–D15 and the related behavioral requirements remain
open and will be addressed in stage m03. The final specification
will be prepared and reviewed in stage m04.
