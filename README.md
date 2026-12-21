# SMART Patient App — Vascular Health Overview

## Project Overview

As a vascular sonographer, I wanted to make it easier for patients to review information about their blood vessel health before an appointment. A patient may remember having blood work but have trouble finding the latest result, its units or when it was measured. I built a patient-facing SMART on FHIR app that brings those details together and lets a patient share a summary for intake.

This is my HL7 Break the Code Fall 2026 FHIR App Builder Credential project. Use only fictional records in the SMART Health IT R4 sandbox.

## Live Application

- [Open the app on GitHub Pages](https://xqx1214.github.io/Smart-App/)
- [View the source on GitHub](https://github.com/xqx1214/Smart-App)

## Launch Instructions

1. Open https://xqx1214.github.io/Smart-App/ in a fresh browser tab with JavaScript and session storage enabled. **Health check** tests static hosting only.
2. Select **Sign in**. The root `launch.html` starts a standalone patient launch. The SMART Health IT R4 sandbox, public client ID and callback are already configured. No local installation, EHR launch, secret or manual launcher settings are required.
3. Select a fictional patient in the sandbox. Follow the patient sign-in prompts and authorize access if prompted. Sandbox screens can vary. Never enter real clinical information.
4. After the redirect, confirm that the patient's name appears under **Patient information**. Review height, the **Vascular Health Overview** and the four history cards. Some records have few results.
5. Scroll to **SMART Health Link**. When the summary is ready, choose **Create health link** once. The app encrypts and uploads a snapshot. Treat the resulting link and QR code as private.
6. Scan the QR with a phone camera or copy the complete viewer URL into a new tab. Follow the compatible viewer's prompts to open the International Patient Summary (IPS). Compare the patient and available sections with the dashboard. Close the viewer when finished.
7. Choose **Sign out** at the top of the dashboard. This clears browser session storage and returns to the start page. The sandbox may retain its own login session. Signing out does not withdraw a shared document.

## Requirement 1 — Working App and Clear Purpose

For a patient preparing for a vascular appointment, locating blood pressure, cholesterol, glucose history and tobacco history across separate reports can be difficult. I chose these measures because they relate to blood vessel health and can help patients prepare specific questions. Different measures may have been recorded on different dates.

I extended the course starter with a responsive dashboard, calculated age, dated measurements, a vascular overview, clinical history cards and clearer messages for incomplete records. The app combines those views with the instructor's document-sharing demonstration. Patients can review the chart and offer a snapshot to a recipient without retyping every medication or result. The app provides no diagnosis, risk score or treatment recommendation.

## Requirement 2 — FHIR Data Retrieval and Use

| R4 resource | Source | Role |
| --- | --- | --- |
| Patient | Sandbox read | Name, gender, birth date, age calculation and document subject |
| Observation | Sandbox search | Height, blood pressure, cholesterol, HbA1c and smoking status |
| Condition | Sandbox search | Medical problems, available clinical status and onset date |
| AllergyIntolerance | Sandbox search | Allergy and intolerance entries and available status |
| MedicationRequest | Sandbox search | Medication orders, status and date authored |
| Immunization | Sandbox search | Vaccine, status and administration date when supplied |
| Composition | Built locally | First document entry, with patient and section references |
| Bundle | Both | The server returns search result Bundles. The app builds a separate document Bundle for sharing. |

In `index.html`, `loadRecord()` reads the patient selected during authorization with `client.patient.read()` and checks the returned ID. Both `searchObservations()` and `retrieveHistory()` use `client.request()` with the authorized patient ID, for example `Condition?patient={id}`. The client follows all pages and returns flat arrays. The app checks the patient reference in `subject` or `patient` and deduplicates by resource ID within type.

The Observation query combines `patient` with comma-separated `http://loinc.org|code` alternatives. I checked these terms using the [NLM LOINC search service](https://clinicaltables.nlm.nih.gov/apidoc/loinc_items/v3/doc.html).

| Measure | LOINC codes used |
| --- | --- |
| Height | 8302-2 |
| Blood pressure | 85354-9 and 55284-4 panels, 8480-6 systolic and 8462-4 diastolic |
| HDL cholesterol | 2085-9 |
| LDL cholesterol | 13457-7 calculated, 18262-6 direct, 2089-1 general |
| Hemoglobin A1c | 4548-4 general, 17856-6 HPLC, 59261-8 IFCC standardized |
| Tobacco smoking status | 72166-2 |

Only final, amended or corrected Observations are eligible. For each measure, `showResults()` filters for a usable value before `newest()` ranks candidates by effective date/time, instant or period end/start. An issue date is a fallback labelled **Reported**. Dated results take priority. An undated result cannot establish recency.

`bloodPressureResult()` compares complete panels with unambiguous separate pairs. Separate measurements require the same precise timestamp and matching encounter and device references when present. A shared calendar date alone is insufficient. The dashboard shows the latest usable reading per measure. The snapshot retains the matching eligible Observations, including prior results, so its contents can be longer.

## Requirement 3 — SMART Workflow and Settings

The root `launch.html` uses the FHIR JavaScript client (`fhirclient` 3.0.1). The first launch option, `3`, selects patient standalone mode. The page encodes the options as base64url JSON and builds the default FHIR base URL (`iss`) as `https://launch.smarthealthit.org/v/r4/sim/{encoded-options}/fhir`. The patient is chosen during sign-in. No patient ID is hardcoded.

`FHIR.oauth2.authorize()` starts discovery at the server's `.well-known/smart-configuration` endpoint. The library can also use FHIR metadata for discovery. It obtains the authorization and token endpoints, saves launch state and redirects the browser. The public client ID `my_web_app` identifies the application. The relative redirect URI `index.html` resolves to `https://xqx1214.github.io/Smart-App/index.html`.

| Requested scope | Why it is requested |
| --- | --- |
| `launch/patient` | Obtain the selected patient context in a standalone launch |
| `openid` | Request OpenID Connect identity information |
| `fhirUser` | Request the signed-in user's FHIR identity alongside OpenID Connect. The dashboard uses the selected patient context. |
| `patient/Patient.read` | Read demographics |
| `patient/Observation.read` | Search measurements and smoking history |
| `patient/Condition.read` | Search medical problems |
| `patient/AllergyIntolerance.read` | Search allergies and intolerances |
| `patient/MedicationRequest.read` | Search medication orders |
| `patient/Immunization.read` | Search vaccinations |

After approval, the authorization server redirects to the callback with a short-lived authorization code and state. Inside `loadRecord()`, `FHIR.oauth2.ready()` uses the saved state to finish the exchange or restore a session. The library exchanges the code for an access token and patient context and attaches the bearer token to FHIR requests. The app checks the sandbox origin and `client.patient.id` before reading. Requested scopes describe what the app asks for. The server determines the actual grant and can deny a request. The dashboard reports read failures and blocks sharing after an incomplete search.

```mermaid
sequenceDiagram
    actor P as Patient
    participant A as Browser app and FHIR client
    participant F as Sandbox FHIR server
    participant S as Authorization server
    P->>A: Sign in via launch.html
    A->>F: Discover SMART configuration
    F-->>A: Authorization and token endpoints
    A->>S: Redirect with client ID, scopes, callback and state
    P->>S: Select sandbox patient and authorize
    S-->>A: Redirect to index.html with code and state
    A->>S: Exchange code during ready()
    S-->>A: Access token and patient context
    A->>F: Authorized patient read and searches
    F-->>A: Patient and search Bundles
    A-->>P: Display dashboard
```

## Requirement 4 — Accurate and Understandable Information

- The dashboard displays height, HDL, LDL and HbA1c to one decimal place and both blood pressure numbers as whole numbers. Rounding applies only to the display. The shared IPS retains the original FHIR measurement values.
- `readQuantity()` preserves the number, comparator and supplied unit or unit code. Different reporting methods may use different units. The app does no conversion. A missing unit stays blank.
- `smokingText()` reads a coded answer, recognizes common SNOMED CT codes and accepts a string or code fallback. Missing information displays **Not available**. Only an explicit recorded answer can indicate never smoking.
- An empty successful search means the available record did not supply a result. It cannot establish normal findings or the absence of allergies. A medication order does not confirm that a patient took the drug.
- A failed search produces a section error. Other independently loaded sections remain visible. Sign out and sign in again to retry. Records may be incomplete, outdated or restricted by permissions.

## Requirement 5 — Responsible Development

I used the course starter and instructor's IPS and SMART Health Link example as the foundation. AI assistance helped adapt the interface, implement FHIR processing, prepare documentation and run simulated browser tests. The libraries listed below handle the protocol, encryption and QR encoding.

This browser app is a public client because anyone can inspect its source. It cannot securely hold a client secret. Authentication occurs at the sandbox. The SMART client uses browser session storage for authorization state. Access tokens, passwords, generated links, management tokens and encryption keys must stay out of source control, screenshots, recordings and logs. Keep the browser and loaded scripts trusted. Avoid shared devices.

Only use synthetic sandbox data. The public demo host handles encrypted files and request metadata. The viewer receives access to the decryption key. Anyone who obtains the URL or QR can read the snapshot while it is available. Browser history, clipboard contents and photographs can expose it. The app provides no guaranteed retention period, automatic expiration or revocation. This educational project has no clinical validation, production security assessment, HIPAA compliance determination or formal IPS conformance certification.

## Requirement 6 — Kill the Clipboard

A patient can present one electronic snapshot to a recipient who would otherwise ask them to re-enter medications, allergies and recent results. The recipient still needs to check the information with the patient. The app does not write to a receiving chart.

1. **Retrieve.** `loadRecord()`, `searchObservations()` and `retrieveHistory()` collect patient-specific data through SMART.
2. **Assemble.** `ipsBundle()` creates a FHIR document Bundle with a Composition first, then the Patient and section resources. Smoking status goes in Social history and HbA1c in Results. `resolveReferences()` maps included resources to document UUIDs. Outside resources such as encounters may still require access to the source server.
3. **Encrypt.** `createHealthLink()` uses Web Crypto to generate a random 32-byte key. The `jose` library encrypts the JSON locally as compact JWE using direct key management and AES-256-GCM.
4. **Upload.** The browser requests a manifest from `https://api.vaxx.link/api/shl` and uses the returned management token to upload the encrypted file to the manifest's file endpoint. This token is separate from SMART authorization.
5. **Share.** The app encodes the manifest URL, key and label as a SMART Health Link in the fragment of a `viewer.tcpdev.org` URL. `drawQr()` uses QRCode.js to encode that same URL locally. The recipient opens the viewer, which requests the manifest and encrypted content and uses the key to decrypt the document. The link represents a snapshot. Later chart changes require a fresh retrieval and a new link.

```mermaid
sequenceDiagram
    participant F as Sandbox FHIR
    participant A as Patient browser
    participant H as api.vaxx.link
    participant V as Recipient viewer
    A->>F: Retrieve authorized resources
    F-->>A: Patient and search results
    A->>A: Assemble document and encrypt locally
    A->>H: Create manifest
    H-->>A: Manifest ID and management token
    A->>H: Upload encrypted document
    H-->>A: Upload confirmation
    A-->>V: Patient shares viewer URL or QR
    V->>H: Request manifest and encrypted content
    H-->>V: Return encrypted content via manifest
    V->>V: Decrypt with link key and display IPS
```

## Limitations and Future Improvements

The overview covers selected codes and value formats. Other codes, missing timestamps, ambiguous pressure pairs and unavailable external references can limit what appears. A recipient viewer may render sections differently. Public demo services and external libraries may be unavailable.

I would add a patient preview with section selection, recipient verification, tested expiration and revocation controls, and formal validation against an IPS implementation guide. A future vascular view could include dated ankle-brachial index measurements with side and source clearly identified.

## Technical Architecture

GitHub Pages serves static HTML, CSS and JavaScript. The project needs no application backend or build step.

| File | Responsibility |
| --- | --- |
| `index.html` | Home page, SMART callback, rendering, data processing, document assembly and sharing |
| `launch.html` | Standalone launch used by Sign in |
| `launch/launch.html` | Separate patient selection example outside the main sign-in path |
| `health.html` | Static hosting check |
| `prompts/observations-and-ui.md` | Earlier course prompt for results and interface work |
| `.nojekyll` | Serve static files without Jekyll processing |
| `.gitattributes` | Text file normalization |
| `README.md` | Reviewer guide and testing instructions |

jsDelivr serves `fhirclient` 3.0.1 for SMART and FHIR requests, `jose` 4.15.5 for JWE and `qrcodejs` 1.0.0 for QR generation. The browser supplies Web Crypto. SMART Health IT provides the simulated clinical system. The public SHL API and compatible viewer support the sharing demonstration.

## Testing

**Completed with simulated services.** Chromium ran the actual client libraries against intercepted SMART, FHIR and hosting responses with synthetic fixtures. Checks covered the authorization redirect and code exchange, demographics, paginated results, duplicate observations, wrong-patient and cancelled records, missing quantities, coded and text smoking status, pressure pairing, empty searches, denied requests, sign-out and upload failure followed by retry. The dashboard fit 320, 390 and 1280 CSS pixels without horizontal overflow. A QR image decoded at phone width matched the viewer URL. Decrypting the captured test upload produced a document with six sections, unique entry URLs and resolved test references. No uncaught page errors were observed in the passing runs.

**Live checks to repeat for this revision**

1. Follow Launch Instructions in a fresh session. Compare the selected patient's identity and results with the sandbox record. Check units and dates across different HbA1c methods if available.
2. Repeat with a patient who has sparse data. Confirm missing smoking and allergy information is explicit. In browser developer tools, block the Observation search and reload the session to check the error message and disabled sharing. Remove the block and sign in again.
3. Check narrow phone and desktop layouts, keyboard navigation and text zoom. Review all history cards and confirm medication orders are labelled.
4. Create a link using fictional data. Open it on a second device and check the summary, including Social history and Results when available. Test sign-out separately. Keep generated links and QR images out of public recordings.
5. I previously scanned a QR code on my iPhone and viewed the IPS before this vascular update. Repeat that end-to-end test with this version to verify live authorization, demo hosting and viewer compatibility.
