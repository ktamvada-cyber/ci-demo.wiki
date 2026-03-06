# Rollback Mechanism - Deep Dive

## How Rollback by Steps Works

### Overview
Rollback uses GitHub Deployments API as the source of truth to find previous successful deployments. The algorithm handles deduplication, filtering, and intelligent indexing.

---

## Complete Rollback Flow Visualization

```
┌──────────────────────────────────────────────────────────────────┐
│ USER ACTION: [prod-rollback steps=1 confirm=yes] on Issue #2    │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 1: PARSE AND VALIDATE                                      │
│                                                                  │
│ Regex: /^\[(staging|prod)-rollback( sha=...| steps=\d+)         │
│         ( confirm=yes)?\]$/                                     │
│                                                                  │
│ Parsed:                                                          │
│   environment: production                                       │
│   action: rollback                                              │
│   steps: 1                                                      │
│   confirm: yes ✓                                                │
│                                                                  │
│ ✓ Authorization check                                           │
│ ✓ Production confirmation validated                             │
│ ✓ Cannot have both sha= and steps= (mutually exclusive)         │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 3: DETERMINE CURRENT SHA                                   │
│                                                                  │
│ SSH to VM:                                                       │
│   git -C /var/www/voicemodal rev-parse HEAD                     │
│                                                                  │
│ Result: current_sha=eeee1111aaaa2222bbbb3333cccc4444dddd5555    │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 4: COMPUTE ROLLBACK TARGET (GitHub Deployments API)        │
│                                                                  │
│ ┌────────────────────────────────────────────────────────────┐ │
│ │ SUBSTEP 1: Query All Production Deployments                │ │
│ └────────────────────────────────────────────────────────────┘ │
│                                                                  │
│   const deployments = await listDeployments({                   │
│     owner: "ktamvada-cyber",                                    │
│     repo: "ci-demo",                                            │
│     environment: "production",                                  │
│     per_page: 50                                                │
│   })                                                             │
│                                                                  │
│   Raw result (50 most recent deployments):                      │
│   [                                                              │
│     { id: 10, ref: "eeee1111aaaa...", created_at: "2024-03-06" }│
│     { id: 9,  ref: "dddd4444cccc...", created_at: "2024-03-05" }│
│     { id: 8,  ref: "cccc3333bbbb...", created_at: "2024-03-04" }│
│     { id: 7,  ref: "main",            created_at: "2024-03-03" }│← NON-SHA
│     { id: 6,  ref: "bbbb2222aaaa...", created_at: "2024-03-02" }│
│     { id: 5,  ref: "aaaa1111ffff...", created_at: "2024-03-01" }│
│     { id: 4,  ref: "aaaa1111ffff...", created_at: "2024-02-28" }│← DUPLICATE
│     { id: 3,  ref: "feature-x",       created_at: "2024-02-27" }│← NON-SHA
│     { id: 2,  ref: "9999eeee8888...", created_at: "2024-02-26" }│
│     { id: 1,  ref: "8888dddd7777...", created_at: "2024-02-25" }│
│   ]                                                              │
│                                                                  │
│ ┌────────────────────────────────────────────────────────────┐ │
│ │ SUBSTEP 2: Filter SHA-Format Refs Only                     │ │
│ └────────────────────────────────────────────────────────────┘ │
│                                                                  │
│   for (deployment of deployments) {                             │
│     const ref = deployment.ref;                                 │
│                                                                  │
│     // Check if ref is 40-char hex SHA                          │
│     if (!/^[a-f0-9]{40}$/.test(ref)) {                          │
│       skippedNonShaRef++;                                       │
│       continue;  // Skip ref="main", ref="feature-x"            │
│     }                                                            │
│     // ... process this deployment                              │
│   }                                                              │
│                                                                  │
│   After filtering:                                              │
│   [                                                              │
│     { id: 10, ref: "eeee1111aaaa..." } ✓                        │
│     { id: 9,  ref: "dddd4444cccc..." } ✓                        │
│     { id: 8,  ref: "cccc3333bbbb..." } ✓                        │
│     { id: 7,  ref: "main" }            ✗ SKIPPED (non-SHA)      │
│     { id: 6,  ref: "bbbb2222aaaa..." } ✓                        │
│     { id: 5,  ref: "aaaa1111ffff..." } ✓                        │
│     { id: 4,  ref: "aaaa1111ffff..." } ✓                        │
│     { id: 3,  ref: "feature-x" }       ✗ SKIPPED (non-SHA)      │
│     { id: 2,  ref: "9999eeee8888..." } ✓                        │
│     { id: 1,  ref: "8888dddd7777..." } ✓                        │
│   ]                                                              │
│                                                                  │
│   Skipped: 2 deployments with non-SHA refs                      │
│                                                                  │
│ ┌────────────────────────────────────────────────────────────┐ │
│ │ SUBSTEP 3: Check Deployment Statuses (Success Filter)      │ │
│ └────────────────────────────────────────────────────────────┘ │
│                                                                  │
│   For each SHA deployment, get its statuses:                    │
│                                                                  │
│   Deployment ID 10 (eeee1111aaaa...):                           │
│     statuses = listDeploymentStatuses({ deployment_id: 10 })    │
│     Result: [                                                    │
│       { state: "success", created_at: "2024-03-06T10:35:00Z" }  │
│       { state: "in_progress", created_at: "2024-03-06T10:30:00Z"}│
│     ]                                                            │
│     everSucceeded = statuses.some(s => s.state === 'success')   │
│     → TRUE ✓ Keep this deployment                               │
│                                                                  │
│   Deployment ID 9 (dddd4444cccc...):                            │
│     statuses = [                                                │
│       { state: "inactive", created_at: "2024-03-06T10:31:00Z" } │
│       { state: "success", created_at: "2024-03-05T15:20:00Z" }  │
│       { state: "in_progress", created_at: "2024-03-05T15:15:00Z"}│
│     ]                                                            │
│     everSucceeded = TRUE ✓ Keep (ignore "inactive" state)       │
│                                                                  │
│   Deployment ID 8 (cccc3333bbbb...):                            │
│     statuses = [                                                │
│       { state: "failure", created_at: "2024-03-04T12:00:00Z" }  │
│     ]                                                            │
│     everSucceeded = FALSE ✗ Skip this deployment                │
│                                                                  │
│   Deployment ID 6 (bbbb2222aaaa...):                            │
│     statuses = [                                                │
│       { state: "success", created_at: "2024-03-02T09:00:00Z" }  │
│     ]                                                            │
│     everSucceeded = TRUE ✓ Keep                                 │
│                                                                  │
│   Deployment ID 5 (aaaa1111ffff...):                            │
│     statuses = [                                                │
│       { state: "success", created_at: "2024-03-01T11:00:00Z" }  │
│     ]                                                            │
│     everSucceeded = TRUE ✓ Keep                                 │
│                                                                  │
│   Deployment ID 4 (aaaa1111ffff...):  ← DUPLICATE SHA           │
│     statuses = [                                                │
│       { state: "success", created_at: "2024-02-28T14:00:00Z" }  │
│     ]                                                            │
│     everSucceeded = TRUE ✓ Keep (will dedupe later)             │
│                                                                  │
│   Deployment ID 2 (9999eeee8888...):                            │
│     statuses = [                                                │
│       { state: "success", created_at: "2024-02-26T10:00:00Z" }  │
│     ]                                                            │
│     everSucceeded = TRUE ✓ Keep                                 │
│                                                                  │
│   Deployment ID 1 (8888dddd7777...):                            │
│     statuses = [                                                │
│       { state: "in_progress", created_at: "2024-02-25T16:00:00Z"}│
│     ]                                                            │
│     everSucceeded = FALSE ✗ Skip (never succeeded)              │
│                                                                  │
│   After status filtering:                                       │
│   successfulShas = [                                            │
│     "eeee1111aaaa...",  # ID 10 ✓                               │
│     "dddd4444cccc...",  # ID 9  ✓                               │
│     # cccc3333bbbb... skipped (failed)                          │
│     "bbbb2222aaaa...",  # ID 6  ✓                               │
│     "aaaa1111ffff...",  # ID 5  ✓                               │
│     "aaaa1111ffff...",  # ID 4  ✓ (duplicate)                   │
│     "9999eeee8888...",  # ID 2  ✓                               │
│     # 8888dddd7777... skipped (never succeeded)                 │
│   ]                                                              │
│                                                                  │
│ ┌────────────────────────────────────────────────────────────┐ │
│ │ SUBSTEP 4: Deduplicate SHAs                                │ │
│ └────────────────────────────────────────────────────────────┘ │
│                                                                  │
│   const seenShas = new Set();                                   │
│   const dedupedShas = [];                                       │
│                                                                  │
│   for (sha of successfulShas) {                                 │
│     if (!seenShas.has(sha)) {                                   │
│       dedupedShas.push(sha);                                    │
│       seenShas.add(sha);                                        │
│     }                                                            │
│   }                                                              │
│                                                                  │
│   Result (newest first):                                        │
│   dedupedShas = [                                               │
│     "eeee1111aaaa...",  # Index 0 (current/newest)              │
│     "dddd4444cccc...",  # Index 1 (previous)                    │
│     "bbbb2222aaaa...",  # Index 2 (2 deployments back)          │
│     "aaaa1111ffff...",  # Index 3 (3 deployments back)          │← DEDUPED
│     "9999eeee8888...",  # Index 4 (4 deployments back)          │
│   ]                                                              │
│                                                                  │
│   Note: aaaa1111ffff appears only ONCE (first occurrence kept)  │
│                                                                  │
│ ┌────────────────────────────────────────────────────────────┐ │
│ │ SUBSTEP 5: Calculate Target Index                          │ │
│ └────────────────────────────────────────────────────────────┘ │
│                                                                  │
│   Input:                                                         │
│     currentSha = "eeee1111aaaa..."                              │
│     stepsBack = 1                                               │
│     dedupedShas = [eeee..., dddd..., bbbb..., aaaa..., 9999...]│
│                                                                  │
│   Find current SHA in array:                                    │
│     currentIndex = dedupedShas.indexOf(currentSha)              │
│     → currentIndex = 0                                          │
│                                                                  │
│   Calculate target:                                             │
│     targetIndex = currentIndex + stepsBack                      │
│     targetIndex = 0 + 1 = 1                                     │
│                                                                  │
│   Validate bounds:                                              │
│     if (targetIndex >= dedupedShas.length) {                    │
│       ERROR: "Rollback steps exceed history"                    │
│     }                                                            │
│     1 < 5 → OK ✓                                                │
│                                                                  │
│   Get target SHA:                                               │
│     targetSha = dedupedShas[targetIndex]                        │
│     targetSha = dedupedShas[1]                                  │
│     targetSha = "dddd4444cccc..."                               │
│                                                                  │
│ ┌────────────────────────────────────────────────────────────┐ │
│ │ RESULT                                                      │ │
│ └────────────────────────────────────────────────────────────┘ │
│                                                                  │
│   api_target_sha = "dddd4444cccc..."                            │
│   used_api = true                                               │
│                                                                  │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 5: DETERMINE TARGET SHA                                    │
│                                                                  │
│ For ROLLBACK with API result:                                   │
│   FINAL_SHA = api_target_sha                                    │
│   FINAL_SHA = "dddd4444cccc..."                                 │
│                                                                  │
│ Output: final_sha=dddd4444cccc...                               │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 5.5: VERIFY COVERAGE GATE                                  │
│                                                                  │
│ Query "test-coverage" check for dddd4444cccc...                 │
│   ✓ Check exists                                                │
│   ✓ status == "completed"                                       │
│   ✓ conclusion == "success"                                     │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 6: CREATE GITHUB DEPLOYMENT                                │
│                                                                  │
│ Creates deployment for rollback:                                │
│   ref: "dddd4444cccc..."                                        │
│   task: "main:rollback"                                         │
│   environment: "production"                                     │
│   payload: {                                                     │
│     action: "rollback",                                         │
│     target_sha: "dddd4444cccc...",                              │
│     current_sha: "eeee1111aaaa...",                             │
│     triggered_by: "ktamvada-cyber"                              │
│   }                                                              │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 7: EXECUTE ROLLBACK                                        │
│                                                                  │
│ SSH to VM:                                                       │
│   cd /var/www/voicemodal                                        │
│   git fetch --prune --tags origin                               │
│   git reset --hard                                              │
│   git clean -fd                                                 │
│   git checkout dddd4444cccc...  ← Target SHA                    │
│   # Write .env                                                  │
│   sudo systemctl restart convirza-voiceagent                    │
│   # Health check                                                │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│ STEP 8: POST STATUS                                             │
│                                                                  │
│   ### ✅ Rollback Operation SUCCEEDED                           │
│   Target SHA: dddd4444cccc...                                   │
│   Rollback Method: steps-based (steps=1)                        │
│   Source: GitHub Deployments API                                │
│   Service Status: ✅ Deployed                                   │
└──────────────────────────────────────────────────────────────────┘
                         │
                         ▼
                    ✅ COMPLETE
```

---

## Edge Cases & Special Scenarios

### Scenario 1: Current SHA Not in History

**Situation:** VM has SHA that was deployed manually (not via workflow).

```javascript
currentSha = "manual1234abcd..."  // Not in deployment history
dedupedShas = [
  "eeee1111aaaa...",  // Index 0
  "dddd4444cccc...",  // Index 1
  "bbbb2222aaaa...",  // Index 2
]
stepsBack = 1

// Find current SHA
currentIndex = dedupedShas.indexOf(currentSha)
→ currentIndex = -1 (not found)

// Use baseline calculation
if (currentIndex < 0) {
  targetIndex = stepsBack;  // Treat array[0] as "current"
  targetIndex = 1;
}

// Get target
targetSha = dedupedShas[1]
→ targetSha = "dddd4444cccc..."
```

**Result:** Treats the newest deployment in history as "virtual current" and goes back from there.

---

### Scenario 2: Steps Exceed History

```javascript
currentSha = "eeee1111aaaa..."
dedupedShas = [
  "eeee1111aaaa...",  // Index 0
  "dddd4444cccc...",  // Index 1
  "bbbb2222aaaa...",  // Index 2
]
stepsBack = 5  // User wants to go back 5 deployments

currentIndex = 0
targetIndex = 0 + 5 = 5

// Validate
if (targetIndex >= dedupedShas.length) {
  ERROR: "Rollback steps exceed history"
  // 5 >= 3 → TRUE
}
```

**Result:** Workflow fails with clear error message.

---

### Scenario 3: Repeated Rollback (Rollback of Rollback)

**Timeline:**
```
1. Initial state: deployed eeee1111aaaa... (current)
2. User rollbacks steps=1 → deploys dddd4444cccc...
3. Now dddd becomes current
4. User rollbacks again steps=1 → what happens?
```

**Deployment history after first rollback:**
```javascript
dedupedShas = [
  "dddd4444cccc...",  // Index 0 (NOW current after first rollback)
  "eeee1111aaaa...",  // Index 1 (the one we just rolled back from)
  "bbbb2222aaaa...",  // Index 2
  "aaaa1111ffff...",  // Index 3
]
```

**Second rollback calculation:**
```javascript
currentSha = "dddd4444cccc..."
stepsBack = 1

currentIndex = dedupedShas.indexOf(currentSha) = 0
targetIndex = 0 + 1 = 1

targetSha = dedupedShas[1] = "eeee1111aaaa..."
```

**Result:** Rolls FORWARD back to eeee (the SHA we originally rolled back from).

**To skip eeee and go to bbbb:**
```
[prod-rollback steps=2 confirm=yes]
```

---

### Scenario 4: Multiple Deployments of Same SHA

**Deployment history:**
```
ID 10: sha=aaaa..., status=success, created=2024-03-06
ID 9:  sha=bbbb..., status=success, created=2024-03-05
ID 8:  sha=aaaa..., status=success, created=2024-03-04  ← DUPLICATE
ID 7:  sha=cccc..., status=success, created=2024-03-03
```

**After filtering and deduplication:**
```javascript
successfulShas = ["aaaa...", "bbbb...", "aaaa...", "cccc..."]

// Dedupe (keeps first occurrence)
dedupedShas = [
  "aaaa...",  // Index 0 (from ID 10, newest occurrence kept)
  "bbbb...",  // Index 1
  "cccc...",  // Index 2
]
// ID 8's aaaa is removed (duplicate)
```

**Why this matters:** Ensures each unique SHA appears only once in history, preventing confusion about which deployment to target.

---

## Summary: The Deduplication Algorithm

```javascript
// Pseudocode for the entire process

function computeRollbackTarget(environment, stepsBack, currentSha) {
  
  // 1. Get all deployments
  const allDeployments = await api.listDeployments({ environment });
  
  // 2. Filter to SHA-format refs only
  const shaDeployments = allDeployments.filter(d => 
    /^[a-f0-9]{40}$/.test(d.ref)
  );
  
  // 3. Check statuses, keep only successful
  const successful = [];
  const seen = new Set();
  
  for (const deployment of shaDeployments) {
    const ref = deployment.ref;
    
    // Skip if already seen (dedupe)
    if (seen.has(ref)) continue;
    
    // Get statuses
    const statuses = await api.listDeploymentStatuses({ deployment.id });
    
    // Keep if EVER achieved success
    if (statuses.some(s => s.state === 'success')) {
      successful.push(ref);
      seen.add(ref);
    }
  }
  
  // 4. successful array is now deduplicated and filtered
  // Already in newest-first order (from API sorting)
  
  // 5. Calculate target
  const currentIndex = successful.indexOf(currentSha);
  let targetIndex;
  
  if (currentIndex >= 0) {
    // Current SHA found in history
    targetIndex = currentIndex + stepsBack;
  } else {
    // Current SHA not in history (manual deployment or deleted)
    // Treat array[0] as "virtual current"
    targetIndex = stepsBack;
  }
  
  // 6. Validate bounds
  if (targetIndex >= successful.length) {
    throw new Error(`Rollback steps exceed history (${stepsBack} steps requested, only ${successful.length} deployments)`);
  }
  
  // 7. Return target
  return successful[targetIndex];
}
```

---

## Key Takeaways

1. **Only SHA-format refs** are considered (skips ref="main", ref="feature-x")

2. **"Ever succeeded" logic** handles GitHub's auto_inactive marking

3. **Deduplication** ensures each unique SHA appears only once

4. **Newest-first order** maintained throughout

5. **Baseline calculation** handles current SHA not in history

6. **Bounds checking** prevents out-of-range errors

7. **Repeatable rollbacks** work correctly (can roll forward/backward multiple times)

