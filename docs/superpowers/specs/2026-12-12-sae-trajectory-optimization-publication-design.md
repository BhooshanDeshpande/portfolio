# SAE Trajectory Optimization Publication

## Intent

Add the SAE paper to the portfolio's existing BibTeX bibliography so its
publication metadata is recorded in the established format.

## Approaches

- **Add one entry to `_bibliography/papers.bib` (chosen):** uses the existing
  publication source of truth and keeps the change minimal.
- **Restore the Publications page or add a standalone page:** out of scope;
  the Publications page was previously removed, and a separate page would
  bypass the existing bibliography workflow.

## Scope and constraints

Add the paper's title, four authors, 2021 publication year, SAE paper number
`2021-01-0097`, and DOI `10.4271/2021-01-0097`. Do not restore or alter the
Publications page, navigation, or runtime behavior. Check for an existing
entry by title and DOI before adding it.

## Validation

Run the documented Jekyll build to verify the bibliography parses and the
site builds successfully.
