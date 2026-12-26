# Allergy Passport

Allergy Passport is a patient-facing SMART on FHIR application for reviewing recorded allergies and sharing a compact allergy passport. It uses synthetic patient records only from the SMART Health IT R4 sandbox. The app is a demonstration, not a clinical decision tool.

## Launch instructions

**Starting URL:** [Open Allergy Passport sign-in](https://churcs4.github.io/Allergy-Passport/launch.html)

1. Select **Browse patients**.
2. In the SMART Health IT patient browser, choose one synthetic patient and submit the selection.
3. The app starts SMART authorization for that patient. Complete the sandbox authorization if prompted.
4. The browser returns to index.html. Confirm that the selected patient's identity and recorded allergy count appear.
5. Expand an allergy to review its category, reactions, severity, status, dates, notes, and source when those fields are present.
6. To demonstrate sharing, select **Share passport**, then **Create secure link**. The page displays a link and QR code.

The starting URL above is the GitHub Pages project URL. Make sure GitHub Pages publishes the version shown in the recording before submitting. The design branch itself is not the live Pages version until it is merged or separately published.

## Project files

| File | Purpose |
| --- | --- |
| index.html | OAuth redirect target, authorized Patient and AllergyIntolerance reads, allergy passport, optional history, and SMART Health Link creation. |
| launch.html | Patient selection interface and SMART standalone authorization start. |
| health.html | Static hosting check. |
| .nojekyll | Allows GitHub Pages to serve the root files as-is. |

## Requirement 1: Working app and clear purpose

The intended user is a patient who wants to review the allergy information already in their electronic health record and show or share it with someone, such as restaurant staff. The app presents the patient's identity and expandable allergy entries. It can create an encrypted SMART Health Link and QR code for sharing.

Compared with the original summary-style starter app, this version focuses its on-screen record on Patient identity and allergies. Allergy items expand to show recorded details, and the sharing bundle contains the patient name and allergy records rather than unrelated summary sections.

## Requirement 2: FHIR data retrieval and use

The app uses the SMART Health IT R4 sandbox. It reads these FHIR resources through the authorized SMART client:

- Patient: client.patient.read() gets the patient supplied in SMART launch context.
- AllergyIntolerance: AllergyIntolerance?patient=<client.patient.id>&_count=20 searches allergies for that authorized patient.
- On demand, AllergyIntolerance/{id}/_history requests older versions of one allergy resource.

The patient ID is taken from client.patient.id; it is not hardcoded in the allergy search. The app uses returned AllergyIntolerance fields for the substance, category, reaction manifestations, severity, status, dates, notes, recorder, and information source. It does not create or update FHIR resources.

The launch page also makes a read-only request to https://r4.smarthealthit.org/Patient/{id} to show the selected patient's name while sign-in starts. The authorized Patient read and allergy search after redirect are made through the SMART client and the issuer described below.

## Requirement 3: SMART workflow and settings

### Launch type and patient context

The app uses a standalone patient launch. The patient browser returns the chosen synthetic patient ID to launch.html. The page includes that ID in the SMART Health IT simulator launch options, so the authorized client receives that patient context.

### Server and SMART discovery

launch.html constructs the issuer URL in this form:

https://launch.smarthealthit.org/v/r4/sim/{encoded-launch-options}/fhir

The encoded options identify the R4 patient-standalone simulation and selected patient. The fhir-client library uses this issuer to discover the SMART authorization and token endpoints.

### Client ID, scopes, and redirect

- **Client ID:** my_web_app. It identifies this public browser app. It is not a client secret or an access token.
- **Scopes:** launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read
  - launch/patient requests patient launch context.
  - openid requests OpenID Connect sign-in.
  - fhirUser requests the SMART user's FHIR identity.
  - patient/Patient.read permits reading the selected Patient.
  - patient/AllergyIntolerance.read permits searching and reading that patient's allergy records.
- **Redirect URI:** index.html, resolved relative to the app's GitHub Pages URL. The sandbox returns the browser there after authorization.

The authorization server grants the access represented by its response; requested scopes should not be described as granted if the server does not grant them.

### Authorization and token flow

1. After the patient is selected, launch.html calls FHIR.oauth2.authorize(). The SMART client sends the browser to the sandbox authorization endpoint.
2. After authorization, the sandbox redirects to index.html with the authorization response.
3. index.html calls FHIR.oauth2.ready(). The fhir-client library completes the authorization-code/token steps as needed and returns an authorized client.
4. The app uses that client to read Patient and search AllergyIntolerance using the patient ID in the launch context.

The app has no client secret or backend. The public client ID is in source; access tokens are managed in the browser by the SMART client and are not committed to this repository.

## Requirement 4: Accurate and understandable information

- If a detail is absent from an allergy resource, the card displays **Not recorded**.
- If a successful allergy search returns no entries, the app says **No allergy information was found in your record**. It does not turn an empty result into “no known allergies.”
- If the FHIR request fails, the app displays an error instead of treating the failure as an empty result.
- The app displays category and status values from the source record. It does not infer a category from the substance name.
- Some synthetic sandbox records categorize environmental allergies as food allergies. The app displays the recorded category; this is a known data-quality limitation.
- recordedDate is presented as **First documented**. meta.lastUpdated is presented as **Record last updated**, not as a clinical review date.
- History is requested only when the patient opens the history control. If the sandbox does not support or return older versions, the app says history is unavailable. A missing history response does not mean the allergy never changed.
- recorder and asserter are shown when available; they do not necessarily identify a person who clinically verified the allergy.

## Requirement 5: Responsible development

The patient records come from a synthetic test sandbox; they are not real patient records. The app is read-only and does not create, update, or correct FHIR resources.

The repository contains no client secret, password, or access token. The SMART client ID is public by design. Do not place tokens or passwords in source code, screenshots, or the demo recording.

Limitations include sandbox data quality, optional or missing AllergyIntolerance details, server-dependent history support, and reference fields that may not resolve to a human-readable name. The app cannot verify clinical accuracy or replace discussion with a healthcare professional. It is not for emergency use.

## Requirement 6: Patient-facing “Kill the Clipboard” feature

This requirement applies because Allergy Passport is patient-facing and provides a SMART Health Link with a QR code.

The app creates a FHIR document bundle containing a minimal Patient resource with the patient's name and the patient's AllergyIntolerance records. It encrypts the bundle in the browser, uploads the encrypted content to the public SHL demo service, and displays a SMART Health Link through the viewer. A recipient can open the link or scan the QR code instead of asking the patient to manually re-enter the allergy details.

The link is intentionally shareable: anyone who receives the full link can access the encrypted content using its included decryption key. Share it only with intended recipients. The link contains the current Patient name and allergy records; it does not include the on-screen version-history snapshots.

## Demonstration recording checklist

The recording must show and explain requirements 1–5. Because this app includes patient-facing SMART Health Link sharing, also demonstrate requirement 6. Show the actual launch and FHIR code for requirement 3. Use synthetic data and keep patient access tokens and passwords out of the recording. The total recording must be no longer than 10 minutes.
