# Agatu Language Keyboard — Android starter project

An offline-first Android Input Method Editor (IME) prototype for the Agatu Language Promotion Project.

## Included in this prototype
- Android keyboard service using the system Input Method API.
- QWERTY letter rows.
- Dedicated visible keys for ɛ, ɔ, ŋ and ʊ.
- Uppercase handling for the special letters (via Shift).
- Numbers and punctuation layer.
- Black, red and green visual theme.
- No INTERNET permission, analytics, network calls, or cloud processing.
- Digraphs and letter sequences are entered by typing their letters normally (e.g. g then b gives `gb`).

## Build with Android Studio
1. Install Android Studio on a computer.
2. Open this folder as an existing project.
3. Allow Gradle sync to finish (the first setup needs internet to download Android build tools; the keyboard itself works offline after installation).
4. Choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Install the APK on an Android test phone.
6. On the phone, open **Settings > System > Languages & input > On-screen keyboard > Manage on-screen keyboards** (menu names vary by phone), enable **Agatu Language Keyboard**, then select it from the keyboard switcher.

## Important prototype notes
- This is source code, not a compiled APK.
- Test on multiple Android phones and screen sizes before public release.
- The current English/Agatu bottom key is a placeholder toggle label; a production release should implement a real language-mode indicator and selector.
- Enter-key behavior should be tested in messaging, browser, and form fields.
- The keyboard currently does not provide dictionary suggestions or autocorrect. This avoids unwanted English autocorrection of Agatu words.
- The `ŋ` special key is provided directly. Sequences such as `ŋm` and `ŋw` are typed by pressing `ŋ` then `m` or `w`.
- Confirm the orthography, key ordering, punctuation, and all uppercase/lowercase behavior with Agatu language teachers and the published Agatu Primer before release.

## Privacy
The manifest deliberately contains no INTERNET permission. This prototype does not transmit typed text.
