## Status labels
### Closed
- [`duplicate`](https://github.com/mattacosta/php-parser/labels/duplicate)
  - The issue is already being tracked.
  - These issues should always have a link to the original.
- [`wontfix`](https://github.com/mattacosta/php-parser/labels/wontfix)
  - The issue does not need to be fixed.

### Open (pending)
- [`postponed`](https://github.com/mattacosta/php-parser/labels/postponed)
  - The issue is waiting on another change or community feedback.
- [`upstream`](https://github.com/mattacosta/php-parser/labels/upstream)
  - The issue is caused by a problem in a dependency.
  - If the issue does not have a solution, it should also be labeled with `postponed`.

### Open (uncategorized)
- [`needs-more-info`](https://github.com/mattacosta/php-parser/labels/needs-more-info)
  - A maintainer needs more information to resolve an issue, such as reproducible
    steps for bugs, or clarification for feature requests.
  - If an issue with this label does not receive a reply within 7 days, the
    issue may be closed.

## Priority labels
These labels are not applied to feature requests.

If a maintainer decides that an issue does not block a release, its severity
may be downgraded.

- [`severity-critical`](https://github.com/mattacosta/php-parser/labels/severity-critical)
  - The issue may cause corruption of stored data.
  - The issue may create a security vulnerability.
  - The issue may significantly affect deployment.
  - The issue may cause severe performance loss.
  - The issue may make multiple features unusable and does not have a workaround.
  - The issue cannot be resolved in a minor-level version update.
- [`severity-major`](https://github.com/mattacosta/php-parser/labels/severity-major)
  - The issue may cause input to be lost, but does not corrupt stored data.
  - The issue may make a single feature unusable and does not have a workaround.
  - The issue is a significant developer experience regression.
  - The issue is a significant user experience regression.
  - The issue cannot be resolved in a patch-level version update.
- [`severity-normal`](https://github.com/mattacosta/php-parser/labels/severity-normal) (default)
  - The issue has a workaround.
- [`severity-minor`](https://github.com/mattacosta/php-parser/labels/severity-minor)
  - The issue is cosmetic, such as an incorrect comment, typo, or bad formatting.

## Community labels
These labels indicate that an issue has been triaged, approved for a later
milestone, and may be resolved by a first-time contributor.

- [`difficulty-beginner`](https://github.com/mattacosta/php-parser/labels/difficulty-beginner)
  - The issue will likely require minimal changes.
  - The issue should not disrupt other components.
- [`difficulty-intermediate`](https://github.com/mattacosta/php-parser/labels/difficulty-intermediate)
  - The issue will likely require many changes.
  - The issue should not disrupt other components.
- [`difficulty-advanced`](https://github.com/mattacosta/php-parser/labels/difficulty-advanced)
  - The issue will likely require knowledge of multiple components.
  - The issue may require knowledge of code provided by a dependency.
  - The issue may require the use of other developer tool(s).
