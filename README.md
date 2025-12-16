# openspec-pre-commit-hook-issue

Test pre-commit hook with openspec

## Setup

### Install pre-commit

```bash
pip install pre-commit
```

### Clone repo

```bash
gh repo clone greenkiwi/openspec-pre-commit-hook-issue
cd openspec-pre-commit-hook-issue
```

### Test the hook

```shell
pre-commit run -a -v -v
```

#### Expected output

```shell
View OpenSpec............................................................Passed
- hook id: openspec-view
- duration: 0.17s


OpenSpec Dashboard

════════════════════════════════════════════════════════════
Summary:
  ● Specifications: 1 specs, 1 requirements
  ● Active Changes: 0 in progress
  ● Completed Changes: 0

Specifications
────────────────────────────────────────────────────────────
  ▪ sample                         1 requirement

════════════════════════════════════════════════════════════

Use openspec list --changes or openspec list --specs for detailed views

Validate OpenSpec with Script............................................Passed
- hook id: openspec-validate-script
- duration: 0.15s

- Validating...
✓ spec/sample
Totals: 1 passed, 0 failed (1 items)

Validate OpenSpec........................................................Passed
- hook id: openspec-validate-script
- duration: 0.15s

- Validating...
✓ spec/sample
Totals: 1 passed, 0 failed (1 items)
```

#### Actual output

```shell
View OpenSpec............................................................Passed
- hook id: openspec-view
- duration: 0.17s


OpenSpec Dashboard

════════════════════════════════════════════════════════════
Summary:
  ● Specifications: 1 specs, 1 requirements
  ● Active Changes: 0 in progress
  ● Completed Changes: 0

Specifications
────────────────────────────────────────────────────────────
  ▪ sample                         1 requirement

════════════════════════════════════════════════════════════

Use openspec list --changes or openspec list --specs for detailed views

Validate OpenSpec with Script............................................Passed
- hook id: openspec-validate-script
- duration: 0.15s

- Validating...
✓ spec/sample
Totals: 1 passed, 0 failed (1 items)

Validate OpenSpec........................................................^CInterrupted (^C): KeyboardInterrupt: 
Check the log at 
```
