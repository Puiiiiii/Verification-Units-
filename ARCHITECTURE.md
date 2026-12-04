# Tester Log Analyzer — V1 Architecture

## Goal

Let a user upload a tester log and receive one likely root-cause category with a short explanation and supporting log evidence.

The V1 categories are:

- **True Reject**
- **Tester Issue**
- **Firmware Issue**
- **Known Limitation**
- **Unknown**

The repository is documentation-only today. This describes the smallest useful first version, not existing software.

## V1 flow

```text
User uploads log
       |
       v
Validate file
       |
       v
Parse supported log format
       |
       v
Apply simple, explicit rules
       |
       v
Show category + reason + evidence
```

Keep this as one application with four responsibilities. A separate service, queue, database, AI system, and plugin framework are not needed to prove the first workflow.

## Responsibilities

1. **Upload and validation** — Accept a supported text log, reject empty, oversized, or unrecognized files with a clear message. Do not infer the root cause from a filename or a `Pass`/`Failed` folder.
2. **Parsing** — Start with the VITL text log format represented by the available examples. Extract only fields needed by the first rules, such as target firmware, installed firmware, whether loading was required or skipped, load result, and relevant test errors. Keep line references for evidence. Add other formats only when there are examples to support them.
3. **Classification** — Run a small set of deterministic, testable rules over parsed facts. If evidence does not clearly support a category, return **Unknown**. A failed test or a log word like `ERROR` alone does not identify root cause.
4. **Result** — Show the category, a concise reason, the relevant log lines, and any parsing warnings.

## Classification guidance

- **Firmware Issue:** Use only when the log provides direct evidence of a firmware problem, such as a required firmware load that failed or an incompatible firmware state that explains the test failure.
- **Tester Issue:** Use only when evidence points to the tester, station, fixture, or test setup.
- **True Reject:** Use only when evidence supports a real product/unit defect, not merely because the test failed.
- **Known Limitation:** Use only for a documented, recognized test or product limitation.
- **Unknown:** Use when evidence is missing, ambiguous, or conflicting. This is the safe default.

The sample logs show why context matters: in the FAIL log, target and installed firmware are both `W0217_0231`, so loading is skipped; in the PASS log, the target is `W0217_0238`, so loading is required and succeeds. The rule must compare the target with the installed version and load outcome. “Loading skipped” alone does not prove a firmware defect; the expected firmware for that run must be known.

## Keep out of V1

- AI-based diagnosis
- Historical database or cross-unit trend analysis
- Multiple services, queues, or distributed processing
- Confidence scores, unless they are meaningfully defined and validated
- Automatic fixes or firmware updates

Add these only when the basic upload, parsing, and classification flow works and there is a concrete need.

## First implementation steps

1. Confirm which VITL log file users should upload and define a file-size limit.
2. Collect sanitized PASS and FAIL examples with confirmed root causes; do not rely on folder names as labels.
3. Define a few rules from confirmed examples, including when to return Unknown.
4. Implement upload → parse → classify → display, with tests for each example and malformed input.
5. Review incorrect or ambiguous results with domain experts before adding more rules.

## Open question

When firmware loading is skipped, what source determines the firmware version expected for that test run? The classifier needs that context to distinguish a normal skip from a wrong or outdated target.
