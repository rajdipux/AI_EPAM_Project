<div style="background-color:#1a7a4a;color:#ffffff;padding:24px 32px;border-radius:8px 8px 0 0;margin-bottom:0;">
  <h1 style="margin:0;font-size:1.6rem;font-weight:700;letter-spacing:0.01em;">🔍 Heuristic Evaluation Report</h1>
  <p style="margin:6px 0 0;opacity:0.85;font-size:0.95rem;">"Create passkey for faster login" onboarding modal (iOS) — 2026-08-04</p>
</div>

---

## Executive Summary

> This screen is a post-authentication modal inviting the user to enroll a passkey for faster, biometric-based login. Structurally it follows a sound onboarding pattern (headline → benefit cards → primary CTA → skip), and the copy avoids jargon. The two most important issues are: (1) the dimmed background shows an active Messages/SMS thread rather than the host app, which is either a confusing account-context mismatch or a mockup artifact that needs confirming, and (2) the green link/skip text color has not been verified against WCAG AA contrast — a common failure point for this color family on white backgrounds.

**Total findings:** 8 (🔴 Critical: 0 | 🟠 High: 2 | 🟡 Medium: 4 | 🔵 Low: 2)

---

## Finding Details

### 🟠 High

#### [H1] Background shows an SMS/Messages thread instead of the host app
- **Heuristic / Principle:** Nielsen #2 — Match between system and the real world
- **Lucide icon suggestion:** `message-square` — [view](https://lucide.dev/icons/message-square)
- **Observation:** The dimmed area behind the modal shows an iMessage-style thread ("Select," a phone number, a "+" compose button), not the app the passkey is being created for. Passkeys are scoped to a specific relying party (app/website), so if this modal genuinely surfaces inside the Messages app (e.g., during an OTP/autofill flow), the context is misleading.
- **Impact:** Users may be unsure which account/service they're enrolling a passkey for, undermining trust in a security-sensitive action.
- **Recommendation:** Confirm with product/design whether this is a real trigger context or a placeholder screenshot. If real, add the app/service name and logo to the modal itself so it's self-contained regardless of background (see M3 below).

#### [H2] Unverified green text contrast on white background
- **Heuristic / Principle:** WCAG 2.2 — 1.4.3 Contrast (Minimum)
- **Lucide icon suggestion:** `contrast` — [view](https://lucide.dev/icons/contrast)
- **Observation:** "Learn more" and "I'll do it later" are rendered in a bright green on a white card background. Bright/saturated greens in this family commonly fall below the 4.5:1 contrast ratio required for normal-weight text.
- **Impact:** Users with low vision may struggle to read or locate these actions; fails an accessibility audit if the exact token doesn't meet AA.
- **Recommendation:** Check the exact hex value against a contrast checker; darken the green if it falls short, and/or add an underline so the link doesn't rely on color alone (WCAG 1.4.1).

---

### 🟡 Medium

#### [M1] "Learn more" and "I'll do it later" are visually identical despite different functions
- **Heuristic / Principle:** Nielsen #4 — Consistency and standards
- **Lucide icon suggestion:** `info` — [view](https://lucide.dev/icons/info)
- **Observation:** Both texts use the same green color, weight, and size — one opens educational content, the other dismisses the entire flow.
- **Impact:** Users may misjudge the outcome before tapping, especially since both sit in a vertical flow with similar visual weight.
- **Recommendation:** Give "Learn more" an inline info icon or underline treatment distinct from the skip action, per Material Design 3's text-button vs. assistive-link distinction.

#### [M2] Two dismissal paths (✕ and "I'll do it later") with unclear behavioral difference
- **Heuristic / Principle:** Nielsen #3 — User control and freedom
- **Lucide icon suggestion:** `x` — [view](https://lucide.dev/icons/x)
- **Observation:** The top-right "✕" and the bottom "I'll do it later" text both appear to dismiss the modal, with no copy indicating whether one defers (ask again later) and the other permanently dismisses.
- **Impact:** Redundant affordances are acceptable in onboarding/paywall patterns, but only if their outcomes are actually identical; otherwise users can't predict what happens next.
- **Recommendation:** If behavior differs, label explicitly (e.g., "Don't ask again" vs. "Remind me later"). If identical, this is intentional redundancy for reachability — no change needed beyond confirming with product.

#### [M3] No app/service name or logo shown inside the modal
- **Heuristic / Principle:** Nielsen #6 — Recognition rather than recall
- **Lucide icon suggestion:** `shield-check` — [view](https://lucide.dev/icons/shield-check)
- **Observation:** The modal relies on background context (or nothing) to convey which account this passkey belongs to; native OS passkey prompts (Apple/Google) always surface the relying-party ID for this reason.
- **Impact:** Users enrolling passkeys across multiple apps may lose track of which service this prompt is for.
- **Recommendation:** Add the app/service name and icon near the headline so the modal is self-contained.

#### [M4] "I'll do it later" touch target may be under minimum size
- **Heuristic / Principle:** WCAG 2.2 — 2.5.8 Target Size (Minimum) / Apple HIG (≥44×44pt)
- **Lucide icon suggestion:** `move` — [view](https://lucide.dev/icons/move)
- **Observation:** The skip text is small and centered; the visible text height looks smaller than the 44pt minimum tap target Apple HIG recommends.
- **Impact:** Users with motor impairments or larger fingers may mis-tap or need multiple attempts.
- **Recommendation:** Confirm the tappable hit area extends to ≥44×44pt via padding, even if the visible text stays compact.

---

### 🔵 Low

#### [L1] "Safeguarded access" icon is abstract relative to the other two icons
- **Heuristic / Principle:** Nielsen #2 — Match between system and the real world
- **Lucide icon suggestion:** `shield-check` — [view](https://lucide.dev/icons/shield-check)
- **Observation:** The key-with-motion-lines icon is less immediately readable as "encryption" than the device+key and padlock icons used for the other two cards.
- **Impact:** Minor — slightly slower recognition, but text label compensates.
- **Recommendation:** Swap for a clearer encryption/shield icon for visual consistency across the three cards.

#### [L2] Benefit cards overlap in message
- **Heuristic / Principle:** Nielsen #8 — Aesthetic and minimalist design
- **Lucide icon suggestion:** `layout-list` — [view](https://lucide.dev/icons/layout-list)
- **Observation:** All three cards ("Passkey," "Enhance your account security," "Safeguarded access") repeat the same security/convenience value proposition rather than each covering distinct ground.
- **Impact:** Adds reading time without adding new information; low but real cognitive load increase.
- **Recommendation:** Consolidate to two cards — one for "faster login," one for "security" — per shadcn/ui's condensed feature-list pattern.

---

## Missing Scope

| # | Missing Feature / Flow | Why It Matters | Priority |
|---|---|---|---|
| 1 | No visible fallback/error state for devices without biometric hardware, or if OS-level passkey creation is cancelled/fails | Users on unsupported devices or who cancel the native prompt need a graceful recovery path, not a dead end | 🟠 |
| 2 | No link to manage/revoke passkeys later (e.g., in account settings) | Modern passkey UX (Apple/Google account settings) always pairs enrollment with a visible management surface | 🟡 |
| 3 | No progress/step indicator if this modal is part of a larger onboarding sequence | Without it, users can't gauge how much onboarding remains | 🔵 |

---

## Modern UX Improvements

| # | Area | Current Approach | Modern Alternative | Lucide Icon |
|---|---|---|---|---|
| 1 | Learn more vs. skip styling | Identical green text for both | Distinct affordances: inline info icon for "Learn more," plain-text skip for dismissal, per Material Design 3 text-button conventions | `info` |
| 2 | Benefit list | 3 overlapping cards | 2 condensed cards or a single checklist card, per shadcn/ui feature-list pattern | `check-circle` |
| 3 | Account context | No app/service branding in-modal | Show service name + logo near the headline, matching native OS passkey prompt conventions (Apple/Google) | `shield-check` |

---

## Icon Audit

| Location | Current Icon | Recommended Lucide Icon | Link |
|---|---|---|---|
| "Passkey" card | Phone-with-key sketch | `key-round` | [view](https://lucide.dev/icons/key-round) |
| "Enhance your account security" card | Padlock | `lock` | [view](https://lucide.dev/icons/lock) |
| "Safeguarded access" card | Key with motion/sparkle lines | `shield-check` | [view](https://lucide.dev/icons/shield-check) |

---

## Quick-win Checklist

- [ ] 🟠 Confirm whether the Messages-thread background reflects a real trigger context; if so, add app/service branding to the modal
- [ ] 🟠 Verify green text contrast ratio against WCAG AA (4.5:1); darken or add underline if it fails
- [ ] 🟡 Differentiate "Learn more" from "I'll do it later" visually
- [ ] 🟡 Clarify or confirm identical behavior between "✕" and "I'll do it later"
- [ ] 🟡 Add app/service name + logo inside the modal
- [ ] 🟡 Confirm "I'll do it later" hit area meets 44×44pt minimum
- [ ] 🔵 Replace "Safeguarded access" icon with a clearer shield/encryption icon
- [ ] 🔵 Consolidate the 3 benefit cards to 2 to reduce redundancy

---

*Generated by Claude Code · heuristic-evaluation skill · Nielsen 10 Heuristics + WCAG 2.2*
