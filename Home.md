# CI/CD Workflows Documentation

## Overview
This repository contains 3 GitHub Actions workflows for automated testing, deployment, and operations management.

---

## 1. Test Coverage Workflow

### Basic Info
- **File:** `.github/workflows/test-coverage.yml`
- **Workflow Name:** `test-coverage`
- **Purpose:** Run automated tests with coverage enforcement

### Triggers
| Trigger Type | When It Runs |
|-------------|--------------|
| `pull_request` | On all PRs |
| `push` | On all branches and tags |
| `workflow_dispatch` | Manual trigger from Actions UI |

### What It Does
1. ✅ Runs Python tests using pytest
2. 📊 Measures code coverage (70% minimum required)
3. 📝 Creates GitHub check run with coverage percentage
4. ⛔ Fails if coverage < 70% OR tests fail

### Configuration Details
```yaml
Runner: ubuntu-latest
Python Version: 3.11
Coverage Tool: pytest-cov
Coverage Threshold: 70%
Coverage Target: app/ directory
```

### Step-by-Step Execution

#### Step 1: Checkout Code
- Checks out the exact commit SHA
- For PRs: uses PR head SHA
- For pushes: uses github.sha

#### Step 2: Setup Python Environment
- Installs Python 3.11
- Caches pip dependencies for faster runs

#### Step 3: Install Dependencies
```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

#### Step 4: Run Tests with Coverage
```bash
pytest --cov=app \
       --cov-report=term-missing \
       --cov-report=json \
       --cov-fail-under=70 \
       -v
```

**Flag Explanations:**
- `--cov=app`: Measure coverage for the `app/` directory
- `--cov-report=term-missing`: Show which lines are NOT covered
- `--cov-report=json`: Generate machine-readable report
- `--cov-fail-under=70`: Exit with error if coverage < 70%
- `-v`: Verbose output

#### Step 5: Report Coverage Summary
- Parses `coverage.json` file
- Extracts coverage percentage
- Adds to GitHub job summary
- Exports for downstream workflows

#### Step 6: Create Check Run
- Creates a custom GitHub check named "test-coverage"
- Attaches to the correct commit SHA
- Shows coverage % in the title
- **Success Criteria:**
  - Tests must pass ✅
  - Coverage must be ≥ 70% ✅

### Check Run Output Examples

**When Passing:**
```
✅ Coverage 85.2% (≥70%)

Tests: PASSED ✅
Coverage: 85.2% (threshold: 70%) ✅

Overall Status: PASSED
```

**When Failing:**
```
❌ Coverage 65.0% (<70%)

Tests: PASSED ✅
Coverage: 65.0% (threshold: 70%) ❌

Overall Status: FAILED
```

### How to Use as Required Check
1. Go to repo Settings → Branches
2. Select branch protection rule (e.g., `main`)
3. Enable "Require status checks to pass"
4. Search for and add "test-coverage" check
5. PRs won't merge unless this check passes

### Key Features
✅ Runs on ALL branches/tags (every SHA gets tested)
✅ Works for both PRs and direct pushes
✅ Creates check on exact commit SHA (not branch)
✅ Always completes (even if tests fail) to show coverage
✅ Exports coverage % for other workflows to use

### Dos and Don'ts

#### ✅ DO
- Add "test-coverage" as required check for protected branches
- Review coverage reports in job summaries
- Maintain or increase coverage with new code
- Check "Files changed" tab for coverage gaps

#### ❌ DON'T
- Lower the 70% threshold without team discussion
- Skip this check for important features
- Merge PRs with failing coverage
- Ignore warnings about missing coverage

### Permissions
```yaml
contents: read    # Read source code
checks: write     # Create check runs
```


---

## 2. Deployment Workflow

### Basic Info
- **File:** `.github/workflows/deploy.yml`
- **Workflow Name:** `Deploy on Comment`
- **Purpose:** Deploy code to staging/production via PR comments

### Triggers
| Trigger Type | Command | Where |
|-------------|---------|-------|
| `issue_comment` | `[staging]` or `[prod]` | On PR comments only |

**Security:** Workflow ALWAYS runs from default branch (main), NOT from PR branch. This prevents attackers from modifying workflow logic in feature branches.

### Environments
| Environment | Container Name | Port | URL |
|------------|----------------|------|-----|
| Staging | `myapp-staging` | 8001 | http://localhost:8001 |
| Production | `myapp-prod` | 8002 | http://localhost:8002 |

### What It Does
1. 🔒 Validates user authorization
2. ✅ Checks PR is open and mergeable (no conflicts)
3. 📦 Builds Docker image tagged with commit SHA
4. 🚀 Deploys container to specified environment
5. ❤️  Health checks the deployed service
6. 💬 Posts deployment status to PR
7. 📊 Creates GitHub Deployment record

### Architecture Flow

```
User comments [staging] or [prod] on PR
             ↓
Workflow runs from MAIN branch (security)
             ↓
Validate: Authorization, PR state, conflicts
             ↓
Checkout exact PR HEAD SHA (not branch)
             ↓
Check if SHA already deployed (skip if yes)
             ↓
      [staging]              [prod]
         ↓                      ↓
    Build image          Wait for approval
    Deploy new          Verify staging image exists
    Health check        Reuse staging image (NO rebuild)
         ↓              Deploy to production
         ↓                   Health check
         ↓                      ↓
    Post status to PR ←────────┘
```

### Configuration
```yaml
Runner: self-hosted (required for local Docker)
VM Host: 192.168.64.2
VM User: deploy
App Path: /var/www/voicemodal
Service Name: convirza-voiceagent
Concurrency: Only 1 deployment at a time
```

### Permissions
```yaml
contents: read        # Read repository code
pull-requests: write  # Read PR metadata
issues: write         # Post status comments
deployments: write    # Create deployment records
checks: read          # Read coverage gate checks
```

### Validation Steps

#### 1. Command Validation
- Must be exactly `[staging]` or `[prod]`
- Case-sensitive, no extra spaces
- Only works on PR comments (not regular issues)

#### 2. Authorization Check
**Authorized Users (configured in workflow):**
- `ktamvada-cyber`
- `gromag`

Unauthorized users get rejection comment with error.

#### 3. PR State Validation
Checks for:
- PR is open (not closed/merged)
- `mergeable_state` is "clean"
- No merge conflicts (`mergeable != false`)

**Possible mergeable_state values:**
- ✅ `clean`: All checks pass, no conflicts
- ❌ `blocked`: Required checks failing
- ❌ `behind`: PR branch is behind base branch
- ❌ `dirty`: Merge conflicts exist
- ⏳ `unknown`: GitHub still calculating (retry after 30s)

#### 4. Coverage Gate Check (for production)
- Reads "test-coverage" check run status
- Production deployments MUST have passing coverage
- Staging deployments skip coverage check

### Deployment Process

#### Staging Deployment

**Steps:**
1. Extract PR head SHA
2. Create GitHub Deployment record
3. Checkout exact SHA
4. Check if already deployed → skip if yes
5. Build Docker image:
```bash
docker build \
  --build-arg COMMIT_SHA=<sha> \
  --build-arg BUILD_TIMESTAMP=<timestamp> \
  -t ci-demo:<sha> .
```
6. Stop and remove old container
7. Run new container:
```bash
docker run -d \
  --name myapp-staging \
  -p 8001:8000 \
  -e ENVIRONMENT=staging \
  -e COMMIT_SHA=<sha> \
  -e API_KEY=${{ secrets.API_KEY }} \
  -e DB_HOST=${{ secrets.DB_HOST }} \
  ci-demo:<sha>
```
8. Health check (10 retries, 2s interval):
```bash
curl http://localhost:8001/
```
9. Post success/failure comment to PR

#### Production Deployment

**Steps:**
1. Validate user authorization
2. **PAUSE for manual approval** (GitHub Environment protection)
3. Verify staging image exists:
```bash
docker image inspect ci-demo:<sha>
```
   - ❌ FAILS if staging image not found
   - ✅ This enforces "test in staging first" workflow
4. Stop and remove old production container
5. Run new container using staging image (NO REBUILD):
```bash
docker run -d \
  --name myapp-prod \
  -p 8002:8000 \
  -e ENVIRONMENT=production \
  -e COMMIT_SHA=<sha> \
  -e API_KEY=${{ secrets.API_KEY }} \
  -e DB_HOST=${{ secrets.DB_HOST }} \
  ci-demo:<sha>
```
6. Health check
7. Post status to PR

### Approval Gate (Production Only)

**How it works:**
1. User comments `[prod]` on PR
2. Workflow validates everything
3. Workflow PAUSES at GitHub Environment protection
4. Designated reviewers get notification
5. Reviewer goes to Actions → workflow run
6. Clicks "Review deployments" button
7. Approves or rejects deployment
8. Workflow continues or stops based on approval

**Who can approve:**
Configured in: Settings → Environments → production → Required reviewers

**Timeout:** 15 minutes (workflow fails if no approval)

### Security Features

#### 1. SHA-Based Deployment
Deploys exact commit SHA from when comment was posted, NOT branch tip.

**Prevents hitchhiker attacks:**
```
Scenario:
1. Attacker creates PR with commit A
2. Maintainer approves commit A
3. Attacker pushes malicious commit B to same branch
4. Maintainer comments [prod]
5. Workflow deploys commit A (captured at comment time)
   ❌ NOT commit B (would happen with branch-based deployment)
```

#### 2. Default Branch Execution
Workflow runs from main branch even for PR comments.

**Prevents workflow tampering:**
```
Attacker cannot modify .github/workflows/deploy.yml
in their PR to bypass authorization checks.
```

#### 3. Staging-First Enforcement
Production MUST reuse staging image (never rebuilds).

**Benefits:**
- Production deploys exact artifact tested in staging
- Forces staging deployment before production
- Prevents untested code in production

#### 4. Already-Deployed Detection
Checks if commit SHA is already running:
```bash
docker inspect myapp-staging --format '{{.Config.Image}}'
```
If same SHA → Skip deployment, post notification

### Concurrency Control
```yaml
concurrency:
  group: deployment
  cancel-in-progress: true
```

**Behavior:**
- Only 1 deployment runs at a time (all environments)
- New deployment cancels old one
- Prevents race conditions

**Risk:** Cancellation during container teardown can leave orphaned containers

### GitHub Deployment Records

**Created via API with full tracking:**
```javascript
{
  ref: "abc123...",              // PR head SHA
  task: "feature_1:deploy",      // Branch visible in UI
  environment: "staging",
  description: "Deploy PR #123 (feature_1) to staging",
  payload: {
    pr_number: "123",
    pr_branch: "feature_1",
    pr_sha: "abc123...",
    triggered_by: "username",
    comment_id: "456789"
  }
}
```

**Visible in:** Repository → Environments → staging/production

### Output Examples

#### Success Comment
```markdown
### ✅ Deployment SUCCEEDED

#### 📋 Deployment Details
| Field | Value |
|-------|-------|
| **Environment** | `staging` |
| **Status** | SUCCEEDED |
| **Commit SHA** | `abc123...` |
| **Build Timestamp** | `2024-02-24T10:30:00Z` |
| **Container** | `myapp-staging` |
| **Port** | `8001` |
| **Service Status** | ✅ Healthy (verified) |

---
#### 🌐 Access Information
**URL:** http://localhost:8001/
**Workflow Run:** [View Logs](...)
```

#### Failure Comment
```markdown
### ❌ Deployment FAILED

#### 📋 Deployment Details
| Field | Value |
|-------|-------|
| **Environment** | `staging` |
| **Status** | FAILED |
| **Service Status** | ❌ Failed |

---
#### ⚠️ Action Required
Check workflow logs for detailed error information.
**Workflow Run:** [View Logs](...)
```

### Commands

#### Deploy to Staging
```
[staging]
```
Comment this on any open PR

#### Deploy to Production
```
[prod]
```
Comment this on PR after staging deployment

### Prerequisites

1. **Self-hosted runner** with Docker access
2. **GitHub Environment secrets:**
   - `staging` environment: `API_KEY`, `DB_HOST`
   - `production` environment: `API_KEY`, `DB_HOST`
3. **Production environment protection:**
   - Required reviewers configured
4. **Ports available:** 8001 (staging), 8002 (production)

### Dos and Don'ts

#### ✅ DO
- Deploy to staging first, test thoroughly
- Wait for all checks to pass before deploying
- Approve production deployments carefully
- Use exact commands (`[staging]` or `[prod]`)
- Check deployment status in PR comments

#### ❌ DON'T
- Deploy PRs with merge conflicts
- Deploy closed PRs
- Skip staging and go straight to production
- Use different command formats
- Deploy without authorization
- Merge PR before production deployment completes

### Troubleshooting

#### "mergeable_state is 'blocked'"
**Cause:** Required checks failing
**Fix:** Wait for checks to pass, then retry

#### "mergeable_state is 'behind'"
**Cause:** PR branch behind main
**Fix:** Merge main into PR branch, push

#### "mergeable_state is 'unknown'"
**Cause:** GitHub calculating state
**Fix:** Wait 30-60 seconds, retry

#### "Staging image does not exist" (production)
**Cause:** Trying to deploy to production without staging
**Fix:** Comment `[staging]` first, then `[prod]`

#### "Container name already in use"
**Cause:** Previous deployment failed mid-operation
**Fix:** Manually remove container:
```bash
docker stop myapp-staging
docker rm myapp-staging
```

#### "Health check failed"
**Cause:** Container started but app not responding
**Debug:**
```bash
docker logs myapp-staging
docker exec myapp-staging curl localhost:8000/
```

