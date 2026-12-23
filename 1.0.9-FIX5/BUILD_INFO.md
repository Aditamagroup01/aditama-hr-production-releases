# ADITAMA HR 1.0.9 FIX5 — Production Build

- Environment: Firebase Production (aditama-hr)
- Android flavor: production
- Android application ID: com.example.aditama_hr_flutter
- Windows build: Release
- Compile define: ADITAMA_ENV=production
- Source baseline: e0fa34aa7836a30edef05430ff9201e1053fdab2 (FIX5)
- Automated tests: 16/16 passed
- Production Firestore Rules, indexes, Functions, Storage rules and database were not modified by this build.

## Artifacts

- ADITAMA_HR_Android_Production_1.0.9_FIX5.apk
- ADITAMA_HR_Windows_Production_1.0.9_FIX5.zip

## SHA-256
- Android APK: 702BBA13BE040A315281AC744D4341C3957CDE1E66F6BC4F0989A41AB33C8532
- Windows ZIP: B98772566FFAD3E8F886FED435513021CA593784A669BC2BA2FA58F6A2FB2B86

Build commands:
- flutter build apk --release --flavor production --dart-define=ADITAMA_ENV=production
- flutter build windows --release --dart-define=ADITAMA_ENV=production
