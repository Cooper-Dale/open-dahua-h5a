# Accessibility Statement

**Open Dahua (Local NetSDK)** aims to be fully accessible to all Home Assistant and CLI users, including people using screen readers, keyboard navigation, and voice assistants.

## Supported Environments & Practices

- **Native Home Assistant UI Components:** All entities use standard Home Assistant platforms (`camera`, `switch`, `select`, `number`, `button`, `binary_sensor`, `sensor`) with semantic `device_class`, `entity_category`, and `translation_key` definitions rather than custom unlabelled HTML cards.
- ** Localization Across 12 Languages:** Config flows, re-authentication prompts, error states, and entity names are translated natively in `custom_components/dahua_h5a/translations/`, allowing screen readers and Home Assistant Assist voice pipelines to announce entity names and states in the user's language.
- **Plain-Text & JSON CLI (`odh`):** The command-line interface supports standard terminal output as well as `--json` machine-readable output without mandatory color/TUI formatting.

## Known Limitations

- Video streams (`camera` entity) have no automatic captions; real-time binary sensors (`motion`, `human_detected`, `sound_detected`, `privacy_active`) provide non-visual state equivalents for automations, notifications, and assistive technologies.

## Reporting Accessibility Barriers

If you encounter an accessibility issue (such as an unclear entity label, missing device class, or broken keyboard/screen-reader flow in ConfigFlow), please [open an issue](https://github.com/wojciehm/open-dahua-h5a/issues/new/choose).
