# TCC UniFAST for Android

TCC UniFAST is the scholarship portal for Tagoloan Community College. Students use it to check scholarship status and submit requirements. The Android app requires Android 7.0 or newer and an internet connection.

- [Official TCC UniFAST portal](https://tcc.unifast.net)
- [Official Android download page](https://tcc.unifast.net/android)
- [Latest stable Android release](https://github.com/nashvel/tcc-unifast-releases/releases/latest)

**Release status:** The first stable APK is being prepared. No official APK has been published yet.

Once published, the public APK will be available worldwide without a GitHub account. The portal and its services apply their existing access rules, including Philippines-only access.

## Install or update

1. On your Android phone, open the official Android download page and download the APK.
2. Open the APK. Android may ask you to allow installs from the browser or file manager that opened it. Leave Google Play Protect enabled.
3. Tap **Install** or **Update**, open TCC UniFAST, and sign in with your existing portal account. For an update, keep the previous version installed so Android can retain app data.
4. If installation fails, use the web portal or contact [official support](https://tcc.unifast.net/help/support).

## Verify the APK

Only accept APKs linked from the official Android page or the release above. Download the APK and its adjacent checksum file from the same release. On Windows, run the following in PowerShell after substituting the version you downloaded.

```powershell
$apk = 'TCC-UniFAST-1.0.0.apk'
$expected = ((Get-Content -LiteralPath "$apk.sha256" -Raw).Trim() -split '\s+')[0]
$actual = (Get-FileHash -LiteralPath $apk -Algorithm SHA256).Hash
if ($expected -ne $actual) { throw 'Checksum mismatch. Do not install the APK.' }
```

If Android SDK Build Tools are available, run `apksigner verify --print-certs` on the APK. Compare the signer SHA-256 fingerprint with the institutional fingerprint independently confirmed by TCC. The expected production package ID is `ph.edu.tcc.unifast`. If the version, checksum, or signer differs, stop the installation and ask official support to confirm the file.

## Report a security concern

Use this repository’s private vulnerability reporting if enabled. Otherwise contact [official TCC UniFAST support](https://tcc.unifast.net/help/support) and request a confidential reporting channel. Include the app version and a brief description. Keep passwords, student records and sensitive screenshots out of public issues.
