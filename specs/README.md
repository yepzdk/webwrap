# Specs

A spec says what a change must do and why, before anyone writes code. Jesper approves
specs; he does not review code. The code is checked by CI, Reviewer and QA, and accepted by
the product owner.

## How a change moves

1. **Spec pull request.** The product owner (or the session that takes the task) copies
   `_template.md` to `specs/<slug>.md`, fills it in and opens a pull request with only that
   file. GitHub asks Jesper for a review, because he owns `specs/` (see `.github/CODEOWNERS`).
2. **Approval.** Jesper reads the spec, comments on its lines and approves it. The spec pull
   request merges. A spec that changes later goes through a new pull request.
3. **Code.** The engineer builds from the merged spec only, and links it in the code pull
   request. A code pull request does not change `specs/`; it merges when CI is green and the
   required check `agent-review` is `success`.
4. **Release.** The release goes out when Jesper publishes the draft release.

`agent-review` is a commit status from the agents: Reviewer posts `failure` or `pending`, and
`success` comes only when review, QA and the product owner have passed the commit (on a spec
pull request: after Jesper's approval).

## Without a spec

- **Small fixes** (a typo, a broken link, a bug with an obvious fix): the issue says why there is
  no spec. They go through the same checks.
- **Dependency updates, minor and patch:** Reviewer checks them like code, and they merge on CI
  and `agent-review`.
- **Dependency updates, major version:** never merged on `agent-review` alone. The product owner
  writes a spec for the upgrade first (what changes, what breaks, how it is tested), or closes
  the update.

## Rules

- One spec per change. Keep it short: a reader decides from it in a few minutes.
- Write for Jesper: what the user sees and can do, not how the code does it.
- The acceptance criteria are what Reviewer and QA check the code against.
- Set `Status` to `Done` with the release version when the change ships.
