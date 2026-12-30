# Accessibility

The target for the rebuilt site is WCAG 2.2 Level AA. The snapshots under `/archive/` are historical records. They are kept as they were, and are not tested or repaired.

## Automated checks

The `build-and-test` job in [`quality-checks.yml`](.github/workflows/quality-checks.yml) runs on every pull request and every push to `main`. After building the site, it runs:

1. html-proofer, for broken internal links.
2. The [shared site check](https://github.com/mgifford/tune-my-repos/blob/main/ACCESSIBILITY.md), kept in the tune-my-repos repository, on 12 pages in light and dark mode.

The shared site check:

- **Fails on problems the live site does not already have:** axe-core failures for WCAG 2.2 A and AA rules, JavaScript errors, missing files and broken internal links.
- **Lists for a person to review:** results axe-core could not decide, and pages that scroll sideways at 320 CSS pixels.
- **Does not test:** keyboard use, focus, forced colours or assistive technology.

To see the results, open the job summary. When you add a page, add it to `pages` in the workflow. A pass does not show WCAG conformance.

## Report a barrier

[Open an issue](https://github.com/mgifford/We4Authors/issues). Say which page, what you expected, what happened, and which browser and assistive technology you used.
