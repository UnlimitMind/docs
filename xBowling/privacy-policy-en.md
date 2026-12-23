# Privacy Policy

**xBowling** · Last updated 23 December 2026

> xBowling is a single-player game with no ads, no analytics and no in-app purchases. The web version runs offline. The Android release integrates TapTap SDK for optional TapTap sign-in and for the real-name verification and anti-addiction (compliance) service required on the domestic TapTap channel.

## 1. Who we are

xBowling is developed and published by an independent developer. For privacy questions, contact [insight-tech@qq.com](mailto:insight-tech@qq.com).

## 2. First launch and consent

On first launch of the Android app, xBowling shows a Privacy Policy & Third-Party SDKs dialog that clearly explains the purpose, method and scope of personal information processing and lists the third-party SDK in full:

- Before you tap **Agree and continue**, the app **does not initialize TapTap SDK** and does not read Android ID, device model, CPU information, device memory or any other device identifier or device information.
- After you tap **Agree and continue**, the app first saves your consent status (including the policy version) on this device, and only then initializes TapTap SDK. TapTap sign-in runs only when you tap **TapTap sign in**; real-name verification and anti-addiction checks run only when you tap Play on the domestic channel or when the game checks whether you may play.
- If you tap **Disagree and exit**, the app does not initialize TapTap SDK, does not collect any personal information and exits the game.
- The dialog cannot be skipped with the Back or Escape key; you must explicitly choose to agree or disagree.
- If this policy or the SDK's data practices change, we update the version number and ask for your consent again.

You can also open this policy and the Third-Party SDK Disclosure at any time from **Settings → Privacy & compliance** or the footer of the title screen.

## 3. Information we process (purpose, method and scope)

We do not operate our own account system or backend, and we do not collect or store personal information on our own servers. We process information only for the purposes, methods and scope below:

- **Optional TapTap sign-in.** Purpose: to show your signed-in status and to use your TapTap open ID as the anti-addiction user identifier. Method and scope: only after you tap **TapTap sign in** and authorize it does TapTap's login SDK authorize your TapTap account and provide basic profile information (TapTap open ID, nickname and avatar) to the app. Signing in is optional; you can play as a guest after completing verification.
- **Real-name verification and anti-addiction.** Purpose: to meet the real-name verification and anti-addiction requirements of the domestic TapTap channel. Method and scope: before entering the game on the domestic channel, you complete TapTap's real-name verification and anti-addiction check. If you are not signed in, the app generates a random guest identifier on your device and passes it to TapTap's compliance service. Identity information you submit for real-name verification is collected and processed by TapTap's compliance service and is not sent to or stored by the developer. TapTap's compliance service also processes play-time and age-range limits as required by applicable rules; the app receives only the verification result, age range and remaining play time so it can apply those limits.
- **TapTap SDK device and network information.** Purpose: to ensure device compatibility, locate and troubleshoot issues, optimize fault handling and detect network connectivity. Method and scope: after you agree and the SDK is initialized, TapTap SDK transmits system version, device model, CPU information, network type, device memory information, Android ID, network status and similar information to TapTap over an encrypted connection. Basic device information is collected once per cold start, and Android ID is collected once on initialization and when you initiate authorization. See section 6 below and the [Third-Party SDK Disclosure](https://unlimitmind.github.io/docs/xBowling/third-party-sdks-en.html) for details.

We do not use this information for advertising, analytics, user profiling or personalized recommendations, and we do not sell personal information.

## 4. Data stored on your device

The game saves your preferences (sound levels, accessibility options, control style, language), best scores, a locally generated guest identifier and your privacy consent status (including the policy version) in your device's local app storage. TapTap SDK may also keep login and verification state on the device. This local information is not visible to us and is removed when you clear the app's data or uninstall the game.

## 5. Permissions and network access

The Android app declares only the `INTERNET` permission (to access network data) and the `ACCESS_NETWORK_STATE` permission (to detect network connectivity). They are used only to initialize TapTap SDK, to support optional TapTap sign-in, and, on the domestic channel, to complete real-name verification and anti-addiction checks. The game does not request access to your location, camera, microphone, contacts, photos, storage, phone state or files; the optional permissions mentioned in TapTap SDK's documentation (such as storage access or reading phone state) are not enabled in this app. The web version runs offline, and GLOBAL builds with compliance disabled only use the network for optional TapTap sign-in.

## 6. Third-party SDK disclosure

The domestic Android release (and GLOBAL builds configured with TapTap credentials) integrates the following SDK. The web version loads no third-party SDK.

- **SDK name:** TapSDK (TapTap SDK) 4.11.3, integrating the `tap-core`, `tap-login` and `tap-compliance` components (with transitive dependencies such as `tap-common`, `tap-themislite`, `tap-compliance-api`, `tap-login-api` and `tap-db`).
- **Developer:** 易玩（上海）网络科技有限公司 (Yiwan (Shanghai) Network Technology Co., Ltd.).
- **Purpose:** to provide optional TapTap account sign-in and the real-name verification and anti-addiction (compliance) checks required on the domestic channel.
- **Scenarios:** initialized at app launch after you agree to this policy; when you tap **TapTap sign in**; when you tap Play on the domestic channel or when the game checks whether the signed-in player may play.
- **Permissions:** `INTERNET` to access network data; `ACCESS_NETWORK_STATE` to check whether the network connection is valid. No other system permissions are requested.
- **Personal information collected and method:** device information (system version, device model, CPU information, network type, device memory information, Android ID) and network status; basic TapTap account profile (open ID, nickname, avatar) that you authorize when you choose to sign in; identity information you submit on TapTap's real-name verification page on the domestic channel (such as name and identity document number, collected and processed by TapTap), verification results, age range, remaining play time and play duration. This information is collected automatically by the SDK or provided/authorized by you, and is transmitted to TapTap over an encrypted connection.
- **Frequency and timing:** basic device information (system version, device model, CPU information, network type and device memory information) is collected once per cold start after you agree and the SDK is initialized; Android ID is collected once on initialization and when you initiate authorization; account information is obtained only when you choose to sign in and authorize it; real-name verification and anti-addiction information is processed only when you choose to start playing or the game checks compliance status. None of this information is collected before you agree.
- **Privacy policy:** [TapTap Privacy Policy](https://www.taptap.cn/doc/privacy-policy)
- **SDK compliance guide:** [TapSDK Compliance Guide](https://developer.taptap.cn/docs/sdk/start/compliance/)

For all disclosure fields, see the [Third-Party SDK Disclosure](https://unlimitmind.github.io/docs/xBowling/third-party-sdks-en.html). TapTap processes this information under its own privacy policy. We do not share personal information with any other third party or sell it.

## 7. Advertising, analytics and purchases

There are no advertisements, tracking pixels, analytics services, crash-reporting services, social plug-ins or in-app purchases in the game, and no third-party SDK other than TapSDK is integrated.

## 8. Children's privacy

The game is suitable for players of all ages and does not directly collect personal data from children. On the domestic channel, TapTap's real-name verification and anti-addiction rules apply to minors. Parents and guardians can contact us with any privacy questions.

## 9. Changes to this policy

If the game changes in a way that affects privacy, or the SDK's data practices change, we will update this page and its policy version before that version is released. If we need your consent again, the privacy dialog will appear on your next launch. The date at the top shows the latest revision.

## 10. Contact

Questions about this policy: [insight-tech@qq.com](mailto:insight-tech@qq.com).
