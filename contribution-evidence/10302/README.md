# Dallinger #10263 contribution validation

PR: https://github.com/Dallinger/Dallinger/pull/10302

Published head: `ee0b93d43ad28a5333fdad9f388450f07ec00a0f`.

- Regression before fix: 3 expected failures, 3 passed.
- EC2 suite after fix: 83 passed.
- EC2 + CLI configuration + command-line suites with metadata discovery disabled and dummy credentials: 199 passed, 29 skipped.
- Full pre-commit: passed.
- Mocked Click CLI dogfood: correct listing, correct named reboot target, unrelated tag rejected; no real EC2 operations.
- Independent code review: no blocking findings.
- Full repository suite was not completed: the environment rejected instance-metadata credential discovery. Two demo-entrypoint failures also reproduced on the untouched baseline because the dlgr.demos distribution was absent.
- At publication CI requires maintainer approval; this is not a passing CI claim.

![Submitted pull request](pr-10302.jpg)
