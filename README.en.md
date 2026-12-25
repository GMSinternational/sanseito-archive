# Changes to the Sanseito party website (an index of web archive records)

[日本語](README.md)

This repository lists, page by page (URL by URL), how many past versions of the official website of Sanseito, a Japanese political party (sanseito.jp), are kept in web archives. It also extracts sentences containing organizational terms such as 支部 ("branch") from those past versions and shows them as usage examples. It was made by an individual unrelated to Sanseito (gamishi, the maintainer of this repository) and is not an official Sanseito resource.

- Page: https://gmsinternational.github.io/sanseito-archive/
- The pages and data are in `docs/`.

## Contents

- `docs/index.html` (change log): for each URL on sanseito.jp and www.sanseito.jp, the number of archived records, the dates of the first and last records, and the count per year. It can be filtered by type (top, news, policy, election, other), archive, year and file format. Each record links to the archived version.
- `docs/shibu.html`, `docs/shibu_db.html` (examples of 支部): sentences containing 支部 extracted from past versions up to 20 September 2021.
- `docs/org_db.html` (organizational terms): 961 examples, extracted from past versions, of fifteen terms about organizational units, posts and members, and systems and activities.
- `docs/shibu_review.html`: a working page used to decide which examples of 支部 to keep.

## Sources and coverage

- The index was built by collecting sanseito.jp URLs from the indexes of the Internet Archive's Wayback Machine, Common Crawl and archive.today. When it was rebuilt on 20 September 2026 it held 36,056 URLs and 92,667 records (the oldest from 12 April 2020, the newest from 15 September 2026).
- No records have been added since then.
- Copyright in the example sentences belongs to the authors of the original pages. Each example carries the URL of its original page and a link to the archived version.

## How this was made

- gamishi chose the subject and decided to collect examples of organizational terms.
- Collecting from the indexes, extracting the examples and the code of the pages were done by Claude Code (Anthropic's AI) following gamishi's instructions.

## License

- The code of the pages (HTML, CSS, JavaScript) is released under the MIT License; see `LICENSE`.
- The index of records (URLs, dates, counts) and this README are released under Creative Commons Attribution 4.0 International (CC BY 4.0); see `LICENSE-docs`.
- The extracted example sentences are excluded from both licenses.
