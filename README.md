# AfyaLink

AfyaLink is a patient portal for people who need to review measurements, radiology reports and images before an appointment. It uses SMART on FHIR R4 to read the selected patient’s record and lets the patient share an encrypted, read-only snapshot through a SMART Health Link.

**[Open AfyaLink](https://harry-gitau.github.io/FHIR-/)** · [Source code](https://github.com/Harry-Gitau/FHIR-) · [Project contributions](#project-contributions) · [SMART workflow](#sign-in-and-permissions) · [Sharing and privacy](#sharing-and-privacy) · [Run locally](#run-locally)

> [!IMPORTANT]
> Harrison is fictional. His record includes a calibration report and a separate teaching study using licensed, de-identified human images from TCIA. The images do not depict Harrison. Sharing is limited to synthetic demonstrations and the specific licensed CT excerpt below. AfyaLink is an educational project and has not undergone clinical validation or a production privacy review.

## Try the demo as Harrison

Use a current browser with JavaScript enabled and an internet connection. The deployed app starts a **standalone patient launch** using the [SMART Health IT sandbox](https://launch.smarthealthit.org/) in R4 mode. The patient picker and server settings are built in. No separate launcher setup, installation or personal healthcare credentials are required.

1. Open **[AfyaLink](https://harry-gitau.github.io/FHIR-/)** and choose **Sign in to AfyaLink**. If another record is already open, choose **Switch patient**.
2. In the SMART Health IT sandbox, select **Mr. Harrison Kihiti** in the Patient field. Choose **Login**, then **Approve**. Use the sandbox demonstration login only.
3. Confirm the name on the dashboard and compare **Recent results** with the [reference values](#what-to-expect-for-harrison). Harrison has one reading per measurement. A trend chart requires multiple comparable readings.
4. Under **Imaging**, open **View report** on the calibration card and choose **View PDF**. Close the report, then open **View images** on the separate abdominal CT study. Advance one slice, zoom and reset the view.
5. Under **Share**, review the available options. Creating a link uploads encrypted data to a public demo service. Review [sharing and privacy](#sharing-and-privacy) first. Choose **Sign out** when finished.

**Switch patient** ends the current app session and reopens the picker. The launcher lists up to nine configured records. The sandbox can remove records independently. The app uses the patient ID granted by SMART for each session.

### About the 16-slice CT series

The CT viewer opens 16 JPEG slices from a teaching collection. Use **Next image** or the arrow keys to move between slices. **View report** on the CT card contains the source credit. The calibration report and PDF belong to a different examination.

Under **Share**, each sandbox patient can create one QR for their own read-only dashboard. For Harrison, leave **Harrison’s record + 16 CT images** selected to include the teaching series alongside his results, reports and PDF. You can also choose the synthetic record alone or the CT series alone. Changing the selection resets consent. The CT-only option uses the educational demo label and excludes Harrison’s identity and measurements.

For the teaching series, AfyaLink verifies all 16 ordered JPEGs and the license file against the approved SHA-256 digest before uploading. The CT collection is compressed losslessly before encryption using JWE `zip=DEF`. Keep the source attribution with any redistributed copies.

Source: Roth H, Farag A, Turkbey EB, Lu L, Liu J, Summers RM (2016). [Data From Pancreas-CT, version 2](https://doi.org/10.7937/K9/TCIA.2016.tNB1kqBU), The Cancer Imaging Archive, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Case PANCREAS_0051, instances 81–96, rendered as vertically flipped 512 × 512 JPEGs at window center 50 and width 400. These previews are for education only.

### What to expect for Harrison

| Section | Harrison's demonstration record |
| --- | --- |
| Overview | Mr. Harrison Kihiti, male, born April 16, 1988. Age is calculated from the birth date. |
| Height | 168 cm |
| Blood pressure | 118/76 mmHg |
| HDL | 58 mg/dL |
| LDL | 102 mg/dL |
| Imaging | 16 abdominal CT teaching slices and a report-only calibration card |
| Reports | A demonstration conclusion, original text and a PDF |

These are reference values from the public sandbox. The data can change or disappear. The portal reads the record on sign-in and does not substitute sample results when a search is empty.

## Project contributions

The starter app launched SMART authorization and read the selected Patient resource. I retained that flow and extended the portal with the following features.

| Addition | Where to review the implementation |
| --- | --- |
| Recent results and historical charts | [Measurement selection and blood pressure pairing](https://github.com/Harry-Gitau/FHIR-/blob/main/index.html#L569-L610) and [trend charts](https://github.com/Harry-Gitau/FHIR-/blob/main/index.html#L391-L426) |
| Patient-specific searches | [Subject checks, authorized requests and pagination](https://github.com/Harry-Gitau/FHIR-/blob/main/index.html#L680-L718) |
| Radiology reports, PDF access and interactive image viewing | [Study and report matching](https://github.com/Harry-Gitau/FHIR-/blob/main/index.html#L823-L840) and [image retrieval](https://github.com/Harry-Gitau/FHIR-/blob/main/index.html#L1115-L1175) |
| Consent-based QR sharing | [Snapshot creation and encryption](https://github.com/Harry-Gitau/FHIR-/blob/main/index.html#L1496-L1546) and [link creation and recipient access](https://github.com/Harry-Gitau/FHIR-/blob/main/index.html#L1718-L1777) |
| Patient interface | Responsive layout, independent loading and error messages, and keyboard controls for imaging |

### Reviewer walkthrough

| Recording time | What to demonstrate |
| --- | --- |
| 0:00–1:00 | Explain the patient problem, then open the deployed portal. |
| 1:00–3:30 | Select Harrison, approve access, inspect results, open the PDF and CT viewer, then show the sharing choices. Keep QR codes and private links off camera. |
| 3:30–6:30 | Show the [launch configuration](https://github.com/Harry-Gitau/FHIR-/blob/main/launch.html#L51-L66), [callback and Patient read](https://github.com/Harry-Gitau/FHIR-/blob/main/index.html#L1321-L1348) and [blood pressure example](#from-fhir-json-to-a-blood-pressure-reading). |
| 6:30–7:30 | Recap the patient workflow and explain why matching the patient and measurement time matters. |

## Explore the portal

| Area | What you can do |
| --- | --- |
| **Overview** | Check the patient's name, initials, gender, birth date and age. Use the navigation to jump between sections. |
| **Results** | Read the latest values, units and dates. Expand a history to see a chart and dated values when comparable measurements exist. |
| **Imaging** | Search by exam name or modality, filter by X-ray, CT, MRI, ultrasound or other modalities, and sort newest or oldest first. Cards show available dates, status, body region, facility, series and image counts. |
| **Reports** | Open a report from an exam card or the newest-first report timeline. Review available indications, performers, interpreters, conclusions, linked results and original documents. |
| **Share** | Generate a SMART Health Link, copy its URL or save a QR image. A recipient can view the snapshot in AfyaLink without a SMART login. |
| **Print** | Print the dashboard without QR sharing controls. Use **Print report** for an individual report or **View PDF** to print the original PDF through the browser. |
| **Appearance** | Toggle dark mode with the moon or sun button. Navigation and cards adapt to phone, tablet and desktop widths. |

Identity loads first. Results, reports, studies and documents load independently. Missing values appear as **Not recorded**. Empty searches, denied access and failed requests have separate messages. A failed radiology search leaves the rest of the record visible.

### Image and document controls

- **View images** opens a dark canvas with available thumbnails, series selection, an image counter, zoom percentage, reset and full-screen controls. On wider screens, linked report details appear beside the image.
- Use **Left / Right** to change images, **+ / −** to zoom, and **Shift + arrow keys** or drag to pan a zoomed image. Press **Esc** to leave a dialog or full-screen mode.
- **View report** displays the provider's content. Use **View PDF** if inline viewing is unavailable, or **Download report** to save a supported file. Downloaded copies remain on the device after sign-out.
- Image and report availability are independent. A study can have a report and no retrievable images, or images without a linked report.

## Sharing and privacy

> [!WARNING]
> **Anyone with the complete link or QR code can read and save the snapshot.** The app does not guarantee expiration or provide a revoke button. **Hide and clear** removes the code from the screen. Signing out does not invalidate existing links. Do not upload identifiable or private medical records.

1. Wait for all sections to finish loading. Under **Share a SMART Health Link**, confirm the synthetic record or specifically licensed CT excerpt and agree to upload an encrypted copy to the public `api.vaxx.link` demo service.
2. Choose **Create QR code**, then **Copy link** or **Save QR code**. The QR image is generated in the browser.
3. Open the complete link in a separate browser or scan the QR with a phone. The read-only viewer displays an unverified snapshot. Later record changes require a new link.

The default snapshot covers one selected patient. Recipients can navigate the overview, results, trend charts, searchable imaging cards and report timeline without access to the sender’s account. Previously generated links remain unchanged. Create a new QR to include the updated view. If the encrypted file exceeds 1,000,000 characters, the app stops before upload instead of dropping images.

| Included in the snapshot | Excluded |
| --- | --- |
| Name, gender and birth date | SMART access tokens, login credentials and the live session |
| Latest displayed measurements and the dated values used for trend charts | Measurements outside the dashboard |
| All loaded exams, including those hidden by filters and the approved CT series where applicable | Access to external provider viewers |
| Available report details, linked results, supported text, PDFs and accessible images | Unsupported files and raw DICOM studies |

Sharing is enabled only for the exact approved sandbox issuers, including the shared picker. The browser builds a FHIR R4 collection Bundle containing Patient, Observation and DocumentReference entries. It encrypts the collection as a compact JWE with a fresh AES-256-GCM key. The host receives ciphertext. The QR contains a viewer URL with the manifest URL and decryption key in the `#shlink:/` fragment. The recipient's browser fetches the encrypted file and decrypts it locally. Treat the entire URL as sensitive.

The browser sends the encrypted file to the host over HTTPS. The decryption key stays in the URL fragment, which browsers omit from HTTP requests. The recipient’s browser uses that key to decrypt the file locally. Anyone who obtains the complete link can do the same. Encryption protects the file against disclosure and undetected changes, but it does not verify the recipient’s identity or establish who authored the clinical content.

---

## Architecture

```mermaid
flowchart TD
    P[Patient] -->|Open AfyaLink| G[GitHub Pages]
    G -->|Static HTML, CSS and JavaScript| A[Patient browser]
    A <-->|SMART sign-in and authorization| S[SMART Health IT sandbox]
    A <-->|Patient-scoped reads| F[FHIR R4 server]
    A -.->|Optional provider session| D[DICOMweb or PACS]
    A -->|Opt-in encrypted upload| H[api.vaxx.link]
    A -->|Link or QR with fragment key| R[Recipient browser]
    R <-->|Manifest and encrypted file| H
```

The portal uses vanilla JavaScript, inline CSS and SVG. It makes **read-only FHIR requests**. Creating a share sends an encrypted copy to a separate service and does not modify the source record. There is no application backend, database, package installation or build step.

| File | Responsibility |
| --- | --- |
| [index.html](index.html) | Landing page, OAuth callback, dashboard, image and report dialogs, sharing and recipient viewer |
| [launch.html](launch.html) | Selects the sandbox launch configuration and starts SMART authorization |
| [health.html](health.html) | Checks static hosting only. It does not test sign-in, FHIR searches or sharing. |
| [.nojekyll](.nojekyll) | Keeps GitHub Pages from processing the site with Jekyll |

The browser loads `fhirclient@3.0.1` and, for eligible sharing sessions, `qrcode-generator@1.4.4` from jsDelivr. The QR library uses an integrity check. Web Crypto handles encryption.

## Sign-in and permissions

The sandbox simulates patient sign-in. OAuth 2.0 authorizes the app to read permitted resources. AfyaLink does not collect passwords. The sandbox client ID `my_web_app` identifies the public browser client. A static app cannot keep a client secret confidential.
```mermaid
sequenceDiagram
    participant A as AfyaLink in the browser
    participant S as SMART authorization server
    participant F as FHIR R4 server
    A->>F: Discover SMART endpoints using the issuer
    F-->>A: Authorization and token endpoints
    A->>S: Request patient context and read scopes
    Note over S: User selects a patient and approves access
    S-->>A: Redirect to index.html with code and state
    A->>S: Exchange the temporary authorization code
    S-->>A: Access token and selected patient ID
    A->>F: Read Patient with the bearer token
    F-->>A: Patient JSON
    A->>F: Search for the selected patient's resources
    F-->>A: FHIR search Bundles
```


In [launch.html](https://github.com/Harry-Gitau/FHIR-/blob/main/launch.html#L32-L66), `sandboxIss` builds the simulator’s FHIR base URL from the R4 configuration and demo choices. This is the default issuer (`iss`). The encoded picker list is configuration, not a credential. The SMART JavaScript client uses discovery to locate authorization endpoints. `FHIR.oauth2.authorize()` redirects the browser to request access.

The relative `redirectUri` resolves to `https://harry-gitau.github.io/FHIR-/index.html`. A registered deployment must match the permitted callback URL. The library uses `state` to associate the callback with the original request. The temporary code is exchanged for an access token. Only send bearer tokens to the intended FHIR server.

On return to [index.html](index.html), `FHIR.oauth2.ready()` completes the authorization code exchange. The library manages state and tokens in browser session storage and attaches the bearer token to FHIR requests. The app calls `client.patient.read()`, checks the returned ID and captures `client.patient.id` for searches and subject checks. The assigned patient comes from the SMART context, not an editable URL parameter.

| Scope | Purpose |
| --- | --- |
| `launch/patient` | Request a selected patient during standalone launch |
| `patient/Patient.read` | Name, birth date and gender |
| `patient/Observation.read` | Recent measurements and explicitly linked report results |
| `patient/DiagnosticReport.read` | Radiology reports and study references |
| `patient/ImagingStudy.read` | Study, series and instance metadata |
| `patient/DocumentReference.read` | Radiology documents and attachment references |
| `patient/Binary.read` | Original authorized files referenced by those records |
| `patient/Media.read` | Patient images linked from DiagnosticReport.media |

The sandbox consent screen may display “Read all data about the selected patient.” AfyaLink requests only the scopes listed above. It uses the patient context and Patient resource for demographics and requests no wildcard or OpenID profile scopes. Scope grants depend on the authorization server. Other servers may restrict Binary and Endpoint separately. An Endpoint describes a service and is usually outside the patient compartment. The app requests no broad user or system permissions. A provider may need to authorize read access to specific Endpoint records or supply contained endpoints.

**Sign out** cancels pending work, releases object URLs, removes displayed data and clears this origin's session storage in the tab. It does not revoke server tokens, sign out of the provider, close independently opened tabs or remove downloaded files. Use an isolated origin when evaluating session storage behavior.

### From FHIR JSON to a blood pressure reading

For Harrison’s synthetic record, the following read-only sandbox examples show the [Patient](https://r4.smarthealthit.org/Patient/5224607?_format=json), [blood pressure Observation](https://r4.smarthealthit.org/Observation/5224609?_format=json) and [CT ImagingStudy](https://r4.smarthealthit.org/ImagingStudy/5224615?_format=json). These public links can expire when the sandbox resets. They illustrate the response format. AfyaLink itself uses the authorized SMART client.

1. `results()` calls `searchPatient("Observation", "patient", {code: codes.join(",")})`. The helper builds the query from `client.patient.id`. The `smart` variable holds the authorized client.
2. `smart.request()` returns a search Bundle. The app reads `entry[].resource`, checks `subject.reference` and examines each Observation’s LOINC coding.
3. In panel `85354-9`, the app reads `component[].valueQuantity` for systolic `8480-6` and diastolic `8462-4`. Harrison’s values produce **118/76 mmHg**.
4. If the panel is incomplete, the fallback checks the measurement times and units before combining separate readings. This reduces the risk of pairing results from different visits.

For a recording, show the Observation **Response** or **Preview** in the browser’s Network panel. Keep authorization headers, tokens, callback URLs and session storage out of view.

## How results and examinations are assembled

- The Observation search uses the authorized patient and six LOINC codes. A complete blood pressure panel takes priority. The fallback pairs separate readings only when their measurement times match.
- DiagnosticReport starts with `patient` and `category=RAD`. If unsupported or empty, a broader patient search checks category and type locally. ImagingStudy and DocumentReference use patient searches. Unsupported patient parameters can fall back to subject. Each search follows same-base Bundle next links and checks returned subjects. Missing or foreign subjects are omitted.
- Explicit imagingStudy references and matching identifier system/value pairs link studies. DocumentReference.context.related can connect a document to a report or study. Dates alone never establish a relationship. Unlinked records stay separate. Search, modality and date sorting run in the browser.
- Reports show supplied conclusions, coded conclusions, referenced Observation labels and values, and supported original files. Text is displayed literally. The app does not extract findings from PDFs, interpret images or infer missing clinical sections. Use Print report for the displayed summary and View PDF for printing the original. Downloads persist on your device.
- Binary files are read only by a local reference from the authorized record. The server must enforce the parent security context. The browser checks declared types and PDF, JPEG and PNG signatures. UTF-8 plain text is supported. External redirects are disabled for file fetches.


### Measurement mapping

| Display | LOINC | Source |
| --- | --- | --- |
| Height | `8302-2` | Observation quantity |
| Blood pressure | `85354-9` | Panel components `8480-6` for systolic and `8462-4` for diastolic, with separate readings as a fallback |
| HDL | `2085-9` | Observation quantity |
| LDL | `13457-7` | Observation quantity |

Cards use the most recent measurement time, falling back to the publication time. The portal displays the units supplied by the server. A chart requires numeric readings at distinct times with the same unit. Blood pressure has separate systolic and diastolic histories. Harrison's single readings do not produce trend lines.

## Connecting images

Harrison’s embedded CT slices work without these optional provider settings. No clinical PACS is configured on the published site.

<details>
<summary>Configure external attachments, viewer links and DICOMweb</summary>


ImagingStudy usually describes an exam without storing pixels. A picture archiving and communication system (PACS) stores the original DICOM instances. A DICOMweb service can render them as JPEGs. Inline PNG/JPEG files and authorized FHIR Binary images work without configuring an external server.

1. Obtain the provider's approved HTTPS service paths and confirm that the imaging system enforces patient access. Do not put passwords, tokens, query strings or patient identifiers in source control.
2. Edit the `trusted` object near the top of the radiology code in index.html. Its three arrays start empty. Add exact HTTPS bases without trailing slashes. Use `attachments` for approved file directories, `viewers` for provider viewer paths and `dicom` for exact WADO-RS service roots. Use dedicated, narrowly scoped paths. The app rejects URLs with credentials, query strings or fragments.
3. For provider viewer links, supply an approved attachment URL or a study-specific active Endpoint address. For WADO-RS, supply a study or series Endpoint reference with active status and a dicom-wado-rs connection type. The address must match a configured root. Supply an ImagingStudy identifier with system `urn:dicom:uid`, series UIDs and instance UIDs. The viewer requests one instance at a time with `Accept: image/jpeg` at `/studies/{studyUID}/series/{seriesUID}/instances/{instanceUID}/rendered`.
4. External fetches use the provider's own browser session. They never forward the FHIR bearer token or arbitrary Endpoint headers. Configure credentialed CORS for the exact Pages origin and allow GET. Cookie restrictions can prevent cross-site access. A separate audience-specific authorization integration is required for PACS servers that only accept their own bearer tokens. Use an approved provider viewer where appropriate.
5. Validate access with a test patient and verify denial for unrelated records. Missing endpoint access, missing instance lists, blocked CORS or unavailable files can leave only the report visible.

Raw DICOM, multiframe decoding, diagnostic window/level, QIDO instance discovery and query-based signed viewer links are outside this implementation. Future work could add provider-approved discovery and a validated DICOM decoder. Rendered JPEGs do not preserve the original diagnostic pixel range.

</details>

## Run locally

With Git and Python 3 installed, run the following commands.

```sh
git clone https://github.com/Harry-Gitau/FHIR-.git
cd FHIR-
python -m http.server 8000 --bind 127.0.0.1
```

Open [http://localhost:8000/](http://localhost:8000/) in a modern browser. Use a web server so the SMART redirect has a valid origin. Sandbox access requires an internet connection. Outside localhost, use HTTPS for Web Crypto and clipboard support. For a QR test on another device, use the published site because a localhost link points back to the scanning device.

## Deploy on GitHub Pages

1. Keep the HTML files and `.nojekyll` at the repository root on `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, **main** and **/(root)**. Save and wait for deployment.
3. Open the [health check](https://harry-gitau.github.io/FHIR-/health.html), then repeat the [Harrison walkthrough](#try-the-demo-as-harrison) from the site root. For a fork, substitute your own Pages address.
4. To change the nine demo choices, edit `demoPatients` in `launch.html` and update `ctPickerIssuer` in `index.html` to the exact generated sandbox URL. Verify that the expected patients appear and keep the demo tip in sync. Preserve the CT-specific issuer and file checks in `canShare()` and `ctDocument()`.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Harrison is missing | Return to the site root and choose **Sign in to AfyaLink**. If Harrison is missing from the shared Patient dropdown, verify that the synthetic record still exists on the public R4 server. |
| An old patient is still open | Choose **Switch patient** or **Sign out** before starting another session. |
| Sign-in expired or permissions were denied | Sign in again and review the requested permissions. A denied resource may require a server configuration change. |
| A report opens without an image | Check whether the record supplies image bytes, linked Media or an approved endpoint with accessible instances. |
| QR sharing is missing or fails | Check the issuer, consent, network access and completion of all three radiology searches. Missing file access or large attachments can prevent sharing. |
| A shared link fails to open | Check that the URL includes its entire fragment. If the host no longer serves the file, ask the sender for a new link. |

## Verification and limits

The public sandbox can reset without notice. Before recording, repeat the sign-in walkthrough and check Harrison’s name, four measurements, calibration PDF and CT image counter. The [health check](https://harry-gitau.github.io/FHIR-/health.html) confirms only that GitHub Pages responds.

The published Harrison walkthrough was checked in Chromium for sign-in, four result cards, the CT viewer, a report PDF and the sharing panel. A separate synthetic test exercised QR creation, scanning, decryption and viewing a report and image with the live demo host. Layout checks covered widths of 320, 375, 768 and 1280 pixels.

Simulated responses covered pagination, mismatched patient references, missing fields, empty searches, authorization errors and rendered WADO-RS images. Live clinical PACS integration, large-file hosting limits, retention guarantees and a formal accessibility audit remain unverified.

## Standards and references

[SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html) · [FHIR JavaScript client](https://docs.smarthealthit.org/client-js/) · [FHIR R4 Observation](https://hl7.org/fhir/R4/observation.html) · [DiagnosticReport](https://hl7.org/fhir/R4/diagnosticreport.html) · [ImagingStudy](https://hl7.org/fhir/R4/imagingstudy.html) · [DocumentReference](https://hl7.org/fhir/R4/documentreference.html) · [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
