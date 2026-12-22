---
title: Insights Powered by Diagnostics
title_original: Insights Powered by Diagnostics
date: '2026-12-21'
source: Databricks Blog
source_url: https://www.databricks.com/blog/insights-powered-diagnostics
author: ''
summary: '[翻译失败，原文如下]


  - What it is: Microhuman.ai is a spin-off of KoHealth Labs and Valor Network. It
  links diagnostic data that''s usually stored separately (...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-22T08:18:41.739792'
---

[翻译失败，原文如下]

- What it is: Microhuman.ai is a spin-off of KoHealth Labs and Valor Network. It links diagnostic data that's usually stored separately (imaging, labs, pathology, medications) into curated, de-identified patient records over time, for pharma, health systems, federal programs and AI developers.
- How Databricks fits: The whole pilot runs on Databricks. Genie produced the analysis, Unity Catalog guards patient data with access controls and audit trails, and Pixels handles imaging. Data passes through governed layers and must clear 25 automated checks before release, and every shared copy can be traced to its recipient.
- Results and pitch: Of 1,000 patient records, 316 showed coronary calcium. 17% of those had no statin on record, and 54% had no other risk sign, so the CT scan was the only evidence of disease. Adding CT findings raised the share of patients flagged for heart review from 70.5% to 89.7%. Microhuman says the same setup scales to whole populations and offers focused micro-pilots, starting next with prostate and lung cancer.

Microhuman.ai is working to make better use of diagnostic information already generated in healthcare. Expert-curated data, combined with AI and clear clinical guardrails, couldhelp clinicians personalize therapy—including identifying when evidence supports lower doses of chemotherapy or other potent treatments.22 The aim is better care for each patient and, over time, a longer, healthier life.

Most diagnostic information is locked in radiology PACS, laboratory systems and unstructured reports, where it cannot easily be searched, linked or used. Microhuman.ai turns radiology, laboratory and pathology data into curated, specialist-validated, de-identified, longitudinal diagnostic datasets, with compliant de-identification and data licensing built in, for pharmaceutical organizations and CROs, large healthcare organizations, federal health programs and AI developers.

Microhuman brings together the diagnostic expertise of KoHealth Labs and Valor Network. Our cardiovascular micro-pilot with Databricks connects imaging, laboratory results, blood pressure measurements and medication records to identify clinical signals that are difficult to see in any one source. The goal isactionable diagnostic intelligencefor clinical care and pharmaceutical research.

## What separate records can miss

A chest CT obtained for a non-cardiac condition, like pneumonia, can reveal coronary calcium, a marker of coronary atherosclerosis.8 Laboratory results, blood pressure and treatment history may be recorded elsewhere. Connecting them gives the finding clinical context and helps the care team assess what needs review.

Microhuman brings together the full spectrum of diagnostic data, curated by experts, with the specialist clinician and data engineer in the loop.

Diagnostic context matters: laboratory methods and units vary, measurements change over time, and an active prescription differs from a discontinued medication.Cleaning and structuring the data requires clinical judgment, preserving those distinctions within alongitudinal patient record, with a focus on the vital diagnostic tests.9,10,11

## How Databricks helps turn data into results

Microhuman built the full micro-pilot workflow in Databricks, using it as the foundation rather than just a place to store data.Geniehelped generateSQL-backed result tables and visualizationsfor the team to inspect and refine.17Unity Catalogserved as the PHI boundary, with access controls, lineage and auditing;Pixelsmade imaging files and their metadata usable alongside clinical datasets.11,18 Databricks subject-matter experts worked alongside our team throughout, helping design the de-identification, pseudonymization and governance layers. Microhuman contributes the diagnostic definitions and clinical interpretation.

The architecture supports diagnosticdata fusion with pseudonymous patient linkage. Data moves through five layers before anyone uses it:

1. Landing.Raw files are stored exactly as received.
2. Bronze.Files are loaded into tables and organized by volume, catalog and data type.
3. Silver.Each source is flattened, cleaned and standardized.
4. Identity vault.In a restricted, admin-only zone, records are scoped and each patient is assigned an internal identity key.
5. Gold.Records are joined on those internal keys to build a longitudinal phenotype for each patient.

Attribute-based access control (ABAC) masks identifiers for internal users. When data leaves the boundary, each recipient receives its own pseudonymized, versioned product carrying recipient-specific tokens, but only after it passes a validation gate of 25 automated checks. Every released copy can be traced to its recipient.

![What separate records can miss](/images/posts/f66359451223.png)

Imaging adds evidence of disease. Linking it with laboratory trends, blood pressure and treatment history gives that finding clinical context.

## What the cardiovascular micro-pilot found

An exploratory review of1,000 patient recordsidentified316 records with documented coronary calcium (31.6% of the 1,000 records). Among those 316 patients,53 (16.8% of those with calcium) had no statin treatment identified in the available medication records. For172 patients (54.4% of those with calcium), the available measurements did not show elevated LDL cholesterol, diabetic-range blood glucose or systolic blood pressure of 130 mmHg or higher; imaging supplied evidence of coronary disease that was not apparent from those measurements alone.

These observations identify specific questions for clinical review. An absent medication entry calls for reconciliation of treatment history before drawing conclusions about treatment.

In the earlier comparison of candidates for cardiovascular review, adding CT chest findings to clinical, laboratory and medication records increased the proportion identified from70.5% to 89.7%of the assessed cohort, a19.2-percentage-point increase. This comparison is distinct from the 1,000-record observations above.

For a client, a Microhuman engagement delivers a focused question, a curated set of variables and a list of specific patients, each with the evidence behind the flag, ready for clinical review, outreach or trial screening.

![From incidental finding to informed care](/images/posts/147e65fba359.png)

## Why earlier review matters

Coronary artery disease affects aboutone in 20 U.S. adults aged 20 and older.1 The relevance extends to warfighters and Veterans: in 2023,47.4% of active-component service members with a recorded blood pressure measurementhad at least one high reading, underscoring the need to evaluate trends rather than treat a single reading as a diagnosis.2

VA also runs an existing low-dose CT lung cancer screening program.21 Those scans could support the same kind of opportunistic coronary calcium review used in our micro-pilot, helping track cardiovascular disease over time.

Stress, elevated blood pressure, LDL cholesterol, smoking and diabetes can contribute to cardiovascular risk; coronary calcium visible on CT provides evidence of atherosclerosis that can be considered alongside those factors.6,7,8

Connecting stress, vascular risk and coronary plaque.

![Stress, vascular risk and coronary plaque](/images/posts/8bac195b363a.png)

InNOTIFY-1, notifying patients and clinicians about coronary calcium increased statin prescribing at six months to51.2%, compared with 6.9%under usual care.12 InSPRINT, intensive blood pressure treatment reduced cardiovascular events by25% relative to standard treatmentin selected high-risk adults aged 50 or older without diabetes or prior stroke.13 These trials support the clinical rationale for appropriatelipid-lowering and antihypertensive care, with relevance across the heart, brain and kidneys.7,13

Recognizing shared risks across the heart, brain and kidneys supports earlier, individualized care.

## Putting diagnostic context into clinical workflow

[翻译失败，原文如下]

Rising imaging use and radiologist shortages increase the need to extract relevant information efficiently.14 Microhuman is designed to bring prior examinations, laboratory trends, medication history and clinical findings alongside the images and reports, giving radiologistsa clearer view of disease and treatment history at the point of interpretation. There is not a shortage of data, but the role of the clinician and radiologist is to synthesize this information, often in a compressed timeframe. The intended benefit is less repetitive chart review of potentially hundreds of data points and better coordination of the next step in care.

For complex conditions such asmetastatic cancer evaluation, connecting serial scans with histology, molecular findings, treatment dates and laboratory trends could help multidisciplinary teams assess disease progression and treatment options.

## Connecting diagnostic data to identify actionable clinical signals

Our micro-pilot also identified a minority of patients with clinical indications for statin therapy and documented statin intolerance. Linking those findings with imaging, laboratory trends and medication history can help identify unresolved cardiovascular risk and opportunities to discuss other treatment options.

The value is in connecting important siloed findings to identify clinically meaningful signals, prioritize treatment review and define patient populations for pharmaceutical research.

Medication entries within the pilot deferral group.

![Medications recorded in the pilot deferral group](/images/posts/78c38cddc2bb.png)

Intolerance to one statin or dose does not necessarily make all lipid-lowering options unsuitable. The broader application includesantihypertensive as well as lipid-lowering therapy. For selected medications, genomic findings can inform medication choice and dosing alongside treatment history and clinical findings.19,20

The next phase can examine which signals become apparent when sources are connected, whether thissaves clinician timeor shortens the path to an appropriate treatment decision, and how it could support fasterreturn to duty for our military. It will also explore howpharmaceutical organizationscan use patterns of intolerance and medication adherence to investigate unmet needs and inform new therapies.

## What Microhuman.ai delivers

Forhealth systems, government healthcare organizations and payors, connected diagnostic data can support population-level review of potential care gaps, strengthen clinical context and coordinate follow-up across care teams. Health systems can also turn existing diagnostic data into a new revenue stream through compliant, royalty-based data licensing.

Forpharmaceutical organizations and research institutions, Microhuman builds regulatory-grade, clinically contextualized datasets forpatient identification, treatment-barrier research, clinical trials and therapeutic development.

For AI developers, Microhuman provides curated, diagnostic data fusion with pseudonymous patient linkage: imaging, laboratory and EMR datasets for model training and validation, without PHI exposure.

Our next micro-pilots will exploreprostate cancer, lung cancer and more, connecting imaging, pathology, molecular and genomic findings with laboratory results and treatment histories. The same approach can extend to immunology, infectious diseases, diabetes, renal disease and other chronic conditions.

## Scalable, governed diagnostic intelligence

This limited micro-pilot surfaced actionable signals from a focused question and a small, curated set of variables. The same governed architecture, with identity resolved in the vault, clinical rules applied in Silver and Gold, and masking and validation enforced in Unity Catalog, can be rerun across much larger populations without losing that precision. Scale changes the number of patients, not the specificity of the output. Each phenotype stays traceable to the source study, report text, laboratory result and rule that produced it.

Microhuman.ai combines diagnostic expertise, data engineering and AI to create diagnostic intelligence.Databricks gives us a direct path from a 1,000-record micro-pilot to population-scale diagnostic intelligence.

## Activate your data value with Microhuman

Every Microhuman engagement starts the way this one did: one defined clinical or research question, the diagnostic data that answers it, and a governed, tokenized result your team can act on and securely share. If you are a pharmaceutical sponsor or CRO looking for trial cohorts, a health system or healthcare group with diagnostic data you cannot yet deploy, or a federal health program serving Veterans and service members, we would welcome a conversation about a focused micro-pilot, diagnostic data assessment and data value activation services for your environment.

Healthcare & Life Sciences

### Get the latest posts in your inbox

Subscribe to our blog and get the latest posts delivered to your inbox.

---

> 本文由AI自动翻译，原文链接：[Insights Powered by Diagnostics](https://www.databricks.com/blog/insights-powered-diagnostics)
> 
> 翻译时间：2026-12-22 08:18
