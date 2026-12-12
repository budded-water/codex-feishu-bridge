## ADDED Requirements

### Requirement: Report known faults with incomplete recovery evidence

The observer SHALL report verified fault evidence from the current incident even when newer evidence is required for a recovery decision. Each disclosed sample SHALL carry its observation time. Fault diagnostics confer no closure authority.

#### Scenario: A repeated firing follows the latest fault sample

- **WHEN** a current incident contains a fresh, in-window backlog or failed recovery sample before its latest firing
- **THEN** the observer SHALL make the known fault and its sample time available to the gateway
- **AND** the recovery assessment SHALL continue to require evidence after the latest firing

#### Scenario: Channel-specific query counts are absent or inconsistent

- **WHEN** the recovery sample has optional channel counts whose sum or identity cannot be validated
- **THEN** the observer SHALL retain its validated aggregate outcome and omit channel attribution


#### Scenario: The final read lacks samples and the preceding observation is still recent

- **WHEN** a current incident's final read supplies no usable samples and its preceding observation retains a verified fault inside the final diagnostic window without conflicting source evidence
- **THEN** the observer SHALL retain the dated fault diagnosis alongside the final unavailable assessment

#### Scenario: One evidence source returns a conflicting batch

- **WHEN** the current read contains a source conflict
- **THEN** the observer SHALL report any independently verified fault in the other source
- **AND** it SHALL leave recovery unconfirmed and exclude disputed evidence from the diagnosis
