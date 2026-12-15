---
name: accessibility
description: Use when designing, implementing or auditing accessible interfaces, WCAG 2.2 AA, keyboard navigation, focus, contrast, screen readers or accessible controls on web, iOS or Android.
license: MIT (see NOTICE.md and licenses/ecc-MIT.txt for required upstream notices)
---

# Accessibility

Identify the applicable accessibility requirements, platform, interaction patterns and users' needs. WCAG 2.2 is a web-content standard; use the relevant native platform guidance and applicable non-web requirements for native apps. The checklist below is not a complete conformance assessment.

## Perceivable and operable

- Prefer native semantic controls, meaningful labels, roles, states and values. Preserve semantic structure (headings, landmarks, label associations); avoid generic elements masquerading as controls without equivalent semantics and keyboard behavior. Icon-only controls need accessible names. Provide useful, nonredundant text alternatives for meaningful images; hide purely decorative elements from assistive technology where appropriate. Do not communicate information through color alone.
- For WCAG AA, check text contrast (SC 1.4.3: normally 4.5:1; large text 3:1) and required non-text component/state contrast (SC 1.4.11: 3:1 against adjacent colors), including applicable exceptions.
- Preserve content and functionality when text is resized (SC 1.4.4) and content reflows (SC 1.4.10: 320 CSS px width for vertically scrolling content, or 256 CSS px height for horizontally scrolling content, with exceptions for content needing two-dimensional layout). Respect native text-size, contrast, transparency and motion preferences.
- Support keyboard operation, logical focus order and visible focus (SC 2.4.7); focused components must not be entirely obscured by author-created content (SC 2.4.11). Focus Appearance (SC 2.4.13) is AAA, not AA. Contain focus inside modal dialogs without trapping users (SC 2.1.2); support Escape or an appropriate native dismissal and an accessible close action. Restore focus to the trigger or appropriate next element when dialogs or menus close.
- Web target size (SC 2.5.8, AA): 24 by 24 CSS px minimum or a qualifying exception (spacing, equivalent control, inline, user-agent control or essential presentation). Prefer larger targets where useful. Native sizes follow platform guidance; 44 pt on iOS is a design recommendation, not a WCAG requirement. Provide accessible alternatives to dragging and gesture-only operations.

## Understandable and robust

Use consistent navigation, predictable interactions and descriptive input errors with useful correction suggestions. Avoid unnecessary repeated entry (SC 3.3.7, with exceptions); support accessible authentication when applicable (SC 3.3.8).

Expose changes through accessible state and appropriate status messages without unnecessarily moving focus or interrupting speech.

| Concern | Web | iOS (SwiftUI) | Android (Compose) |
| --- | --- | --- | --- |
| Label | Native label or accessible name | accessibilityLabel | contentDescription where appropriate |
| Supporting description | aria-describedby | accessibilityHint | Semantics appropriate to description or state |
| Role/state | Native HTML; ARIA only as needed | Native controls, traits, accessibilityValue | Native components and semantics |
| Dynamic status | Appropriate status role or live region | Accessible value plus announcement where needed | Live region semantics where appropriate |

SwiftUI has no direct declarative equivalent to an ARIA live region. On iOS 17+, use AccessibilityNotification.Announcement when appropriate, with suitable announcement priority; older supported targets may use UIAccessibility.post(notification: .announcement, argument: ...). Keep the underlying accessible state and visible message current. Verify availability against the deployment target. Prefer native controls rather than adding redundant roles.

## Verify

For an actual WCAG AA audit, evaluate all applicable A and AA criteria against the full standard; also consider media alternatives/captions, timing, flashing, page language, structural semantics, text spacing and hover/focus content (SC 1.2.x, 2.2.x, 2.3.1, 3.1.1, 1.3.1, 1.4.12 and 1.4.13). Use the [W3C Quick Reference](https://www.w3.org/WAI/WCAG22/quickref/) rather than duplicating the standard.

Test representative tasks using keyboard and relevant assistive technology (for example VoiceOver or TalkBack), text scaling, focus transitions, contrast, reduced motion and error/recovery paths. Automated checks supplement, not replace, manual verification. Report actual platform, criterion, impact and evidence; distinguish unchecked criteria from verified ones. Do not claim AA compliance from this checklist or an automated scan alone.

## Primary references

- [WCAG 2.2](https://www.w3.org/TR/WCAG22/) and [Understanding WCAG](https://www.w3.org/WAI/WCAG22/Understanding/)
- [ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)
- [Apple accessibility](https://developer.apple.com/documentation/accessibility) and [Announcement](https://developer.apple.com/documentation/accessibility/accessibilitynotification/announcement)
- [Apple accessibility design guidance](https://developer.apple.com/design/human-interface-guidelines/accessibility)
- [Android accessibility](https://developer.android.com/guide/topics/ui/accessibility)
