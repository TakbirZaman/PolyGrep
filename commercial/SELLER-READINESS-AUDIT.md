# Commercial readiness audit

Audit date: 2026-12-03  
Scope: README, CMake configuration, test source and repository metadata. No local build or release artifact was executed.

## Product summary
MIT-licensed C++17 multithreaded code-search engine with CLI and Windows desktop front ends (Qt, MFC, WPF and WinForms), plus regex/literal search, extension filters, cancellation and word-frequency reporting.

## Existing evidence
The README documents build commands, release downloads and CI. CMake configures the core, C ABI, CLI and tests; GUI targets are optional/conditional. The test source exercises thread-pool behavior, search correctness, cancellation and related engine behavior.

## Release blockers and risks
- Verify each downloadable release asset against the exact tagged source commit and publish SHA-256 checksums.
- Test clean Windows installations on supported Windows versions, including VC++ runtime/dependency handling and antivirus false-positive review.
- Test Qt/MFC/WPF/WinForms/CLI separately; do not imply every UI is included in every release bundle.
- Add user-facing documentation for regex syntax, encoding behavior, symlinks, permission errors, large files, binary detection, cancellation and result limits.
- Add security/privacy notes: searches are local; clarify whether telemetry or network access occurs.
- Run CI on a clean matrix (MSVC, MinGW/GCC, Qt optional) and attach test results to release notes.
- Review third-party notices and retain the MIT license in all redistributed packages.

## Commercial packaging
The core is MIT licensed, so a commercial offer should be based on support, customization, enterprise packaging or a separately licensed proprietary distribution only where rights permit. Do not imply the MIT-licensed repository itself is exclusive.

## Status
**Good candidate for a support/customization listing after release artifact and clean-install verification.** This audit does not verify current binary downloads or installer behavior.
