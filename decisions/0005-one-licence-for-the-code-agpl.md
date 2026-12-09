# 0005: One licence for the code, AGPL-3.0-or-later, from this record on

**Decision:** from the commit that adds this record, the code of this repository is licensed AGPL-3.0-or-later as a
whole; every version published before it stays available under Apache-2.0. Prose stays under CC BY 4.0. This replaces
[0004](0004-new-code-under-agpl-published-code-stays-apache.md).

**Status:** accepted, 2026-12-09; the cut is the commit that adds this record. **Shape:** [decision record](https://github.com/Tewf/reader-ergonomics-software-design/blob/8896e91b1a354a565bb0266a26b314329d82db98/shapes/decision-record.md).
**Proposed in:** a recheck of what the licence files hold, read by the maintainer.

## Context

Decision 0004 split the tree by file: a file added after 17 Nov. 2026 was to open with an SPDX line for the AGPL, and a
file published before stayed under Apache-2.0, edits included. A recheck on 9 Dec. 2026 found three things.

- No file carries the SPDX line, because no code file was added since the cut
  (`git diff --diff-filter=A --name-only d9f7128 HEAD` lists none).
- All the code was therefore still under Apache-2.0, and under that rule every improvement to an existing file would
  have stayed so.
- The repository's page showed Apache-2.0, read from `LICENSE`. A reader does not open each file to learn its licence.

The Linux kernel is under the GPL for its whole tree, version 2 only. That licence binds whoever distributes copies.
This code is meant to run as a service, and a host that modifies it distributes nothing: section 13 of the AGPL is the
clause that reaches that case.

## Decision

- `LICENSE` holds the text of the GNU AGPL, version 3. From the cut, every code file of this repository is under
  AGPL-3.0-or-later, whenever it was first written.
- Every version published before the cut stays available under Apache-2.0, whose text is now
  [LICENSES/Apache-2.0.txt](../LICENSES/Apache-2.0.txt). A licence granted is not taken back from copies made under it.
- No SPDX line is required in each file. One may be added.
- A contribution is taken under the same licence as the repository.

## Options

| Option | Consequences | Outcome |
|---|---|---|
| One licence for the code, AGPL-3.0-or-later, from the cut | one licence to read, shown on the repository's page; an edit to an old file is covered | chosen |
| Keep decision 0004, licence by file | every edit to an existing file stays Apache-2.0; the header rule had no file to apply to | replaced |
| GPL-3.0, the kernel's family | covers copies that are distributed; does not reach a modified version run as a service | rejected |
| Apache-2.0 for everything | the widest reuse; a competitor may close a copy and sell it | rejected, as in 0004 |

## Consequences

- Good: one licence, and it covers every improvement made from now on.
- Bad: a firm that refuses AGPL code now refuses all of it; the versions published before the cut can still be taken
  under Apache-2.0 and closed.
- To keep it true: `LICENSE` is the AGPL text and the README says the same sentence. Every commit before the cut is
  the maintainer's (`git shortlog -sn --all` names one author), so no other author's agreement was needed.

## See also

[decisions/](README.md) · [decision 0004](0004-new-code-under-agpl-published-code-stays-apache.md), which this one replaces · [README, Licence](../README.md#licence).
