# Deployment Flow Visualization

## Deploy Workflow - Complete Flow

### Staging Deployment Flow

```
┌──────────────────────────────────────────────────────────────────┐
│ USER ACTION: Comment [staging] on PR #123                       │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ TRIGGER: issue_comment event (runs from MAIN branch)            │
│ Security: Feature branch cannot modify workflow                 │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 1: VALIDATE DEPLOYMENT TRIGGER                             │
│                                                                  │
│ ✓ Parse comment: "[staging]" → environment = staging            │
│ ✓ Check authorization: ktamvada-cyber, gromag                   │
│ ✓ Check PR is open: state == "open"                             │
│ ✓ Check mergeable_state: "clean" (no conflicts, checks pass)    │
│ ✓ Extract PR head SHA: abc123def456... (40 chars)               │
│                                                                  │
│ Output: should_deploy=true, pr_sha=abc123...                    │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 1.5: CREATE GITHUB DEPLOYMENT                              │
│                                                                  │
│ Creates deployment via API:                                     │
│   ref: abc123def456... (PR head SHA)                            │
│   task: "feature-branch:deploy"                                 │
│   environment: "staging"                                         │
│   payload: {pr_number, pr_branch, pr_sha, triggered_by}         │
│                                                                  │
│ Sets status: "in_progress"                                      │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 1.6: VERIFY COVERAGE GATE (STAGING SKIPS THIS)             │
│                                                                  │
│ Staging: ⏭️ Skipped                                              │
│ Production: Would check "test-coverage" here                    │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 2: CHECKOUT PR HEAD COMMIT                                 │
│                                                                  │
│ uses: actions/checkout@v4                                       │
│ with:                                                            │
│   ref: abc123def456... (EXACT SHA, not branch)                  │
│   fetch-depth: 1                                                │
│                                                                  │
│ Security: Deploys exact commit, prevents hitchhiker attacks     │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 4: CAPTURE BUILD METADATA                                  │
│                                                                  │
│ BUILD_TIMESTAMP: 2024-03-06T10:30:00Z                           │
│ DEPLOYMENT_ID: 123456 (github.run_id)                           │
│ COMMIT_SHA: abc123def456... (full 40 chars)                     │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 4.5: SETUP SSH KEY                                         │
│                                                                  │
│ mkdir -p ~/.ssh                                                 │
│ echo "$SSH_PRIVATE_KEY" > ~/.ssh/id_rsa                         │
│ chmod 600 ~/.ssh/id_rsa                                         │
│ ssh-keyscan 192.168.64.2 >> ~/.ssh/known_hosts                  │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 5: CHECK ALREADY DEPLOYED                                  │
│                                                                  │
│ SSH to VM:                                                       │
│   CURRENT_SHA=$(git -C /var/www/voicemodal rev-parse HEAD)      │
│                                                                  │
│ If CURRENT_SHA == abc123def456...:                              │
│   → already_deployed=true → SKIP DEPLOYMENT                     │
│ Else:                                                            │
│   → already_deployed=false → CONTINUE                           │
└────────────────────────┬─────────────────────────────────────────┘
                         │ (already_deployed=false)
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 7: DEPLOY TO STAGING                                       │
│                                                                  │
│ SSH to deploy@192.168.64.2:                                     │
│                                                                  │
│   cd /var/www/voicemodal                                        │
│                                                                  │
│   git config --global --add safe.directory /var/www/voicemodal  │
│                                                                  │
│   git fetch --prune --tags origin                               │
│                                                                  │
│   git reset --hard                                              │
│   git clean -fd                                                 │
│                                                                  │
│   git checkout abc123def456...  ← EXACT SHA                     │
│                                                                  │
│   cat > .env <<EOF                                              │
│   ENVIRONMENT=staging                                           │
│   DEPLOYMENT_ID=123456                                          │
│   API_KEY=<secret>                                              │
│   DB_HOST=<secret>                                              │
│   PORT=8000                                                     │
│   COMMIT_SHA=abc123def456...                                    │
│   EOF                                                            │
│                                                                  │
│   sudo systemctl restart convirza-voiceagent                    │
│                                                                  │
│   sleep 3  # Wait for service initialization                    │
│                                                                  │
│   # Health check loop (10 retries × 2s = 20s max)              │
│   for i in {1..10}; do                                          │
│     curl -f -s http://localhost:8000/ && break                  │
│     sleep 2                                                     │
│   done                                                           │
│                                                                  │
│ Output: readiness_status=deployed                               │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 10: POST DEPLOYMENT STATUS                                 │
│                                                                  │
│ Posts to PR:                                                     │
│                                                                  │
│   ### ✅ Deployment SUCCEEDED                                   │
│   Environment: staging                                          │
│   Commit SHA: abc123...                                         │
│   Build Timestamp: 2024-03-06T10:30:00Z                         │
│   VM Host: 192.168.64.2                                         │
│   Service Status: ✅ Deployed                                   │
│   URL: http://192.168.64.2/staging                              │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 11: UPDATE DEPLOYMENT STATUS                               │
│                                                                  │
│ Updates GitHub Deployment record:                               │
│   state: "success"                                              │
│   description: "Deployment successful"                          │
│   log_url: <workflow-run-url>                                   │
└──────────────────────────────────────────────────────────────────┘
                         │
                         ▼
                    ✅ COMPLETE
```

---

### Production Deployment Flow

```
┌──────────────────────────────────────────────────────────────────┐
│ USER ACTION: Comment [prod] on PR #123                          │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ TRIGGER: issue_comment event (runs from MAIN branch)            │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 1: VALIDATE DEPLOYMENT TRIGGER                             │
│                                                                  │
│ ✓ Parse comment: "[prod]" → environment = production            │
│ ✓ Check authorization: ktamvada-cyber, gromag                   │
│ ✓ Check PR state and mergeability                               │
│ ✓ Extract PR head SHA: abc123def456...                          │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 1.5: CREATE GITHUB DEPLOYMENT                              │
│                                                                  │
│ Same as staging, but environment = "production"                 │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 1.6: VERIFY COVERAGE GATE ⚠️ PRODUCTION REQUIREMENT         │
│                                                                  │
│ Query GitHub Checks API for SHA abc123def456...:                │
│                                                                  │
│   checks = listCheckRunsForRef(ref: abc123...)                  │
│                                                                  │
│   coverageCheck = checks.find(c => c.name == "test-coverage")   │
│                                                                  │
│   ❌ FAIL if:                                                    │
│     - Check not found                                           │
│     - Check status != "completed"                               │
│     - Check conclusion != "success"                             │
│                                                                  │
│   ✅ PASS if:                                                    │
│     - Check exists, completed, conclusion=success               │
│     - Coverage ≥ 70%                                            │
└────────────────────────┬─────────────────────────────────────────┘
                         │ ✅ Coverage gate passed
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 2-4.5: Same as Staging                                     │
│ (Checkout, metadata, SSH setup)                                 │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 5: CHECK ALREADY DEPLOYED                                  │
│ (Same as staging)                                                │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ 🔐 APPROVAL GATE: Manual Review Required                         │
│                                                                  │
│ Workflow PAUSES here                                            │
│                                                                  │
│ Designated reviewers get notification:                          │
│   "Review deployment to production environment"                 │
│                                                                  │
│ Reviewer goes to Actions → Run → "Review deployments" button    │
│                                                                  │
│ Reviews:                                                         │
│   - Environment: production                                     │
│   - Commit SHA: abc123def456...                                 │
│   - URL: http://192.168.64.2/production                         │
│                                                                  │
│ Options:                                                         │
│   [Approve and deploy]  [Reject]                                │
│                                                                  │
│ ⏱️ Timeout: 15 minutes (workflow fails if no approval)           │
└────────────────────────┬─────────────────────────────────────────┘
                         │ ✅ APPROVED
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 8: VERIFY STAGING DEPLOYMENT ⚠️ STAGING-FIRST ENFORCEMENT   │
│                                                                  │
│ Query GitHub Deployments API:                                   │
│                                                                  │
│   deployments = listDeployments({                               │
│     environment: "staging",                                     │
│     sha: abc123def456...                                        │
│   })                                                             │
│                                                                  │
│   ❌ FAIL if:                                                    │
│     - No staging deployment found for this SHA                  │
│     - Staging deployment status != "success"                    │
│                                                                  │
│   ✅ PASS if:                                                    │
│     - Staging deployment exists with status "success"           │
│                                                                  │
│ Why: Ensures production deploys exact code tested in staging    │
└────────────────────────┬─────────────────────────────────────────┘
                         │ ✅ Staging verified
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 9: DEPLOY TO PRODUCTION                                    │
│                                                                  │
│ SSH to deploy@192.168.64.2:                                     │
│                                                                  │
│   SAME PROCESS AS STAGING but:                                  │
│     - ENVIRONMENT=production                                    │
│     - Uses production secrets (API_KEY, DB_HOST)                │
│     - .env contains production values                           │
│                                                                  │
│   git checkout abc123def456...  ← Same SHA as staging           │
│   sudo systemctl restart convirza-voiceagent                    │
│   # Health check                                                │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 10-11: Post status & update deployment                     │
│ (Same as staging)                                                │
└──────────────────────────────────────────────────────────────────┘
                         │
                         ▼
                    ✅ COMPLETE
```

---

## Ops Workflow - Complete Flows

### RESTART Operation Flow

```
┌──────────────────────────────────────────────────────────────────┐
│ USER ACTION: Comment [staging-restart] on Ops Console Issue #2  │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ TRIGGER: issue_comment event                                    │
│ Condition: github.event.issue.number == 2                       │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 1: PARSE AND VALIDATE COMMAND                              │
│                                                                  │
│ Regex: /^\[(staging|prod)-restart\]$/                           │
│                                                                  │
│ ✓ Command matches: [staging-restart]                            │
│ ✓ Environment: staging                                          │
│ ✓ Action: restart                                               │
│ ✓ Check authorization: ktamvada-cyber, gromag                   │
│ ✓ No confirmation needed for staging                            │
│                                                                  │
│ Output: should_run=true, action=restart, environment=staging    │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 3: DETERMINE CURRENT SHA                                   │
│                                                                  │
│ SSH to VM:                                                       │
│   CURRENT_SHA=$(git -C /var/www/voicemodal rev-parse HEAD)      │
│                                                                  │
│ Output: current_sha=xyz789abc012...                             │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 5: DETERMINE TARGET SHA                                    │
│                                                                  │
│ For RESTART: FINAL_SHA = CURRENT_SHA                            │
│                                                                  │
│ Output: final_sha=xyz789abc012...                               │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 6: CREATE GITHUB DEPLOYMENT                                │
│                                                                  │
│ Creates deployment record:                                      │
│   ref: xyz789abc012... (current SHA)                            │
│   task: "main:restart" (or current branch)                      │
│   environment: "staging"                                         │
│   payload: {action: "restart", triggered_by, ...}               │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 7: EXECUTE RESTART OPERATION                               │
│                                                                  │
│ SSH to deploy@192.168.64.2:                                     │
│                                                                  │
│   # Write .env with CURRENT SHA                                 │
│   cat > /var/www/voicemodal/.env <<EOF                          │
│   ENVIRONMENT=staging                                           │
│   DEPLOYMENT_ID=123456                                          │
│   API_KEY=<secret>                                              │
│   DB_HOST=<secret>                                              │
│   PORT=8000                                                     │
│   COMMIT_SHA=xyz789abc012...                                    │
│   EOF                                                            │
│                                                                  │
│   # Restart service (NO git checkout)                           │
│   sudo systemctl restart convirza-voiceagent                    │
│                                                                  │
│   # Wait 3 seconds                                              │
│   sleep 3                                                       │
│                                                                  │
│   # Health check (10 retries × 2s)                              │
│   for i in {1..10}; do                                          │
│     curl -f -s http://localhost:8000/ && break                  │
│     sleep 2                                                     │
│   done                                                           │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 8: POST OPERATION STATUS                                   │
│                                                                  │
│ Posts to Ops Console Issue #2:                                  │
│                                                                  │
│   ### ✅ Restart Operation SUCCEEDED                            │
│   Environment: staging                                          │
│   Operation: restart                                            │
│   Service Status: ✅ Healthy (verified)                         │
│   URL: http://192.168.64.2/staging                              │
└──────────────────────────────────────────────────────────────────┘
                         │
                         ▼
                    ✅ COMPLETE
```

---

### REDEPLOY Operation Flow

```
┌──────────────────────────────────────────────────────────────────┐
│ USER ACTION: [staging-redeploy sha=v1.2.3] on Issue #2          │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 1: PARSE AND VALIDATE                                      │
│                                                                  │
│ Regex: /^\[(staging|prod)-redeploy sha=([^ ]+)( confirm=yes)?\]$│
│                                                                  │
│ Parsed:                                                          │
│   environment: staging                                          │
│   action: redeploy                                              │
│   target_sha: v1.2.3                                            │
│                                                                  │
│ ✓ Authorization: ktamvada-cyber, gromag                          │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 2.5: RESOLVE REF TO SHA                                    │
│                                                                  │
│ Input: v1.2.3 (tag)                                             │
│                                                                  │
│ Try as tag:                                                      │
│   tag = getGitRef({ ref: "tags/v1.2.3" })                       │
│   resolvedSha = tag.object.sha                                  │
│   → abc123def456... ✅                                           │
│                                                                  │
│ If failed, try as branch, then raw ref, then commit             │
│                                                                  │
│ Output: resolved_sha=abc123def456..., ref_type=tag              │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 3: DETERMINE CURRENT SHA                                   │
│                                                                  │
│ SSH: CURRENT_SHA=$(git -C /var/www/voicemodal rev-parse HEAD)   │
│                                                                  │
│ Output: current_sha=old456abc789...                             │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 5: DETERMINE TARGET SHA                                    │
│                                                                  │
│ For REDEPLOY: FINAL_SHA = resolved_sha                          │
│                                                                  │
│ Output: final_sha=abc123def456...                               │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 5.5: VERIFY COVERAGE GATE                                  │
│                                                                  │
│ Query checks for SHA abc123def456...:                           │
│                                                                  │
│   checks = listCheckRunsForRef(ref: abc123def456...)            │
│   coverageCheck = checks.find(c => c.name == "test-coverage")   │
│                                                                  │
│   ✓ Check exists                                                │
│   ✓ status == "completed"                                       │
│   ✓ conclusion == "success"                                     │
│   ✓ Coverage ≥ 70%                                              │
└────────────────────────┬─────────────────────────────────────────┘
                         │ ✅ Coverage passed
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 6: CREATE GITHUB DEPLOYMENT                                │
│                                                                  │
│ Branch lookup for abc123def456...:                              │
│   1. Try PR association → pr_branch = "feature-x"               │
│   2. If not PR, try branch HEAD lookup                          │
│   3. If not HEAD, try deployment history                        │
│   4. Fallback to workflow branch                                │
│                                                                  │
│ Creates deployment:                                              │
│   ref: abc123def456...                                          │
│   task: "feature-x:redeploy"                                    │
│   environment: "staging"                                         │
│   payload: {action: "redeploy", target_sha, ...}                │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 7: EXECUTE REDEPLOY OPERATION                              │
│                                                                  │
│ SSH to deploy@192.168.64.2:                                     │
│                                                                  │
│   cd /var/www/voicemodal                                        │
│                                                                  │
│   git config --global --add safe.directory /var/www/voicemodal  │
│   git fetch --prune --tags origin                               │
│   git reset --hard                                              │
│   git clean -fd                                                 │
│                                                                  │
│   # Checkout TARGET SHA                                         │
│   git checkout abc123def456...                                  │
│                                                                  │
│   # Verify checkout                                             │
│   DEPLOYED_SHA=$(git rev-parse HEAD)                            │
│   # Should equal abc123def456...                                │
│                                                                  │
│   # Write .env with target SHA                                  │
│   cat > .env <<EOF                                              │
│   ENVIRONMENT=staging                                           │
│   DEPLOYMENT_ID=123456                                          │
│   API_KEY=<secret>                                              │
│   DB_HOST=<secret>                                              │
│   PORT=8000                                                     │
│   COMMIT_SHA=abc123def456...                                    │
│   EOF                                                            │
│                                                                  │
│   sudo systemctl restart convirza-voiceagent                    │
│   sleep 3                                                       │
│                                                                  │
│   # Health check                                                │
│   for i in {1..10}; do                                          │
│     curl -f -s http://localhost:8000/ && break                  │
│     sleep 2                                                     │
│   done                                                           │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 8: POST STATUS                                             │
│                                                                  │
│   ### ✅ Redeploy Operation SUCCEEDED                           │
│   Target SHA: abc123def456...                                   │
│   Original Ref: v1.2.3                                          │
│   Service Status: ✅ Deployed                                   │
└──────────────────────────────────────────────────────────────────┘
                         │
                         ▼
                    ✅ COMPLETE
```

---

