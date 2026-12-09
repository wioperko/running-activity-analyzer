# Sports Activity Management and Analysis Application

## Project Goal

The goal of the project is to create an application for managing data about people and their sports activities.

The application will communicate with JSON files that store information about participants and their completed activities.

The project will be divided into the following layers:

* data models
* data validation
* data conversion
* repositories
* service layer
* testing

## Glossary

- **Participant** — a person who performs sports activities,
  including running, cycling, swimming, strength training,
  and Pilates.
- **Activity** — a recorded sports activity performed by a participant.

---

# Data Structure

### Participants

Each participant has:

* a unique ID
* first name
* last name
* date of birth
* email address

Example:

```json
{
    "participant_id": "P001",
    "first_name": "Anna",
    "last_name": "Kowalska",
    "birth_date": "1994-06-15",
    "email": "anna@example.com"
}
```

### Activities

Each activity has:

* a unique ID
* participant ID
* date
* activity type
* duration

The activity type will be defined as an `Enum`.

Example values:

* `RUNNING`
* `CYCLING`
* `SWIMMING`
* `STRENGTH`
* `PILATES`

Example:

```json
{
    "activity_id": "A001",
    "participant_id": "P001",
    "date": "2026-09-15",
    "activity_type": "RUNNING",
    "duration_minutes": 52
}
```

## Data Organization

After retrieving the data from the JSON files, it will be processed into a structure that allows aggregation of the time spent by individual participants on specific activities.

Example structure:

```python
{
    participant: {
        ActivityType.RUNNING: 320,
        ActivityType.STRENGTH: 90,
        ActivityType.PILATES: 120,
    }
}
```

Here, `participant` represents an instance of the `Participant` class. The values represent the total number of minutes spent by a given participant on each activity type.

## Example Result

```text
Anna Kowalska

RUNNING: 320 min
STRENGTH: 90 min
PILATES: 120 min

-----------------

TOTAL: 530 min
```

---


# Planned Architecture

The project will be divided into the following layers.

```text
JSON files
    ↓
JsonFileReader
    ↓
Validation
    ↓
Conversion
    ↓
Domain models
    ↓
Repositories
    ↓
Service layer
    ↓
Aggregated results

Tests → cover all application layers
```

## Data Models

Models representing:

* `Participant`
* `Activity`

as well as an enum defining the activity type.

## Validation

Validation will include, among other things:


## Validation

Stage 1 implements the following record-level validation rules:

- **VR-01:** Required fields must be present.
- **VR-02:** Participant IDs must follow the required format.
- **VR-03:** Activity IDs must follow the required format.
- **VR-04:** First names must be non-empty strings.
- **VR-05:** Last names must be non-empty strings.
- **VR-06:** Email addresses must pass email validation.
- **VR-07:** Birth dates must be valid and not in the future.
- **VR-08:** Activity dates must be valid and not in the future.
- **VR-09:** Activity types must match the supported enum values.
- **VR-10:** Activity duration must be an integer from 1 to 1440 minutes.

The current validators allow additional JSON fields.

**Planned change:** Restrict ID validation to ASCII digits (`[0-9]`). The current implementation uses `\d`, which also accepts Unicode decimal digits.

Dataset-level validation, including duplicate identifiers and participant-reference integrity, will be specified in stage m03.

See `docs/assumptions.md` for the detailed validation rules, examples, and exact error messages.


## Conversion

Data retrieved from JSON files will be converted into appropriate Python objects.

* ISO-formatted date strings will be converted into `date` objects.
* Activity type strings will be converted into `ActivityType` enum members.
* Other values will be represented according to the types defined in the domain models.

Conversion is performed only after a record has passed validation.

Invalid records are not passed to converters. This prevents
conversion errors caused by missing or incorrectly formatted data.

Repositories will be responsible for enforcing this sequence.

## Repositories

Repositories will provide access to validated domain objects by coordinating JSON reading, validation, and conversion.

Planned repositories:

* `ParticipantRepository`
* `ActivityRepository`

## Service Layer

The service layer will be responsible for business logic, primarily data aggregation.


```text
get_activity_duration_by_participant()
```

The service should make it possible to retrieve the total duration for each activity type for a given participant.

## Testing

Tests will cover the individual application layers:

* validation
* conversion
* repositories
* service logic

### Future improvements

- Organize tests into `tests/unit` and `tests/integration`.
- Add acceptance tests based on the project specification
  once the repository and service layers are implemented.

## Installation and Development

### Requirements

- Python 3.13 or newer
- [uv](https://docs.astral.sh/uv/)

### Installation

Clone the repository:

```bash
git clone https://github.com/wioperko/running-activity-analyzer.git
cd running-activity-analyzer
```

Install the project and its development dependencies:

```bash
uv sync
```

### Running Tests

Run the test suite with coverage:

```bash
uv run pytest
```

The project requires at least 90% test coverage.

### Type Checking

Run Mypy in strict mode:

```bash
uv run mypy src tests
```

Strict mode is enabled in `pyproject.toml`.

### Linting and Formatting

Check code quality:

```bash
uv run ruff check .
```

Check code formatting:

```bash
uv run ruff format --check .
```

Automatically format Python files:

```bash
uv run ruff format .
```

### Application Status

The JSON reader, validators, converters, and their tests are implemented. Repository, service, and command-line functionality are planned for subsequent development stages.
