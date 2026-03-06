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

