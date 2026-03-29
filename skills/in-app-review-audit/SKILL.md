---
name: in-app-review-audit
description: Use when auditing, implementing, or improving in-app review prompts (StoreKit requestReview, Google Play In-App Review API, expo-store-review). Covers trigger timing, gating logic, rate limiting, bad-timing prevention, and optimal placement after positive milestones.
---

# In-App Review Prompt Audit

Audit and optimize when and how your app asks users for App Store / Play Store reviews. The goal is to maximize the chance the prompt appears at a moment of user delight, not during setup, frustration, or mid-task.

## When to Use

- App has or needs an in-app review prompt
- Reviewing whether review prompt timing is optimal
- Adding review prompt to a new app
- Debugging low review conversion or negative reviews

## Audit Checklist

Run through each section. For each finding, note status and recommended fix.

### 0. App Stage Assessment (run first)

Before auditing, determine the app's stage. This changes every threshold and recommendation below.

| Stage | MAU | Cooldown | Trigger Strategy | Lifetime Cap |
|-------|-----|----------|------------------|--------------|
| **Early** | <10K | 14-30 days | Maximize: use 4-6 trigger points, every positive moment counts | Optional (8-10) |
| **Growth** | 10K-100K | 30-60 days | Balance: use 3-4 strongest triggers | 5-6 |
| **Scale** | 100K+ | 60-90 days | Minimize fatigue: use 2-3 triggers only | 3-4 |

**How to determine stage:** Check analytics, ask the user, or look for MAU/DAU tracking in the codebase. If unknown, default to Early for indie/solo apps, Growth for team-built apps.

**Key principle:** At Early stage, every review matters for App Store ranking. The cost of a missed review opportunity outweighs the cost of mild prompt fatigue. At Scale, fatigue-driven 1-star reviews become a real risk.

All thresholds in sections below are marked with stage-specific values where they differ.

### 1. Native API Integration

Search the codebase for review-related code:

```
expo-store-review, StoreReview, requestReview, StoreKit,
InAppReview, ReviewManager, in-app-review, store-review
```

**Check:**
- Is a native review API integrated (not a custom modal)?
- Is `isAvailableAsync()` or equivalent called before requesting?
- Is the import lazy-loaded or guarded for dev/simulator environments?

**Platform APIs:**
| Platform | API | Package (React Native) |
|----------|-----|----------------------|
| iOS | StoreKit `requestReview()` | `expo-store-review` |
| Android | Play In-App Review | `expo-store-review` (wraps both) |

**Red flag:** Custom "rate us" modals that open the store page directly. These bypass the native in-app dialog and have much lower conversion.

### 2. Trigger Points

Find every call site. For each one, classify:

| Type | Description | Example |
|------|-------------|---------|
| **Automatic** | Fires on app event without user action | After completing all daily tasks |
| **Manual** | User taps a button | "Rate App" in settings |
| **Milestone** | Fires when user hits achievement | 7-day streak, badge unlock |

**Ideal triggers (highest conversion):**
1. After dismissing a milestone/achievement celebration
2. After completing all items for the day (with delay)
3. After a streak milestone (7, 14, 30 days)
4. After unlocking a badge or achievement

**Poor triggers (all stages):**
- On app launch
- During onboarding
- After an error or failed action
- Mid-task (while user is actively doing something)

**Context-dependent triggers:**
- **After a purchase:** Poor at Scale (user hasn't experienced what they paid for yet, can trigger buyer's remorse). Good at Early/Growth for indie apps where the purchase itself signals high satisfaction and emotional investment. If used, add a 1-2s delay after the success confirmation.

### 3. Gating Logic

Check what conditions must be met before the prompt fires.

**Minimum recommended gates (adjust by stage from Section 0):**

| Gate | Early (<10K) | Growth (10K-100K) | Scale (100K+) | Why |
|------|-------------|-------------------|---------------|-----|
| Days since install | 3+ days | 7+ days | 7+ days | User needs time to form opinion |
| Engagement signal | Streak >= 3 or sessions >= 3 | Streak >= 5 or sessions >= 5 | Streak >= 7 or sessions >= 10 | Confirms active user |
| Content threshold | 2+ items tracked | 3+ items tracked | 5+ items tracked | User has invested in the app |
| Cooldown period | 14-30 days | 30-60 days | 60-90 days | Avoids fatigue (stage-dependent) |
| Not during onboarding | Boolean | Boolean | Boolean | Never prompt during setup flow |

**Check for missing gates:** If the only gate is "days since install", the prompt may fire for users who opened the app once on day 1, never returned, and happen to open again on day 8. Combine time gates with engagement gates.

### 4. Rate Limiting

Both iOS and Android have built-in limits (iOS: ~3 per 365 days, Android: limited quota). But your code should also self-limit.

**Check:**
- Is there a cooldown between requests? (See stage-specific values in Section 0)
- Is the cooldown timestamp persisted (survives app restart)?
- Is `markRequested()` called AFTER `requestReview()`, not before? (Calling before wastes cooldown if the native API declines to show)
- Is there a max lifetime prompt count? (See Section 0; optional for Early stage, recommended for Growth/Scale)

**Common bug:** Marking the request timestamp before the native call. If the OS suppresses the dialog (quota exceeded), you've burned a cooldown for nothing.

```typescript
// BAD: marks before native call
markReviewRequested();
await StoreReview.requestReview();

// BETTER: mark after (at minimum avoids wasting cooldown on thrown errors)
await StoreReview.requestReview();
markReviewRequested();
```

### 5. Bad-Timing Prevention

Walk through the user journey and check each state:

| Scenario | Should prompt fire? | How to prevent |
|----------|-------------------|----------------|
| First launch | No | Min days gate |
| During onboarding | No | Check onboarding complete flag |
| Mid-task (actively logging) | No | Delay 2-3s after completion |
| After an error | No | Never trigger in error handlers |
| After a purchase (Scale) | No | Cooldown or explicit block |
| After a purchase (Early/Growth) | Context-dependent | OK for indie apps if user shows high satisfaction; add 1-2s delay |
| After cancelling subscription | No | Check subscription state |
| App backgrounded/foregrounded | No | Only on positive in-app events |

**The "split attention" problem:** If your prompt fires at the exact moment of a celebration (confetti, animation), the user's attention is split. Add a 2-3 second delay so they enjoy the win first, THEN see the prompt.

### 6. Optimal Placement Strategy

**The "post-delight" pattern:** Trigger the review prompt shortly after a moment the user feels good about the app.

For a supplement/habit tracker:
1. User completes all daily supplements -> confetti plays -> 2s delay -> review prompt
2. User hits 7-day streak milestone -> celebration dismissed -> review prompt
3. User earns a badge -> celebration dismissed -> review prompt

For other app types:
- **Fitness:** After completing a workout, hitting a PR
- **Productivity:** After completing all tasks for the day
- **Learning:** After finishing a lesson or streak
- **E-commerce:** After successful delivery confirmation (not purchase)
- **Social:** After receiving likes/engagement milestone

**Priority order for trigger selection:**
1. Milestone dismissal (user explicitly acknowledged an achievement)
2. Daily completion with delay (natural stopping point)
3. Streak threshold (proves sustained engagement)
4. Session count threshold (weakest signal, use as fallback only)

## Store-Specific Notes

**iOS (StoreKit):**
- `requestReview()` may silently do nothing if quota exceeded. No callback.
- Works in simulator but dialog is non-functional.
- Apple can reject apps that incentivize reviews or use custom prompts.

**Android (Play In-App Review):**
- Review flow may not show dialog. Google controls visibility.
- The flow object expires, so request it close to when you need it.
- Don't tell the user a review dialog will appear (Google policy).

**Both platforms:** Never tell the user "please leave a 5-star review" or show your own modal first. Just call the native API at the right moment.

### 7. Conversion Tracking

Review prompts without measurement are guesswork. Check if the app tracks:

**Minimum metrics to recommend:**
- `review_prompts_shown`: Total count of soft-ask dialogs displayed
- `review_positive_taps`: User tapped "Love it" / positive option
- `review_negative_taps`: User tapped "Not really" / negative option
- `review_dismissed`: User dismissed without choosing

These can be simple SharedPreferences/UserDefaults counters if the app has no analytics. The goal is to calculate a conversion ratio (positive taps / prompts shown) and identify if the prompt is working.

**If no tracking exists:** Recommend adding it. Even local counters visible in a debug menu are better than nothing.

**If analytics exist (Firebase, Amplitude, etc.):** Check that review events are logged with trigger context (which trigger fired: milestone, achievement, purchase, share, etc.) so underperforming triggers can be identified and removed.

## Output Format

Present findings as a table:

| Area | Status | Finding | Recommendation |
|------|--------|---------|----------------|
| App Stage | Early/Growth/Scale | MAU estimate, stage determination | Thresholds used |
| Native API | OK/ISSUE | What you found | What to change |
| Triggers | OK/ISSUE | ... | ... |
| Gating | OK/ISSUE | ... | ... |
| Rate Limiting | OK/ISSUE | ... | ... |
| Bad Timing | OK/ISSUE | ... | ... |
| Conversion Tracking | OK/MISSING | Whether prompt outcomes are measured | How to add tracking |

Follow with prioritized recommendations: High / Medium / Low impact. Frame recommendations relative to the app's stage: avoid recommending Scale-stage restrictions to Early-stage apps.
