# AfyaLink

**Your health, connected.** AfyaLink is a patient portal that uses SMART on FHIR R4 to show measurements, radiology reports and images in one place. Patients can share a read-only snapshot by QR code. The app runs in the browser on GitHub Pages.

**[Open AfyaLink](https://harry-gitau.github.io/FHIR-/)** · [Health check](https://harry-gitau.github.io/FHIR-/health.html) · [Sharing and privacy](#sharing-and-privacy) · [Run locally](#run-locally)

> [!IMPORTANT]
> Avery is fictional. Her record includes synthetic test patterns and a separate teaching study using licensed, de-identified human images from TCIA. The images do not depict Avery. Sharing is limited to synthetic demonstrations and the specific licensed CT excerpt below. AfyaLink is an educational project and has not undergone clinical validation or a production privacy review.

## Try the demo as Avery

1. Open **[AfyaLink](https://harry-gitau.github.io/FHIR-/)** and choose **Sign in to AfyaLink**. If another record is already open, choose **Switch patient**.
2. In the SMART Health IT sandbox, select **Avery QRDemo-E936D462** in the Patient field. Choose **Login**, then **Approve**. Use the sandbox demonstration login only.
3. Choose **View 16 CT slices** on Avery’s profile. For the original two test patterns and the PDF, open the calibration study under **Imaging**.
4. To test sharing, read the [privacy notes](#sharing-and-privacy) before creating a link. Choose **Sign out** when finished.

**One login for all patients.** The Patient dropdown includes Avery, the CT demo and eight other sandbox records. Choose **Switch patient** to end the current app session and reopen the same list. The picker specifies the available choices. SMART authorization determines which record the app can read.

### View the 16-slice CT series

Select **Avery QRDemo-E936D462** and choose **View 16 CT slices**. The same study appears under **Imaging → Abdominal CT - 16 slices (TCIA teaching series)**. Use Next image or the arrow keys. The source credit is in View report. The original standalone CT demo is also available.

Under **Share**, each sandbox patient can create one QR for their own read-only dashboard. For Avery, leave **Avery’s record + 16 CT images** selected to include the teaching series alongside her results, calibration images, reports and PDF. You can also choose the synthetic record alone or the CT series alone. Changing the selection resets consent. The CT-only option uses the educational demo label and excludes Avery’s identity and measurements.

For the teaching series, AfyaLink verifies all 16 ordered JPEGs and the license file against the approved SHA-256 digest before uploading. The separate imaging demo shares just its demo name, study and credit with the images. The CT collection is compressed losslessly before encryption using JWE `zip=DEF`. Keep the source attribution with any redistributed copies.

Source: Roth H, Farag A, Turkbey EB, Lu L, Liu J, Summers RM (2016). [Data From Pancreas-CT, version 2](https://doi.org/10.7937/K9/TCIA.2016.tNB1kqBU), The Cancer Imaging Archive, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Case PANCREAS_0051, instances 81–96, rendered as vertically flipped 512 × 512 JPEGs at window center 50 and width 400. These previews are for education only.

### What to expect for Avery

| Section | Avery's demonstration record |
| --- | --- |
| Overview | Avery QRDemo-E936D462, female, born April 16, 1988. Age is calculated from the birth date. |
| Height | 168 cm |
| Blood pressure | 118/76 mmHg |
| HDL | 58 mg/dL |
| LDL | 102 mg/dL |
| Imaging | 16 abdominal CT teaching slices and a calibration phantom with two synthetic PNG test images |
| Reports | A demonstration conclusion, original text and a PDF |

These are reference values from the public sandbox. The data can change or disappear. The portal reads the record on sign-in and does not substitute sample results when a search is empty.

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

Sharing is enabled only for the exact approved sandbox issuers, including the shared picker. The CT demo also supports its original direct launch URL. The browser builds a FHIR R4 collection Bundle containing Patient, Observation and DocumentReference entries. It encrypts the collection as a compact JWE with a fresh AES-256-GCM key. The host receives ciphertext. The QR contains a viewer URL with the manifest URL and decryption key in the `#shlink:/` fragment. The recipient's browser fetches the encrypted file and decrypts it locally. Treat the entire URL as sensitive.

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

<details>
<summary>Expand the SMART launch flow, requested scopes and session handling</summary>


[launch.html](launch.html) loads fhirclient 3.0.1 and calls `FHIR.oauth2.authorize()` for the SMART Health IT R4 patient sandbox. Use trusted launcher URLs only, as a launcher can supply the issuer. The public client ID is `my_web_app`. Never put a client secret in a static site.

On return to [index.html](index.html), `FHIR.oauth2.ready()` completes the authorization code exchange. The library manages state and tokens in browser session storage and attaches the bearer token to FHIR requests. The app calls `client.patient.read()`, checks the returned ID and captures `client.patient.id` for searches and subject checks. The assigned patient comes from the SMART context, not an editable URL parameter.

| Scope | Purpose |
| --- | --- |
| `launch/patient` | Request a selected patient during standalone launch |
| `openid` | Request OpenID Connect identity |
| `fhirUser` | Request the signed-in user's FHIR identity |
| `patient/Patient.read` | Name, birth date and gender |
| `patient/Observation.read` | Recent measurements and explicitly linked report results |
| `patient/DiagnosticReport.read` | Radiology reports and study references |
| `patient/ImagingStudy.read` | Study, series and instance metadata |
| `patient/DocumentReference.read` | Radiology documents and attachment references |
| `patient/Binary.read` | Original authorized files referenced by those records |
| `patient/Media.read` | Patient images linked from DiagnosticReport.media |
| `patient/AllergyIntolerance.read` | Legacy allergy permission, unused |
| `patient/Condition.read` | Legacy problem permission, unused |
| `patient/MedicationRequest.read` | Legacy prescription permission, unused |
| `patient/Immunization.read` | Legacy immunization permission, unused |

The last four scopes remain for compatibility with the previous launch configuration. Review them before deployment. Scope grants depend on the authorization server. Other servers may restrict Binary and Endpoint separately. An Endpoint describes a service and is usually outside the patient compartment. The app requests no broad user or system permissions. A provider may need to authorize read access to specific Endpoint records or supply contained endpoints.

**Sign out** cancels pending work, releases object URLs, removes displayed data and clears this origin's session storage in the tab. It does not revoke server tokens, sign out of the provider, close independently opened tabs or remove downloaded files. Use an isolated origin when evaluating session storage behavior.

</details>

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

Cards use the most recent measurement time, falling back to the publication time. The portal displays the units supplied by the server. A chart requires numeric readings at distinct times with the same unit. Blood pressure has separate systolic and diastolic histories. Avery's single readings do not produce trend lines.

## Connecting images

Avery’s embedded test images work without these optional provider settings. No clinical PACS is configured on the published site.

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
3. Open the [health check](https://harry-gitau.github.io/FHIR-/health.html), then repeat the [Avery walkthrough](#try-the-demo-as-avery) from the site root. For a fork, substitute your own Pages address.
4. To change the ten demo choices, edit `demoPatients` in `launch.html` and update `ctPickerIssuer` in `index.html` to the exact generated sandbox URL. Verify that all ten patients appear and keep the demo tip in sync. Preserve the CT-specific issuer and file checks in `canShare()` and `ctSnapshot()`.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Avery is missing | Return to the site root and choose **Sign in to AfyaLink**. If Avery is missing from the shared Patient dropdown, verify that the synthetic record still exists on the public R4 server. |
| An old patient is still open | Choose **Switch patient** or **Sign out** before starting another session. |
| Sign-in expired or permissions were denied | Sign in again and review the requested permissions. A denied resource may require a server configuration change. |
| A report opens without an image | Check whether the record supplies image bytes, linked Media or an approved endpoint with accessible instances. |
| QR sharing is missing or fails | Check the issuer, consent, network access and completion of all three radiology searches. Missing file access or large attachments can prevent sharing. |
| A shared link fails to open | Check that the URL includes its entire fragment. If the host no longer serves the file, ask the sender for a new link. |

## Verification and limits

The published Avery walkthrough was checked in Chromium for sign-in, four result cards, two synthetic images, a report PDF and the sharing panel. A separate synthetic test exercised QR creation, scanning, decryption and viewing a report and image with the live demo host. Layout checks covered widths of 320, 375, 768 and 1280 pixels.

Simulated responses covered pagination, mismatched patient references, missing fields, empty searches, authorization errors and rendered WADO-RS images. Live clinical PACS integration, large-file hosting limits, retention guarantees and a formal accessibility audit remain unverified.

## Standards and references

[SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html) · [FHIR JavaScript client](https://docs.smarthealthit.org/client-js/) · [FHIR R4 Observation](https://hl7.org/fhir/R4/observation.html) · [DiagnosticReport](https://hl7.org/fhir/R4/diagnosticreport.html) · [ImagingStudy](https://hl7.org/fhir/R4/imagingstudy.html) · [DocumentReference](https://hl7.org/fhir/R4/documentreference.html) · [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
