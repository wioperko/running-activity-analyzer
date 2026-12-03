# Project Decisions — Stage 1

> **Status: Stage 1 decisions accepted.**
>
> This document records decisions D1–D7 and D16–D18, their rationale and implementation status. Decisions for later stages are documented in [`../assumptions.md`](../assumptions.md).

## D1. Representation of activity types in JSON

**Decision:** `activity_type` values are uppercase, e.g. `"RUNNING"`. `ActivityType` inherits from `StrEnum`, and each enum value matches its name.

**Rationale:** A consistent representation simplifies validation and conversion; no multiple spellings need to be supported.

**Implementation status:** Implemented in the model and sample data.

## D2. List of activity types

**Decision:** The supported values are `RUNNING`, `CYCLING`, `SWIMMING`, `STRENGTH`, and `PILATES`. New types require a specification change.

**Rationale:** A closed set keeps the domain model, validator, examples, and documentation consistent.

**Implementation status:** Implemented in `ActivityType`.

## D3. Duration type

**Decision:** Activity duration is an `int` measured in whole minutes.

**Rationale:** Whole minutes are sufficient and support exact integer aggregation.

**Implementation status:** Implemented in the domain model, input types and example data.

## D4. Duration range

**Decision:** A single activity lasts from 1 to 1440 minutes, inclusive. Boolean values are not accepted as integers.

**Rationale:** Zero and negative values do not represent a completed activity; 1440 minutes equals one day.

**Implementation status:** Implemented and covered by boundary tests.

## D5. Participant date of birth

**Decision:** Store `birth_date`, not `age`. JSON uses the exact `YYYY-MM-DD` format; the domain object uses `datetime.date`. Future dates are rejected. No minimum participant age is required.

**Rationale:** Birth date is stable; age can be calculated when needed.

**Implementation status:** Implemented in model, validator and converter.

## D6. ID format and uniqueness

**Decision:** Participant IDs match `^P\d{3,}$`; activity IDs match `^A\d{3,}$` (full-string match). IDs are unique among accepted records of each entity type. Python regex `\d` also matches Unicode decimal digits.

**Rationale:** Prefixes distinguish entity types. Uniqueness prevents records being counted twice.

**Implementation status:** Pattern validation and `UniqueIdValidator` exist and were tested in Stage 1. The end-to-end rule **first fully valid record wins**, including checking participant references before reserving an activity ID, is scheduled for Stage 2 (D9–D10). This is not yet a claim about a completed repository pipeline.

## D7. Allowed activity dates

**Decision:** Activity dates must use exact `YYYY-MM-DD` syntax and cannot be later than the date of execution. Earlier dates are allowed.

**Rationale:** Canonical syntax avoids ambiguity; the dataset represents completed activities.

**Implementation status:** Implemented in `parse_iso_date` and the activity validator; covered by tests.

## D16. File writing

**Decision:** The first application version does not write source participant records, activity records or aggregated reports to files. Output is a text report in the terminal (D14).

**Rationale:** No current requirement justifies file writers; keeping them out avoids unnecessary implementation.

**Implementation status:** Excluded from the accepted Stage 1 scope. Earlier references to `FileWriter`, `ParticipantJsonFileWriter` and `ActivityJsonDataWriter` described a provisional, historical implementation. Check the working tree for any obsolete writer classes or tests before considering the repository synchronized.

## D17. Validation and conversion approach

**Decision:** The project uses custom validators, converters, `ValidationResult` and `ValidationError`, rather than a third-party validation framework.

**Rationale:** Supports learning about data validation, conversions, type hints and test isolation.

**Implementation status:** Implemented in Stage 1.

## D18. Domain term for a person

**Decision:** Use `Participant` consistently, rather than a mixture of `Runner`, `Athlete` and `Participant`.

**Rationale:** Consistent terminology improves code and documentation clarity.

**Implementation status:** Models, validators, converters and tests use `Participant`. The target input path is `data/participants.json`; check that no obsolete `runners.json` references remain in the current working tree.

---

## Stage 1 closure and next steps

The mentor's final Stage 1 review accepted the stage, reporting **5/5, 110 passing tests, approximately 99% coverage, and clean strict type/lint checks**. This document update does not independently rerun those checks.

1. Verify and clean up obsolete `Runner`/`runners.json` references and writer files, if still present.
2. Maintain any remaining optional Stage 1 cleanups separately from the functional requirements of later stages.
3. Refer to [`../assumptions.md`](../assumptions.md) for D8–D15, VR, EH, FR, NFR, contracts and acceptance scenarios.
4. Review the project specification before Stage 2 (repositories and dataset integrity), Stage 3 (aggregation), and Stage 4 (CLI and report).
