# Upgrade Options — ESFA.DAS.ProvideFeedback (Employer)

Assessment: 11 projects (all net8.0 → net10.0), 0 security vulnerabilities, deprecated/recommended package signals, binary/source incompatibilities in several projects, no central package management.

## Strategy

### Upgrade Strategy
Solution is 11 projects, all on modern .NET, with a shallow dependency graph and no CI-green constraint. All-at-Once is the recommended default.

| Value | Description |
|-------|-------------|
| **All-at-Once** (selected) | Upgrade all projects simultaneously in a single atomic pass. |
| Top-Down | Upgrade entry-point apps first, multi-targeting shared libraries until consolidation. |

## Project Structure

### Package Management
No Directory.Packages.props found; versions are set per project. Multiple projects reference the same packages.

| Value | Description |
|-------|-------------|
| **Keep Per-Project** (selected) | Keep package versions in each .csproj; avoids restructuring during the upgrade. |
| Central Package Management | Move versions into Directory.Packages.props. Larger change, not required for the TFM upgrade. |

## Compatibility

### Unsupported Packages
Assessment flagged packages with deprecated or recommended replacements. Known replacements are applied automatically.

| Value | Description |
|-------|-------------|
| **Resolve Inline** (selected) | Resolve each incompatible package within the same task. |
| Defer Resolution | Use type stubs and create follow-up tasks for real replacements. |

### Unsupported API Handling
Assessment flagged binary/source incompatibilities for several projects. These are mainly modern-to-modern changes and are expected to be few.

| Value | Description |
|-------|-------------|
| **Fix Inline** (selected) | Resolve every API change within the same task. |
| Defer Complex Changes | Apply simple replacements inline and stub complex ones with follow-up tasks. |
