# Forest Tag — Quest private-release readiness

This is a working checklist, not a claim that the app is approved or ready to upload.

## Current project
- The game is a Three.js/WebXR browser game hosted at https://justinbaldwin212-del.github.io/forest-tag-vr./
- The existing interface includes a Unity-inspired visual skin. The game is not a Unity-engine project.
- The Android package is generated with Bubblewrap as a web-app wrapper. It must be tested on the target Quest headset before treating it as a release build.
- Package ID: `com.foresttag.vr`
- Current manifest version: `1.1.0` (version code `2`).

## Important release blockers
1. **Signing key continuity:** the current test workflow generates a fresh temporary keystore on every run. That is acceptable only for disposable test builds. It is not suitable for future updates: every release must use the same securely stored signing certificate. Never commit a keystore or password to this repository.
2. **Quest validation:** confirm that the generated APK passes Meta's current upload validator and that WebXR immersive mode, controllers, audio/microphone permissions, suspend/resume, and app exit behavior work on a Quest 3S. A successful GitHub build alone does not prove this.
3. **App-sharing requirement:** Meta's App Lab policy requires App Sharing support. Verify the current implementation against Meta's App Lab policies and VRCs before submission.
4. **Privacy disclosure:** the game uses PeerJS/WebRTC networking, requests microphone access for voice chat, and stores player/editor data in browser local storage. Prepare accurate privacy disclosures and test consent/permission behavior. Do not claim that no data is processed.
5. **Store assets and metadata:** prepare original screenshots, an app description, age/content rating information, and any required privacy/data-use declarations.

## Intended distribution
For a limited group of Quest testers, use an **invite-only private release channel** for a Quest (App Lab) app. Meta's current documentation distinguishes this from a **Quest (Private app)** / business channel, which is intended for managed Meta for Work or Meta for Education organizations.

## Secure release signing
Before a release build can be considered update-safe, create one keystore and store it securely in GitHub Actions secrets (for example, base64-encoded keystore bytes, keystore password, key alias, and key password). Keep a separate offline backup. Do not regenerate this key for later versions.

## Current status
- [x] Web game and GitHub Pages hosting exist.
- [x] Automated test-APK workflow exists and can be triggered by game changes.
- [ ] Latest automated APK run must finish successfully and artifact must be checked.
- [ ] Stable release signing must be configured.
- [ ] Quest 3S end-to-end testing must pass.
- [ ] Meta Developer Dashboard app page, release channel, assets, and disclosures must be completed.
- [ ] Upload validation and Meta review/approval must be completed where applicable.

## Official Meta references
- App Lab FAQs: https://developers.meta.com/vr/faqs/
- Uploading VR apps: https://developers.meta.com/vr/resources/publish-upload-overview/
- Android signing: https://developers.meta.com/vr/resources/publish-mobile-app-signing/
- Release channels: https://developers.meta.com/vr/resources/publish-release-channels/
- Invite users to a private channel: https://developers.meta.com/vr/resources/publish-release-channels-add-users/
