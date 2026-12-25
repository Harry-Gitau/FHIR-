# SMART patient record

A static R4 patient portal for GitHub Pages. It shows patient identity, recent results and radiology examinations. All clinical operations are reads. There is no application server, database or build step.

```mermaid
flowchart LR
  P[Patient] -->|Open site| G[GitHub Pages]
  G -->|Static HTML and JS| A[App in the browser]
  A <-->|SMART authorization code flow| S[SMART authorization server]
  A <-->|Bearer token and R4 reads| F[FHIR R4 server]
  A <-->|Separate provider session| D[Authorized DICOMweb or PACS service]
```

GitHub Pages serves the app files. The browser requests clinical data directly from the configured services. Use synthetic patients in the public sandbox. This demonstration has not undergone a production privacy or compliance review.

## Sign-in and permissions

[launch.html](launch.html) loads fhirclient 3.0.1 and calls `FHIR.oauth2.authorize()` for the SMART Health IT R4 patient sandbox. Use trusted launcher URLs only, as a launcher can supply the issuer. The public client ID is not a password. Never put a client secret in a static site.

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

The last four scopes remain for compatibility with the previous launch configuration. Review them before deployment. The sandbox granted the five new resource scopes during testing. Other servers may restrict Binary and Endpoint separately. An Endpoint describes a service and is usually outside the patient compartment. The app requests no broad user or system permissions. A provider may need to authorize read access to specific Endpoint records or supply contained endpoints.

Sign out cancels pending work, releases object URLs, removes displayed data and clears this origin's session storage in the tab. It does not revoke server tokens, sign out of the provider, close independently opened tabs or remove downloaded files. Use an isolated origin for clinical deployments.

## How results and examinations are assembled

- Observation searches use the patient and LOINC codes 8302-2 (height), 2085-9 (HDL), 13457-7 (LDL) and 85354-9 (blood pressure). The panel supplies 8480-6 and 8462-4. Separate readings must have matching times. Results use effectiveDateTime then issued.
- DiagnosticReport starts with `patient` and `category=RAD`. If unsupported or empty, a broader patient search checks category and type locally. ImagingStudy and DocumentReference use patient searches. Unsupported patient parameters can fall back to subject. Each search follows same-base Bundle next links and checks returned subjects. Missing or foreign subjects are omitted.
- Explicit imagingStudy references and matching identifier system/value pairs link studies. DocumentReference.context.related can connect a document to a report or study. Dates alone never establish a relationship. Unlinked records stay separate. Search, modality and date sorting run in the browser.
- Reports show supplied conclusions, coded conclusions, referenced Observation labels and values, and supported original files. Text is displayed literally. The app does not extract findings from PDFs, interpret images or infer missing clinical sections. Use Print report for the displayed summary and View PDF for printing the original. Downloads persist on your device.
- Binary files are read only by a local reference from the authorized record. The server must enforce the parent security context. The browser checks declared types and PDF, JPEG and PNG signatures. UTF-8 plain text is supported. External redirects are disabled for file fetches.

## Connecting images

ImagingStudy usually describes an exam without storing pixels. A picture archiving and communication system (PACS) stores the original DICOM instances. A DICOMweb service can render them as JPEGs. Inline PNG/JPEG files and authorized FHIR Binary images work without configuring an external server.

1. Obtain the provider's approved HTTPS service paths and confirm that the imaging system enforces patient access. Do not put passwords, tokens, query strings or patient identifiers in source control.
2. Edit the `trusted` object near the top of the radiology code in index.html. Its three arrays start empty. Add exact HTTPS bases without trailing slashes. Use `attachments` for approved file directories, `viewers` for provider viewer paths and `dicom` for exact WADO-RS service roots. Use dedicated, narrowly scoped paths. The app rejects URLs with credentials, query strings or fragments.
3. For provider viewer links, supply an approved attachment URL or a study-specific active Endpoint address. For WADO-RS, supply a study or series Endpoint reference with active status and a dicom-wado-rs connection type. The address must match a configured root. Supply an ImagingStudy identifier with system `urn:dicom:uid`, series UIDs and instance UIDs. The viewer requests one instance at a time with `Accept: image/jpeg` at `/studies/{studyUID}/series/{seriesUID}/instances/{instanceUID}/rendered`.
4. External fetches use the provider's own browser session. They never forward the FHIR bearer token or arbitrary Endpoint headers. Configure credentialed CORS for the exact Pages origin and allow GET. Cookie restrictions can prevent cross-site access. A separate audience-specific authorization integration is required for PACS servers that only accept their own bearer tokens. Use an approved provider viewer where appropriate.
5. Validate access with a test patient and verify denial for unrelated records. Missing endpoint access, missing instance lists, blocked CORS or unavailable files can leave only the report visible.

The viewer supports drag, Shift plus arrows for pan, left/right navigation, plus/minus zoom, series selection and full screen with a viewport fallback. For patient review only. Raw DICOM, multiframe decoding, diagnostic window/level, QIDO instance discovery and query-based signed viewer links are outside this implementation. Future work could add provider-approved discovery and a validated DICOM decoder. Rendered JPEGs do not preserve the original diagnostic pixel range.

## Publish and verify

1. Review and merge the desired changes into the publishing branch. Keep index.html, launch.html, health.html and .nojekyll at the repository root.
2. In GitHub Settings → Pages choose **Deploy from a branch**, **main**, **/(root)** and save. Wait for the Pages deployment.
3. Open [Health check](https://harry-gitau.github.io/FHIR-/health.html) and [Sign in](https://harry-gitau.github.io/FHIR-/launch.html). Select a sandbox patient and approve the requested scopes. Confirm that identity appears before the remaining sections. Check another sandbox patient if no results are present.
4. For a record with images, open a report, check original text, test PDF viewing, navigate images and switch series. Sign out and verify that the record disappears. Check the signed-out links at the [site root](https://harry-gitau.github.io/FHIR-/).
5. Use isolated fixtures for paginated responses, missing subjects, unrelated patients, missing endpoints, unsupported files, expired sessions and authorization failures. Keep fixtures outside the published site.

A live sandbox test completed sign-in and returned successful searches with no matching examinations for the selected patient. Browser tests with synthetic responses exercised reports, Binary text, PDF, embedded images, Media and simulated WADO-RS JPEG retrieval. A live PACS image has not been verified.

[SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html) · [FHIR R4 ImagingStudy](https://hl7.org/fhir/R4/imagingstudy.html) · [FHIR R4 DiagnosticReport](https://hl7.org/fhir/R4/diagnosticreport.html)
