# Moonshine IDE release steps

1. Ensure CHANGELOG.md file updated with all issues and feature implementation against the release
1. Ensure Bamboo build values are proper to the release build.
1. Updates iTunesConnect version update details from CHANGELOG.md
1. Ensure no certificate details or native build information supplied in build-lib.xml
1. Update application updater version at server
   - /var/www/html/moonshine/downloads/updater.xml
   - /var/www/html/moonshine/downloads/msdki/MoonshineSDKInstaller_update_v2.xml
1. Ensure CHANGELOG.md file has no 'pending' mark against to-be-release version number or anything

# Sanity test Moonshine IDE release candidate:
1. Upgrade from the previous stable version
1. Uninstall both Moonshine IDE and Moonshine SDK Installer
1. Delete the specific folders on the OS that may have had remnants of the old installs:
   - Windows:
     - C:\MoonshineSDKs
	 - C:\Users\%USERNAME%\AppData\Roaming\net.prominic.MoonshineSDKInstaller
	 - C:\Users\%USERNAME%\AppData\Roaming\com.moonshine-ide
   - macOS:
     TBD!
1. Clean install Moonshine IDE
1. SDK Installer should be installed and launched, followed by pressing "Install Everything"
1. Download all sdks including Apache Royale nightly build
1. The `Subversion->Grant Permission` and `Git->Grant Permission` needs to be run and confirmed it worked
1. The Git repository access should then be configured in Moonshine such that this screen works:

   ![](images/git-screen.jpg)

1. Create each type of projects available in Moonshine
1. Close and re-open through Recent icons
1. Re-open through `Project -> Import` dialog
1. General open/close editors using the mouse and keyboard shortcuts
1. Build each project (if possible) and debug where it's applicable
1. Check `Help -> Getting Started` reports appropriately
1. Check `Help -> About` reports appropriately
1. The following projects should be checked out and confirmed they can COMPILE and RUN: 

- Royale / Groovy / Ratpack:
  - Recaptch test application

- Flex/AIR:
  - Moonshine itself
  - Native

- Haxe/AIR:
  - GB-Auth

- Groovy/Grails:
  - SwitchBoard
  - Structure4Notes

- Java:
  - DominoMeter Java Add-In
  - Jedi
  - STARTcloud
  - SystemHealth

- Notes/Domino:
  - The new Domino Visual Editor needs to be tested for creating a basic NSF which can confirm launch in the Notes Client.
  - Domino Form Builder to easily define a few fields and generate an NSF

# Release
1. Copy nightly builds to next stable locations
1. After the release update the links on https://moonshine-ide.com website
1. Push new chocolatey package
