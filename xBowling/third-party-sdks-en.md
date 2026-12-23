# Third-Party SDK Disclosure

**xBowling** · Last updated 23 December 2026

xBowling integrates only one third-party SDK, **TapSDK**, for optional TapTap sign-in and for the real-name verification and anti-addiction (compliance) checks required on the domestic channel. The app does not integrate advertising, analytics, crash-reporting, payment, social-sharing or other third-party SDKs. The web version loads no TapSDK and runs offline. The fields below fully disclose the SDK name, developer, purpose, scenarios, permissions, personal information collected and method, privacy policy link, and collection frequency/timing.

## 1. SDK details

- **SDK name:** TapSDK (TapTap SDK) 4.11.3
- **Components:** `com.taptap.sdk:tap-core:4.11.3`, `com.taptap.sdk:tap-login:4.11.3`, `com.taptap.sdk:tap-compliance:4.11.3` (transitive dependencies include `tap-common`, `tap-themislite:1.0.7.8`, `tap-compliance-api`, `tap-login-api` and `tap-db`, all parts of the same SDK)
- **Developer:** 易玩（上海）网络科技有限公司 (Yiwan (Shanghai) Network Technology Co., Ltd.)
- **Purpose:** to provide optional TapTap account sign-in and the real-name verification and anti-addiction (compliance) checks required for the domestic TapTap channel. The SDK is not used for advertising, analytics, user profiling or personalized recommendations.
- **Scenarios:**
  - initialized at app launch after the user taps **Agree and continue** to accept the Privacy Policy (the SDK is not initialized or called before consent);
  - TapTap sign-in when the user taps **TapTap sign in** on the title screen;
  - real-name verification and anti-addiction checks when a user on the domestic channel taps Play, or when the game checks whether the signed-in player may play during a session.
- **Privacy policy:** [TapTap Privacy Policy](https://www.taptap.cn/doc/privacy-policy)
- **SDK compliance guide:** [TapSDK Compliance Guide](https://developer.taptap.cn/docs/sdk/start/compliance/)
- **SDK personal information rules:** [TapSDK Privacy Policy](https://developer.taptap.cn/docs/sdk/start/agreement/)

## 2. Permissions

The app manifest (`AndroidManifest.xml`) declares only the following permissions related to TapSDK:

| Permission | Purpose | When requested | Required |
| --- | --- | --- | --- |
| `android.permission.INTERNET` | Access network data to initialize the SDK, TapTap sign-in, real-name verification and anti-addiction checks, and device compatibility troubleshooting/optimization | Declared at install time (normal permission, no dialog) | Yes |
| `android.permission.ACCESS_NETWORK_STATE` | Detect current network connection status and network type to check connectivity and troubleshoot compatibility | Declared at install time (normal permission, no dialog) | Yes |

The app does **not** request location, camera, microphone, contacts, photos, storage, phone state, SMS, calendar, Bluetooth, accounts or other permissions. Optional permissions listed in TapSDK's official documentation (such as storage access or reading phone state) are not declared in this app's manifest, are not enabled, and are not requested; the SDK does not proactively request them.

## 3. Personal information collected and method

| Type | Details | Purpose | Method |
| --- | --- | --- | --- |
| Device information | System version, device model, device CPU information, network type, device memory information, Android ID | Ensure system compatibility, locate and resolve issues, and troubleshoot/optimize service faults | Collected automatically by TapTap SDK and transmitted to TapTap over an encrypted connection |
| Network information | Network status, network type | Check whether network connectivity is valid; compatibility and fault troubleshooting | Collected automatically by TapTap SDK and transmitted to TapTap over an encrypted connection |
| TapTap account information (optional) | TapTap open ID, nickname, avatar | Show signed-in status; use open ID as the anti-addiction user identifier | Returned to the app by TapTap Login only after the user taps **TapTap sign in** and authorizes it; displayed locally and not stored on the developer's servers |
| Real-name verification and anti-addiction information (domestic channel only) | Identity information submitted on TapTap's real-name verification page (such as name and identity document number; actual fields depend on TapTap's page), verification results, age range, remaining play time, play duration | Complete real-name verification and anti-addiction checks and enforce time/duration/age limits | Collected and processed by TapTap's compliance service when the user starts playing or a compliance check runs; the app receives only the verification result, age range and remaining play time, and does not store identity information |

Additional notes:

- When not signed in, the app generates a random guest identifier (`guest_...`) locally on the device and passes it as `userIdentifier` to TapTap's compliance service for anti-addiction checks. The identifier contains no real identity information.
- The developer does not operate its own servers and does not collect, upload or store the above personal information on developer servers; the information is transmitted directly to TapTap and processed under the [TapTap Privacy Policy](https://www.taptap.cn/doc/privacy-policy).
- TapTap SDK may store login state and real-name verification state locally on the device. Clearing app data or uninstalling the app deletes this local data.
- Except as necessary to provide the functions above, the app does not share, transfer or sell personal information to any other third party.

## 4. Collection frequency and timing

| Information/operation | Frequency and timing |
| --- | --- |
| System version, device model, CPU information, network type, device memory information | Collected once per cold start after the user consents to the Privacy Policy and the SDK is initialized |
| Android ID | Collected once when the SDK is initialized after consent; once when the user initiates authorization (such as sign-in or compliance check) |
| Network status/network type | Used during SDK initialization, sign-in, compliance checks and network connectivity checks |
| TapTap account information (open ID, nickname, avatar) | Obtained only after the user taps **TapTap sign in** and completes authorization |
| Real-name verification and anti-addiction information | Processed only when a user on the domestic channel taps Play or the game checks compliance status |
| Upload of device, login and compliance data | Transmitted to TapTap over an encrypted connection after consent, when the corresponding feature is triggered |

**Before the user consents to the Privacy Policy:** the app does not initialize TapTap SDK, does not read Android ID or any of the device information above, and does not make the network requests above. If the user taps **Disagree and exit**, the app does not initialize the SDK and exits.

## 5. Protection of minors

Real-name verification and anti-addiction checks on the domestic channel are provided by TapTap's compliance service. Rules for the protection of minors, time-period limits, play-duration limits and spending limits are governed by applicable laws and regulations and the actual results returned by TapTap's compliance service. Parents and guardians with questions can contact us at the email below.

## 6. Contact

For questions about this disclosure or personal information processing, contact [insight-tech@qq.com](mailto:insight-tech@qq.com).

See also: [Privacy Policy](https://unlimitmind.github.io/docs/xBowling/privacy-policy-en.html)
