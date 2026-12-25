# SMART Patient App

A patient-facing SMART on FHIR app for GitHub Pages. The patient signs in against the SMART Health IT R4 sandbox. The app displays patient identity and recent height, blood pressure, HDL and LDL results.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | App home and OAuth redirect target. Shows the patient record.
| `launch.html` | Patient standalone launch. Calls `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Publishing instructions and how to sign in. |

## Publish and verify

1. Put these files, including `.nojekyll`, at the root of a GitHub project repository and push them to `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**. Save.
3. After deployment, open `launch.html` and sign in as a patient. The app opens `index.html` and shows identity followed by recent results.

| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://<owner>.github.io/<repo>/` |
| Health check | `https://<owner>.github.io/<repo>/health.html` |
| Patient sign-in | `https://<owner>.github.io/<repo>/launch.html` |

These URLs assume a project site with the default domain. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with the file paths directly under that root. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Patient sign-in

[launch.html](launch.html) calls `FHIR.oauth2.authorize()` for the [SMART R4 sandbox](https://launch.smarthealthit.org/). The public client ID `my_web_app` identifies the app. There is no client secret. The sandbox handles patient selection and sign-in. The library can use a launcher-supplied `iss`, so use trusted launch URLs.

The browser returns to [index.html](index.html). `FHIR.oauth2.ready()` restores the launch state and handles the authorization code exchange. The library manages tokens in browser session storage and attaches the access token as a Bearer credential to FHIR requests. Sign out clears this tab's session storage and returns home. It does not revoke server tokens or end the sandbox login.

The existing scope string includes `launch/patient openid fhirUser patient/Patient.read` and `patient/Observation.read`. It also requests legacy read permissions for AllergyIntolerance, Condition, MedicationRequest and Immunization. The record page does not use these additional permissions.

## Record requests

1. `client.patient.read()` loads the patient selected during authorization.
2. `client.request()` searches Observation by `client.patient.id` and six comma-separated LOINC codes across all result pages. Height (8302-2), HDL (2085-9) and LDL (13457-7) use valueQuantity. Blood pressure uses panel 85354-9 with components 8480-6 and 8462-4, falling back to separate readings with matching timestamps.
3. Results use effectiveDateTime, then issued. Missing quantities show “Not recorded”. A failed search leaves identity visible.

[SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html) · [FHIR client API](https://docs.smarthealthit.org/client-js/client.html)
