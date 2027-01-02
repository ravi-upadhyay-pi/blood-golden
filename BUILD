repo(name: "blood_golden")

git_dep(
    name: "rules_blood",
    url: "https://github.com/ravi-upadhyay-pi/rules-blood.git",
    rev: "0a844de04cbbd20c9f97502fcbbd27e2cd638252",
)

load("@rules_blood//rules:defs.weld", blood)

const CAPS: Vec<str> = [
    "Env",
    "Fs",
]

// Reusable golden-file assertion library with zero external Blood dependencies.
blood.blood_library(
    name: "golden",
    package_name: "golden",
    srcs: ["src/golden.blood"],
    caps: CAPS,
    visibility: ["PUBLIC"],
)

// Unit and self-golden tests for `golden`.
blood.blood_test(
    name: "test",
    package_name: "golden.tests",
    srcs: ["src/golden_tests.blood"],
    caps: CAPS,
    data: glob(["golden/**"]),
    deps: [":golden"],
)

// Static and dead-code lint check for the public library API.
blood.blood_lint(
    name: "lint",
    package_name: "golden",
    srcs: ["src/golden.blood"],
    caps: CAPS,
    dead: true,
    entries: [
        "golden.assert_golden",
        "golden.check_golden",
        "golden.format_unified_diff",
    ],
)

blood.blood_lint(
    name: "test_lint",
    package_name: "golden.tests",
    srcs: ["src/golden_tests.blood"],
    caps: CAPS,
    dead: true,
    deps: [":golden"],
)
