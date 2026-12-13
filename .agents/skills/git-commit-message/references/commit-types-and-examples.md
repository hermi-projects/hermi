# Commit Type Reference and Examples

## Approved Commit Types

Use one of these approved types after the Jira ID in the commit message subject line:

| Type | Use it for |
| :--- | :--- |
| `feat` | A new feature |
| `fix` | A bug fix |
| `docs` | Documentation only |
| `style` | Formatting only, with no change to the logic |
| `refactor` | A code change that is not a feature or a fix |
| `perf` | A performance improvement |
| `test` | New or changed tests |
| `build` | The build system or the dependencies |
| `ci` | The CI configuration |
| `chore` | Other maintenance |
| `revert` | A revert of an earlier commit |

## Examples

### Commit message with body and footer

```text
PROJ-123 fix: prevent racing of requests

Introduce a request id and a reference to the latest request.
Dismiss incoming responses other than from the latest request.

BREAKING CHANGE: change request callback order

```

### Commit message with body and no footer

```text
PROJ-124 fix: remove string template from client code

It is incompatible with IE.

```

### Commit message with no body and no footer

```text
PROJ-125 docs: update release notes

```
