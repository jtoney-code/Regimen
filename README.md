# Regimen 
*Your Health In Your Hands*

A patient-facing SMART on FHIR app that helps patients reconcile medications & improve health literacy. The patient signs in against the SMART Health IT R4 sandbox. The app additionally builds an International Patient Summary (IPS) from the patient's record and can create a SMART Health Link for their IPS.

- App: https://jtoney-code.github.io/Regimen/
- Repository: https://github.com/jtoney-code/Regimen

## Launch instructions 
| Item | Value |
| --- | --- |
| First URL to open | `https://jtoney-code.github.io/Regimen/` |
| Sandbox |  SMART Health IT R4 sandbox `(launch.smarthealthit.org)`. No launcher setup is needed: `launch.html` already contains the sandbox settings. |
| Launch mode | Patient standalone launch (sandbox launch type `3`) |
| Settings to enter | None. All configuration is public and already in `launch.html` (see Requirement 3). |

Steps:
1. Open the first URL above. The page shows **"Welcome to Regimen."** Select **Sign in**. The page should then show **"Starting patient sign-in…"** and redirects to the sandbox.
2. On **Patient Login**, choose any patient and select **Login**. The sandbox accepts any password for its demo users.
3. On **Authorize App Launch**, review the requested permissions and select **Approve.**
4. The browser returns to `index.html.` **Success:** the page titled **Regimen** shows in descending order:
  -  Patient banner (including patient name, date of birth & age)
  - Chart of patient's medications with drop-down menu allowing the patient to view charts of **All,** **Active,** or **Historical** medications
  - International Patient Summary (IPS) & buttons allowing for downloading IPS document and creating a SMART Health Link.
5. Try following a health education link: In the **Medications** chart, find & select a hyperlink located under a listed medication. This hyperlink should open a new tab to MedLinePlus educational material related to that specific medication or medication type.
6. Return to main **Regimen** page in original tab.
7. At the bottom of the record, select **Create SMART Health Link** and scan the QR code with a phone.

## Requirement 1: Working app & clear purpose
**Who the app is for:** 
Regimen is for patients managing numerous medications looking to reconcile their medications into one clear, consolidated view & learn more about their active & historical medications.

**What problem the app addresses:** 
The problem Regimen addresses is the issue of a patient not knowing which of their medications are active or historical & their recorded medications' purpose. More broadly, medication reconciliation addresses medication errors and gaps in communication, specifically omissions, duplications, dosing & timing mismatches, drug & condition interactions, outdated lists & confusion.

**What the user can do with the app:**
- Request & review their medications from disparate care settings (including dosage instructions, time period, status, intent/source, & refills allowed) in one consolidated chart. A drop-down menu allows the patient to view charts of **All,** **Active,** or **Historical** medications
  - Select a hyperlink located under a listed medication. This hyperlink should open a new tab to [MedLinePlus](https://medlineplus.gov/) educational material related to that specific medication / medication type.
- Request & review their **International Patient Summary (IPS)**, a portable summary of the health information available in the patient record. IPS includes problems, allergies & intolerances, medications, immunizations, and results & observations.
- Download JSON file of their IPS document to share
- Create a SMART Health Link QR Code to share IPS document

**What was added or improved beyond the starter app:**
The starter app was a patient standalone app showing the signed-in patient's demographics, observations & SMART Health Link. This version focuses primarily upon medication reconciliation, its main feature being a chart of **Medications** pulled from the patient record. **Health education links** were added in the **Medications** chart, where the patient can select a hyperlink located under a listed medication. This hyperlink opens a new tab to MedLinePlus educational material related to that specific medication / medication type. The **IPS** was also altered to a more user-friendly viewing where patients can open each category of interest ("Problem list," "Allergies & intolerances," etc.) individually instead of sorting through a wall of text.
The **UI** was altered to add a patient banner running across the top displaying patient name, date of birth, & age, a clinical blue background & font/layout changes. 

## Requirement 2: FHIR data retrieval & use
**Sandbox:** `https://launch.smarthealthit.org/v/r4/sim/…/fhir` (FHIR R4, synthetic data).

**FHIR resources the app requests:**
| FHIR Resource | Code that requests the data | How app uses the resource | 
| --- | --- | --- |
| Patient | `client.patient.read()` | Identifying the patient & displaying their information in the record header |
| MedicationStatement | `requestMedicationRecords(client, "MedicationStatement", patientId)` | Displays what medications patient is reported to be taking now, took in the past, or plans to take in the future, medication dosage instructions & the time period medication was or is being taken |
| MedicationRequest | `requestMedicationRecords(client, "MedicationRequest", patientId)` | Displays what medications were ordered for the patient, indicates medication status & type (`active,` `completed,` `on hold,` `cancelled,` `draft` / `proposal,` `plan,` `order`, etc.) |
| Medication | `patient/Medication.read` | Identifies drug via RxNorm, NDC or SNOMED CT code |
| Condition | `requestIPSRecords(client, "Condition", patientId)` | Displays patient's reported conditions in the IPS |
| AllergyIntolerance | `requestIPSRecords(client, "AllergyIntolerance", patientId)` | Displays patient's reported allergies, intolerances, or "no known allergy" in the IPS |
| Immunization | `requestIPSRecords(client, "Immunization", patientId)` | Displays patient's recorded vaccination event in IPS |
| Observation | `requestIPSRecords(client, "Observation", patientId)` | Displays patient's reported observations - measurements, assertions & findings - in the IPS |

**How the resources relate:** **Patient** resource identifies the patient whose information is being requested, so it applies to all other FHIR resources requested in the app. **Condition,** **AllergyIntolerance,** **Immunization,** & **Observation** are all resources included in the IPS to build a more complete patient profile, and **MedicationStatement** & **MedicationRequest** both inform IPS's "Medication" section, where all medications patient is reported to be taking now, took in the past, or plans to take in the future. 
As Regimen is a medication reconciliation app, **MedicationStatement** & **MedicationRequest** are important resources in determining which of the partient's medications are active or historical.

## Requirement 3: SMART workflow and settings
Library: SMART on FHIR JavaScript Client Library (fhirclient), version 3.0.1.
Loaded from jsDelivr in both `launch.html` and `index.html`
| Component | In this app |
| --- | --- |
| Launch type | **Standalone** started by the user opening `launch.html`. The sandbox launch type is `3` (patient standalone), encoded in the `launchOptions` list |
| FHIR server base URL `(iss)` | `sandboxISS`, built as `"https://launch.smarthealthit.org/v/r4/sim/{encoded launchOptions}/fhir"`. `authorize()` requests the discovery document `{iss}/.well-known/smart-configuration` to find the authorization and token endpoints |
| Client ID | `my_web_app` identifies client app to the authorization server. **Client ID** identifies which app is making the request - Regimen, a public app - while a **client secret** proves that a confidential app is who it claims to be. An **access token** actually grants permission to call the FHIR API. |
| Scopes | `openid fhirUser` returns an ID token naming the signed-in user. `patient/Patient.read`, `patient/AllergyIntolerance.read`, `patient/Condition.read`, `patient/MedicationRequest.read`, `patient/Immunization.read`, `patient/Observation.read`, `patient/MedicationStatement.read`, `patient/Medication.read` allow the patient to read specified resources in their Current Medication chart and IPS statement. Scopes are all read-only. FHIR server may grant fewer scopes than requested; app verifies scopes granted immediately after `FHIR.oauth.ready()` and before `loadRegimen()`. App displays a warning identifiying each missing permission, such as "patient/Observation.read was not granted" & can distinguish `HTTP 403` failures from other HTTP failures. |
| Redirect URI | Browser returns to `index.html` after authorization, resolved by the library to `https://jtoney-code.github.io/Regimen/index.html`. This URL must match the registered configuration so codes are only directed to the Regimen app. |
| Starting authorization `FHIR.oauth2.authorize()` | Authorization is started in `launch.html` calling `FHIR.oauth2.authorize({ clientId, scope, redirectUri, iss })`. The app supplies the FHIR server's `iss` & the SMART client (SMART on FHIR Javascript Client Library, or `fhirclient`) discovers the authorization endpoint & performs the browser redirect to `index.html`. |
| Completing authorization `FHIR.oauth2.ready()` | The return is handled in `index.html` using `FHIR.oauth2.ready()`. The app does not exchange the authorization for an access token, but delegates that OAuth work - including processing the response & obtaining or restoring access tokens - to the SMART client library. The app uses the resulting authentication `client` to make FHIR requests. |

## Requirement 4: Accurate and understandable information
Regimen intends to present information to its intended user accurately & understandably. Here is how the app reacts when information is missing or unavailable, and limitations in what the app displays:
- Empty searches show **Not available**; failed requests show **Could not retrieve**. Partial results remain visible with warnings. Loading, empty & error states are displayed as separate messages in "Recent results" section & each state tells the patient what is happening without making missing data look like a retrieval failure (**"Loading your observations..."**, **"The sandbox patient has no matching observations"**, **"Results could not be retrieved"**, etc.)
- App displays a warning identifying each missing scope permission, such as "patient/Observation.read was not granted" & can distinguish `HTTP 403` failures from other HTTP failures.
- The initial request still asks for up to 100 records per page, but Regimen now follows subsequent pages. If a later page fails, it preserves the records already retrieved and warns that the "**Results may be incomplete.**"

## Requirement 5: Responsible development
- **Synthetic data:** The app uses synthetic patients, as it connects to the SMART Health IT sandbox. The app in its current version should not be used with real patient data.
- **Secret protection:** The repository contains no passwords, tokens, or client secrets. Regimen is a static GitHub Pages application, so it cannot safely keep a traditional server-side secret hidden in its JavaScript. The app relies on the FHIR server's **authorization** system to control which patient information it can access. It does not embed a private OAuth client secret in the application, & the FHIR access token is managed through the SMART authorization session. In addition, the SMART Health Link generated by a patient selecting **Create SMART Health Link** is encrypted & its decryption key is generated in the browser and kept in the part of the link after `#`, which browsers do not send to servers. 
- **Limitations:**
  -  The app requests read-only resources, so cannot create, update or delete information.
  -  Sandbox & synthetic data only
  -  SMART Health Link uses the public demonstration server `api.vaxx.link` while a real deployment hosts its own encrypted files with passcode & expiry
  -  The purpose of the Regimen app is to be a medication reconciliation app, so accuracy of charted medications proves to be a challenge. For example, patients may not be taking medications charted as `active`.

## Requirement 6: "Kill and Clipboard" feature
The app allows the patient to view their **International Patient Summary**

`index.html` assembles the [International Patient Summary](https://hl7.org/fhir/uv/ips/) in the browser. **Create health link** encrypts that document and hosts it on the public [SHL demo API](https://api.vaxx.link), then builds a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) you can scan in the [viewer](https://viewer.tcpdev.org/).

## Files

| File | Purpose |
| --- | --- |
| `index.html` | App home and OAuth redirect target. Shows an International Patient Summary and can create a SMART Health Link. |
| `launch.html` | Patient standalone launch. Calls `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Publishing instructions and how to sign in. |

## Author
I'm Julia Toney, a Health Information Management graduate student at Southwestern Oklahoma State University. I created Regimen as a love letter to my grandma, Sandra, who raised me. My grandma passed away in October 2026 after a long battle with cancer & multiple health complications. Being in & out of healthcare settings the last year of her life made transitions of care essential for her well-being. I deeply appreciate her care team & all the health professionals who helped my grandma along the way. I hope through continuing to develop my health information interoperability skills through the HL7 Break the Code program I can simplify workflows for health professionals and encourage patients to be more confidently involved in their own care.

## Sources
References: [SMART App Launch](https://hl7.org/fhir/smart-app-launch/) · [FHIR R4](https://hl7.org/fhir/R4/) · [International Patient Summary](https://hl7.org/fhir/uv/ips/) · [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
