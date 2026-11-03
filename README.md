<h1 align="center">Complete Intro to Computer Science: Algorithms and Data Structures</h1> <br>

<p align="center">
 As taught by Brian Holt for Frontend Masters
</p>

Learn computer science with Brian Holt!

- [See the course website][site]
- [See it on Frontend Masters][fem]

## PRs

If you have any issues with _this_ repo, please file the issues with the main repo [here][other-repo]. Feel free to open PRs for mistakes in this repo though.

## License

The **code** is this repo is licensed under the Apache 2.0 license.

The **content** is this repo is licensed under the CC-BY-NC-4.0 license.

[site]: https://btholt.github.io/complete-intro-to-computer-science
[fem]: https://www.frontendmasters.com
[other-repo]: https://github.com/btholt/complete-intro-to-computer-science

## Local development and verification

Use Node.js 26 LTS and npm. Run `npm ci`, then `npm start` for the visualizers, `npm run build` for the production bundle, or `npm test -- --runInBand` for the exercise tests.

The HTML entry uses an explicit module script for `src/index.js`, as required by current Parcel. Parcel 2.16, Babel 7, and Jest 29 are tested together. The exercise implementations remain intentionally incomplete: 50 tests pass and 46 are skipped across 38 suites. The tree and sorting pages are demonstrations and exercise starting points, not completed algorithm implementations.

The November 3, 2026 local npm audit dropped from 139 package findings (including 9 critical and 52 high) to 20 (16 moderate and 4 low), with no new advisory IDs. Two distinct advisories remain in the Jest development dependency tree. This is a partial security update, not a clean audit. The production build and browser navigation between the tree and sorting pages were checked; no deployment was performed.
