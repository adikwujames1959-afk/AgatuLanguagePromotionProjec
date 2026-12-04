# Build the Agatu keyboard using only an Android phone

This project includes a GitHub Actions workflow that can compile the APK in the cloud. You do not need Android Studio or a computer, but you do need a GitHub account and a web browser.

## Steps

1. Download and extract `Agatu_Language_Keyboard_Android_Project.zip` on your Android phone.
2. Create or sign in to a GitHub account at https://github.com.
3. Create a new **public** repository named `agatu-language-keyboard` (public repositories can use GitHub Actions free minutes; check GitHub's current limits).
4. Open the new repository in Chrome. Use the repository's **Add file → Upload files** option.
5. Upload the contents of the extracted project folder, including the hidden `.github/workflows/android.yml` file. If your phone's file picker hides dot-folders, create `.github/workflows` in GitHub using **Add file → Create new file** and name it `.github/workflows/android.yml`, then paste the workflow content from this project.
6. Commit the uploaded files to the `main` branch.
7. Open the repository's **Actions** tab. Select **Build Agatu Language Keyboard APK**, then **Run workflow** if it has not started automatically.
8. Wait for the workflow to finish successfully. Open the completed run and download the artifact named `Agatu-Language-Keyboard-debug`.
9. Extract the downloaded artifact ZIP. It contains `app-debug.apk`. Tap it to install. Android may ask you to allow installs from your browser or file manager.
10. Enable the keyboard in Android Settings → System (or General management) → Languages & input → On-screen keyboard → Manage keyboards. Menu names vary by phone. Select **Agatu Language Keyboard** and switch to it from the keyboard selector.

## Important
- GitHub cloud build requires internet while compiling and downloading the APK. Once installed, this keyboard's basic typing works offline.
- Do not share your GitHub password or verification codes with anyone.
- This is a first prototype. Test it before public distribution.
- The app has no INTERNET permission and does not send typed text anywhere.
