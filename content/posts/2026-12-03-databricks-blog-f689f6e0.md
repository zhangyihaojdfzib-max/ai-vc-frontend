---
title: Build end-to-end ML workflows with Genie Code
title_original: Build end-to-end ML workflows with Genie Code
date: '2026-12-03'
source: Databricks Blog
source_url: https://www.databricks.com/blog/build-end-end-ml-workflows-genie-code
author: ''
summary: '[翻译失败，原文如下]


  - Production ML requires more than model training. Teams must also manage features,
  deployment, automation and monitoring.

  - Genie Code h...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-04T03:02:50.820701'
---

[翻译失败，原文如下]

- Production ML requires more than model training. Teams must also manage features, deployment, automation and monitoring.
- Genie Code helps developers build ML workflows across Databricks, from data preparation and model tuning to serving and MLOps.
- Follow a loan default example from an initial notebook to a deployed, monitored workflow using Genie Code prompts.

Building a machine learning model is only one part of putting ML into production. Data scientists also need to engineer features, track experiments, deploy models, automate pipelines and monitor performance over time. Managing these interconnected workflows requires significant engineering effort, often across multiple tools.

Genie Code helps data scientists work across the ML lifecycle using natural language. With access to Databricks tools and workspace context, it can help developers explore data, build models, identify potential issues and set up the infrastructure needed to deploy and operate them. Instead of manually connecting every component, developers can guide Genie Code through the workflow, review its decisions and iterate as they go.

In this post, we'll demonstrate that process using a loan default prediction model. Starting with a raw dataset, we'll use Genie Code to move through three stages: crawl (build a working model), walk (improve and deploy it) and run (automate retraining and monitor model health). Along the way, you'll see Genie Code act as a design partner for modeling and architecture choices, not just a code generator.

## Why Genie Code for ML?

Genie Code brings AI-assisted development to the Databricks Platform, combining coding capabilities with an understanding of your organization's data and business context. Powered by Genie Ontology, it can use context from Unity Catalog and your workspace to understand what data means, how assets relate and what's already been built. This helps Genie Code make more informed recommendations based on your specific environment rather than generating code in isolation.

Genie Code also works across Databricks ML capabilities, including MLflow, Feature Store and Model Serving. This allows developers to build on their work as they move from experimentation to deployment and monitoring, rather than treating each stage as a separate project.

Throughout the process, data scientists stay in control. They can inspect generated code, validate decisions and refine the workflow as requirements evolve.

![](/images/posts/467d8609d796.png)

We'll do this with a crawl, walk, run progression:

- Crawl— Get from raw data to a working model. Use Genie Code to explore the dataset, identify potential leakage, engineer features, train models and track experiments with MLflow.
- Walk— Turn an experiment into a deployable ML solution. Add reusable Feature Views, tune model performance, generate explanations and deploy the model through Model Serving.
- Run— Automate and monitor the workflow. Use Genie Code to configure scheduled retraining, deployment workflows and monitoring, establishing the foundation for production MLOps.

## The dataset

We're using raw Lending Club loan data that ships with every Databricks workspace (insamples/databricks/datasets/lending-club-loan-stats). Lending Club is a consumer lending marketplace. We'll use its sample loan data to train a binary classifier that predicts whether a borrower will default. The dataset contains 145 columns, including information that could introduce target leakage if used without careful feature selection.

## Before you build: scout what already exists

Before writing a line of modeling code, it’s a good idea to take a second and survey what’s already in your workspace. Genie Code has access to Unity Catalog, your existing notebooks, and an entiregraph ontologyof trusted assets in the platform, which means it can tell you what's already been built for a problem like yours. A simple prompt like this is a great way to start:

I want to build a classifier to predict loan defaults. Are there existing features or tables I could reuse, any pipelines that already clean or augment lending data, or any registered models or notebooks that tackle a similar problem?

In larger-scale projects, taking the time to do this initial exploration can save days of work. Genie Code can surface Feature Views you can reuse instead of rebuilding, augmentation pipelines already running on similar data, and even models that already solve a comparable problem. For this walkthrough, we'll build the workflow from scratch rather than reuse existing assets, but checking what's already available is a useful first step when working with your own data.

## Crawl: From raw data to a working model

Genie Code prompt:

I have raw Lending Club loan data in/Volumes/samples/databricks/datasets/lending-club-loan-stats/. I want to build a binary classifier that predicts whether a borrower will default. Can you explore the data, engineer a proper label from the loan status field, clean up features that wouldn't be available at prediction time or are leaky, and then fit a few models to find the best one? Log everything to MLflow so I can compare runs. Useinsert_catalog_herefor any tables you write.

That's it. Don’t forget to insert your catalog. I’ll walk through what it produced. If you’d like to follow along with the code, I put all of the assets and prompts in a repohere.

### Label engineering and feature cleanup

The table below shows six loan statuses in the sample:

Status

Count

What it means

Current

122,469

Loan is active, outcome unknown

Fully Paid

5,660

Borrower repaid in full

In Grace Period

1,062

Payment due recently, could go either way

Late (31-120 days)

1,032

Seriously delinquent

Late (16-30 days)

Delinquent

Charged Off

Written off as a loss

If you just slap a classifier on all 130k rows, you're making a critical mistake: "Current" loans haven't been resolved yet. You don't know if they'll default, so they are effectively unlabeled data.

Genie Code caught this immediately. It excluded "Current" and "In Grace Period" loans (ambiguous), and then created a mapping for the remaining columns. This illustrates how Genie Code can apply problem-specific reasoning to label engineering rather than relying on predefined modeling steps.

It is worth pointing out that with loan data like this, you would normally split train and test by time so you don't leak the future into the past. Since this sample is a single quarter of originations, there isn't enough of a window for a temporal split to mean much, and we split randomly instead. Genie Code is great at surfacing insights like this and can flag trade-offs instead of blindly acting.

It made similarly reasonable decisions for the many potential features in front of it. Of the 145 original columns, Genie Code identified and removed:

- Post-origination payment data (total_pymnt,recoveries, last_pymnt_d, etc.) - These exist because payments were made. At application time, they wouldn't exist.
- Identifiers and unrelated text (id,member_id,url) - No predictive value for tabular ML.
- Hardship and settlement columns - Only populated after a loan goes bad. No better example of target leakage than these.
- Joint application fields - Mostly null for individual applications.

Domain reasoning like this helps distinguish a usable model from a misleading one. Genie Code helped identify modeling decisions that could have undermined the results before training began, including unresolved labels and target leakage.

### The pipeline approach

Genie Code built sklearn Pipelines with ColumnTransformer:

- Tree models getOrdinalEncoderfor categoricals (trees split on values, ordering doesn't matter)
- Linear models getOneHotEncoder+StandardScaler(linear models need the numeric separation)
- Null handling lives inside the pipeline viaSimpleImputer

### Results

We can trace everything Genie Code did in our conversation.

![](/images/posts/796374801922.gif)

[翻译失败，原文如下]

As with any AI-generated code, it's important to execute and validate the results. You can also ask Genie Code to explain its decisions or revise its approach. Here, Genie Code trained three models and logged their results to MLflow, including confusion matrices and ROC curves, following established Databricks development patterns.

![](/images/posts/5da5997d7ea6.png)

## Walk: Tune, explain, and deploy

We've trained three models in a single notebook. Next, we'll add the feature management, tuning, interpretability and serving capabilities needed to move toward deployment.

To get there, we need:

- Consistent transformations between training and inference (no train/serve skew)
- Proper hyperparameter tuning (to train a better model)
- Explainability (often required by regulators in financial services)
- A live endpoint that serves predictions over REST

### Prompt 1: Tune and explain the model

Working with Genie Code is an iterative process. For complex tasks, it often helps to break the work into smaller steps, review the output and refine your instructions. Here, we'll combine several tasks into one prompt to demonstrate the workflow:

I built a basic loan default classifier insrc/crawl/, but it needs to be production-quality. I want to split the next stage into three notebooks insrc/walk/:

1. Feature engineering: set up a Feature View so my training and inference transformations stay in sync.
2. Training: run a hyperparameter search over the best model type from crawl, log all trials to MLflow.
3. Interpretability: in a separate notebook, load the best model from MLflow and run SHAP to explain its predictions

Feature engineering: set up a Feature View so my training and inference transformations stay in sync.

Training: run a hyperparameter search over the best model type from crawl, log all trials to MLflow.

Interpretability: in a separate notebook, load the best model from MLflow and run SHAP to explain its predictions

Useyour_catalog_here.lending_club_walkfor any feature views.

### Feature Views: solving train/serve skew

A common production ML failure is a model that receives differently transformed data at inference time than it saw during training. You clean a column one way in your training notebook, a different way in your serving pipeline, and suddenly your model cannot understand its input data.

Genie Code solved this by wrapping all feature logic in a singlecompute_loan_features()function and writing the cleaned output to a Delta source table. It then registered each feature column in Unity Catalog (Databricks'ColumnSelectionpattern), keyed onloan_id. The registered feature definitions support governance and discoverability, whilecompute_loan_features()remains the source of truth for how the features are computed. Reusing these definitions across training and inference helps reduce the risk of training-serving skew. The benefit extends beyond this model: reusable, governed feature definitions help teams build on existing work rather than recreate feature logic for every project.

### Hyperparameter tuning: multiple trials for real improvement

![](/images/posts/2038ed0c3fcd.gif)

In the initial modeling stage, we used default hyperparameters, and Random Forest technically won in terms of AUC. But its recall was near zero, which is bad: it was barely flagging any defaults. Gradient boosting has far more headroom under proper tuning; that's the model we selected for further tuning. The model tuning notebook runs anOptunahyperparameter optimization study over theHistGradientBoostingClassifiersearch space: learning rate, max depth, regularization strength, leaf sizes. With our best model, we attain the following results.

Metric

Initial Random Forest

Tuned gradient boosting

Test AUC

0.7074

0.7212

Test Recall

0.0443

0.6215

Test F1

0.0831

0.4685

The tuned gradient boosting model improved AUC modestly, from 0.707 to 0.721. The larger gains were in recall and F1: recall increased from 4.4% to 62.2%, while F1 improved from 0.083 to 0.469 compared with the initial Random Forest baseline. These improvements came at the expense of some precision. The right trade-off for a lending model depends on the business costs of missed defaults and false positives.

While this is a vast improvement on our original attempt, this would be a great place to iterate further. Finding the best trade-off between false positive and false negative rates requires business judgment and is an area where talking to Genie Code about your goals can shine.

### SHAP: making the model explainable

A model that performs well isn't enough in regulated industries. Lending models must be explainable. The interpretability notebook loads the best model from MLflow and runsSHAP(SHapley Additive exPlanations) on a 1,000-row sample.

The SHAP analysis reveals which features the model relies on most. Interest rate, loan grade, and revolving utilization dominate the global importance. This makes intuitive sense: borrowers with high interest rates already got flagged as riskier by Lending Club's own underwriting. The waterfall plots for individual predictions show exactly how each feature pushed a specific loan toward or away from a default prediction.

![](/images/posts/6a89924160a2.png)

Much like the performance measures, plots get logged as artifacts on the same MLflow run as the model, keeping explanations and predictions together.

### Prompt 2: Deploy the model

With our tuned model and SHAP analysis in place, the next step is to deploy a Model Serving endpoint for real-time inference.

Register the best model from the walk experiment to Unity Catalog and stand up a Model Serving endpoint so I can hit it with REST calls. Put the deployment notebook insrc/walk/04_deployment. Also add a05_sample_inferencenotebook that loads the endpoint and tests running a sample of predictions on it.

### Deployment: from notebook to REST endpoint

The deployment notebook does three things:

1. Registers the best model to Unity Catalog (stablebox_catalog.lending_club_walk.loan_default_classifier v1)
2. Sets the champion alias so downstream consumers always get the right version
3. Creates aModel Servingendpoint that auto-scales to zero

![](/images/posts/a0f014c4d866.gif)

The endpoint was provisioned in under 10 minutes. Once ready, scoring a loan is your pick between an SDK call and a REST API call:

Model Serving handles the serving infrastructure, so developers can deploy models behind a REST API without manually provisioning compute. Endpoints can scale to accommodate changing inference demand.

The final notebook grabs 20 random loans from the source table, sends them to the live endpoint, and compares predictions to actual outcomes.

### Where we've gone so far

With two prompts, we generated five notebooks. Compared with the initial Random Forest baseline, the selected and tuned gradient boosting model increased recall from about 4% to 62%. It's explainable, versioned in Unity Catalog, and serving predictions over REST.

## Run: Automate retraining and monitor model health

Our model is now deployed and serving predictions, but operationalizing ML also requires maintaining its performance over time. Changes in data distributions and business conditions can affect model quality, making automated workflows and ongoing monitoring essential.

### Prompt 1: Automate it

I want to wrap the walk stage into aDeclarative Automation Bundle(DAB) so the whole pipeline runs as an automated Databricks job. Put the bundle config insrc/run/. The job should:

1. Run feature engineering first
2. Then training (depends on step 1)
3. Then deployment (depends on step 2)

Run feature engineering first

Then training (depends on step 1)

Then deployment (depends on step 2)

Also add a schedule so it retrains weekly. Useyour_catalog_here.lending_club_walkfor everything.

[翻译失败，原文如下]

Genie Code produced adatabricks.ymlthat connects the feature engineering, model training and deployment notebooks into an automated workflow with explicit dependencies:

The bundle also includes dev and prod targets, a weekly schedule (Monday at 6 AM), and email notifications on failure. Runningdatabricks bundle deploydeploys the workflow configuration and resources. The scheduled job orchestrates the existing feature engineering, training and deployment notebooks with defined dependencies and failure notifications. Instead of manually configuring the orchestration, we used Genie Code to build on the notebooks created during experimentation and make their execution repeatable.

One caveat is that this example is configured to retrain and redeploy every week without a model promotion gate. In a real pipeline, a better configuration would have a validation step that scores the new model on a held-out set and only promotes it if it beats the current champion. For something high-stakes like credit risk, a human approval step before it goes live is also warranted. There is nothing stopping us from working through this logic with Genie Code, though I exclude the steps for brevity.

### Prompt 2: Monitor it

Last piece: I need to know when this model goes stale. Build a monitoring dashboard in src/run/ that shows model health, including prediction distribution over time, drift metrics, and the latest accuracy against a holdout set.

I want to see when the input data shifts enough that I should retrain. It should be incorporated in the DAB.

### The inference log

When inference logging is enabled, inference tables can capture serving requests and responses with associated metadata. Actual outcomes, when available, must be supplied and joined separately to assess model accuracy. In this walkthrough, the monitoring notebook uses synthetic timestamps to simulate a week of inference traffic forData Quality Monitoring.

Changes in interest rates or the borrower population can cause data drift and may affect model performance. Monitoring helps identify changes that warrant investigation and potentially retraining.

![](/images/posts/661184c3e4a3.png)

## From prototype to an operational ML workflow

Let's recap what we did in this post:

Stage

Notebooks

What it delivered

Assets

Crawl

Label engineering, leakage removal, 3 trained models, MLflow tracking

https://github.com/mpkrass7/ml-crawl-walk-run-with-genie-code/blob/master/src/crawl/lending_club_crawl.py

Feature Views, Optuna tuning (14x recall), SHAP explanations, live REST endpoint

https://github.com/mpkrass7/ml-crawl-walk-run-with-genie-code/tree/master/src/walk

1 + DAB config

Automated weekly retraining, daily drift monitoring, alerting

https://github.com/mpkrass7/ml-crawl-walk-run-with-genie-code/tree/master/src/run

The walkthrough illustrates three practical benefits:

- Move from experimentation toward production without starting over.Build on the work you've already done as you add deployment, automation and monitoring.
- Spend less time connecting tools and workflows.Genie Code helps developers use integrated Databricks capabilities for feature management, experiment tracking, serving and MLOps.
- Keep control of important decisions.Genie Code can help identify issues and recommend approaches, while data scientists review outputs, validate assumptions and refine the workflow based on business requirements.

The result is a foundation for an operational ML system, built incrementally through natural-language prompts and developer review.

Explorethe companion repositoryto follow the walkthrough in your own Databricks workspace. You can also apply the same crawl, walk, run approach to your own dataset and use Genie Code to build out each stage of the ML lifecycle.

### How does Genie Code help with machine learning development?

Genie Code helps data scientists build and iterate on ML workflows using natural language. It can assist with data preparation, feature engineering, model training, evaluation and deployment using Databricks capabilities.

### Can Genie Code help build MLOps workflows?

Yes. Genie Code can help generate workflows for model registration, deployment, automated retraining and monitoring. In this walkthrough, it creates a Declarative Automation Bundle to orchestrate the ML pipeline and configure a recurring schedule.

### How does Genie Code work with MLflow?

Genie Code can generate code that uses MLflow to track experiments, compare model performance, log artifacts and register trained models. This makes it easier to manage the transition from experimentation to deployment.

### Can Genie Code help prevent training-serving skew?

Genie Code can help developers create reusable feature definitions using Databricks Feature Views. Sharing feature definitions across training and inference helps reduce the risk of inconsistencies between the data used to develop a model and the data used to generate predictions.

### Is the workflow in this tutorial ready for production?

The walkthrough demonstrates several important components of a production ML workflow, including model serving, automation and monitoring. Real-world deployments may also require additional validation, approval gates and governance controls, particularly for high-stakes applications.

Data Science and ML

---

> 本文由AI自动翻译，原文链接：[Build end-to-end ML workflows with Genie Code](https://www.databricks.com/blog/build-end-end-ml-workflows-genie-code)
> 
> 翻译时间：2026-12-04 03:02
