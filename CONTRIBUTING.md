# Contributing

Thank you for helping improve J-J Market Express. Contributions may include fixes to notebook analysis, new visualizations, clearer documentation, or reproducibility improvements.

## Before you start

- Read `SETUP.md` and verify that the notebooks run in the same environment.
- Create a small, focused change or issue so the project remains easy to review.
- Do not commit credentials, customer data, model artifacts, or other sensitive information.

## Development workflow

1. Create a branch from `main`:

   ```bash
   git switch -c your-change
   ```

2. Make your changes and keep generated assets intentional. Notebook outputs and large binary files should only be committed when they add value to the analysis.
3. Restart the relevant notebook kernel and run the changed notebook from the beginning.
4. Verify that `jj_market_express.duckdb` still opens with DuckDB and that existing imports or database paths have not changed unexpectedly.
5. Review the notebook diff and remove accidental output, debugging statements, or temporary files.

## Pull request guidelines

- Explain the business question, analysis changes, and expected results.
- Link any related issue.
- Summarize which notebook or notebooks you ran.
- Include screenshots for dashboard or visualization changes.
- Confirm that no sensitive data or credentials are included.

## Notebook conventions

- Keep notebook sections and filenames easy to identify.
- Prefer clear variable names and short, documented transformation steps.
- Preserve the existing point-in-time and data-cleaning logic unless the change is intentional and explained.
- Pin version-sensitive dependencies when an update could change analysis behavior.
