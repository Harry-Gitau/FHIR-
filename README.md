# AfyaLink

AfyaLink is a patient-facing [SMART on FHIR R4](https://hl7.org/fhir/smart-app-launch/) portal for viewing health measurements, radiology reports, imaging previews, and documents. It supports consent-based sharing of an encrypted, read-only snapshot through [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/).

**[Launch app](https://harry-gitau.github.io/FHIR-/)** · **[Health check](https://harry-gitau.github.io/FHIR-/health.html)**

> **Demonstration only.** Records are synthetic. The 16 CT preview slices are licensed, de-identified teaching images, not images of the fictional patient. The app is not clinically validated and must not be used with identifiable medical records.

## Features

- SMART patient sign-in and patient-scoped FHIR R4 reads.
- Recent results and historical charts (height, blood pressure, HDL, LDL).
- Searchable imaging examinations, linked radiology reports, PDFs, and image previews.
- Report viewing, downloading, and printing.
- Encrypted QR/link sharing of selected demo records.

## Try it

1. [Open AfyaLink](https://harry-gitau.github.io/FHIR-/) and select **Sign in to AfyaLink**.
2. In the SMART Health IT R4 sandbox, choose **Mr. Harrison Kihiti**, then **Login** and **Approve**.
3. Explore **Results**, **Imaging**, **Reports**, and **Share**. For the CT teaching series, select **View images**; the separate calibration report has a PDF.

The demo depends on records maintained by the public sandbox, which may change or disappear.

## Architecture

The site runs as static HTML/CSS/JavaScript on GitHub Pages, using `fhirclient@3.0.1` for SMART authorization. It reads authorized `Patient`, `Observation`, `DiagnosticReport`, `ImagingStudy`, `DocumentReference`, `Binary`, and linked `Media` resources. Searches are patient-scoped, and reports and imaging studies are matched by explicit references or identifiers.

- `index.html` — patient dashboard, reports, image viewer, and sharing.
- `launch.html` — SMART authorization and demo patient selection.
- `health.html` — static hosting check (not a FHIR or authentication test).

The app has no dedicated backend or database, makes no writes to the source FHIR server, and has no configured clinical PACS. The teaching CT viewer uses 16 rendered JPEG slices, not diagnostic DICOM decoding. External provider attachments and DICOMweb require separately authorized HTTPS endpoints and configuration in `index.html`.

## Local development

```sh
git clone https://github.com/Harry-Gitau/FHIR-.git
cd FHIR-
python -m http.server 8000 --bind 127.0.0.1
```

Open [http://localhost:8000/](http://localhost:8000/). The SMART sandbox requires an internet connection. For GitHub Pages, deploy the repository root from `main` under **Settings → Pages**.

## Privacy and limitations

- Sharing is restricted to approved synthetic-demo issuers. It uploads an encrypted snapshot to the public `api.vaxx.link` demo service; the decryption key is carried in the complete shared URL/QR code.
- **Anyone with the full link can access and save the snapshot.** Link expiration and revocation are not guaranteed; sign-out does not invalidate an existing link.
- Report and image availability depends on the source server and its permissions. The app does not interpret imaging, generate clinical findings, or verify clinical content.
- Original downloads remain on the recipient's device after sign-out. Production medical-data use would require a security/privacy review, controlled storage, access management, and validated integrations.

## CT image attribution

The demonstration uses 16 de-identified teaching slices from **PANCREAS_0051**, instances 81–96, of [Pancreas-CT, version 2](https://doi.org/10.7937/K9/TCIA.2016.tNB1kqBU), The Cancer Imaging Archive (Roth et al., 2016), licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). These are educational previews, not diagnostic images.

## References

[SMART App Launch](https://hl7.org/fhir/smart-app-launch/) · [FHIR R4](https://hl7.org/fhir/R4/) · [FHIR JavaScript Client](https://docs.smarthealthit.org/client-js/) · [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/) · [DICOMweb](https://www.dicomstandard.org/using/dicomweb)
