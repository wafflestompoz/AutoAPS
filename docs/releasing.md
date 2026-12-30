# Releasing

GitHub Actions (`.github/workflows/build.yml`) builds every push and pull request: it runs the `core` unit tests and uploads a debug APK as a workflow artifact.

## Publish a release

1. Merge the changes to `main`. CI sets the version name from the tag and the version code from the run number, so there's nothing to bump by hand.
2. Tag the commit and push the tag:
   ```sh
   git tag v0.1.0
   git push origin v0.1.0
   ```
3. The workflow builds `AutoAPS-0.1.0.apk`, writes a SHA-256 checksum, and publishes a GitHub Release with both files and the safety notice in the release text.

Tags with a suffix, such as `v0.1.0-beta.1`, are published as pre-releases. GitHub labels them as such and doesn't show them as the "Latest" release.

## Signing (set up once)

The release job refuses to publish without the signing secrets. A debug-signed APK is debuggable, so anyone with USB access to an unlocked phone could read the stored Nightscout token, and its signature changes with every build, so users can't tell a genuine update from a tampered copy.

1. Create a keystore and keep it, and its password, somewhere safe, such as a password manager. If you lose it, you can never ship an update that installs over existing copies.
   ```sh
   keytool -genkeypair -v -keystore autoaps-release.jks -storetype PKCS12 -alias autoaps \
     -keyalg RSA -keysize 4096 -validity 10000
   ```
2. In the repo on GitHub, open **Settings > Secrets and variables > Actions** and add:
   - `SIGNING_KEYSTORE_BASE64`: the output of `base64 -w0 autoaps-release.jks`
   - `SIGNING_STORE_PASSWORD`
   - `SIGNING_KEY_ALIAS`: `autoaps`
   - `SIGNING_KEY_PASSWORD` (the same as the store password for a PKCS12 keystore)
3. Put the certificate's SHA-256 fingerprint in the README's Security section, so users can check an APK. `keytool -list -v -keystore autoaps-release.jks` prints it, and the release job prints it in its log too.

The workflow's third-party actions are pinned to exact commits. When you update one, pin the new commit and keep the version as a comment.
