# Git & open-source workflow

## Git's model in one paragraph
Git stores **snapshots** (commits) that point to their parent(s). A **branch** is a movable pointer to a commit. `HEAD` is where you are. Merging joins histories; **rebasing** replays your commits on top of a new base, rewriting them (new hashes). Remote branches (`origin/main`, `upstream/develop`) are your local copies of someone else's pointers.

## The fork workflow
```text
upstream (apache/fineract, OWASP/Nest)   ← you never push here
   ↑ PR
origin (your fork)                        ← you push feature branches here
   ↑ push
local clone                               ← you work here
```

```bash
git remote add upstream https://github.com/OWASP/Nest.git
git fetch upstream
git switch -c feature/x upstream/main      # branch from the *latest* upstream
# ...work...
git fetch upstream && git rebase upstream/main   # keep current before review
git push --force-with-lease origin feature/x     # safe force-push after rebase
```

## Commit hygiene
- One logical change per PR; unrelated formatting goes elsewhere.
- **Squash** only as far as the project wants: Mifos web-app wants one commit; Fineract wants functional changes kept as separate commits (squash only formatting fixes) and merges with a merge commit.
- Message conventions differ by repo:
    - **Fineract**: PR title `FINERACT-1234: Add ...` (Apache JIRA key + present-tense imperative). **All commits must be GPG-signed** (`./scripts/verify-signed-commits.sh`). Disclose AI help with an `Assisted-By: <tool-model-version>` trailer in the commit message (Fineract's AI policy, following ASF guidance).
    - **Mifos web-app**: branch `WEB-<id>-desc`, commit and PR title `WEB-<id>: Description`, base `dev`.
    - **Nest**: base `main`; commits must be **signed off** (`git commit -s`, DCO) **and cryptographically signed** (GPG or SSH key). A bot closes PRs that lack them or that reference an issue you aren't assigned to.

### Setting up signed commits (SSH key method)
```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
# then add the same public key on GitHub as a *Signing key*
git commit -s -m "Fix N+1 in project node"   # -s adds Signed-off-by
```

## Resolving conflicts properly
A conflict means two people changed the same lines. Don't just pick "mine": read both sides, understand the intent of the upstream change, and re-run tests. In Fineract a lost `<include>` line in a Liquibase master changelog after a conflict silently stops your migration from ever running — the registration check script exists for this.

## Reviews
- Respond to every comment: fix it, or explain why not.
- Push fixes as new commits during review if the project prefers, then squash at the end.
- Don't resolve a reviewer's thread yourself unless the project says so.
- Bots are reviewers too: Nest requires CodeRabbit and SonarQube comments to be resolved before you mark the PR ready.

## Check yourself
- [ ] What's the difference between `--force` and `--force-with-lease`, and why does it matter on a shared branch?
- [ ] Explain what `Signed-off-by` certifies versus what a signed commit proves.
- [ ] You rebased and your PR shows 300 changed files. What happened and how do you fix it?
