# Shipping a new APK to ashleyrichards.tech

Full explanation lives in the `ashleyrichards.tech` repo:
`~/Desktop/development/ashleyrichards.tech/UPLOAD_APKS.md`. This file is
just the Strefa Ciszy-specific quick reference.

1. `flutter build apk --release`, then verify it's signed with the real
   release key (not debug) before shipping it.
2. Ship it — either:
   - **Dashboard (easiest):** go to `ashleyrichards.tech/admin/`, open the
     Strefa Ciszy card under App Versions, fill in the new version/build,
     and drag `build/app/outputs/flutter-apk/app-release.apk` onto the
     drop zone.
   - **Script:**
     ```bash
     ~/Desktop/development/ashleyrichards.tech/scripts/upload_apk.sh \
       strefaciszy \
       build/app/outputs/flutter-apk/app-release.apk \
       <version> <build> \
       "What changed in this build"
     ```
     (`app_slug` is `strefaciszy`, downloads as `StrefaCiszy.apk`)

Either way it takes effect immediately, no redeploy needed, and
automatically overwrites the previous build.
