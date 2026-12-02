# Restore Android APK delivery and document the recovery route

> **Status:** `complete`

- **📊 Model:** gpt-6 · high · docs-only
- **📍 Venue:** chatgpt-work
- **🔗 Session:** unavailable — this venue exposes no session identifier

## Goal

Deliver the current debug APK and make the existing build alternatives discoverable from the APK instructions. The owner also requested orientation in Fleet Manager and this repository, and durable prevention of premature capability claims.

## Scope

Documentation and debug artifact delivery only. Preserve game code, tuning, version 66, save formats, stable debug signing, production signing, and publishing boundaries. One PR here and one in fleet-manager because each owns different records. No competing implementation PR was present; open card and PR identify this documentation scope.

## Previous-session review

previous-session review: the September support-feed session added a versioned producer for Spider Bot. The August run-feedback session shipped local comprehension evidence; its next useful step remains human playtesting. Neither authorizes gameplay changes in this delivery task.

## Outcome and verification

Added `docs/technical/android-debug-delivery.md`, linked it from the README's APK entry, and appended measured December evidence to `docs/CAPABILITIES.md`. The old capability records already described connector alternatives; the defect was retrieval and premature blocker reporting, not an inadequate owner prompt. No gameplay, version, save, signing or workflow changes.

Direct documentation review checked the procedure against the current workflow and the observed GitHub responses. The workspace's initial Godot 4.7.2 did not match the repository pin; using the official 4.7.1 binary, `python3 tools/verify.py --require-godot` passed every stage, including 270 game checks. No device playtest was performed. Strict substrate close-out is run after this final status flip; CI remains the merge gate. This records-only change uses the session-close skill's direct-review route.

## Delivery handoff

The documentation slice is complete. APK delivery is a post-merge action, not a result claimed by this card: observe the actual main push run, download and inspect the artifact, and attach its receipt to [PR #184](https://github.com/menno420/spider-swing/pull/184). Fleet Manager's matching `2026-12-02-apk-delivery-recovery` card owns the cross-repository final delivery outcome. If no run fires, use the documented alternate route and preserve provenance.

## 💡 Session idea

Place the build recovery route beside the download instructions so a simple APK request reaches the existing capability knowledge before a blocker is reported.
