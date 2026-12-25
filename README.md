# SMART Patient App

A patient-facing SMART on FHIR app for GitHub Pages. A patient signs in to the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/), sees their record, and can share chosen sections as a SMART Health Link with a QR code. All data is synthetic.

## Purpose

- **Who it is for:** patients.
- **Problem:** patients retype the same health history on clipboards at every new office, even though the information already exists electronically.
- **What the patient can do:** see their details and recent results, review problems, allergies, medications and immunizations, then choose what to share and create a link or QR code.
- **Added beyond the starter app:** the Recent results section, the section picker for sharing, and the health link.

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Patient standalone launch. Calls `FHIR.oauth2.authorize()`. |
| `index.html` | Redirect target and the app. Calls `FHIR.oauth2.ready()`, reads FHIR data, shows the record, builds the health link. |
| `launch/launch.html` | Optional patient picker that opens the sandbox patient browser, then signs in as the chosen patient. |
| `health.html` | Static hosting check. |
| `prompts/observations-and-ui.md` | The prompt used with an AI tool to add observations and the new page design. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |

## FHIR data

Sandbox: SMART Health IT R4 (`https://launch.smarthealthit.org/v/r4/...`). All reads use the signed-in patient's ID from the authorized client, never a hardcoded ID.

| Resource | What the app reads |
| --- | --- |
| Patient | Name, gender, birth date (and date of death, if any) |
| Observation | Height `8302-2`, blood pressure (panel `85354-9`, systolic `8480-6`, diastolic `8462-4`), HDL `2085-9`, LDL `13457-7`. The newest value for each is shown. |
| Condition, AllergyIntolerance, MedicationRequest, Immunization | Shown as lists for the summary and the health link |

The app only reads. It never creates or updates resources.

## SMART on FHIR workflow

| Part | This app |
| --- | --- |
| Launch type | Standalone, started by the patient from `launch.html`. The sandbox is told to show a patient login (or uses the patient chosen in `launch/launch.html`). |
| `iss` | The sandbox FHIR base URL. The SDK reads its SMART configuration to find the authorize and token endpoints. |
| Client ID | `my_web_app`, a public client. It names the app. It is not a secret or a token. |
| Scopes | `launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Immunization.read patient/Observation.read` |
| Redirect URI | `index.html` on this site. The SDK turns it into the full address. |
| Start | `FHIR.oauth2.authorize()` in `launch.html` |
| Finish | `FHIR.oauth2.ready()` in `index.html` exchanges the code for an access token and returns a client that sends it with every request. |

After a scope change, sign out and sign in again.

## Missing or unavailable information

- A result without a value shows "Not recorded".
- No matching observations shows a message that the sandbox patient has none.
- A failed request shows a plain message for that section. The patient's identity still shows.
- An empty list means nothing was returned. It does not mean the patient has no allergies, problems or medications.
- If any section fails to load, the health link is turned off so a partial summary is never shared as complete.

## Requirement 6: Kill the Clipboard

The health link lets a patient share a summary without retyping their history.

- **What it uses:** the patient plus only the sections the patient ticks (Recent results, Problems, Allergies, Medications, Immunizations).
- **How it works:** the page builds an [International Patient Summary](https://hl7.org/fhir/uv/ips/) document in the browser, encrypts it, uploads only the encrypted file to the public [SHL demo server](https://api.vaxx.link), and builds a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html). The QR code is that link.
- **What the recipient sees:** scanning the code opens the summary in a [viewer](https://viewer.tcpdev.org/).
- **Works now:** choosing sections, encryption, the link and the QR code.
- **Planned:** a passcode and an expiry time. Today, anyone who has the link or QR code can open it.

## Responsible development

- **Synthetic data:** the app uses only synthetic sandbox patients.
- **Secrets:** the app is a public client with no client secret. The access token stays in the browser's session storage and is cleared on sign-out. Nothing secret is committed to this repository.
- **Health link:** the one place data leaves the browser. Use it with sandbox data only.

## Limitations

- Read-only, and works only with the SMART Health IT sandbox.
- Shows the newest result for each test, not history.
- LDL uses code `13457-7`. Some sandbox patients record LDL under a different code, so the row may say "Not recorded".
- The health link has no passcode or expiry, and its summary has not been validated against the IPS profile.
- English only.

## Publish and verify

1. Put these files, including `.nojekyll`, at the root of a GitHub project repository and push them to `main`.
2. In **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, then **main** and **/(root)**. Save.
3. Open `launch.html`, sign in as a patient, and confirm the record appears.

| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://<owner>.github.io/<repo>/` |
| Health check | `https://<owner>.github.io/<repo>/health.html` |
| Patient sign-in | `https://<owner>.github.io/<repo>/launch.html` |
| Patient picker | `https://<owner>.github.io/<repo>/launch/launch.html` |

[HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html) · [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
