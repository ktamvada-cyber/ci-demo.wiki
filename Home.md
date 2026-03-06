# CI/CD Workflows Documentation

## Overview
This repository contains 3 GitHub Actions workflows:
1. **Test Coverage** - Automated testing with coverage enforcement
2. **Deploy on Comment** - PR comment-triggered SSH deployment to VM
3. **Ops Control Plane** - Operational commands (restart, redeploy, rollback)

---

## 1. Test Coverage Workflow

**File:** `.github/workflows/test-coverage.yml`

### Triggers
- `pull_request` - All PRs
- `push` - All branches and tags
- `workflow_dispatch` - Manual trigger

### Purpose
Runs Python tests with coverage measurement and creates a GitHub check run that can gate deployments.

### Configuration
```yaml
Runner: ubuntu-latest
Python: 3.11
Coverage Threshold: 70%
Target Directory: app/
```

### What It Does
1. Checks out code (PR head SHA or push SHA)
2. Sets up Python 3.11 with pip caching
3. Installs dependencies from `requirements.txt`
4. Runs pytest with coverage:
   ```bash
   pytest --cov=app \
          --cov-report=term-missing \
          --cov-report=json \
          --cov-fail-under=70 \
          -v
   ```
5. Parses coverage.json and extracts coverage percentage
6. Creates GitHub check run named "test-coverage" with:
   - Title showing coverage % (e.g., "✅ Coverage 85.2% (≥70%)")
   - Success if tests pass AND coverage ≥ 70%
   - Attached to exact commit SHA being tested

### Permissions
```yaml
contents: read    # Read source code
checks: write     # Create check runs
```

### Key Features
- **Runs on all branches/tags** - Every SHA gets coverage data
- **Always completes** - Uses `continue-on-error: true` to report coverage even if tests fail
- **Creates named check** - "test-coverage" check can be used as required status check
- **SHA-specific** - Check attached to exact commit being tested

### Check Run Output
**Success:**
```
✅ Coverage 85.2% (≥70%)

Tests: PASSED ✅
Coverage: 85.2% (threshold: 70%) ✅

Overall Status: PASSED
```

**Failure:**
```
❌ Coverage 65.0% (<70%)

Tests: PASSED ✅
Coverage: 65.0% (threshold: 70%) ❌

Overall Status: FAILED
```

### How to Use as Required Check
1. Settings → Branches → Branch protection rule
2. Enable "Require status checks"
3. Add "test-coverage" check
4. PRs won't merge unless coverage ≥ 70%

---

## 2. Deploy on Comment Workflow

**File:** `.github/workflows/deploy.yml`

### Triggers
- `issue_comment` with `[staging]` or `[prod]` on PR comments only

**Security:** Workflow ALWAYS runs from default branch (main), not from PR branch - prevents workflow tampering.

### Purpose
Deploy code to VM via SSH when authorized users comment on PRs.

### Configuration
```yaml
Runner: self-hosted
VM Host: 192.168.64.2
VM User: deploy
VM App Path: /var/www/voicemodal
Service Name: convirza-voiceagent
Concurrency: deployment (cancel-in-progress)
Timeout: 15 minutes
```

### Environments
| Environment | URL | Approval Required |
|------------|-----|-------------------|
| staging | http://192.168.64.2/staging | No |
| production | http://192.168.64.2/production | Yes (manual) |

### Authorized Users
```javascript
Staging: ktamvada-cyber, gromag
Production: ktamvada-cyber, gromag
```

### Deployment Flow

#### 1. Validation
- Check comment is exactly `[staging]` or `[prod]`
- Verify user is authorized for target environment
- Check PR is open
- Verify mergeable_state == "clean" (no conflicts, checks passing)
- Extract PR head SHA for SHA-based deployment

#### 2. Coverage Gate Check
- Queries "test-coverage" check run for PR SHA
- Production: REQUIRES passing coverage check
- Staging: Skips coverage check
- Fails if:
  - Check doesn't exist
  - Check is not completed
  - Check conclusion != "success"

#### 3. Create GitHub Deployment
Creates deployment record via API:
```javascript
{
  ref: prSha,  // PR head SHA
  task: "${prBranch}:deploy",
  environment: "staging" or "production",
  payload: {
    pr_number, pr_branch, pr_sha,
    triggered_by, comment_id
  }
}
```

#### 4. Setup SSH
- Creates ~/.ssh directory
- Installs SSH_PRIVATE_KEY secret
- Adds VM host to known_hosts

#### 5. Check Already Deployed
- SSHs to VM: `git -C ${VM_APP_PATH} rev-parse HEAD`
- Gets currently deployed SHA
- If same as target SHA → Skip deployment

#### 6. Staging Deployment
SSH to VM and execute:
```bash
cd /var/www/voicemodal

git config --global --add safe.directory /var/www/voicemodal
git fetch --prune --tags origin
git reset --hard
git clean -fd
git checkout <EXACT_SHA>

# Write .env file with:
# ENVIRONMENT=staging
# DEPLOYMENT_ID=<github.run_id>
# API_KEY=<secret>
# DB_HOST=<secret>
# PORT=8000
# COMMIT_SHA=<sha>

sudo systemctl restart convirza-voiceagent

# Wait 3 seconds
sleep 3

# Health check (10 retries, 2s interval)
curl -f -s http://localhost:8000/
```

#### 7. Production Deployment
**Additional checks before production:**
- **Manual Approval** - Workflow pauses for reviewer approval
- **Staging Verification** - Queries GitHub Deployments API to verify same SHA was successfully deployed to staging

Then executes same SSH deployment as staging but with `ENVIRONMENT=production`.

### Security Features

#### SHA-Based Deployment
Deploys exact PR head SHA from comment time, NOT branch tip.

**Prevents hitchhiker attacks:**
```
Timeline:
1. Attacker creates PR with commit A
2. Maintainer approves commit A  
3. Attacker pushes malicious commit B to branch
4. Maintainer comments [prod]
5. Workflow deploys commit A (captured at step 1)
   ❌ NOT commit B
```

#### Default Branch Execution
`issue_comment` trigger always runs workflow from main branch.

**Prevents:**
- Attacker modifying `.github/workflows/deploy.yml` in PR to bypass authorization
- GitHub ignores PR branch workflows for issue_comment events

#### Coverage Gate
Production deployments require:
- "test-coverage" check run exists for SHA
- Check status == "completed"
- Check conclusion == "success"

#### Staging-First Enforcement
Production deployment queries GitHub Deployments API for staging deployments of same SHA.

**Fails if:**
- No staging deployment found for SHA
- Staging deployment exists but status != "success"

### Permissions
```yaml
contents: read        # Read code
pull-requests: write  # Read PR metadata  
issues: write         # Post comments
deployments: write    # Create deployment records
checks: read          # Read coverage checks
```

### Commands

#### Deploy to Staging
Comment on PR:
```
[staging]
```

#### Deploy to Production
Comment on PR (after staging):
```
[prod]
```
Then approve in Actions UI when prompted.

### Output Comments

#### Success
```markdown
### ✅ Deployment SUCCEEDED

Environment: staging
Status: SUCCEEDED
Commit SHA: abc123...
Build Timestamp: 2024-03-06T10:30:00Z
Deployment ID: 123456
VM Host: 192.168.64.2
App Path: /var/www/voicemodal
Service Status: ✅ Deployed

URL: http://192.168.64.2/staging
```

#### Already Deployed
```markdown
### ℹ️ Deployment Skipped (Already Running)

Environment: staging
Status: Already Deployed
Commit SHA: abc123...
VM Host: 192.168.64.2

✅ This exact version is already deployed.
```

#### Validation Failure
```markdown
### ❌ Deployment Rejected

Error Details:
❌ AUTHORIZATION FAILED: User "bob" not authorized for production
Authorized users: ktamvada-cyber, gromag
```

#### Coverage Gate Failure
```markdown
### ❌ Deployment Rejected - Coverage Gate Failed

Error Details:
❌ Coverage check "test-coverage" not found for SHA abc123

Coverage Requirements:
- Coverage tests must run on target SHA
- Coverage must be ≥70%
- All tests must pass
```

### Key Features
- ✅ SHA-based deployment (security)
- ✅ Coverage gate for production
- ✅ Staging-first enforcement
- ✅ Manual approval for production
- ✅ Already-deployed detection
- ✅ Health check after deployment
- ✅ Full audit trail via GitHub Deployments

### Troubleshooting

#### "mergeable_state is 'blocked'"
**Cause:** Required checks failing  
**Fix:** Wait for checks to pass

#### "mergeable_state is 'behind'"
**Cause:** PR branch behind main  
**Fix:** Merge main into PR branch

#### "mergeable_state is 'unknown'"
**Cause:** GitHub calculating state  
**Fix:** Wait 30-60s, retry

#### "Coverage check not found"
**Cause:** test-coverage workflow hasn't run on PR SHA  
**Fix:** Push to PR to trigger tests

#### "No staging deployment found"
**Cause:** Trying to deploy to production without staging first  
**Fix:** Comment `[staging]` first, then `[prod]`

---

