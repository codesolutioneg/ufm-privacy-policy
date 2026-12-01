# UFM — Privacy Policy

**Effective date:** 1 December 2026  
**Last updated:** 1 December 2026  
**Version:** 1.0

**UFM (Urban Facilities Management)** is a mobile app for property owners, tenants, and buyers. This page is the privacy policy for that app.

**UFM (إدارة المرافق الحضرية)** تطبيق للموبايل للملاك والمستأجرين والمشترين. الصفحة دي سياسة الخصوصية بتاعة التطبيق.

## 1. In short

UFM lets a person who already has an account in our property system sign in and see the records that belong to that account: properties, units, contracts, payments, maintenance, and requests.

Three points matter most:

1. The app talks to our property system (Odoo) directly. It does not send your property records to a separate mobile backend.
2. Your email and password are kept on the phone, in the operating system’s secure storage, so the app can stay signed in. They are sent to Odoo only to sign you in and to load your records.
3. If you allow notifications, we store a push token for your device so we can tell you when a request or a maintenance job changes. We do not sell personal data, and the app does not include an advertising SDK.

## 2. Who we are

The UFM mobile app is published by **Code Solution** for **Urban Facilities Management**, a MakePlace Group company (“UFM”, “we”, “us”).

- Privacy and account enquiries: [info@code-solution.org](mailto:info@code-solution.org)
- Android package / iOS bundle: `com.codesolutioneg.ufm`

This policy covers the UFM app on iOS and Android. It does not replace the privacy terms of Apple, Google, or Odoo. Those companies process some data under their own policies when you use their services.

## 3. Who this policy is about

| Who | How we get their data | What the app can show |
| --- | --- | --- |
| Owners | An account we create in the property system | Properties, units, collections, receivables, owner requests, and quotes linked to that owner |
| Tenants | An account we create in the property system | Rental contracts, installments, maintenance, and renewal requests linked to that tenant |
| Buyers | An account we create in the property system | Reservations, ownership contracts, and installments linked to that buyer |

The app does not let the public browse other people’s records. After sign-in, Odoo returns only the records that account is allowed to read.

## 4. What we collect

### 4.1 Account data

| Data | Required? | Why |
| --- | --- | --- |
| Email (login) | Required to sign in | Identifies your Odoo user |
| Password | Required to sign in | Proves it is your account. Stored on the device in secure storage and sent to Odoo over HTTPS |
| Name, email, and phone on your contact record | Already held in Odoo | Shown on your profile in the app |

We do not offer public self-registration inside the app. An administrator creates the account.

### 4.2 Property records

While you are signed in, the app reads the property data your role is allowed to see. Depending on the role, that can include project and unit details, contract dates and amounts, payment and receivable lines, maintenance requests, owner requests, reservation requests, and ownership contracts.

That data is stored in Odoo. The app displays it. It does not keep a separate copy of those business records on our own mobile server.

### 4.3 Device and notifications

If you allow notifications:

- The app obtains a Firebase Cloud Messaging token for the device.
- It sends that token, the platform (`ios` or `android`), and your account identifiers to Odoo, where they are stored so we can send a notification about your own request or maintenance update.
- The app also subscribes the device to a Firebase topic named `allufmusers`, which we use to send a test or general notice to installed copies of the app.

The app asks for the notification permission only. It does not ask for location, camera, microphone, contacts, or photo-library access.

The app reads the Android OS version locally to know whether it must request the notification permission. That version number is not uploaded as a profile.

### 4.4 What we do not collect

- We do not collect precise location.
- We do not read your contacts, photos, or files.
- We do not use the app for advertising, and we do not sell personal data.
- We do not add an analytics or crash-reporting SDK beyond what Firebase Cloud Messaging needs to deliver notifications.

## 5. Why we use the data

| Purpose | Data |
| --- | --- |
| Sign you in and keep the session | Email, password, Odoo user id |
| Show your properties, money, and requests | Records Odoo already holds for your account |
| Send a notification when your request or maintenance status changes | Push token and account id |
| Send a notice to installed copies of the app | Firebase topic subscription |
| Secure and operate the service | Connection logs kept by Odoo and by Google Firebase |

We use the data to provide the app. We do not use it to build advertising profiles.

## 6. Where the data goes

| Processor | What it receives | Why |
| --- | --- | --- |
| Odoo, at `codesolutioneg-cloudnine.odoo.com` | Login, the records you open, and the push token | The property system and the store of device tokens |
| Google Firebase Cloud Messaging | Device push token and notification content | Delivers the notification to the phone |
| Apple or Google, if you install from their store | The usual store account and install data | Distributes the app. We do not receive your card number |

The password and session are stored on the phone with the platform secure storage (iOS Keychain or Android encrypted storage). Signing out deletes them from the phone.

## 7. How long we keep it

- Property and account records stay in Odoo for as long as the property account exists, or until an administrator deletes them.
- The push token stays until you sign out, the token is replaced, or we delete the device row.
- The copy of your password on the phone is removed when you sign out or uninstall the app.

## 8. Security

The app connects to Odoo over HTTPS. Sign-in uses your own Odoo user. The password is not written into a public log by the app. No method of storage or transmission is perfect. Contact us if you believe an account has been exposed.

## 9. Children

UFM is a property-management app for adults who have an account with us. It is not directed at children under 13, and we do not knowingly collect personal data from them.

## 10. Your choices and rights

- You can refuse notifications. The rest of the app still works. You will not get push alerts.
- You can sign out. That removes the saved email, password, and session from the phone.
- You can ask us what account data we hold, ask for a correction, or ask us to delete the mobile device token. Email [info@code-solution.org](mailto:info@code-solution.org).
- Property records are part of the management file in Odoo. Deleting them can affect contracts and accounts, so an administrator handles that request.

Depending on where you live, you may also have a right to complain to a data-protection authority.

## 11. Changes

If this policy changes, we will update the date at the top of this page. The public address of this policy is:

https://github.com/codesolutioneg/ufm-privacy-policy

## 12. Contact

**Code Solution**  
Email: [info@code-solution.org](mailto:info@code-solution.org)  
App: UFM (`com.codesolutioneg.ufm`)
