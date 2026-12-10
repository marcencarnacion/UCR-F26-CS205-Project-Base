# AI-assisted development

## Tools and role

The team used **GitHub Copilot in VS Code** and **ChatGPT** as assistants for
planning, code exploration, implementation suggestions, debugging, and
documentation. They helped break requirements into smaller tasks, explain
unfamiliar code and errors, compare implementation approaches, and draft changes.
AI output was treated as a proposal, not as an authority or a substitute for
team decisions.

Earlier project notes specifically recorded Copilot support for validation and
data handling, regression tests, mobile responsiveness and accessibility, and
iOS integration; those contributions are retained here.

## Areas of assistance

AI assistance supported feature planning and development across the project,
including dark mode, water tracking, the statistics dashboard, custom themes,
mood notes and tags, sleep and exercise tracking, mood calendar, correlations,
streaks, and goals. It also helped with:

- Reviewing input validation, JSON import/export, persistence, browser file
  handling, and related security and data-integrity improvements.
- Designing and reviewing the lightweight Node.js regression tests, including
  date boundaries, missing and paired data, constant values, and simulated data.
- Improving mobile layouts, navigation, touch targets, safe-area handling,
  keyboard focus, and chart accessibility.
- Integrating the existing React app with Capacitor for Android and iOS, and
  preparing build and setup documentation.
- Debugging build, dependency, and platform setup issues and updating project
  documentation.

The repository history separately credits Nashwaan for mood notes and tags,
correlation insights, streaks and goals, Android packaging, and navigation and
data-layer improvements. Those implementation commits do not identify which AI
tools were used for each contribution, so no per-feature tool attribution is
claimed here.

## Review, testing, and human decisions

Team members reviewed proposed changes against the existing architecture,
project requirements, and data formats; checked diffs; and retained or revised
suggestions based on behavior and test results. Validation, import behavior,
statistics, and correlations received focused regression tests. The project was
also built for web and native targets, with the web deployment, Android
emulator, and iOS simulator exercised during development.

The final regression suite, production build, production dependency audit, and
diff checks are rerun for this submission. These checks cover important utility
behavior but are not a complete UI, accessibility, or physical-device test.
Humans chose the feature scope, resolved behavior questions, reviewed
correlation assumptions, decided which dependency changes were acceptable, and
remain responsible for the submitted code.

## Limitations and challenges

AI-generated code can be incorrect, outdated, overly defensive, or based on
browser and native APIs that are not available on every platform. It can miss
data-loss cases, accessibility problems, dependency risks, and the difference
between association and causation. The team reviewed these areas manually and
added regression tests, but tests cannot establish that every browser or device
will behave identically.

Actual cross-platform challenges included file-system APIs that are not
consistently supported in Safari and mobile WebViews, local storage being
unencrypted and device-specific, and CocoaPods setup requiring a working `PATH`
and UTF-8 locale in the iOS build environment. File import/export and keyboard
behavior still need broader physical-device testing. The full dependency audit
also continues to report development-only findings; see the README for current
details. No forced major dependency upgrade was applied.
