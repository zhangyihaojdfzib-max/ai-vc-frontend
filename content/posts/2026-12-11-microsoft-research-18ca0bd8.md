---
title: 'Research Shaping the Future of AI: Microsoft at NeurIPS 2026 - Microsoft Research'
title_original: 'Research Shaping the Future of AI: Microsoft at NeurIPS 2026 - Microsoft
  Research'
date: '2026-12-11'
source: Microsoft Research
source_url: https://www.microsoft.com/en-us/research/blog/research-shaping-the-future-of-ai-microsoft-at-neurips-2026/
author: ''
summary: '[翻译失败，原文如下]


  #### At NeurIPS 2026, research from across Microsoft explores some of AI’s most
  consequential questions, from how intelligent systems per...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-11T17:27:05.697619'
---

[翻译失败，原文如下]

#### At NeurIPS 2026, research from across Microsoft explores some of AI’s most consequential questions, from how intelligent systems perceive and reason to how their performance can be evaluated reliably. Spanning foundational discoveries and practical advances, the work points toward AI that is more capable, efficient, and trustworthy, while illuminating the challenges that remain.

Microsoft’s ambition is to advance AI that can transform how people work, how businesses operate, and how governments serve their communities. With Microsoft services and products reaching billions of people worldwide, the company has an opportunity to bring advances in AI research to extraordinary scale, along with a responsibility to help make AI more capable, reliable, efficient, and trustworthy.

Research across Microsoft supports that ambition, bringing together scientists and engineers working on nearly every aspect of AI, from foundational questions about learning and reasoning to practical advances in intelligent systems. At the Conference on Neural Information Processing Systems (NeurIPS) 2026, Microsoft researchers and their collaborators have 175 accepted papers, including seven selected for oral presentation. Together, these contributions reflect the breadth of questions being pursued and the many approaches needed to advance the field.

For researchers, Microsoft offers the freedom to pursue ambitious ideas alongside interdisciplinary colleagues, backed by the infrastructure, products, and platforms to bring discoveries into practical use. That combination creates opportunities for inventions to move beyond the research setting and potentially reach billions of people around the world.

Below, we highlight the seven papers selected for oral presentation and what each one makes possible. You can explore every accepted paper, along with sessions and events, on theMicrosoft at NeurIPS 2026page.

Advancing AI sometimes requires questioning familiar assumptions, whether by enabling intelligent systems to navigate unfamiliar environments or helping models reason more precisely about visual information.

Yifei Dong, Fengyi Wu, Yilong Dai, Lingdong Kong, Guangyu Chen, Yetong Sha, Qiyu Hu, Feng Liu, Siyu Huang, Qi Dai, Zhi-Qi Cheng

People can follow an instruction like “go down the hall and stop at the second door” because they can picture the route before they take it. Giving AI agents that same ability is a central challenge for embodied AI, where systems must act in physical or simulated spaces.

This paper asks an agent to follow a written instruction using only a single view of its surroundings, with no image of the destination to guide it. The researchers built a benchmark of 39,016 navigation trajectories paired with 117,048 human-verified instructions, then tested two approaches. In one, the agent imagines future views and learns to act entirely within that imagined space. In the other, a single model predicts both what the agent will see and what it should do next.

The two approaches revealed complementary strengths: imagining future views produced more coherent paths, while the unified model adapted better to unfamiliar environments. The findings offer a way to study how language, visual prediction, and decision-making work together, an important step toward AI agents that can navigate unfamiliar surroundings without being shown their destination.

Kesen Zhao, Beier Zhu, Junbao Zhou, Xingyu Zhu, Zhongqi Yue, Hanwang Zhang

Ask someone what they see in a photograph, and they will point. AI models that reason about images have no such gesture. To refer to part of an image, they must translate its location into words or pick from a coarse grid of fixed patches. Both methods blur the details that matter. The grid approach often requires rebuilding parts of the model as well.

This work lets models reason about images using continuous numerical coordinates, so each step of their reasoning can mark the precise region it depends on. The change requires only minimal modification to the model and works with both standard fine-tuning and reinforcement learning.

Across three benchmarks and comparisons with 11 established methods, the approach improved both the precision with which models located objects and their answer accuracy, while also speeding up training. By allowing models to ground their reasoning in specific regions of an image, the work addresses a fundamental challenge in visual AI: connecting what a model concludes to the evidence it actually sees.

[翻译失败，原文如下]

- View all accepted papers under this theme:A Process-Level Evaluation of LLM Discovery AgentsAgent^2 RL-Bench: Can LLM Agents Engineer Agentic RL Post-Training?AgentLens: Revealing The Lucky Pass Problem in SWE-Agent EvaluationAI Agents Push Humans Out of the LoopAutoSaddler: Automatic Harness Optimization with Durable Updates from Agent Execution TracesBeyond Right and Wrong: Evaluating Second-order Social Reasoning in Large Language ModelsBigger Isn’t Better: Why the Indiscriminate Scaling of Foundation Models Can’t Solve BiologyBridging the Gap Between Latent and Explicit Reasoning with Looped TransformersCAIRN: Cross-Room 3D Scene Understanding with Topology-Aware Large Multimodal ModelsCMI-Trans: Cross Modal Inconsistency-aware Transport for HSI-LiDAR ClassificationCSBench: A Comprehensive Benchmark for Evaluating Project-Level System Construction in Computer ScienceDiffusion Models without Classifier-free GuidanceDocAtlas: Long-Document Understanding as Mutable-State InteractionDPIAgent: Divide, Protocol, Isolate for Agentic Reproduction Test GenerationDrugSAGE: Self-evolving Agent Experience for Efficient State-of-the-Art Drug DiscoveryECHO: Terminal Agents Learn World Models for FreeEnhancing Gaze Reasoning in Vision Foundation Models for Gaze FollowingMoGe-3: Fine-Detail Monocular Geometry Estimation with Self-Guided Sparse Volumetric RefinementFrontierOR: Benchmarking LLMs’ Capacity for Efficient Algorithm Design in Large-Scale OptimizationGenZ: Hybrid statistical-foundational models for knowledge discovery from real-valued multidimensional targetsHarbor Adapters and Harbor-Mix: Infrastructure and a Curated Meta-Dataset for Large-Scale Agentic EvaluationImagine3D-LLM: Teaching MLLMs to Imagine 3D Scenes Before AnsweringInterpreting Neural Combinatorial Optimization via Evolving Programmatic BottlenecksLanguage-Conditioned World Modeling for Visual NavigationLensVLM: Selective Context Expansion for Compressed Visual Representation of TextMeasuring and Mitigating the Distributional Gap Between Real and Simulated User BehaviorsMorphoHELM: A Comprehensive Benchmark for Evaluating Representations for Microscopy-Based Morphology AssaysMOSAIC: Scaling Long-Horizon Language Agents via Multi-Scale Adaptive Inference ControlMulti-Turn RL Makes Small Language Model Competitive for Optimization ModelingOpenWebRL: Demystifying Online Multi-turn Reinforcement Learning for Visual Web AgentsPredictive 4D Generation with Latent State MachinesR-GRec: Relation-Guided Generative Recommendation via Collaborative Graph SupervisionReinforcement World Model Learning for LLM-based AgentsRepoLaunch: Automating Build and Management of Code Repositories across Languages and PlatformsRethinking Reward Models for Multi-Domain Test-Time ScalingRL Excursions during Pre-training: How early is too early for on-policy learning?RoutingBench: Can Agentic Routing Analysis Scale to Production Datacenter Networks?StableAvatar: Ultra-Long Audio-Driven Avatar Video GenerationThe Era of Agentic Organization: Learning to Organize with Language ModelsThe Invisible Hand of Physics: When Video Diffusion Models Know More Than They ShowThe PokeAgent Challenge: Competitive and Long-Context Learning at ScaleViDiHand: The Surprising Effectiveness of Video Diffusion Models for Hand Motion ReconstructionTraining-free Spatially Grounded Geometric Shape EncodingTruthful Calibration Errors for Multi-Class PredictionWordEval: Evaluating Word-Native Operation Fidelity in Document EditingXL-SafetyBench: A Country-Grounded Cross-Cultural Benchmark for LLM Safety and Cultural Sensitivity

- A Process-Level Evaluation of LLM Discovery Agents
- Agent^2 RL-Bench: Can LLM Agents Engineer Agentic RL Post-Training?
- AgentLens: Revealing The Lucky Pass Problem in SWE-Agent Evaluation
- AI Agents Push Humans Out of the Loop
- AutoSaddler: Automatic Harness Optimization with Durable Updates from Agent Execution Traces
- Beyond Right and Wrong: Evaluating Second-order Social Reasoning in Large Language Models
- Bigger Isn’t Better: Why the Indiscriminate Scaling of Foundation Models Can’t Solve Biology
- Bridging the Gap Between Latent and Explicit Reasoning with Looped Transformers
- CAIRN: Cross-Room 3D Scene Understanding with Topology-Aware Large Multimodal Models
- CMI-Trans: Cross Modal Inconsistency-aware Transport for HSI-LiDAR Classification
- CSBench: A Comprehensive Benchmark for Evaluating Project-Level System Construction in Computer Science
- Diffusion Models without Classifier-free Guidance
- DocAtlas: Long-Document Understanding as Mutable-State Interaction
- DPIAgent: Divide, Protocol, Isolate for Agentic Reproduction Test Generation
- DrugSAGE: Self-evolving Agent Experience for Efficient State-of-the-Art Drug Discovery
- ECHO: Terminal Agents Learn World Models for Free
- Enhancing Gaze Reasoning in Vision Foundation Models for Gaze Following
- MoGe-3: Fine-Detail Monocular Geometry Estimation with Self-Guided Sparse Volumetric Refinement
- FrontierOR: Benchmarking LLMs’ Capacity for Efficient Algorithm Design in Large-Scale Optimization
- GenZ: Hybrid statistical-foundational models for knowledge discovery from real-valued multidimensional targets
- Harbor Adapters and Harbor-Mix: Infrastructure and a Curated Meta-Dataset for Large-Scale Agentic Evaluation
- Imagine3D-LLM: Teaching MLLMs to Imagine 3D Scenes Before Answering
- Interpreting Neural Combinatorial Optimization via Evolving Programmatic Bottlenecks
- Language-Conditioned World Modeling for Visual Navigation
- LensVLM: Selective Context Expansion for Compressed Visual Representation of Text
- Measuring and Mitigating the Distributional Gap Between Real and Simulated User Behaviors
- MorphoHELM: A Comprehensive Benchmark for Evaluating Representations for Microscopy-Based Morphology Assays
- MOSAIC: Scaling Long-Horizon Language Agents via Multi-Scale Adaptive Inference Control
- Multi-Turn RL Makes Small Language Model Competitive for Optimization Modeling
- OpenWebRL: Demystifying Online Multi-turn Reinforcement Learning for Visual Web Agents
- Predictive 4D Generation with Latent State Machines
- R-GRec: Relation-Guided Generative Recommendation via Collaborative Graph Supervision
- Reinforcement World Model Learning for LLM-based Agents
- RepoLaunch: Automating Build and Management of Code Repositories across Languages and Platforms
- Rethinking Reward Models for Multi-Domain Test-Time Scaling
- RL Excursions during Pre-training: How early is too early for on-policy learning?
- RoutingBench: Can Agentic Routing Analysis Scale to Production Datacenter Networks?
- StableAvatar: Ultra-Long Audio-Driven Avatar Video Generation
- The Era of Agentic Organization: Learning to Organize with Language Models
- The Invisible Hand of Physics: When Video Diffusion Models Know More Than They Show
- The PokeAgent Challenge: Competitive and Long-Context Learning at Scale
- ViDiHand: The Surprising Effectiveness of Video Diffusion Models for Hand Motion Reconstruction
- Training-free Spatially Grounded Geometric Shape Encoding
- Truthful Calibration Errors for Multi-Class Prediction
- WordEval: Evaluating Word-Native Operation Fidelity in Document Editing
- XL-SafetyBench: A Country-Grounded Cross-Cultural Benchmark for LLM Safety and Cultural Sensitivity

As AI moves into consequential settings such as hiring, research into how evaluation choices affect conclusions about fairness underscores the need for more rigorous assessments.

Nicole Meister, Hannah Cha, Mohammed Alsobay, Alexandra Chouldechova, Alex Dow, Hanna Wallach, Jennifer Wortman Vaughan, Carlos Guestrin, Tatsunori Hashimoto, Solon Barocas

Before an AI system is trusted with a consequential task, such as screening job applicants, someone must test whether it treats people fairly. This paper shows how much the results of those tests depend on choices that can seem minor.

[翻译失败，原文如下]

The researchers reviewed 40 studies of gender and racial bias in generative AI-based resume screening. Although the studies asked essentially the same question and relied on the same fundamental method, they reached vastly different conclusions. To understand why, the team ran 762 experiments that swapped the evaluation design choices made in each of these papers, such as the names on a resume or the model being tested. A different choice changed the conclusion between 38% and 81% of the time.

The variation was not entirely random. In some settings, the researchers could predict the outcomes of experiments they had not yet conducted, suggesting that evaluation results follow patterns that more rigorous methods could account for. The findings underscore a critical challenge for AI used in consequential decisions: assessments of fairness must be reliable enough that seemingly minor testing choices do not determine whether a system is judged fair.

- View all accepted papers under this theme:AdShot: Benchmarking Multimodal Large Language Models for Video Advertisement ClippingAutomated Hypothesis Discovery for Characterizing Annotation DisagreementConsumer Search and Social Learning in Agentic MarketsCost Efficient Fairness Audit Under Partial FeedbackExploring Advertising Manipulation in Diffusion Image GenerationfxBench: Evaluating and Understanding Formula Suggestions in SpreadsheetsGroupMemBench: Benchmarking LLM Agent Memory in Multi-Party ConversationsLearning Where and What to Restore for Composite Image RestorationMedmarks: A Comprehensive Open-Source LLM Benchmark Suite for Medical TasksPopulation-Aligned Persona Generation for LLM-based Social SimulationProgress-Aware Distillation for Mitigating Stagnation in Small Language Model AgentsReinforcing VLAs in Task-Agnostic World ModelsSLOPE: Optimistic Potential Landscape Shaping for Model-based Reinforcement LearningStatistical Estimation of Adversarial Risk in Large Language Models under Best-of-N SamplingSynthetic Tasks for Training AutoResearchUniSteer: Unified Noise Steering for Efficient Human-Guided VLA AdaptationVLMGuard: Bootstrapping Malicious Prompt Detectors from Unlabeled Vision-Language Prompts in the WildWorking with AI: Measuring the Applicability of Generative AI to OccupationsXL-DocBench: Benchmarking Evidence-Grounded Extra-Long Document Understanding

- AdShot: Benchmarking Multimodal Large Language Models for Video Advertisement Clipping
- Automated Hypothesis Discovery for Characterizing Annotation Disagreement
- Consumer Search and Social Learning in Agentic Markets
- Cost Efficient Fairness Audit Under Partial Feedback
- Exploring Advertising Manipulation in Diffusion Image Generation
- fxBench: Evaluating and Understanding Formula Suggestions in Spreadsheets
- GroupMemBench: Benchmarking LLM Agent Memory in Multi-Party Conversations
- Learning Where and What to Restore for Composite Image Restoration
- Medmarks: A Comprehensive Open-Source LLM Benchmark Suite for Medical Tasks
- Population-Aligned Persona Generation for LLM-based Social Simulation
- Progress-Aware Distillation for Mitigating Stagnation in Small Language Model Agents
- Reinforcing VLAs in Task-Agnostic World Models
- SLOPE: Optimistic Potential Landscape Shaping for Model-based Reinforcement Learning
- Statistical Estimation of Adversarial Risk in Large Language Models under Best-of-N Sampling
- Synthetic Tasks for Training AutoResearch
- UniSteer: Unified Noise Steering for Efficient Human-Guided VLA Adaptation
- VLMGuard: Bootstrapping Malicious Prompt Detectors from Unlabeled Vision-Language Prompts in the Wild
- Working with AI: Measuring the Applicability of Generative AI to Occupations
- XL-DocBench: Benchmarking Evidence-Grounded Extra-Long Document Understanding

Fundamental research is developing new mathematical and computational approaches that offer stronger guarantees for 3D alignment and better predictions of rare, extreme events from limited data.

Daniel Barath, Keisuke Tateno, Marc Pollefeys, Federico Tombari

Many systems that reconstruct the 3D world must first work out how a set of cameras, scanners, or images are rotated relative to one another. The measurements they rely on are noisy, and some are simply wrong. Existing methods can often find a good answer, but they cannot prove it is the best one.

This paper presents the first algorithm that can certify it has found the globally optimal solution to this alignment problem, even when many measurements are outliers. On every problem the researchers tested, it finished with that proof, typically within a few seconds, and it stayed accurate at outlier rates where other methods failed.

The method was tested across settings as different as photo-based 3D reconstruction, lidar scans from self-driving datasets, and cryo-electron microscopy, which scientists use to determine the structure of proteins. By making it possible to verify that an alignment is the best achievable solution, even when some measurements are wrong, the method offers a more reliable foundation for reconstructing 3D scenes and interpreting scientific images.

The code is publicly available:https://github.com/danini/optimal-angular-synchronization(opens in new tab)

Isabella Thiel, Juan M. Bello-Rivas, Yannis Kevrekidis, Themis Sapsis

Rare, extreme events in chaotic systems are difficult to learn from short trajectories. They often arise from brief periods when small disturbances can grow rapidly. A machine learning model trained from limited data may reproduce the typical evolution accurately while missing the local dynamics that generate extreme events.

This work uses an ensemble of runs from a computationally inexpensive but imperfect simulator to probe those dynamics. During training, the runs are nudged toward a reference trajectory. The way these runs spread apart reveals which disturbances grow, without requiring us to change the underlying simulator. In a simplified model of ocean and atmospheric flow, this signal substantially improved long-run rare-event statistics. Averaged over high thresholds, the conditioned model captured how often events occurred and how much of the domain they covered better than a baseline trained on 20 times more high-resolution data.

The result shows that the physics of instability is not merely an explanation after the fact. It can guide a model toward the dynamics that generate extremes, even when high-resolution data is scarce.

The significance is that a model can capture a system’s everyday behavior while missing the rare events that may have the greatest consequences. By identifying the instabilities that produce those events, the approach could help researchers better estimate how often extreme conditions arise and how widely they spread, even when detailed training data is scarce. Although demonstrated in a simplified model, the work offers a promising direction for studying extreme behavior in complex physical systems.

[翻译失败，原文如下]

- View all accepted papers under this theme:A Cross-Interaction Neural Architecture for Submodular FunctionsActive Corpus Selection for Training Subgraph Retrievers Using OOD QueriesAgentic-imodels: Evolving agentic interpretability tools via autoresearchAI Construct Lexis: A Network of Constructs and Measurement Instruments Used in AI EvaluationAI Evaluation Should Require Standardized Item-Level Data ReleasesAn Efficient Geometric Characterization of Robust Fair LearningBeyond Hard Negatives: Grounded Positive Supervision for Compositional CLIPCalibration without Ground TruthCAPO: A Primal-Dual Framework for Constraint-Aware Prompt OptimizationSAI++: Cascaded Sparse Autoencoders Learn Multi-Level Visual Concepts in Multimodal LLMsCIPHERGRID Benchmark: From Multimodal Rule Inference to Sequential ActionCoherence Mechanisms for Provable Self-ImprovementComplLLM: Fine-tuning LLMs to Discover Complementary Signals for Decision-makingConditional Evaluation of Language Models with Cheap Auxiliary SignalsCoTrek: Toward Scalable On-Policy Distillation for Long Chain-of-Thought ReasoningDeformGen: Dynamics-Based Topology Augmentation for Deformable Manipulation Policy LearningDEFT: Disentanglement-Enhanced Fine-Tuning for EEG Foundation ModelsDialectics of Alignment: Harnessing Unsafe Knowledge for Dynamic Safety RoutingEmpathyChat: Structured Cognitive Reasoning in Empathetic Spoken DialogueEvalAwareBench: A Benchmark for Measuring Evaluation Awareness in Frontier Language ModelsFirefly: Illuminating Verified Real-world Tool Call Data GenerationFrom Patches to Trajectories: Privileged Process Supervision for Software-Engineering AgentsFrom Raw Experience to Skill Consumption: A Systematic Study of Model-Generated Agent SkillsGenAI Evaluation Results are Largely Artifacts of Evaluation Design Choices: Evidence from Audit Studies of Resume ScreeningGeneralizing Test-time Compute-optimal Scaling as an Optimizable GraphGet a GRIP, this will be a long TRIP: A Quantifiable Long-Range Framework for Verifying Over-squashingGroup-Graph Policy Optimization for Long-Horizon Agentic Reinforcement LearningGUI-Libra: Data-Efficient Post-Training for Reliable Reasoning-and-Acting in Native GUI AgentsHoloCode: A Code-Centric Multi-Agent Framework for Image-to-3D Scene Generationinterwhen: A Generalizable Framework for Steering Reasoning Models with Test-time VerificationIntrinsic Muon: Spectral Optimization on Riemannian Matrix ManifoldsIs Text All You Need? Text as a Universal Information Bottleneck for Speech LLMsJailbreak susceptibility prediction and mitigation via the behavioral geometry of modelsJump Start Your Policy Learning with Lessons from 145,000 Training RunsKnowing When to Ask: Segment-Level Credit Assignment for LLM Tool UseLanguage Model Goal Selection Differs from Humans’ in a Self-Directed Learning TaskLatent-Lens: Visual Perception in Small Language Models Through Latent CommunicationLOFT: Low-Rank Orthogonal Fine-Tuning via Task-Aware Support SelectionLogit-Conditioned Diffusion Decoding for Frozen Discrete-Token VLMsMining Logic under Uncertainty: Probabilistic Soft Logic with Energy-Based Inference for Chain-of-Thought VerificationNo One Knows the State-of-the-Art in Geospatial Foundation ModelsOATS: Online Data Augmentation for Time Series Foundation ModelsPolyMind: Exploring Width Scaling for Reflective Reasoning in Language AgentsPractical Estimation of the Bayes Optimal Fairness-Accuracy Tradeoff with Soft LabelsPreDiff: Sequential Recommendation by Denoising Preference DistributionsPretext Reasoning: Scaling the Building Blocks of Interleaved Multimodal ReasoningQuery-Limited Community Recovery in Stochastic Block ModelsQUEST: Q-Learning for Uncertainty-Guided Efficient Search TeamsReinforce Adjoint Matching: Scaling RL Post-Training of Diffusion and Flow ModelsReject, Resample, Repeat: Understanding Parallel Reasoning in Language Model InferenceScaling Reasoning Efficiently via Relaxed On-Policy DistillationRethinking Knowledge Distillation for Diffusion Language ModelsRethinking Language Model Scaling under Transferable Hypersphere OptimizationRethinking Vector Field Learning for Generative SegmentationReToken: One Token to Improve Vision-Language Models for Visual RetrievalRustMizan: A Compilable, Contamination-Aware Benchmarking Framework for Rust VulnerabilitiesScaling Reward Modeling without Human SupervisionSCOPE-RL: Stable and Quantitative Control of Policy Entropy in RL Post-TrainingScreenSearch: Uncertainty-Aware OS ExplorationSecuring AI Agents with Information-Flow ControlWhen Novices Teach Better: Skill-Level Effects in Behavioral CloningSkillGen: Verified Inference-Time Agent Skill SynthesisSkillOpt: Executive Strategy for Self-Evolving Agent SkillsSSD: Shell-Guided Spherical Diffusion for Molecular Geometry GenerationSTAR-Math: Multi-Agent Mathematical Reasoning under Persistent Meta-Strategic SupervisionStepwise Penalization for Length-Efficient Chain-of-Thought ReasoningSwift Sampling: Selecting Temporal Surprises via Taylor SeriesSynthetic Web: Benchmarking Language Agents under Adversarial Search RankingTaskGround: Structured Executable Task Inference for Full-Scene Household ReasoningTest-Time Learning with an Evolving LibraryTest-time scaling of diffusions with flow mapsThe FACTS Leaderboard: A Comprehensive Benchmark for Large Language Model FactualityThinking with Images as Continuous Policy: Numerical Visual Chain-of-ThoughtTo trust or not to trust: Attention-based Trust Management for LLM Multi-Agent SystemsTreemapMix: Dirichlet-Controlled Multi-Image Augmentation for Probability and Ordinal SupervisionTrust Region Policy DistillationUnderstanding Layer Patching in Model Size InterpolationVermeer: Autoregressive generative modeling of microscopy predicts protein localizationVeruSAGE-Bench: A Benchmark Suite for Rust System VerificationVideo Models Can Reason with Verifiable RewardsWhat MLLMs Learn about When they Learn about Multimodal ReasoningWhen Does Interaction Help? Representational Tradeoffs in Value-Based Imitation LearningWhen Does Subspace Direction Matter for LoRA? Regime Analysis of the Magnitude Principle in Few-Shot AdaptationWhy Latent Actions Fail, and How to Prevent It

[翻译失败，原文如下]

- A Cross-Interaction Neural Architecture for Submodular Functions
- Active Corpus Selection for Training Subgraph Retrievers Using OOD Queries
- Agentic-imodels: Evolving agentic interpretability tools via autoresearch
- AI Construct Lexis: A Network of Constructs and Measurement Instruments Used in AI Evaluation
- AI Evaluation Should Require Standardized Item-Level Data Releases
- An Efficient Geometric Characterization of Robust Fair Learning
- Beyond Hard Negatives: Grounded Positive Supervision for Compositional CLIP
- Calibration without Ground Truth
- CAPO: A Primal-Dual Framework for Constraint-Aware Prompt Optimization
- SAI++: Cascaded Sparse Autoencoders Learn Multi-Level Visual Concepts in Multimodal LLMs
- CIPHERGRID Benchmark: From Multimodal Rule Inference to Sequential Action
- Coherence Mechanisms for Provable Self-Improvement
- ComplLLM: Fine-tuning LLMs to Discover Complementary Signals for Decision-making
- Conditional Evaluation of Language Models with Cheap Auxiliary Signals
- CoTrek: Toward Scalable On-Policy Distillation for Long Chain-of-Thought Reasoning
- DeformGen: Dynamics-Based Topology Augmentation for Deformable Manipulation Policy Learning
- DEFT: Disentanglement-Enhanced Fine-Tuning for EEG Foundation Models
- Dialectics of Alignment: Harnessing Unsafe Knowledge for Dynamic Safety Routing
- EmpathyChat: Structured Cognitive Reasoning in Empathetic Spoken Dialogue
- EvalAwareBench: A Benchmark for Measuring Evaluation Awareness in Frontier Language Models
- Firefly: Illuminating Verified Real-world Tool Call Data Generation
- From Patches to Trajectories: Privileged Process Supervision for Software-Engineering Agents
- From Raw Experience to Skill Consumption: A Systematic Study of Model-Generated Agent Skills
- GenAI Evaluation Results are Largely Artifacts of Evaluation Design Choices: Evidence from Audit Studies of Resume Screening
- Generalizing Test-time Compute-optimal Scaling as an Optimizable Graph
- Get a GRIP, this will be a long TRIP: A Quantifiable Long-Range Framework for Verifying Over-squashing
- Group-Graph Policy Optimization for Long-Horizon Agentic Reinforcement Learning
- GUI-Libra: Data-Efficient Post-Training for Reliable Reasoning-and-Acting in Native GUI Agents
- HoloCode: A Code-Centric Multi-Agent Framework for Image-to-3D Scene Generation
- interwhen: A Generalizable Framework for Steering Reasoning Models with Test-time Verification
- Intrinsic Muon: Spectral Optimization on Riemannian Matrix Manifolds
- Is Text All You Need? Text as a Universal Information Bottleneck for Speech LLMs
- Jailbreak susceptibility prediction and mitigation via the behavioral geometry of models
- Jump Start Your Policy Learning with Lessons from 145,000 Training Runs
- Knowing When to Ask: Segment-Level Credit Assignment for LLM Tool Use
- Language Model Goal Selection Differs from Humans’ in a Self-Directed Learning Task
- Latent-Lens: Visual Perception in Small Language Models Through Latent Communication
- LOFT: Low-Rank Orthogonal Fine-Tuning via Task-Aware Support Selection
- Logit-Conditioned Diffusion Decoding for Frozen Discrete-Token VLMs
- Mining Logic under Uncertainty: Probabilistic Soft Logic with Energy-Based Inference for Chain-of-Thought Verification
- No One Knows the State-of-the-Art in Geospatial Foundation Models
- OATS: Online Data Augmentation for Time Series Foundation Models
- PolyMind: Exploring Width Scaling for Reflective Reasoning in Language Agents
- Practical Estimation of the Bayes Optimal Fairness-Accuracy Tradeoff with Soft Labels
- PreDiff: Sequential Recommendation by Denoising Preference Distributions
- Pretext Reasoning: Scaling the Building Blocks of Interleaved Multimodal Reasoning
- Query-Limited Community Recovery in Stochastic Block Models
- QUEST: Q-Learning for Uncertainty-Guided Efficient Search Teams
- Reinforce Adjoint Matching: Scaling RL Post-Training of Diffusion and Flow Models
- Reject, Resample, Repeat: Understanding Parallel Reasoning in Language Model Inference
- Scaling Reasoning Efficiently via Relaxed On-Policy Distillation
- Rethinking Knowledge Distillation for Diffusion Language Models
- Rethinking Language Model Scaling under Transferable Hypersphere Optimization
- Rethinking Vector Field Learning for Generative Segmentation
- ReToken: One Token to Improve Vision-Language Models for Visual Retrieval
- RustMizan: A Compilable, Contamination-Aware Benchmarking Framework for Rust Vulnerabilities
- Scaling Reward Modeling without Human Supervision
- SCOPE-RL: Stable and Quantitative Control of Policy Entropy in RL Post-Training
- ScreenSearch: Uncertainty-Aware OS Exploration
- Securing AI Agents with Information-Flow Control
- When Novices Teach Better: Skill-Level Effects in Behavioral Cloning
- SkillGen: Verified Inference-Time Agent Skill Synthesis
- SkillOpt: Executive Strategy for Self-Evolving Agent Skills
- SSD: Shell-Guided Spherical Diffusion for Molecular Geometry Generation
- STAR-Math: Multi-Agent Mathematical Reasoning under Persistent Meta-Strategic Supervision
- Stepwise Penalization for Length-Efficient Chain-of-Thought Reasoning
- Swift Sampling: Selecting Temporal Surprises via Taylor Series
- Synthetic Web: Benchmarking Language Agents under Adversarial Search Ranking
- TaskGround: Structured Executable Task Inference for Full-Scene Household Reasoning
- Test-Time Learning with an Evolving Library
- Test-time scaling of diffusions with flow maps
- The FACTS Leaderboard: A Comprehensive Benchmark for Large Language Model Factuality
- Thinking with Images as Continuous Policy: Numerical Visual Chain-of-Thought
- To trust or not to trust: Attention-based Trust Management for LLM Multi-Agent Systems
- TreemapMix: Dirichlet-Controlled Multi-Image Augmentation for Probability and Ordinal Supervision
- Trust Region Policy Distillation
- Understanding Layer Patching in Model Size Interpolation
- Vermeer: Autoregressive generative modeling of microscopy predicts protein localization
- VeruSAGE-Bench: A Benchmark Suite for Rust System Verification
- Video Models Can Reason with Verifiable Rewards
- What MLLMs Learn about When they Learn about Multimodal Reasoning
- When Does Interaction Help? Representational Tradeoffs in Value-Based Imitation Learning
- When Does Subspace Direction Matter for LoRA? Regime Analysis of the Magnitude Principle in Few-Shot Adaptation
- Why Latent Actions Fail, and How to Prevent It

Rethinking how models are trained and designed could make better use of limited data while enabling smaller architectures to achieve strong results without relying on ever-larger models.

Tian Qin, Kimia Hamidieh, David Alvarez-Melis

Every large AI model begins with a budget. Scaling laws help researchers spend it wisely by matching model size to the data and computing power available. But these laws rest on an assumption that is starting to crack. They treat fresh, high-quality data as limitless. In reality, computing power is now growing faster than the supply of good data to train on.

Coauthor Kimia Hamidieh began working on this problem as a Microsoft Research PhD intern in the summer of 2025. This paper builds on that work with a framework that measures how much a reused or paraphrased piece of training data is worth compared with a new one. Studying models from 14 million to 600 million parameters, the researchers found that value is far from constant. It depends on model size, the amount of data per parameter, and how much reused data is already in the mix.

The framework identifies three training regimes, constrained by computing power, data availability, or model size, and shows that conventional approaches to allocating computing resources are suboptimal across most practical settings. By accounting for the changing value of reused data, the research offers a more realistic basis for balancing the cost and effectiveness of training large AI models.

[翻译失败，原文如下]

Alessandro Burzio, Tobias Fischer, Sven Elflein, Qunjie Zhou, Riccardo de Lutio, Jiawei Ren, Jiahui Huang, Shengyu Huang, Marc Pollefeys, Laura Leal-Taixé, Zan Gojcic, Haithem Turki

AI models that rebuild 3D scenes from photographs have grown enormous, with some passing a billion parameters. But much of that size may be spent on repetition. Evidence suggests that many of their layers do nearly the same job. Each one nudges the same prediction a little closer to the answer.

Déjà View makes that refinement explicit. Instead of stacking many unique layers, it runs a single transformer block in a loop, and the number of loops can be adjusted when the model is used, trading compute for quality as needed. Across five benchmarks spanning indoor, outdoor, object-level, and driving scenes, it matched or outperformed substantially larger models while using a fraction of their parameters and comparable or less compute.

The researchers also found that the looped design outperformed an otherwise identical model without shared parameters. This suggests that repeatedly refining a prediction can be more than a way to reduce model size: it may offer a more effective approach to designing AI systems for 3D reconstruction.

- View all accepted papers under this theme:A2Eval: Agentic and Automated Evaluation for Embodied BrainBreaking the Exactness Barrier: Interleaved DeepSeek Sparse Attention for Efficient Long Context ReasoningBridging Compute- and Data-Optimal PretrainingCoPE-VideoLM: Leveraging Codec Primitives For Efficient Video Language ModellingDéjà View: Looping Transformers for Multi-View 3D ReconstructionDiffusion-warm sampling of the XY model enables fast thermalization at scaleExpress Language ModelingFree energy Estimation on Any State SpaceGeneZip: Region-Aware Compression for Long Context DNA ModelingLoad Balancing Mixture of Experts with Similarity Preserving RoutersMemory Grafting: Scaling Language Model Pre-training via Offline Conditional MemoryNext-Latent Prediction Transformers Learn Compact World ModelsSOL-ExecBench: Speed-of-Light Benchmarking for Real-World GPU Kernels Against Hardware LimitsSPECS: Faster Test-Time Scaling through Speculative Drafts and Dynamic SwitchingThe 1/W Law: Context Length is the Dominant Energy Lever in LLM Inference FleetsTracing Agentic Failure from the Flow of Success

- A2Eval: Agentic and Automated Evaluation for Embodied Brain
- Breaking the Exactness Barrier: Interleaved DeepSeek Sparse Attention for Efficient Long Context Reasoning
- Bridging Compute- and Data-Optimal Pretraining
- CoPE-VideoLM: Leveraging Codec Primitives For Efficient Video Language Modelling
- Déjà View: Looping Transformers for Multi-View 3D Reconstruction
- Diffusion-warm sampling of the XY model enables fast thermalization at scale
- Express Language Modeling
- Free energy Estimation on Any State Space
- GeneZip: Region-Aware Compression for Long Context DNA Modeling
- Load Balancing Mixture of Experts with Similarity Preserving Routers
- Memory Grafting: Scaling Language Model Pre-training via Offline Conditional Memory
- Next-Latent Prediction Transformers Learn Compact World Models
- SOL-ExecBench: Speed-of-Light Benchmarking for Real-World GPU Kernels Against Hardware Limits
- SPECS: Faster Test-Time Scaling through Speculative Drafts and Dynamic Switching
- The 1/W Law: Context Length is the Dominant Energy Lever in LLM Inference Fleets
- Tracing Agentic Failure from the Flow of Success

## The bigger picture

Taken together, the research highlights questions that will shape AI’s future: how intelligent systems can better understand the world, how their performance can be evaluated reliably, and how advances can be achieved with less data and computing power. Across these efforts, the challenge is not simply to expand what AI can do, but to build the foundations for systems that people can use and trust.

For Microsoft, connecting fundamental discoveries with the infrastructure, products, and platforms to bring them into wider use creates opportunities for impact at scale. Realizing that potential will require ambitious scientific exploration alongside rigorous evaluation, security, and careful attention to the consequences of increasingly capable AI.

---

> 本文由AI自动翻译，原文链接：[Research Shaping the Future of AI: Microsoft at NeurIPS 2026 - Microsoft Research](https://www.microsoft.com/en-us/research/blog/research-shaping-the-future-of-ai-microsoft-at-neurips-2026/)
> 
> 翻译时间：2026-12-11 17:27
