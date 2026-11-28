# todo-list Specification

## Purpose

This capability defines behavior for these requirements.

- Todo title validation

## Requirements

### Requirement: Todo title validation
The system SHALL trim leading and trailing whitespace from a new todo title, preserve inner whitespace, and reject missing or blank titles with error code `BAD_TITLE`.

#### Scenario: Inner whitespace preserved
- **WHEN** a todo is added with title `"  a  b  "`
- **THEN** the stored title is `"a  b"` and `done` is `false`

#### Scenario: Missing title rejected
- **WHEN** a todo is added with a `null`, `undefined`, or whitespace-only title
- **THEN** the operation fails with code `BAD_TITLE` and the list is unchanged
