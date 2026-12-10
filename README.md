ersion 1.6 opens the live [7Movies site](https://7movies.mn/) in a full-screen Android app with remote navigation and a visible focus highlight. It requires an internet connection.

## Install or update

1. Copy [7Movies-TV.apk](./7Movies-TV.apk) to your Android TV, Google TV, or Android phone.
2. Open the APK with a file manager. If Android prompts you, allow that file manager to install apps.
3. Open **7Movies TV** from your apps list. To update an existing installation, install the new APK over it.

The APK supports Android 6.0 or newer. On phones, it opens in landscape and uses the TV layout. Touch navigation on a phone is untested.

## Remote controls

- **Left / Right** move through the cards or controls in the current row. The focused catalog card scrolls to the center.
- **Up / Down** move between catalog rows and restore the last card you focused in a row. In the Episodes menu, they move between episodes.
- **OK** selects the highlighted item. **Back** closes the Episodes or Servers menu and returns focus to its button.
- **Boost** appears beside the speaker icon on supported players. Highlight it and press **OK** to cycle through **Off**, **2×**, and **3×**.
- Playback controls hide after **10 seconds** of inactivity. Press an arrow or **OK** once to bring them back with the same control highlighted.

## Website changes

The app picks up ordinary catalog changes when the site loads. A website redesign or a different video player can require an APK update for remote controls and focus behavior. Watch history and My List entries stored on the old domain may start fresh on `7movies.mn`.

## Build from the source workspace

From the workspace root, run `bash work/app/build.sh`. The script uses the Android SDK tools under `work/sdk/` and writes the signed APK next to this README. Keep the existing signing key for builds that need to install over a previous release.
