# Moonshine IDE release steps

1. Ensure CHANGELOG.md file updated with all issues and feature implementation against the release
1. Ensure Bamboo build values are proper to the release build.
1. Updates iTunesConnect version update details from CHANGELOG.md
1. Ensure no certificate details or native build information supplied in build-lib.xml
1. Update application updater version at server
   - /var/www/html/moonshine/downloads/updater.xml
   - /var/www/html/moonshine/downloads/msdki/MoonshineSDKInstaller_update_v2.xml
1. Ensure CHANGELOG.md file has no 'pending' mark against to-be-release version number or anything
1. Sanity test Moonshine IDE release candidate: 

    - Upgrade from the previous stable version
    - Clean install the new version
    - Download sdk installer
    - Download all sdks including Apache Royale nightly build
    - Test compile Prominic's MyAccount
    - Create each type of projects available in Moonshine
    - Close and re-open through Recent icons
    - Re-open through `Project -> Import` dialog
    - General open/close editors using the mouse and keyboard shortcuts
    - Build each project (if possible) and debug where it's applicable
    - Check `Help -> Getting Started` reports appropriately
    - Check `Help -> About` reports appropriately

1. After the release update the links on https://moonshine-ide.com website
