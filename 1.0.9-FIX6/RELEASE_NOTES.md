# ADITAMA HR 1.0.9 FIX6 — Production

**Release channel:** Production  
**Firebase project:** `aditama-hr`  
**Build date:** 2026-12-29  
**Source commit:** `8b76b7f` (FIX6 changes based on FIX5 baseline `e0fa34a`)  
**Approval:** Explicit owner approval received 2026-12-29.

## Changes
- Employee office choices and attendance-location authorization now use explicit Firestore office assignments from HRD/HR SPV; authorization fails closed when assignment data cannot be read.
- MOD assignment checkout supports overnight completion after a valid check-in.
- HRD schedule panel labels reflect the selected Firebase environment.
- Firestore Rules source includes Admin read/list access for `officeLocations` (this rule change is not deployed to Production as part of this release).

## Verification
- Flutter tests: 16/16 passed.
- Android and Windows release builds completed.
- APK native-library strings checked: Production APK contains `aditama-hr`; Testing APK contains `aditama-testing`.
- Windows ZIP archives validated with 34 entries and application executable present.
- Owner reports successful Android and Windows acceptance testing of FIX6 Testing build.

## Operational boundary
This publication contains application binaries and release metadata only. No Firestore data, Firestore Rules, indexes, Functions, Storage rules, or Firebase Production configuration were deployed or modified during publication.

## Files
- `ADITAMA_HR_Android_Production_1.0.9_FIX6.apk`
- `ADITAMA_HR_Windows_Production_1.0.9_FIX6.zip`
- `SHA256SUMS.txt`
