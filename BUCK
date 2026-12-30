load("@rules_blood//buck2:defs.bzl", "blood_library", "blood_lint", "blood_test")

_CAPS = [
    "Env",
    "Fs",
]

# Reusable golden-file assertion library with zero external Blood dependencies.
blood_library(
    name = "golden",
    package_name = "golden",
    srcs = ["src/golden.blood"],
    caps = _CAPS,
    visibility = ["PUBLIC"],
)

# Unit and self-golden tests for `golden`.
blood_test(
    name = "test",
    package_name = "golden.tests",
    srcs = ["src/golden_tests.blood"],
    caps = _CAPS,
    data = glob(["golden/**"]),
    deps = [":golden"],
)

# Static and dead-code lint check for the public library API.
blood_lint(
    name = "lint",
    package_name = "golden",
    srcs = ["src/golden.blood"],
    caps = _CAPS,
    dead = True,
    entries = [
        "golden.assert_golden",
        "golden.check_golden",
        "golden.format_unified_diff",
    ],
)

blood_lint(
    name = "test_lint",
    package_name = "golden.tests",
    srcs = ["src/golden_tests.blood"],
    caps = _CAPS,
    dead = True,
    deps = [":golden"],
)
