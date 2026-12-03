# Release checklist

Use this list when cutting a public version (starting with 1.0). Do not commit installers, APKs or other binaries into git. Attach them to the GitHub Release and upload them to itch.io instead.

Date / version: _______________

## Build

- [ ] Windows installers built for every Windows app in this release (`.exe`), named as in the README (for example `Books-1.0-Setup.exe`)
- [ ] Android APKs built for every Android app in this release, named as in the README (for example `Books-1.0.apk`)
- [ ] Games is Windows only; Home and Keyboard are Android only; Cinema and Maps are not in 1.0
- [ ] Version number and “about” information inside each app match the release (1.0)
- [ ] English and Spanish strings checked
- [ ] Light and dark themes open correctly
- [ ] A quick smoke test on Windows 10 or 11, and on an Android device or emulator at the confirmed minimum version

## Sign (if any)

- [ ] Decision recorded: are Windows installers signed with a code signing certificate? (See the open decisions in the launch-pages notes.)
- [ ] If yes: each `.exe` is signed, and the publisher name is noted in the README SmartScreen section
- [ ] If no: the README SmartScreen wording still tells people to verify the SHA-256 first
- [ ] Android APKs signed with the release keystore (do not put the keystore or passwords in this repository)

## Checksums

- [ ] SHA-256 computed for every published file
- [ ] [SHA256SUMS](SHA256SUMS) updated (replace every `TBD`)
- [ ] Filenames in `SHA256SUMS` match the uploaded files exactly

On Windows, in PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 .\Books-1.0-Setup.exe
```

On Linux or macOS:

```bash
sha256sum Books-1.0-Setup.exe Books-1.0.apk
```

## VirusTotal

- [ ] Each published file uploaded to [VirusTotal](https://www.virustotal.com/)
- [ ] Links added to the VirusTotal table in [README.md](README.md) (replace every `TBD`)
- [ ] SHA-256 column in that table filled with the same hashes as `SHA256SUMS`
- [ ] Any unexpected detection reviewed before the release is announced

A file page on VirusTotal has the form:

`https://www.virustotal.com/gui/file/<sha256>`

## GitHub Release

- [ ] [CHANGELOG.md](CHANGELOG.md) dated and accurate
- [ ] README download links pointed at the release assets
- [ ] Android permissions and minimum version confirmed (no leftover “TBD” if they are now known)
- [ ] Tag created (for example `v1.0`) and a GitHub Release opened with the changelog text
- [ ] All installers, APKs and `SHA256SUMS` uploaded as release assets
- [ ] Release is published (or saved as a draft first, then published)

## itch.io

- [ ] Project still a **Downloadable** **Tools** page for the whole suite (unless that decision changed)
- [ ] Cover, page banner and theme already set
- [ ] Real screenshots uploaded, replacing the placeholders, if they are ready; otherwise leave the labeled placeholders
- [ ] Each file uploaded and tagged **Windows** or **Android**
- [ ] Visibility set from draft to public only when the files and description are ready
- [ ] itch.io URL added to the README (replace “URL TBD”)

## Website

- [ ] Download buttons on [lrpsec.com/brutalist-apps](https://lrpsec.com/brutalist-apps/) pointed at the GitHub Release and/or itch.io
- [ ] Site descriptions, FAQ and screenshots updated if that copy is ready
- [ ] Privacy policy still matches how the released apps actually behave

## After publish

- [ ] A clean machine (or a VM) can install a Windows app and an Android APK from the public links
- [ ] SHA-256 of the downloaded files still matches `SHA256SUMS`
- [ ] Support email [business@lrpsec.com](mailto:business@lrpsec.com) is monitored
