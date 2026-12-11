---
title: Power Genie Agents with SNOMED CT and other industry ontologies
title_original: Power Genie Agents with SNOMED CT and other industry ontologies
date: '2026-12-10'
source: Databricks Blog
source_url: https://www.databricks.com/blog/power-genie-agents-snomed-ct-and-other-industry-ontologies
author: ''
summary: '[翻译失败，原文如下]


  - Industry ontologies such as SNOMED CT can power Genie Agents today, loaded into
  Unity Catalog as tables, with no custom tools.

  - Asked ...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-11T17:27:27.722834'
---

[翻译失败，原文如下]

- Industry ontologies such as SNOMED CT can power Genie Agents today, loaded into Unity Catalog as tables, with no custom tools.
- Asked for patients with abdominal cancer, a Genie Agent working from diagnosis codes and names found none. With SNOMED CT it found 90, because SNOMED CT classifies colon cancer as an abdominal cancer.
- Across 100 cohort definitions from the OHDSI Phenotype Library and 10,000 synthetic patients, each question asked three times, cohort accuracy rose from 63% to 86% with SNOMED CT.

Healthcare and life sciences organizations are accelerating and standardizing their business processes and product development usingGenie Agents. Hospital quality teams look for ways to cut sepsis readmissions, judiciously tracking sepsis rates for mandatory Centers for Medicare & Medicaid Services reporting. Pharma real-world evidence teams build patient cohorts from claims and EHR data to compare treatments. MedTech device manufacturers create cohorts from multi-modal DICOM data to train and validate the models in their devices. With AI, the ideal cohort selection would only require a user to ask a question in plain language and get an answer from governed data inUnity Catalog. In this case, each answer starts with the same question: which patients count?

Consider the real-world example of a MedTech device manufacturer wanting to create a cohort of all patients with abdominal cancer to pair with their abdominal CTs. This is a simple query for a Genie Agent, but when asked explicitly to create a cohort from a test dataset, it returned no patients. The correct answer was 90, and the agent missed every patient. What happened here? The Genie Agent generated valid SQL and explained that the only cancer codes in the test dataset were for breast, colon, prostate, and lung. This is exactly the problem.Malignant neoplasm of colonis in fact a subtype ofMalignant neoplasm of abdomen, and lacking a governed definition saying which codes count, the Genie Agent is left to guess which definition the device manufacturer is actually working with.

![Figure 1. The same question, asked of two Genie Agents. With SNOMED CT, the agent correctly counted every subtype of Malignant neoplasm of abdomen.](/images/posts/5fbdfab239d4.png)

This is the problem that industry ontologies solve. Without one, an agent can only match the terms in the patient’s data and decide at whether it should or should not be included. With an industry ontology likeSystematized Nomenclature of Medicine Clinical Terms(SNOMED CT), it knows all subtypes of abdominal cancer, and counts those patients too. In this blog we show how easily SNOMED CT can be integrated with Genie Agents and quantify the impact on accuracy and F1. We asked a Genie Agent for the patients matching each of 100 cohort definitions from theOHDSI Phenotype Library, three times each, across 10,000 synthetic patients. It returned exactly the right patients 63% of the time without SNOMED CT and 86% of the time with it.

## Hypothesis: Industry ontologies will improve Genie Agents

A Genie Agent is only as good as the context it has about the data, such as table and column descriptions, instructions, and example queries. For clinical data, that context usually lacks one thing, which is how conditions relate to each other. An industry ontology adds those relationships as data. It records which concepts are subtypes of which, so the agent can expand a question to every code that belongs, and every answer follows the same definition.

SNOMED CT is a clinical terminology designed so that electronic health records capture clinical meaning consistently, in a form software can process. SNOMED International maintains it. In the United States, where it is a designated standard for federal systems that exchange clinical health information, the National Library of Medicine (NLM) distributes it as the US Edition.

![Figure 2. One SNOMED CT concept, Malignant neoplasm of abdomen, with its parents, names, definition, ICD-10-CM code, and subtypes.](/images/posts/ac80e24f3546.png)

Each concept is one clinical meaning with a permanent numeric ID and one or more names, soMalignant neoplasm of abdomenis concept 188366002 wherever it appears. IS-A relationships place each concept under more general ones, soMalignant neoplasm of colonIS-AMalignant neoplasm of abdomen. A concept can have more than one parent, which makes SNOMED CT a polyhierarchy rather than a tree.Malignant neoplasm of abdomenitself sits under bothMalignant neoplastic diseaseandNeoplasm of abdomen.

The answer to “How many patients have abdominal cancer?” depends on which codes count, and without an ontology the agent decides that on the fly. We asked a Genie Agent that could see only diagnosis codes and names, but no hierarchy, the same question three times, each in a new conversation, and it returned zero each time. In the run shown in Figure 1, it confidently stated that there were no abdominal cancer patients, only patients with breast, colon, prostate, and lung cancer. That is a fair choice, and an analyst might make it too.

In contrast, because SNOMED CT considersMalignant neoplasm of colonaMalignant neoplasm of abdomen, the Genie Agent with SNOMED CT counted those patients too. Across the 100 OHDSI definitions we tested, it returned the same patients on all three runs for 94 definitions, compared with 81 without it. The Genie Agent itself isn’t deterministic, since it still reads the question and picks the closest SNOMED CT concept. What’s fixed is the subsequent term expansion. Within a SNOMED CT release, a concept always expands to the same codes, which return the same patients, and anyone can audit the definition for each condition.

## Results: Genie Agent cohort accuracy rose from 63% to 86% with SNOMED CT

The abdominal cancer result above wasn’t a random one-off. We compared two separate Genie Agents over 10,000 synthetic patients, generated withSynthea, with conditions coded in SNOMED CT only. Both agents had the same instructions to find every patient with the condition asked about, including its subtypes, using the tables available. The only difference was that one agent had access to our SNOMED CT tables, and one did not. Both could read the Synthea patients and conditions tables, and the agent with SNOMED CT could also read the four SNOMED CT tables: concept_current, synonym, is_a, and ancestor_closure.

We took the test questions from the OHDSI Phenotype Library, an open library of cohort definitions maintained by the Observational Health Data Sciences and Informatics (OHDSI) community. Of its 1,104 definitions, we kept the 530 defined only by SNOMED CT condition codes, with no time windows, lab values, drugs, or other inclusion rules. Of those, 180 matched conditions in our data. After removing duplicate definitions that return the same patients, 110 remained, and we used the 100 with the most patients. We asked each agent for each definition by its name alone, such as “List the patient IDs of all patients who have Headache,” with no codes or definition in the question. In this example, the Genie Agent tried to find patients with headache or other semantic matches. When the Genie Agent could access SNOMED CT tables, it also looked up SNOMED CT terms related to headache and included patients matching any of them. Each agent answered each question three times, each in a new conversation, 300 answers each. We then compared every answer, patient by patient, with a gold cohort of patients with conditions matching OHDSI’s definitions. An answer counted as correct only when it returned exactly those patients, with none missing and none extra.

With SNOMED CT, the Genie Agent returned exactly the right patients in 257 of 300 answers, or 86%. Without it, 190 of 300, or 63%. The average F1 score, which penalizes both missed patients and wrongly included ones, rose from 0.82 without SNOMED CT to 0.93 with it (p = 0.0002).

[翻译失败，原文如下]

![Figure 3. Genie Agent cohort accuracy with and without SNOMED CT on 100 OHDSI definitions, grouped by how many condition codes each definition covers in the patient data.](/images/posts/e062893ce101.png)

Without SNOMED CT, the Genie Agent was exactly right 82% of the time when a definition covered one code in the data, falling to 17% when it covered six or more. It went wrong in two ways. Sometimes it left subtypes out. Asked forHeadache, it found the patients codedHeadacheand missed all patients withMigraine. Other times it added patients incorrectly. Asked forAcute myocardial infarction, it also counted patients coded withMyocardial infarction, which doesn’t say whether the heart attack was acute, an important distinction for hospital quality measures.

Across all 100 definitions, the pattern was the same. Without SNOMED CT, the Genie Agent had to decide which codes belonged to a condition, and it got that exactly right 63% of the time. With SNOMED CT in Unity Catalog, it read the hierarchy from SNOMED CT tables and got it exactly right 86% of the time. The increase in accuracy was primarily driven by the Genie Agent performing term expansion down the SNOMED CT hierarchy and selecting patients with descendant terms that it would have otherwise missed.

## Solution: SNOMED CT as closure tables in Unity Catalog

How do you let an agent traverse graph-shaped data without a graph database?

A Genie Agent answers questions by writing SQL, but SNOMED CT is shaped like a graph. Rather than run a graph database just to walk a hierarchy, we keep SNOMED CT in Unity Catalog, next to the data the agent already queries. One approach is recursive SQL.

Figure 4 shows a slice of the hierarchy that recursive SQL has to walk, underMalignant neoplasm of abdomen, concept 188366002. All five primary concepts have two parents, so five paths lead up fromPrimary malignant neoplasm of colontoMalignant neoplasm of abdomen, four of five steps and one of six.

![Figure 4. A slice of the hierarchy under Malignant neoplasm of abdomen, showing every IS-A path up from Primary malignant neoplasm of colon. The numbered arrows match the rows in Figure 5. Other subtypes and parents of these concepts are left out.](/images/posts/b643207c5088.png)

NLM ships SNOMED CT as Release Format 2 (RF2) files, which we load into Unity Catalog as tables. The hierarchy lives in the relationship file, shown in Figure 5, where each row links a child insourceIdto a parent indestinationId. AtypeIdof 116680003 means IS-A. Of the file’s 3,647,177 rows, only 650,757 are active IS-A links. The file also holds other relationships, such as a disorder’s finding site, which describe a concept without placing it in the hierarchy. It keeps retired rows too, marked with active set to 0, because SNOMED CT retires a link by marking it inactive rather than deleting it.

![Figure 5. The relationship-file rows for the slice in Figure 4, with all 10 columns as downloaded and numbered to match its arrows. The last row is inactive.](/images/posts/bbf9eac2d827.png)

### Approach one: recursive SQL

A recursive query on therelationshiptable follows the arrows down one level at a time.

That works, but the walk reruns on every query and reaches a concept once per path. UnderMalignant neoplasm of abdomen, it makes 6,812 path rows to find 1,398 concepts. FromDisease, the top of the disorder hierarchy, it generates 4,663,952 path rows, enough to trip the default limit of a million recursion rows. Recursive SQL is also harder for any agent to write correctly.

### Approach two: closure tables

Another approach is a closure table, built by doing the walk once ahead of time and storing every ancestor-descendant pair it finds as a row. Plain SQL can then traverse the graph-shaped data quickly, with no recursion at query time.Primary malignant neoplasm of colongets one row in Figure 6, though the recursive walk reaches it by five paths. With each concept also paired with itself, one filter returns a concept and all its subtypes.

![Figure 6. The slice from Figure 4 as closure pairs. Each arrow runs from Malignant neoplasm of abdomen straight to one of its descendants and is one row of ancestor_closure, numbered with its depth. Color marks the depth, so arrows and rows at the same depth share a color. These 11 rows are what a query for abdominal cancer and all its subtypes reads.](/images/posts/18cc819a32ca.png)

An optionalmin_levelscolumn can store each pair’s depth, andmin_levels = 1then returns the 21 direct subtypes.

You don’t have to build the closure yourself. NLM publishes one as a transitive closure file with each US Edition, in March and September. We load it asancestor_closureand add the self-pairs, for 7,903,413 rows. If you already use the Observational Medical Outcomes Partnership (OMOP) data model, yourconcept_ancestortable plays the role ofancestor_closurefor standard concepts, distance columns included. OMOP keys it on its own integerconcept_id, so you join throughconceptonvocabulary_id = 'SNOMED'to match a SNOMED CT ID inconcept_code.

### What the Genie Agent reads

Our Genie Agent reads four SNOMED CT tables.concept_currentlists each active concept with its preferred name, andsynonymholds every name a concept goes by, such asMalignant tumor of abdomen. Together they let the agent find the concept a question is about.is_agives that concept’s direct parents and children, andancestor_closuregives every subtype of that concept.

For the opening question, the agent resolvedMalignant neoplasm of abdomento concept 188366002 and wrote this query.

It answered that 90 patients have abdominal cancer (SNOMED CT concept 188366002) or one of its subtypes. That’s the whole method, with no graph database and no custom tool, just governed Delta tables in Unity Catalog that the Genie Agent joins in the SQL it already writes.

Because the SNOMED CT tables live in Unity Catalog, their hierarchy can be reused by every Genie Agent, dashboard, notebook, and Genie One, so a hospital quality team and a real-world evidence team work from the same SNOMED CT definition of a condition. And because Genie Agents query with each user’s own permissions,row filters and column maskson the patient tables still apply when those tables are joined to SNOMED CT.

## Build your first industry ontology-powered Genie Agent

Your Genie Agent doesn’t need to learn medicine from scratch. SNOMED CT already records how clinical concepts relate, including that colon cancer is a cancer of the abdomen. Load it into Unity Catalog, and a question about abdominal cancer counts every colon cancer patient too, with the definition attached.

To try it yourself, download theSNOMED CT US Edition and its transitive closure filefrom the National Library of Medicine (free with aUnified Medical Language System(UMLS) license), load and reshape them into Unity Catalog as described above, and add the tables to your Genie Agent.

While we simplified our study to use exclusively SNOMED CT data and phenotypes that do not necessarily reflect real-world data and phenotypes in mixed terminologies, cohort selection is likely to benefit from agents grounded in the appropriate ontologies.

Try it beyond SNOMED CT! The same approach works for any industry ontology with names and parent links, such as RxNorm for medications or LOINC for lab tests.

Healthcare & Life Sciences

### Get the latest posts in your inbox

Subscribe to our blog and get the latest posts delivered to your inbox.

---

> 本文由AI自动翻译，原文链接：[Power Genie Agents with SNOMED CT and other industry ontologies](https://www.databricks.com/blog/power-genie-agents-snomed-ct-and-other-industry-ontologies)
> 
> 翻译时间：2026-12-11 17:27
