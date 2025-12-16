# Sample Spec

## Purpose

This capability provides a sample spec for testing purposes.


## Requirements

### Requirement: pre-commit validation for openspec specs

The system SHALL provide a pre-commit hook that validates all specs in the `openspec/specs/` directory.

#### Scenario: when pre-commit hook is run

- **GIVEN** a repository uses OpenSpec
- **WHEN** the 'openspec-validate' pre-commit hook is run 
- **THEN** pre-commit SHALL execute openspec validate --specs against the `openspec/specs/` directory
- **AND** SHALL validate only specs, not changes
