---
---
# AppstroMed – Privacy Policy

**Effective / Last Updated:** December 22, 2026

AppstroMed ("App", "we", "our", or "us") is a multi-tenant hospital healthcare application provided by **APPSTRICE TECHNOLOGIES**. This Privacy Policy explains how we collect, use, share, store, and protect your personal and healthcare information when you use the AppstroMed mobile application and related services.

By creating an account or using AppstroMed, you agree to the practices described in this Privacy Policy.

---

## Information We Collect

Depending on the features you use within your chosen hospital tenant, AppstroMed collects the following categories of information:

- **Account & Contact Information:** Full name, email address, country code, mobile phone number, login password, and selected hospital code/ID.
- **Patient Profile & Personal Health Details:** Gender, date of birth, age, blood group, weight, height, and optional profile photograph.
- **Medical Records, Prescriptions & Clinical Data:** Consultation concerns/symptoms, doctor-issued structured prescriptions (diagnosis, consultation notes, prescribed medicines, dosage instructions, advice, follow-up dates), handwritten/uploaded prescription images and official PDFs, diagnostic lab test bookings and uploaded diagnostic prescriptions, health package bookings, and pharmacy prescription delivery submissions.
- **Hospital & Appointment Information:** Selected hospital details, clinic and online doctor appointments, dates, time slots, queue token numbers, and reschedule/cancellation records.
- **Video Consultation Session Details:** Real-time audio/video communication during active calls and session metadata (appointment ID, session ID, call status, join/leave timestamps, and call duration).
- **Ambulance, Nursing, Diagnostic & Pharmacy Booking Details:**
  - *Ambulance Bookings:* Pickup area and address, destination area and address, contact phone number, booking notes, assigned driver/vehicle information, and fare status.
  - *Home Nursing Bookings:* Selected nursing category/package, service schedule, patient address, contact details, and notes.
  - *Diagnostic Lab Tests & Scans:* Selected tests or uploaded prescription slip, collection mode (lab visit or home sample collection), collection address, booking recipient (`booking_for`), and GPS coordinates used to check hospital service-radius eligibility.
  - *Pharmacy Delivery:* Recipient name, phone number, pickup or home delivery preference, delivery address, and uploaded prescription image.
- **Location Information:** Approximate and precise device GPS coordinates and reverse-geocoded street addresses, collected only while using the app when you choose to detect your location for ambulance pickup, home nursing, diagnostic home sample collection distance verification, or pharmacy home delivery. AppstroMed does not track your location continuously in the background.
- **Payment Verification Details:** Payment transaction IDs (such as Razorpay Payment IDs), payment method, payable amount, payment status, and booking reference IDs. We do **not** collect or store your debit/credit card numbers, CVV, UPI PINs, or net-banking passwords; these are entered directly within Razorpay's secure checkout.
- **Device & Application Information:** Device operating system/platform (`Android` or `iOS`), app-generated device identifier, Firebase Cloud Messaging (`FCM`) push notification token, and local app preferences/notification history stored on your device.

---

## How We Use Your Information

We use your information strictly to deliver and support healthcare services:

- Create, authenticate, and manage your patient account, profile, and hospital connection.
- Provide secure access to your medical records, diagnostic bookings, prescriptions, and downloadable prescription PDFs/images.
- Book, reschedule, cancel, and manage clinic visits and online doctor appointments.
- Connect real-time video and audio consultations with your doctor, including incoming call alerts.
- Process, dispatch, and track ambulance services, home nursing care, diagnostic lab tests (including home sample collection radius verification), health packages, and pharmacy prescription deliveries.
- Process and verify online payments through our payment gateway partner.
- Send essential service notifications, including incoming doctor call rings, appointment confirmations/updates, prescription availability alerts, and booking status updates.
- Provide customer and hospital support, prevent fraud or unauthorized access, and meet legal and regulatory obligations.

---

## App Permissions

AppstroMed requests only the device permissions required for specific healthcare features:

- **Camera:** Used for live video during doctor video consultations, capturing a profile photo, and photographing prescriptions or medical documents for diagnostic bookings and pharmacy deliveries.
- **Microphone:** Used for real-time two-way audio communication during doctor video consultations.
- **Location (While Using the App):** Used when you opt to auto-detect your address or verify service-area distance for ambulance pickup, home nursing visits, diagnostic home sample collection, and pharmacy home delivery.
- **Photos & Files / Media:** Used to select and upload profile photos, prescriptions, or PDF/image medical documents from your device gallery or files, and to save or share downloaded prescriptions.
- **Notifications & Full-Screen Call Alerts:** Used to deliver incoming doctor video call alerts (including lock-screen call ringing), appointment reminders, prescription uploads, and booking updates.
- **Bluetooth (Android):** Used to route consultation audio to connected Bluetooth headsets or earphones during doctor video calls.
- **Network & Internet Access:** Used to communicate securely with hospital servers, video consultation services, and payment gateways, and to detect network connectivity.

You can manage or revoke permissions anytime through your device settings, though disabling certain permissions may limit related features (such as video consultations or GPS address detection).

---

## Video Consultations

- **Real-Time Processing:** Audio and video streams are transmitted in real time exclusively to conduct the teleconsultation between you and your treating doctor using short-lived, session-specific access tokens generated by our server.
- **No Recording or Media Storage:** AppstroMed does **not** record or store video or audio streams from your consultations (`recording_enabled` is disabled in production). Only non-media session metadata (appointment reference, call timestamps, status, and duration) is stored in your consultation history. If a participating hospital ever enables clinical recording in the future, clear advance notice and your explicit consent will be required before any recording begins.
- **Patient Consent & Controls:** You provide consent by booking a video consultation, granting camera/microphone access, and choosing to accept or join the call. During any consultation, you can mute your microphone, turn off your camera, switch cameras/audio output, or leave the call at any time.

---

## Information Sharing

We share your information only on a strict need-to-know basis to fulfill your healthcare requests:

- **Your Selected Hospital & Treating Doctors:** Profile details, appointment information, symptoms/concerns, medical history, and prescriptions so doctors and hospital clinical teams can deliver care.
- **Hospital Diagnostic, Pharmacy, Nursing & Ambulance Staff:** Only the details required to complete your booking—such as patient name, phone number, pickup/destination or home-visit address, uploaded prescription, and booking notes—are shared with assigned hospital lab staff, pharmacy teams, home nurses, or ambulance drivers/dispatchers.
- **Authorized Technology & Payment Service Providers:** Limited data is shared with infrastructure, notification, video, and payment providers listed below solely to operate AppstroMed features.
- **Legal & Emergency Requirements:** Information may be disclosed if required by applicable Indian law, court order, government/regulatory authority, or in a genuine medical emergency to protect patient safety.

**No Advertising or Commercial Sale:** AppstroMed does **not** include third-party advertising SDKs or marketing trackers, and we **never** sell, rent, or share your personal or medical information for third-party advertising, behavioral profiling, or commercial marketing purposes.

---

## Third-Party Services

AppstroMed uses the following third-party service providers to operate core application features:

- **Vercel (`appstromate.vercel.app`):** Cloud application and API hosting infrastructure that processes authenticated app requests in transit.
- **Cloudinary (`res.cloudinary.com`):** Cloud media storage and CDN used to securely store and deliver uploaded prescription images/documents and profile/hospital media assets.
- **Razorpay:** Online payment processing partner. When you initiate an online payment, Razorpay receives the payable amount, currency (INR), booking reference metadata, hospital merchant name, and prefilled patient contact details (name, email, phone number) to process UPI, card, wallet, or net-banking payments and return a payment verification ID.
- **Google Firebase Cloud Messaging (FCM):** Push notification service that receives your device's FCM registration token, device platform (`Android`/`iOS`), and notification payload data to deliver incoming call alerts, appointment updates, and prescription notifications.
- **Real-Time Video Consultation Providers:** Depending on your hospital's active configuration, live video calls are powered by **Agora** (primary production provider), **ZEGOCLOUD** (fallback), or **100ms (HMSSDK)**—and, where configured by a hospital, **Jitsi Meet** or **Google Meet** meeting links. These providers receive ephemeral room/channel identifiers, short-lived access tokens, display name/user ID, network metadata, and live audio/video streams strictly for the duration of the call.
- **Device Platform Location & Geocoding Services (Google Play Services / Android Location & Apple CoreLocation):** Used when you tap GPS location detection to convert device coordinates into a street address.

Each third-party provider processes data in accordance with its own privacy policy and security standards.

---

## Data Security

We implement technical and administrative safeguards designed to protect your personal and healthcare information against unauthorized access, misuse, alteration, or disclosure:

- **Encryption in Transit:** All communication between the AppstroMed app, our backend APIs (`HTTPS`), Cloudinary CDN, Razorpay, Firebase, and video providers is encrypted using TLS/HTTPS.
- **Token-Based Authentication & Session Controls:** Access to patient endpoints requires rotating JWT Bearer access and refresh tokens. Tokens are invalidated on sign-out, push device tokens are unregistered on logout, and authorization headers are restricted exclusively to our API origin (never sent to external CDNs).
- **Multi-Tenant Isolation & Role-Based Access:** Each patient's data is strictly isolated to their registered hospital tenant (`hospital_id`), with separate authenticated boundaries for patient, doctor, and hospital administrative access.
- **Server-Side Verification:** Online payments and ephemeral video room tokens are verified and issued server-side.

While we follow industry-standard security practices, no method of electronic transmission or storage is completely immune to risk. Please keep your login credentials confidential and notify us immediately if you suspect unauthorized account access.

---

## Data Retention

We retain your information only for as long as necessary to provide healthcare services and comply with legal obligations:

- **Account & Profile Information:** Retained while your account remains active or until you request account deletion.
- **Medical Records, Prescriptions & Clinical Bookings:** Retained in accordance with your treating hospital's clinical record-keeping policies and applicable Indian healthcare regulations (such as the Clinical Establishments Act and National Medical Commission record retention guidelines, typically a minimum of 3 years for outpatient records or longer where required by law).
- **Payment & Billing Records:** Retained as required under applicable Indian accounting, financial, and tax laws (typically up to 7–8 years).
- **Push Tokens & Local Cache:** Device FCM push tokens are deleted when you sign out or delete your account. Cached session and notification data on your device is cleared when you sign out or uninstall the app.

---

## Account and Data Deletion

You have the right to request deletion of your AppstroMed account and associated personal data:

- **In-App Deletion Option:** Currently, account deletion is not triggered directly inside the app interface (only Sign Out is available in-app). To delete your account, please submit a request by email as described below.
- **Account Deletion Request Channel:** Send an email with the subject line **"Account Deletion Request – AppstroMed"** to **[appstrice.seo123@gmail.com](mailto:appstrice.seo123@gmail.com)** (or contact your registered hospital desk).
- **Identity Verification Requirements:** To prevent unauthorized deletion, please include your registered **full name**, **mobile number**, **email address**, and **hospital code** from your registered email address (we may verify ownership via your registered phone number or email before completing deletion).
- **Deletion Processing Time:** Verified requests are processed within **7 to 15 business days**, and we will send you a confirmation email once completed.
- **Information Retained After Deletion:** Upon deletion, your login credentials, active profile details, saved preferences, and push notification tokens are permanently deleted or deactivated. Certain records—specifically legally mandated medical/prescription records maintained by your treating hospital and statutory payment/billing transaction logs—may be retained only for the period required by applicable Indian healthcare, tax, or legal compliance obligations, and will not be used for any other purpose.

---

## Children's Privacy

AppstroMed accounts are intended for individuals aged **18 years and older**. We do not knowingly permit children under 18 to create independent accounts without verifiable parent or legal guardian consent. A parent or legal guardian may use their own adult account to book consultations, lab tests, or healthcare services on behalf of a minor dependent; in such cases, the parent or legal guardian provides consent for processing the child's healthcare data strictly for medical care.

If you believe personal information of a minor has been provided to AppstroMed without proper parental or guardian consent, please contact us at **[appstrice.seo123@gmail.com](mailto:appstrice.seo123@gmail.com)** so we can review and promptly remove the data where required.

---

## Changes to This Privacy Policy

We may update this Privacy Policy periodically to reflect changes in our app features, third-party integrations, or legal requirements. Any updates will be published with a revised **Last Updated** date on our Privacy Policy page and inside the AppstroMed app under **Profile → Privacy Policy**. For material changes affecting how we process your personal or healthcare data, we may also notify you through an in-app notice, push notification, or email. Updates take effect on the date posted unless a later effective date is specified.

---

## Contact Us

If you have any questions, concerns, or requests regarding this Privacy Policy or your personal data, please contact us:

**APPSTRICE TECHNOLOGIES**  
PIPILAI, JAGADISHPUR HAT,  
Howrah, West Bengal 711114,  
India.

**Email:** [appstrice.seo123@gmail.com](mailto:appstrice.seo123@gmail.com)
