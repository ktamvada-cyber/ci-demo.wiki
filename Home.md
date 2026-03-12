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

## 3. Ops Control Plane Workflow

**File:** `.github/workflows/ops.yml`

### Triggers
1. `workflow_dispatch` - Manual execution from Actions UI
2. `issue_comment` - ChatOps commands on designated Ops Console issue

**Condition:** Only runs on Ops Console issue #2 (`OPS_ISSUE_NUMBER: 2`)

### Purpose
Provides operational commands for managing deployed applications: restart, redeploy, rollback.

### Configuration
```yaml
Runner: self-hosted
OPS_ISSUE_NUMBER: 2  # Commands only work on this issue
VM Host: 192.168.64.2
VM User: deploy
VM App Path: /var/www/voicemodal
Service Name: convirza-voiceagent
Concurrency: ops (cancel-in-progress)
Timeout: 15 minutes
```

### Authorized Users
```javascript
Staging: ktamvada-cyber, gromag
Production: ktamvada-cyber, gromag
```

### Command Grammar

#### Staging Commands
```
[staging-restart]
[staging-redeploy sha=<40-char-hex>]
[staging-redeploy sha=<tag>]
[staging-rollback sha=<40-char-hex>]
[staging-rollback steps=N]
```

#### Production Commands (Requires confirm=yes)
```
[prod-restart]
[prod-redeploy sha=<40-char-hex> confirm=yes]
[prod-redeploy sha=<tag> confirm=yes]
[prod-rollback sha=<40-char-hex> confirm=yes]
[prod-rollback steps=N confirm=yes]
```

**Rules:**
- Case-sensitive
- SHA can be 40-char hex, tag (v1.2.3), or branch (main)
- Steps must be positive integer (1, 2, 3...)
- Cannot mix `sha=` and `steps=`
- Production redeploy/rollback MUST have `confirm=yes`

### Operations

#### RESTART
**Purpose:** Restart service without changing code

**What it does:**
1. SSHs to VM
2. Writes .env file with current SHA
3. Runs `sudo systemctl restart convirza-voiceagent`
4. Waits 3 seconds
5. Health checks (10 retries, 2s interval)

**Example:**
```
[staging-restart]
```

**Use when:**
- Service is unresponsive
- Need to reload env variables
- No code changes needed

---

#### REDEPLOY
**Purpose:** Deploy specific commit SHA

**What it does:**
1. Resolves ref (tag/branch/SHA) to commit SHA
2. Verifies coverage gate (must have passing "test-coverage" check)
3. SSHs to VM
4. Executes:
```bash
cd /var/www/voicemodal
git config --global --add safe.directory /var/www/voicemodal
git fetch --prune --tags origin
git reset --hard
git clean -fd
git checkout <SHA>
# Write .env file
sudo systemctl restart convirza-voiceagent
# Health check (10 retries, 2s)
```

**Examples:**
```
[staging-redeploy sha=abc123def456789012345678901234567890abcd]
[staging-redeploy sha=v1.2.3]
[staging-redeploy sha=main]
[prod-redeploy sha=v1.2.3 confirm=yes]
```

**Use when:**
- Deploy specific known-good SHA
- Deploy from tag (e.g., v1.2.3)
- Forward deployment to specific commit

---

#### ROLLBACK
**Purpose:** Revert to previous deployment

**Methods:**

##### A. Rollback by Steps (Recommended)
Uses GitHub Deployments API to find previous successful deployments.

**How it works:**
1. Queries GitHub Deployments API for environment
2. Filters deployments with ref matching SHA format (40-char hex)
3. Checks deployment statuses - keeps only deployments that EVER achieved "success"
4. Deduplicates SHAs, sorts newest first
5. Calculates target:
   - If current SHA found: `targetIndex = currentIndex + steps`
   - If current SHA not found: `targetIndex = steps`
6. Validates bounds
7. Returns target SHA

**Example history:**
```
Index 0: sha=cccc... (current)
Index 1: sha=bbbb... (previous) ← steps=1
Index 2: sha=aaaa... (2 back)   ← steps=2
```

**Examples:**
```
[staging-rollback steps=1]
[prod-rollback steps=1 confirm=yes]
[prod-rollback steps=2 confirm=yes]
```

##### B. Rollback by SHA
Directly deploys specified SHA (no history lookup).

**Examples:**
```
[staging-rollback sha=abc123def456789012345678901234567890abcd]
[staging-rollback sha=v1.2.3]
[prod-rollback sha=v1.2.3 confirm=yes]
```

**What rollback executes:**
Same as redeploy - SSHs to VM, checks out target SHA, restarts service, health checks.

---

### Rollback Intelligence

#### Primary: GitHub Deployments API
```javascript
// 1. Get all deployments for environment
const deployments = await listDeployments({ environment });

// 2. Filter to SHA-based refs only (skip ref=main, etc.)
const shaDeployments = deployments.filter(d => 
  /^[a-f0-9]{40}$/.test(d.ref)
);

// 3. Check each deployment's statuses
// Keep if EVER achieved "success" state
const successful = [];
for (deployment of shaDeployments) {
  const statuses = await listDeploymentStatuses({ deployment.id });
  if (statuses.some(s => s.state === 'success')) {
    successful.push(deployment.ref);
  }
}

// 4. Deduplicate and sort newest first
const uniqueShas = [...new Set(successful)];

// 5. Calculate target index
const currentIndex = uniqueShas.indexOf(currentSha);
const targetIndex = (currentIndex >= 0) 
  ? currentIndex + stepsBack 
  : stepsBack;

// 6. Return target
return uniqueShas[targetIndex];
```

**Why this works:**
- Handles deployments marked "inactive" by GitHub
- Only uses successfully completed deployments
- Deduplicates repeated deployments
- Skips non-SHA refs (e.g., ref=main)

### Coverage Gate
Redeploy and rollback verify "test-coverage" check:
- Check must exist for target SHA
- Check must be completed
- Check conclusion must be "success"
- Fails if coverage < 70%

### GitHub Deployment Tracking
Creates deployment record for every operation:
```javascript
{
  ref: targetSha,  // Always 40-char SHA
  task: "${branch}:${action}",
  environment: "staging" or "production",
  payload: {
    action: "restart" | "redeploy" | "rollback",
    pr_number: "123" or null,
    pr_branch: "feature_1",
    target_sha: targetSha,
    triggered_by: "username",
    ops_workflow_run: runId
  }
}
```

**Branch Lookup Strategy:**
1. Try PR association API
2. Try branch HEAD lookup  
3. Try deployment history
4. Fallback to workflow trigger branch

### Permissions
```yaml
contents: read        # Read code
issues: write         # Post to Ops Console
deployments: write    # Create deployment records
checks: read          # Read coverage checks
```

### Workflow Dispatch Inputs
When using Actions UI manually:
- **environment:** staging or production
- **action:** restart, redeploy, or rollback
- **sha:** (optional) Commit SHA, tag, or branch
- **steps:** (optional) Rollback steps (default=1)
- **confirm:** (required for prod) Type "yes"

### Output Comments

#### Success
```markdown
### ✅ Rollback Operation SUCCEEDED

Environment: production
Operation: rollback
Status: SUCCEEDED
Target SHA: abc123...
Rollback Method: steps-based (steps=1)
Source: GitHub Deployments API
VM Host: 192.168.64.2
Service Status: ✅ Deployed

URL: http://192.168.64.2/production
```

#### Validation Failure
```markdown
### ❌ Ops Command Rejected

Error Details:
❌ Invalid command: Production rollback requires confirm=yes
Example: [prod-rollback steps=1 confirm=yes]
```

#### Coverage Gate Failure
```markdown
### ❌ Redeploy Blocked - Coverage Gate Failed

Error Details:
❌ Coverage check "test-coverage" not found for SHA abc123

Coverage Requirements:
- Coverage tests must run on target SHA
- Coverage must be ≥70%
- All tests must pass
```

### Key Features
- ✅ Dual trigger (ChatOps + UI)
- ✅ Rollback intelligence via Deployments API
- ✅ Coverage gate for redeploy/rollback
- ✅ Tag/branch resolution to SHA
- ✅ Issue-based access control
- ✅ Production confirmation gate
- ✅ Health checking after operations
- ✅ Full audit trail

### Prerequisites
1. Create Ops Console issue (#2)
2. Set `OPS_ISSUE_NUMBER: 2` in workflow
3. SSH private key in secrets: `SSH_PRIVATE_KEY`
4. Environment secrets: `API_KEY`, `DB_HOST`
5. At least one successful deployment (for rollback)

### Troubleshooting

#### "Commands only accepted on Ops Console issue #2"
**Cause:** Posted on wrong issue  
**Fix:** Post on issue #2

#### "Production rollback requires confirm=yes"
**Cause:** Missing confirmation  
**Fix:** Add `confirm=yes`

#### "No rollback target found"
**Cause:** Insufficient deployment history  
**Fix:** Check GitHub Environments UI, ensure >= (steps+1) deployments exist

#### "Rollback steps exceed history"
**Cause:** Requesting more steps than available  
**Fix:** Reduce steps or use SHA-based rollback

#### "Coverage check not found"
**Cause:** Target SHA doesn't have coverage tests  
**Fix:** Ensure tests ran on that SHA

#### "Could not resolve ref to commit SHA"
**Cause:** Tag/branch doesn't exist  
**Fix:** Verify tag/branch name, check for typos

---

## Summary Table

| Workflow | Trigger | Purpose | Runner | Deployment Method |
|----------|---------|---------|--------|-------------------|
| test-coverage.yml | PR/push/manual | Run tests, enforce coverage | ubuntu-latest | N/A |
| deploy.yml | PR comments | Deploy code to VM | self-hosted | SSH to VM |
| ops.yml | Issue comments/manual | Ops commands | self-hosted | SSH to VM |

## Key Concepts

### SHA-Based Deployment
All workflows deploy exact commit SHAs, never branch names. Prevents "hitchhiker commits" where attackers add malicious code after approval.

### Coverage Gate  
Production deployments and ops operations require:
- "test-coverage" check run exists
- Status = "completed"
- Conclusion = "success"
- Coverage ≥ 70%

### Environment Protection
Production requires manual approval via GitHub Environments.

### VM Deployment
All deployments use SSH to VM at 192.168.64.2:
1. git checkout <SHA>
2. Write .env file with secrets
3. sudo systemctl restart convirza-voiceagent
4. Health check http://localhost:8000/

### Rollback Mechanism
Uses GitHub Deployments API as source of truth:
- Filters successful deployments
- Deduplicates SHAs
- Calculates target by steps
- Falls back gracefully if current SHA not in history

---

## Additional Resources

📊 **[Deployment Flow Visualization](Deployment-Flow-Visualization)** - Complete step-by-step flow diagrams for all workflows

🔄 **[Rollback Mechanism Explained](Rollback-Mechanism-Explained)** - Deep dive into rollback algorithm with deduplication logic

---

## Quick Links

- [Test Coverage Workflow](#1-test-coverage-workflow)
- [Deploy Workflow](#2-deploy-on-comment-workflow)
- [Ops Control Plane](#3-ops-control-plane-workflow)
- [Summary Table](#summary-table)
- [Key Concepts](#key-concepts)


---

## 📋 Testing & Validation

### Staging Commands Test Report
**[View Full Test Report →](Staging-Commands-Test-Report)**

Comprehensive testing of all ChatOps staging commands using actual commits from authorized branches.

**Test Summary:**
- ✅ **12 unique commands tested**
- ✅ **16 total test executions**
- ✅ **100% success rate** for valid commands
- 📅 **Test Date:** 2026-03-11 to 2026-03-12

**Tested Commands:**
- `[staging-restart]` - Service restart
- `[staging-redeploy sha=...]` - Deploy specific commit
- `[staging-rollback sha=...]` - Rollback to specific commit
- `[staging-rollback steps=N]` - Rollback N deployments

All commands validated with actual GitHub Deployments API integration.
