# ForgeTrainer Privacy Policy

**Developer:** Ashish  
**Effective date:** 8 December 2026 (Europe/Amsterdam)  
**Note:** The product may also appear as NextRep; this policy applies to ForgeTrainer.

This privacy policy explains what ForgeTrainer collects, what it does not collect, and how your information is handled. It is written for a small MVP and aims to be clear under GDPR principles (transparency, data minimisation, purpose limitation).

## 1. Account information (Firebase Auth)

When you create or sign in to an account, authentication is handled by **Firebase Authentication**. Depending on the sign-in method you choose, this may include:

- Email address (email sign-in)
- Apple Sign In identity (for example an Apple-provided email or private relay, and related Apple identity tokens processed by Firebase)

We do **not** store passwords in our own database or cloud. Password handling, where applicable, is performed by Firebase Auth according to Google’s Firebase terms and privacy practices.

## 2. In-app purchases (StoreKit / Apple)

Premium purchases are processed by **Apple** through StoreKit / App Store billing. Apple handles payment details. ForgeTrainer only receives entitlement status (for example whether Premium is active, restored, expired, or refunded) so the app can unlock or lock features. We do not receive or store your full payment card details.

## 3. On-device profile and training data (SwiftData)

Profile and training content you enter in the app—such as name, age or birth year (if provided), motivation, habits, routines, and workouts—is stored **on your device** using SwiftData.

**Today, this data is not synced to any server** operated by us. It remains local to your device unless and until a future version clearly offers cloud sync and you choose to use it (in which case this policy will be updated).

## 4. Analytics

ForgeTrainer does **not** use third-party analytics SDKs beyond what is inherent to **Firebase Authentication** and **Apple StoreKit / App Store** services. We do not run separate product analytics, advertising trackers, or crash-reporting products in the current MVP.

## 5. What we do NOT collect

- Passwords in our own database or backend
- Full payment card numbers or Apple ID password
- Server-side copies of your workouts, routines, habits, or profile fields (they stay on-device today)
- Advertising identifiers for ad targeting
- Third-party marketing or behavioural analytics beyond Firebase Auth and Apple StoreKit
- Contacts, photos, microphone, or location (not used by the current MVP for these purposes)

## 6. Legal basis and your choices (GDPR-minded summary)

We process account authentication data to provide sign-in (contract / service delivery) and process purchase entitlement status to deliver Premium features you buy. On-device data is under your control on your device.

You can sign out, delete the app (which removes on-device SwiftData), manage Apple subscriptions in Settings / App Store, and request account-related deletion via the contact path below. Firebase Auth account deletion may also be requested through the same contact channel.

## 7. Data retention

- **On-device data:** remains until you delete it in-app or remove the app from the device.
- **Firebase Auth account records:** retained while your account exists, subject to Firebase/Google practices and any deletion request we can fulfil.
- **Purchase entitlements:** reflected from Apple; Apple retains purchase records under Apple’s policies.

## 8. Children

ForgeTrainer is not directed at children under 13 (or the minimum age required in your country). Do not use the app if you are below the applicable age.

## 9. Changes

If we add cloud sync, analytics, or new data uses, we will update this policy and the effective date. Material changes should be reflected before or when the new behaviour ships.

## 10. Contact

Developer: **Ashish**. For privacy questions or account deletion requests, contact the developer via the **App Store listing** for ForgeTrainer, or open an issue on the [forgetrainer-privacy](https://github.com/ashishkumrgupta/forgetrainer-privacy) GitHub repository.
