# Development

## Complexity Tests

Pacsea includes complexity analysis tests to monitor code quality and maintainability. To view the detailed output from these tests, use the `--nocapture` flag:

### Cyclomatic Complexity
```bash
cargo test --test cyclomatic_complexity test_cyclomatic_complexity -- --nocapture
```

### Data Flow Complexity
```bash
cargo test --test data_flow_complexity test_data_flow_complexity -- --nocapture
```

### Run Both Complexity Tests
```bash
cargo test --test cyclomatic_complexity --test data_flow_complexity -- --nocapture
```

Or run all tests matching "complexity":
```bash
cargo test complexity -- --nocapture
```

### Output Results to a File

To save the test output to a file, redirect stdout. To filter out test runner output (keep only the complexity reports), use grep:

```bash
# Cyclomatic complexity (filtered)
cargo test --test cyclomatic_complexity test_cyclomatic_complexity -- --nocapture 2>&1 | grep -vE "(^running|^test result:|^test tests::|Finished.*test.*profile|Running unittests|Running tests/)" | sed '/^$/N;/^\n$/d' > cyclomatic_complexity_report.txt

# Data flow complexity (filtered)
cargo test --test data_flow_complexity test_data_flow_complexity -- --nocapture 2>&1 | grep -vE "(^running|^test result:|^test tests::|Finished.*test.*profile|Running unittests|Running tests/)" | sed '/^$/N;/^\n$/d' > data_flow_complexity_report.txt

# Both tests (combined, filtered)
cargo test --test cyclomatic_complexity --test data_flow_complexity -- --nocapture 2>&1 | grep -vE "(^running|^test result:|^test tests::|Finished.*test.*profile|Running unittests|Running tests/)" | sed '/^$/N;/^\n$/d' > complexity_report.txt

# Append to existing file (use >> instead of >)
cargo test complexity -- --nocapture 2>&1 | grep -vE "(^running|^test result:|^test tests::|Finished.*test.*profile|Running unittests|Running tests/)" | sed '/^$/N;/^\n$/d' >> complexity_report.txt
```

Note: The `2>&1` redirects stderr to stdout so all output is captured, `grep -vE` filters out test runner output, and `sed '/^$/N;/^\n$/d'` collapses multiple consecutive empty lines into single empty lines.

The tests generate detailed reports including:
- Summary statistics (total files, functions, complexity)
- Top 10 most complex functions
- Files ranked by total complexity
- Complexity distribution across the codebase
- Functions exceeding complexity thresholds
