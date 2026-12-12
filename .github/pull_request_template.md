## PR Quality Gate

Before submitting, check every box below. An unchecked item blocks review.

### 1. Repository policies
- [ ] I read the repository's `CONTRIBUTING.md` and `AGENTS.md`
- [ ] I checked the AI/contribution policy for this repo
- [ ] My PR title follows the convention: `grep: <what changed>`

### 2. Duplicate scan
- [ ] I searched open and closed issues for the same problem
- [ ] I searched open and closed PRs for the same fix
- [ ] No duplicate PR exists for this issue

### 3. Parallel agent isolation
- [ ] No other agent is working on the same problem in this repo
- [ ] I claimed my work via `agent_activity.py start` (or equivalent)
- [ ] I work on my own branch/worktree, not on shared main

### 4. Problem reproduction & root cause
- [ ] I reproduced the problem before fixing it
- [ ] I identified the root cause, not just the symptom
- [ ] I referenced the issue number in the PR description (`Closes #XXX`)

### 5. Architecture understanding
- [ ] I read the relevant source files before changing them
- [ ] I understand how my change fits into the repository architecture
- [ ] I did not introduce speculative abstractions or dependencies

### 6. Tests: regression, edge-case, security
- [ ] I added a regression test that fails without the fix
- [ ] I tested edge cases (empty input, special characters, large input)
- [ ] I ran the full test suite: `cargo test`
- [ ] I ran clippy: `cargo clippy --all-targets -- -D warnings`
- [ ] I ran fmt: `cargo fmt --all -- --check`

### 7. AI-generated code verification
- [ ] I reviewed every line of AI-generated code
- [ ] I verified the code against the repository's conventions
- [ ] No unverified AI output was included

### 8. Human review before opening
- [ ] I read the full diff before submitting
- [ ] I confirmed the PR description is written in my own words
- [ ] The PR description is short (problem + change, no generated walls of text)

### 9. Maintainer feedback
- [ ] I will address all maintainer review comments
- [ ] I will rebase/update the branch if requested
- [ ] I will not force-push after review starts

### 10. Post-merge regression tracking
- [ ] I will monitor CI after merge for regressions
- [ ] I will revert or follow-up if a regression is found
- [ ] I will update the task file in `kurucu-hafiza/gorevler/` with the result

---

**Contribution Audit V2**: This PR is part of the quality-over-quantity initiative. Merge count is not the KPI; real engineering impact is.
