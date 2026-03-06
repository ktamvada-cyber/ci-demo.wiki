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

