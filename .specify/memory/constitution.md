<!--
Sync Impact Report:
Version change: 1.1.0 → 2.0.0
Modified principles: Complete redesign - all principles rewritten around clean code and delightful UX
Added sections: Two-pillar structure (Clean Code Pillar, Delightful UX Pillar)
Removed sections: Previous five-principle structure
Templates requiring updates:
  ✅ .specify/templates/plan-template.md - Constitution Check section aligns with new principles
  ✅ .specify/templates/spec-template.md - User scenarios and testing emphasis aligns with UX principles
  ✅ .specify/templates/tasks-template.md - Task organization aligns with both pillars
Follow-up TODOs: None
Rationale: MAJOR version bump - complete reconceptualization of principles around two core themes: clean code and delightful user experience
-->

# Adi Presso Constitution

**Mission**: Build software that developers love to maintain and users love to use.

This constitution is built on two inseparable pillars: **Clean Code** (internal quality) and **Delightful User Experience** (external quality). Every decision, every line of code, every feature must serve both pillars.

---

## Clean Code Pillar

### Principle I: Readability is King

Code MUST be written for humans first, machines second. Every identifier (variable, function, class) MUST have a clear, descriptive name that reveals intent. Functions MUST do one thing and do it well (max 20 lines). Comments MUST explain "why", not "what". Code that requires mental gymnastics to understand is unacceptable.

**Enforcement**: Automated linting (ESLint/Pylint/Clippy), mandatory code reviews with readability as primary criterion, pair programming for complex logic.

**Rationale**: Developers spend 10x more time reading code than writing it. Readable code accelerates debugging, onboarding, and feature development. Unreadable code creates technical debt that compounds exponentially.

---

### Principle II: Zero Tolerance for Duplication

DRY (Don't Repeat Yourself) is non-negotiable. Duplicated logic MUST be extracted into reusable functions, classes, or modules. Copy-paste programming is forbidden. Shared behavior MUST be abstracted appropriately (but avoid premature abstraction).

**Enforcement**: Code review checklist includes duplication check, static analysis tools to detect similar code blocks, refactoring sprints to eliminate discovered duplication.

**Rationale**: Duplication multiplies bugs (fix in one place, miss in another), increases maintenance burden, and violates the Single Source of Truth principle. Every piece of knowledge should have one authoritative representation.

---

### Principle III: Test Everything That Matters

All business logic, edge cases, and user-facing behavior MUST have automated tests. Tests MUST be written BEFORE implementation (TDD). Test coverage MUST exceed 80% for critical paths. Tests MUST run fast (<5s unit, <30s integration) and be deterministic (no flaky tests).

**Enforcement**: CI/CD pipeline blocks merges below coverage threshold, TDD practiced in pair programming, test failures treated as P0 bugs.

**Rationale**: Tests are executable documentation, safety nets for refactoring, and bug prevention. Code without tests is legacy code from day one. TDD forces better design and catches issues before they reach production.

---

### Principle IV: Simplicity Over Cleverness

Choose the simplest solution that solves the problem. Avoid over-engineering, premature optimization, and "clever" code. Prefer standard library functions over custom implementations. Complexity MUST be justified with measurable benefits and documented thoroughly.

**Enforcement**: Architecture reviews for new patterns, complexity metrics (cyclomatic complexity <10), "can a junior understand this?" test in code reviews.

**Rationale**: Simple code is maintainable code. Clever code impresses for a moment but creates maintenance nightmares. The best code is boring, predictable, and easy to change.

---

## Delightful User Experience Pillar

### Principle V: Speed is a Feature

Performance is not optional. Initial page load MUST be <2 seconds, interactions MUST respond in <200ms, animations MUST run at 60fps. Optimize for perceived performance (skeleton screens, optimistic updates). Monitor real-user metrics (Core Web Vitals) continuously.

**Enforcement**: Performance budgets in CI/CD, Lighthouse scores >90, real-user monitoring with alerts, performance testing before major releases.

**Rationale**: Users abandon slow applications. Every 100ms delay reduces conversions. Speed directly impacts user satisfaction, retention, and business metrics. Fast is delightful.

---

### Principle VI: Accessibility is Non-Negotiable

Every feature MUST be fully accessible (WCAG 2.1 AA minimum). Keyboard navigation MUST work everywhere. Screen readers MUST announce content correctly. Color contrast MUST meet standards. Forms MUST have clear labels and error messages.

**Enforcement**: Automated accessibility testing (axe, Lighthouse), manual testing with screen readers, accessibility review in design phase, user testing with assistive technology users.

**Rationale**: Accessibility is a human right, not a nice-to-have. 15% of users have disabilities. Accessible design benefits everyone (keyboard shortcuts, clear labels, good contrast). Legal compliance (ADA, Section 508) is mandatory.

---

### Principle VII: Intuitive by Default

Interfaces MUST be self-explanatory. Users should accomplish tasks without documentation, training, or guessing. Follow platform conventions (iOS HIG, Material Design). Provide immediate feedback for all actions. Error messages MUST be helpful, not technical.

**Enforcement**: Usability testing with real users, design reviews against platform guidelines, user journey mapping, A/B testing for major flows.

**Rationale**: Intuitive interfaces reduce support burden, increase adoption, and create positive emotional responses. Users judge software quality by its interface. Confusion is the enemy of delight.

---

### Principle VIII: Mobile-First, Responsive Always

Design for mobile screens first, then scale up. All features MUST work on phones, tablets, and desktops. Touch targets MUST be ≥44px. Text MUST be readable without zooming. Layouts MUST adapt gracefully to any screen size.

**Enforcement**: Mobile-first CSS methodology, responsive design testing across devices, touch-friendly component library, viewport testing in CI/CD.

**Rationale**: Mobile traffic exceeds desktop. Users expect seamless experiences across devices. Responsive design is cheaper than maintaining separate codebases. Mobile constraints force better design decisions.

---

### Principle IX: Delight in the Details

Micro-interactions matter. Buttons MUST provide visual feedback. Transitions MUST be smooth. Loading states MUST be informative. Empty states MUST guide users. Success moments MUST be celebrated (subtle animations, encouraging messages).

**Enforcement**: Design system with delightful components, animation guidelines, user testing for emotional response, polish sprints before releases.

**Rationale**: Delight comes from thoughtful details. Users remember how software makes them feel. Small touches (smooth animations, helpful messages, satisfying interactions) create emotional connections and brand loyalty.

---

## Integration: Where Clean Code Meets Delightful UX

These pillars are interdependent:

- **Clean code enables fast iteration** → Faster UX improvements
- **Good UX requires maintainable code** → Sustainable quality
- **Tests prevent UX regressions** → Consistent experience
- **Performance requires clean architecture** → Scalable speed
- **Accessibility needs semantic HTML** → Clean markup

Every feature MUST satisfy both pillars. A beautiful UI with buggy code fails. Clean code with poor UX fails. Excellence requires both.

---

## Development Workflow

**Code Reviews**: Two approvals required - one for clean code, one for UX quality. Reviews MUST check: readability, duplication, test coverage, performance, accessibility, and user experience.

**Definition of Done**: Feature is not done until it passes all clean code checks AND delivers delightful UX (tested with real users when possible).

**Technical Debt**: Tracked explicitly, addressed in every sprint (minimum 20% capacity). Both code quality debt and UX debt are tracked.

**Continuous Improvement**: Regular retrospectives on both code quality and user satisfaction. Metrics tracked: code coverage, complexity, performance, accessibility scores, user satisfaction (NPS/CSAT).

---

## Governance

This constitution supersedes all other practices. Amendments REQUIRE consensus from all active contributors and MUST maintain focus on clean code and delightful UX. Version bumps follow semantic versioning:

- **MAJOR**: Fundamental changes to principles or pillar structure
- **MINOR**: New principles added or significant expansions
- **PATCH**: Clarifications, examples, or enforcement details

Compliance verified in every code review and quarterly audits. Violations MUST be addressed before merge.

**Version**: 2.0.0 | **Ratified**: 2025-10-19 | **Last Amended**: 2025-10-19
