# Unreleased

- Tooling: dev lockfile refresh, transitive `analyzer` 14.8.0 (was 14.7.0) and `_fe_analyzer_shared` 112.0.0 (was 111.0.0). The package is unchanged.
- Tooling: CI runs on Dart 3.14.4 (was 3.14.0), the Dart in Flutter 3.50.4. Dev lockfile refresh: transitive `cli_util` 0.6.2 (was 0.6.1) and `http_parser` 4.1.3 (was 4.1.2). The package is unchanged.
- Tooling: dev lockfile refresh, `test` 1.34.0 (was 1.33.0) with `test_api` 0.7.16, `test_core` 0.6.22, `shelf_packages_handler` 3.0.3 and `shelf_static` 1.2.1; `node_preamble` is no longer needed. The package is unchanged.

# 1.0.3

- Fixed: `Zxcvbn().evaluate('')` returns a result instead of throwing a `RangeError`: score 0, 1 guess (`guesses_log10` 0), an empty match sequence and the default feedback, as upstream zxcvbn.js does for an empty password. Other passwords score as before.

# 1.0.2

- Fixed: `Zxcvbn().evaluate` no longer loops forever and runs out of memory on a password that contains two recent years (1900 to 2019), such as "19851985", "1999-2000" or "born1990in2005". The recent-year matcher computed its next search position relative to the remaining text instead of the whole password. It now finds every recent year once, at its index in the password, so a password with more than one recent year can score differently than before (the second year was recorded at the wrong position). Passwords with at most one recent year score as before.
- Fixed: `feedback.get_match_feedback` returns the "Repeats like \"abcabcabc\" are only slightly harder to guess than \"abc\"" warning for multi-character repeats. The message was a bare string statement, so these repeats got no warning. Scores are unchanged.
- Removed dead null and type checks the analyzer flagged (`unnecessary_null_comparison`, `unnecessary_type_check`, an unused local). No behaviour change.
- Tooling: GitHub Actions CI (`dart analyze --fatal-infos`, `dart test`) replaces the old Travis config. `.gitignore` covers `.dart_tool/` and `build/`.
- Tooling: CI fails on unformatted Dart code (`dart format --set-exit-if-changed`); formatted `frequency_lists.dart`, `matching.dart` and `scoring.dart` (whitespace only, no behaviour change)
- Tooling: dev lockfile refresh, transitive `coverage` 1.16.1 (was 1.16.0) and `cli_util` 0.6.1 (was 0.6.0). The package's own dependencies are unchanged
- Tooling: dev lockfile refresh, transitive `coverage` 1.16.2 (was 1.16.1). The package's own dependencies are unchanged

# 1.0.1

VESPR fork of [careapp-group/zxcvbn-dart](https://github.com/careapp-group/zxcvbn-dart) 1.0.0, which is capped below Dart 3.

- SDK constraint `>=2.12.0 <3.0.0` → `>=3.0.0`, so the package resolves on Dart 3.
- `matching.dart`: the nullable-returning matcher ends with an explicit `return null`, which Dart 3 requires.

# 1.0.0

Null Safety! Thanks to @lmordell and @hpoul for their contributions.

# 0.0.1

Initial version.

- Port of Coffee Script to Dart.
- Port all tests.
- Verify behaviour
