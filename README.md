# SMART Patient App

A patient-facing SMART on FHIR app. A patient signs in to the SMART Health IT sandbox, sees their health record in plain language, and can share chosen sections with a SMART Health Link and QR code. All data is synthetic.

| | |
| --- | --- |
| **App (open this first)** | https://keariesdonelson00.github.io/Smart-App-HL7/launch.html |
| **Source code** | https://github.com/KeariesDonelson00/Smart-App-HL7 |
| **Sandbox** | SMART Health IT, FHIR R4 (`https://launch.smarthealthit.org`) |

## Launch instructions

- **Launch mode:** patient standalone launch. You start from the app, not from the SMART Launcher page.
- **Settings to enter:** none. The client ID (`my_web_app`), scopes, redirect URI and sandbox address are already in `launch.html`.
- **Before you start:** allow pop-ups for `keariesdonelson00.github.io`. The patient list opens in a separate window.

1. Open https://keariesdonelson00.github.io/Smart-App-HL7/launch.html
2. Select **Browse patients**. The sandbox patient list opens in a new window.
3. Search for `Ziemann` and tick **Reyna Ziemann**. She is a good first example because she has data in every section.
4. Select **OK**. The window closes and sign-in starts.
5. On the sandbox page **Authorize App Launch**, select **Approve**.
6. You return to the app, on the page **My health record**.
7. Scroll to **SMART Health Link**, choose the sections to share, and select **Create health link**.
8. Scan the QR code, or open the link shown above it.

**A successful launch shows** the heading "My health record", the patient's name, gender, birth date and age, then recent results, problems, allergies, medications and immunizations. After step 7 it also shows a link and a QR code.

**To see how missing data is shown,** sign out, repeat the steps, and choose **Sherron Kutch** (no HDL or LDL result) or **Tarsha Stokes** (no allergy records).

The sandbox is public and its patients can change. If a named patient is not listed, choose any other patient.

## Requirement 1: Working app and clear purpose

- **Who it is for:** patients.
- **Problem:** patients rewrite the same health history on paper forms at each new office, even though it already exists electronically.
- **What the patient can do:** view their details and recent results, review problems, allergies, medications and immunizations, then choose what to share by link or QR code.

**Added or improved beyond the starter app**

- A Recent results section with height, blood pressure, HDL and LDL, showing the newest value, unit and date.
- Checkboxes to choose which sections go into the health link.
- LDL is found under both common codes, calculated and directly measured.
- Clear messages when records are missing or do not load, both in the app and in the shared summary.
- A redesigned record page that also works on a phone.

## Requirement 2: FHIR data retrieval and use

The app connects to the SMART Health IT R4 sandbox. All reads are in `index.html`.

| Resource | Request | Used for |
| --- | --- | --- |
| Patient | `client.patient.read()` | Name, gender, birth date, age, or age at death |
| Observation | `Observation?patient={id}&combo-code={codes}` | Newest height, blood pressure, HDL and LDL |
| Condition | `Condition?patient={id}` | Problems list |
| AllergyIntolerance | `AllergyIntolerance?patient={id}` | Allergies list |
| MedicationRequest | `MedicationRequest?patient={id}` | Medications list |
| Immunization | `Immunization?patient={id}` | Immunizations list |

**How the resources relate.** Patient is the center. Every other resource points back to it with a patient or subject reference, so the app searches each one with `patient={id}`. The ID is `client.patient.id`, which comes from the sign-in. It is never typed into the code, so the app always asks for the signed-in patient's data.

**How the responses are used**

- `loadRecord()` reads the Patient, then requests the other five types at the same time.
- `fetchObservations()` asks only for the LOINC codes the app shows, and reads every page of results.
- `showResults()` removes cancelled and mistaken results, and `newest()` picks the latest one.
- `bloodPressure()` reads the systolic and diastolic values from one blood pressure Observation, so the two numbers belong together.
- `loadList()` turns the other resources into readable lists and skips records marked entered in error.

LOINC codes: height `8302-2`, blood pressure panel `85354-9`, systolic `8480-6`, diastolic `8462-4`, HDL `2085-9`, LDL `13457-7` (calculated) and `18262-6` (direct).

The app only reads from the FHIR server. It never creates or changes records there.

## Requirement 3: SMART workflow and settings

The app uses the [`fhirclient`](https://github.com/smart-on-fhir/client-js) JavaScript library, version 3.0.1.

| Part | In this app |
| --- | --- |
| **Launch type** | Standalone. The user starts at `launch.html`. No EHR sends an `iss` or `launch` value, so the app supplies the server address itself. The chosen patient is placed in the sandbox address, and the sandbox returns that patient as launch context after sign-in. |
| **FHIR server base URL (`iss`)** | `https://launch.smarthealthit.org/v/r4/sim/{options}/fhir`. The `{options}` part holds sandbox settings, including the chosen patient. The library reads the server's SMART configuration (`.well-known/smart-configuration`) to find the authorization and token addresses. |
| **Client ID** | `my_web_app`. It names the app to the authorization server and is public. A client secret would prove the app's identity and must stay private. An access token is a temporary key to the data, issued after approval. This app is a public client, so it has no secret. |
| **Scopes** | See the next table. |
| **Redirect URI** | `https://keariesdonelson00.github.io/Smart-App-HL7/index.html`. It is written as `index.html` in the code and the library makes it a full address. The browser returns here with the authorization code. On a real server it must exactly match the registered address, so that codes cannot be sent to another site. The public sandbox does not require registration. |
| **Starting authorization** | `FHIR.oauth2.authorize()` in `launch.html` |
| **Completing authorization** | `FHIR.oauth2.ready()` in `index.html` |

| Scope | Why it is needed |
| --- | --- |
| `launch/patient` | Asks the server to supply a patient with the sign-in |
| `openid`, `fhirUser` | Identify the signed-in user |
| `patient/Patient.read` | Name, gender and birth date |
| `patient/Observation.read` | Recent results |
| `patient/Condition.read` | Problems |
| `patient/AllergyIntolerance.read` | Allergies |
| `patient/MedicationRequest.read` | Medications |
| `patient/Immunization.read` | Immunizations |

Requested scopes are only a request. The server or the user may grant fewer. If a section's scope is not granted, that request fails, the section says it could not load, and sharing is turned off.

**The steps in order**

1. The user picks a patient in `launch.html`.
2. `authorize()` finds the server's SMART addresses and sends the browser to the authorization page with the client ID, scopes, redirect URI, a random `state` value and a PKCE code challenge.
3. The user approves. The sandbox returns the browser to `index.html` with a short-lived authorization code in the address.
4. `ready()` checks `state` and exchanges the code, with the matching PKCE verifier, for an access token. PKCE stops someone else from using a stolen code. The token response also contains the patient ID.
5. `ready()` returns a `client`. It adds the access token to each FHIR request and provides `client.patient.id`.

## Requirement 4: Accurate and understandable information

| Situation | What the patient sees |
| --- | --- |
| One result is missing | "Not recorded" beside that test |
| No allergy records returned | "No allergy records were returned. This does not mean you have no allergies." The other lists have similar messages. |
| A section fails to load | "Could not load. Reload the page to try again." Other sections still show. |
| Part of the record failed | The health link is turned off, so an incomplete summary is not shared as complete |
| Sign-in does not finish | A message asking the patient to sign in again |

Each result shows its unit and date. Problems, allergies and medications show a status such as active, resolved or stopped. Records marked entered in error are left out.

**Limits of what is shown:** only the newest value of four results appears, with no history or normal ranges. Names come directly from the sandbox and can be technical. The app does not give medical advice.

## Requirement 5: Responsible development

**Synthetic data.** The app connects only to the SMART Health IT sandbox, which holds sample patients. Do not enter or share real patient data.

**Secret protection.** The app is a public client, so there is no client secret. No password or token is in this repository. The access token is kept in the browser's session storage for that tab and is cleared from it on sign-out. The client ID is public and safe to publish. Do not show the full address bar after sign-in, or browser developer tools, in shared recordings.

**Limitations**

- Works only with the SMART Health IT R4 sandbox.
- Read-only, and in English only.
- Sign-out clears this browser tab. It does not cancel the token on the server.
- Selecting **Deny** on the sandbox page shows an error from the sandbox instead of returning to the app.
- The health link has no passcode or expiry time.
- The shared summary has not been checked against the official IPS profile.
- Sign-in, the libraries, the health link server and the viewer are outside services. If one is down, that part of the app will not work.

## Requirement 6: "Kill the Clipboard" feature

The app is for patients and includes an International Patient Summary, a SMART Health Link and a QR code.

- **What it shares:** name, gender and birth date, plus only the sections the patient ticks.
- **How it works:** the browser builds the summary and encrypts it, then uploads only the encrypted file to a public demo server (`api.vaxx.link`). The link contains the file's address and the key to open it. The QR code is the same link.
- **What the recipient sees:** scanning the code opens the summary in a [web viewer](https://viewer.tcpdev.org/).
- **How it helps:** the patient shares existing records instead of rewriting them, and the office does not start from a blank form.
- **Works now:** choosing sections, encryption, the link, the QR code and opening the summary.
- **Planned:** a passcode, an expiry time and IPS profile validation. Today, anyone with the link or QR code can open the summary.

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Start page. Patient choice and `FHIR.oauth2.authorize()`. |
| `index.html` | Redirect target and main app. `FHIR.oauth2.ready()`, FHIR requests, display and sharing. |
| `launch/launch.html` | The same start page at a second address. |
| `health.html` | Simple check that the site is online. |
| `prompts/observations-and-ui.md` | Prompt used with an AI tool during development. |

The app was developed from the provided starter code with help from AI tools.
