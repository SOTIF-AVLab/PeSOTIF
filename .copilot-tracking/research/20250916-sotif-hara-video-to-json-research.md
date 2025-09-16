<!-- markdownlint-disable-file -->
# Task Research Documents: SOTIF / ISO 26262 HARA Pipeline From Video Frames To Structured JSON

Initial creation of research document. This living document investigates how to transform raw driving video streams into clustered key safety-relevant frames and automatically produce hazard-oriented JSON assessments compliant in style with `samples/json_format.md` (Severity, Exposure, Controllability with rationales) while aligning with SOTIF (ISO/PAS 21448) and ISO 26262 HARA principles. Content will evolve with deeper internal + external evidence.

## Table of Contents
- [Scope and Success Criteria](#scope-and-success-criteria)
- [Outline](#outline)
- [Potential Next Research](#potential-next-research)
- [Research Executed](#research-executed)
  - [File Analysis](#file-analysis)
  - [Code Search Results](#code-search-results)
  - [External Research (Evidence Log)](#external-research-evidence-log)
  - [Project Conventions](#project-conventions)
- [Dataset Evaluation: nuScenes (Candidate Integration)](#dataset-evaluation-nuscenes-candidate-integration)
- [Key Discoveries](#key-discoveries)
  - [Project Structure](#project-structure)
  - [Implementation Patterns](#implementation-patterns)
  - [Complete Examples](#complete-examples)
  - [API and Schema Documentation](#api-and-schema-documentation)
  - [Configuration Examples](#configuration-examples)
- [Technical Scenarios](#technical-scenarios)
  - [Video -> Key Frame Selection & Safety-Relevance Ranking](#video---key-frame-selection--safety-relevance-ranking)
  - [Perception & Scene Understanding Stack](#perception--scene-understanding-stack)
  - [Risk Attribute Estimation & JSON Generation](#risk-attribute-estimation--json-generation)
  - [Traceability, Audit & Safety Case Artifacts](#traceability-audit--safety-case-artifacts)
  - [Small Multimodal Driving / Safety Models](#small-multimodal-driving--safety-models)
  - [Operational Design Domain (ASAM OpenODD) Integration](#operational-design-domain-asam-openodd-integration)
- [Consolidated Open Questions](#consolidated-open-questions)
- [Summary of Selected Approaches (Current)](#summary-of-selected-approaches-current)
- [Implementation Readiness Assessment](#implementation-readiness-assessment)
 - [Calibration & Uncertainty Experimental Protocol](#calibration--uncertainty-experimental-protocol)
 - [Weather & Illumination Classifier Sources](#weather--illumination-classifier-sources)
## Scope and Success Criteria
- Scope: Pipeline research from raw recorded driving video to safety assessment JSON (per provided template) including: frame extraction, keyframe clustering, perception (segmentation/detection/environment), multimodal reasoning, mapping to Severity/Exposure/Controllability, traceability, data quality checks. Excludes: full ASIL decomposition, formal FMEA, production-grade deployment code, proprietary ISO text reproduction.
- Assumptions: (1) We have access to generic pre-trained vision & multimodal models; (2) Dataset includes varied environmental conditions matching folder taxonomy; (3) Computation can run offline (batch) initially; (4) Safety engineer will review model outputs before integration in safety case.
- Success Criteria:
  - Defined, evidenced preferred approach per major scenario (keyframe selection, perception fusion, JSON mapping)
  - Clear rationale grounded in SOTIF/ISO 26262 principles (avoid unjustified automation, ensure traceability & coverage)
  - Concrete examples & configuration snippets enabling next planning phase

## Outline
1. Context & objectives
2. Internal repository artifacts analysis
3. External standards & algorithm research (SOTIF, HARA, CV & multimodal)
4. Scenario breakdown & requirements
5. Alternative approaches & evaluation
6. Selected approaches with implementation detail drafts
7. Data & model quality, validation, coverage strategies
8. Traceability & audit logging concepts
9. Open questions & next research items

### Potential Next Research
- Dataset ontology alignment
  - **Reasoning**: Need mapping from existing folder taxonomy (Environment/Object) to structured model class outputs
  - **Reference**: Observed samples directory taxonomy
- Model bias & uncertainty quantification methods
  - **Reasoning**: Safety-related outputs must include confidence/uncertainty meta-data per SOTIF objectives
  - **Reference**: SOTIF requirement for unknown unsafe scenarios
- Automated trigger condition classification
  - **Reasoning**: Need robust detection of glare, low illumination, adverse weather for JSON Trigger Conditions
  - **Reference**: JSON template trigger examples

## Research Executed

### File Analysis
- samples/json_format.md: Provides mandatory JSON schema (Scene Description, Relevant Objects, Trigger Conditions, Severity, Exposure, Controllability, rationales). Acts as target output contract.
- samples/classes.txt: 11 base traffic object classes (car, bus, truck, train, bike, motor, person, rider, traffic_sign, traffic_light, traffic_cone) — aligns with common urban driving perception taxonomies (COCO-like plus traffic_cone). Will form base detection label set.

### Code Search Results
_Pending deeper internal searches (repo currently minimal)._ 

### External Research (Evidence Log)
- ISO 26262 Wikipedia (accessed 2025-09-16): Confirms S/E/C qualitative classification & linkage to ASIL, emphasizes lifecycle traceability & configuration management importance. Source: https://en.wikipedia.org/wiki/ISO_26262
- SegFormer (arXiv:2105.15203) (accessed 2025-09-16): Hierarchical Transformer encoder + lightweight MLP decoder yields strong Cityscapes performance; efficient candidate for semantic segmentation in varied conditions. Source: https://arxiv.org/abs/2105.15203
- Mask2Former (arXiv:2112.01527) (accessed 2025-09-16): Unified segmentation (semantic/instance/panoptic) via masked attention; reduces model proliferation and supports panoptic reasoning helpful for occlusion & uncommon object context. Source: https://arxiv.org/abs/2112.01527
- CLIP (arXiv:2103.00020) (accessed 2025-09-16): Image-text contrastive embeddings enabling zero-shot labeling & semantic diversity clustering for keyframe selection; assists rationale natural language grounding. Source: https://arxiv.org/abs/2103.00020
- DINOv2 (arXiv:2304.07193) (accessed 2025-09-16): High-quality self-supervised ViT features enabling robust, domain-transferable embeddings for unsupervised clustering & anomaly detection (distance/outlier). Source: https://arxiv.org/abs/2304.07193
- YOLOv8 (Ultralytics docs, accessed 2025-09-16): Real-time oriented detector family (nano→x) with strong speed/accuracy trade-offs; export to ONNX/TensorRT and per-class confidence scores useful for entropy proxy & later calibration. Source: https://docs.ultralytics.com
- LLaVA / Visual Instruction Tuning (arXiv:2304.08485) (accessed 2025-09-16): Multimodal instruction-following model producing grounded descriptions; candidate for structured rationale generation with careful prompt constraints to minimize hallucinations. Source: https://arxiv.org/abs/2304.08485
- nuScenes Dataset (official site, accessed 2025-09-16): 1000 scenes, each 20s (≈15h), 1.4M images, 390k lidar sweeps, 1.4M radar sweeps, 1.4M 3D bounding boxes (40k keyframes) across Boston & Singapore; multimodal suite (6 cams @12Hz, 1 LiDAR @20Hz, 5 RADAR @13Hz, IMU, GPS); 23 annotated object classes + attributes (visibility, activity, pose); non-commercial license requirement. Source: https://www.nuscenes.org/nuscenes#dataformat
- nuScenes-lidarseg / Panoptic (official site, accessed 2025-09-16): 1.1B–1.4B annotated lidar points with 32 semantic classes (23 foreground + 9 background) across 40k keyframes; adds point-level semantics enabling panoptic / occupancy style reasoning & improved occlusion analysis. Source: https://www.nuscenes.org/nuscenes#dataformat
- DriveLM Repository (GitHub, accessed 2025-09-16): Provides DriveLM-Data (nuScenes + CARLA derived) enabling Graph VQA tasks across Perception→Planning chain; code under Apache-2.0, language data under CC BY-NC-SA 4.0; highlights dataset construction for reasoning-linked driving tasks and leaderboard for Driving-with-Language challenge. Source: https://github.com/OpenDriveLab/DriveLM
- DriveAGI / GenAD & Vista (GitHub, accessed 2025-09-16): Aggregated initiative for foundation-style driving models; Vista (NeurIPS 2024) world model for long-horizon future prediction; GenAD dataset (CVPR 2024 Highlight) >1700 hours raw driving video (processed images ~24 TB) emphasizing scale & diversity (244 cities / 40 countries) — potential large-scale pretraining reservoir for exposure modeling & rare condition mining. Source: https://github.com/OpenDriveLab/DriveAGI
- OpenDriveLab HuggingFace Org (HuggingFace, accessed 2025-09-16): Hosts models (e.g., Vista), lane segmentation (lanesegnet_r50) and datasets (DriveLM, OpenDV-YouTube-Language) under research-friendly licenses (Apache-2.0 code; dataset-specific terms). Source: https://huggingface.co/OpenDriveLab
- LLaVA 1.5 7B (HuggingFace model card, accessed 2025-09-16): 7.06B parameter vision-language instruction-following model derived from LLaMA/Vicuna finetuned on multimodal instruction data; license inherits Llama 2 Community License (restrictions for certain commercial uses); provides examples of 4-bit quantization & Flash-Attention 2 acceleration — relevant for resource-constrained safety rationale generation. Source: https://huggingface.co/llava-hf/llava-1.5-7b-hf
- ASAM OpenODD 1.0.0 (official site, accessed 2025-09-16): Standard defining technology-independent UML data model & exchange formats (YAML, CSV, spreadsheets, OpenSCENARIO DSL) for specifying Operational Design Domains (ODD), including concepts of Operational Domain (OD), Current OD (COD) & Target OD (TOD); supports modular inclusion/exclusion of environmental conditions, multi-language translation, and interoperability across OpenX standards for testing & homologation workflows. Source: https://www.asam.net/standards/detail/openodd/

### Dataset Evaluation: nuScenes (Candidate Integration)

#### Overview
nuScenes provides a rich multimodal urban driving dataset emphasizing dense object annotations and cross-sensor calibration. It focuses on two geographically and traffic-diverse cities (Boston, Singapore), enabling evaluation across differing road geometries (right vs left-hand traffic) and environmental illumination/weather variations (limited snow).

#### Structural Characteristics Relevant to Our Pipeline
- Temporal Units: 1000 scenes × 20s → discrete evaluation chunks aligning with our keyframe clustering design (natural segment length ~ proposed 10 min segmentation is longer; requires concatenation / multi-scene batching for exposure statistics).
- Keyframe Rate: Annotations at 2Hz (keyframes) vs raw sensor rates (cams 12Hz, lidar 20Hz, radar 13Hz). Our proposed keyframe selection can operate on higher-rate frames but ground-truth risk labels would align with 2Hz annotated frames (affects supervision alignment if we later learn hazard relevance).
- Multimodal Synergy: S/E/C rationale quality can be enhanced by leveraging depth / velocity surrogates from lidar+radar (e.g., improved TTC estimation for Controllability).
- Schema: Relational tokens (sample, sample_data, sample_annotation, instance, ego_pose, calibrated_sensor) give strong provenance mapping supporting our traceability strategy.

#### Pros (Advantages)
1. Multimodal Sensor Fusion: Direct availability of lidar + radar + camera → strengthens occlusion, anomaly, and controllability inference (radar velocity aiding emerging object detection).
2. Rich Annotation Attributes: Visibility & activity attributes map to our primitives (e.g., low visibility → influences Controllability; parked vs moving changes Severity potential).
3. Point-Level Semantics (lidarseg): Enables environment context scoring (drivable surface boundaries, vegetation, static structures) → supports exposure refinement & rationale detail.
4. Geographic Diversity: Two continents & differing traffic orientation improve generalization tests; aids SOTIF unknown scenario exploration across infrastructure differences.
5. Balanced Inclusion of Rare Classes: Manual scene selection increases minority class presence (supports evaluation of rule robustness for unusual objects / appearance anomalies).
6. Strong Calibration & Synchronization Metadata: Facilitates reconstructing physical metrics (approx TTC, relative motion) crucial for Controllability justification.
7. License Clarity for Research: Non-commercial free use fits current research phase (no immediate licensing barrier for prototyping risk pipeline).

#### Cons (Limitations / Gaps)
1. Limited Environmental Weather Diversity: Minimal or no snow accumulation scenes; particulate/fog scenarios less frequent → reduces trigger-condition coverage for our taxonomy (need augmentation or synthetic generation).
2. Temporal Span Per Scene Short (20s): For Exposure modeling (E classification), requires aggregating many scenes; raw frequency of conditions may bias toward curated interesting events rather than natural operational distribution.
3. Geographic Scope Restricted to 2 Cities: Lacks rural, highway, mountainous, extreme weather contexts → potential under-representation of certain hazard trigger profiles.
4. Keyframe Annotation Rate (2Hz) Lower Than Proposed Frame Sampling: Higher-frequency keyframe selection may not have ground-truth labels unless we interpolate or pseudo-label, complicating supervised hazard relevance ranking development.
5. Non-Commercial License: Future productization or commercial safety case tooling would need additional license negotiation.
6. Radar Sparsity & Class Coverage: While radar present, some smaller obstacle types (e.g., traffic_cone) may have limited radar returns, affecting integrated sensor fusion confidence modeling.
7. Night / Extreme Low Illumination Limited: Potential insufficiency for robust glare/low illumination classifier training → may require domain adaptation.

#### Fit to Our Trigger Condition & JSON Fields
| JSON Target Concept | nuScenes Support | Gap / Mitigation |
| ------------------- | ---------------- | ---------------- |
| Relevant Objects     | 23 3D classes incl. vehicle.*, human.*, movable_object.* | Map to our simpler class set; create aggregation mapping table. |
| Trigger: Low illumination | Partially (time-of-day variation) | Augment with synthetic nighttime or nuImages set for more night frames. |
| Trigger: Rain / Snow / Particulate | Rain limited; snow & particulate scarce | Synthetic weather augmentation (GAN/physics) or external datasets (e.g., ACDC for adverse weather). |
| Occlusion Assessment | Visibility token + panoptic lidarseg + overlapping boxes | Combine visibility + mask occlusion ratio computation. |
| Uncommon / Anomalies | Rare classes (construction vehicles, debris) + activity attributes | Add embedding distance anomaly layer for unseen patterns. |
| Controllability (TTC) | Lidar & radar velocity proxies | Implement fused state estimation per keyframe pair. |
| Exposure Statistics | Aggregated over scenes; curated selection bias | Build weighted re-sampling / supplement with complementary long-tail datasets. |

#### Integration Strategy Outline
1. Data Loader: Utilize nuscenes-devkit to extract synchronized multi-sensor frames; extend to produce unified IR objects matching our schema.
2. Keyframe Handling: Treat annotated 2Hz keyframes as ground-truth reference points; run higher-rate clustering only within ±Δ window of keyframes for alignment.
3. Primitive Extraction Enhancements: Use radar velocity & lidar point density to refine occlusion and motion emergence scoring.
4. Exposure Baseline: Compute condition frequency (time-of-day bins, weather tags if derivable, visibility distribution) → flag bias vs operational deployment expectations.
5. Trigger Condition Bootstrapping: Derive low_illumination via luminance stats; generate synthetic adverse weather overlays for classifier pretraining.

#### Mapping Example (Class Aggregation)
```json
{
  "vehicle.car": "car",
  "vehicle.truck": "truck",
  "vehicle.bus.rigid": "bus",
  "vehicle.bus.bendy": "bus",
  "vehicle.motorcycle": "motor",
  "human.pedestrian.adult": "person",
  "human.pedestrian.child": "person",
  "movable_object.trafficcone": "traffic_cone",
  "movable_object.barrier": "barrier",
  "movable_object.debris": "debris"
}
```

#### Risk Pipeline Impact Summary
- Severity: Access to 3D size + velocity improves collision energy proxy estimation.
- Exposure: Needs careful normalization due to curated scene selection (risk of overestimating typical frequency of dense urban conflicts).
- Controllability: Multi-sensor velocity + visibility + occlusion metadata directly enhances C classification justification traceability.

#### Open Questions (nuScenes Specific)
- How to robustly infer weather tags (rain presence) without explicit labels (consider image-based weather classifier + lidar intensity variance features)?
- Whether to include nuImages (image extension) to bolster illumination & appearance variability for trigger classifier training.
- Strategy for augmenting absent snow/fog: synthetic pipeline vs merging with ACDC / BDD100K weather subsets.
- Handling license transition if pipeline used beyond research — plan early abstraction layer to swap dataset sources.


### Project Conventions
- Standards referenced: `.github/copilot-instructions.md` (priority rules) ✅
- Instructions followed: Research confined to `.copilot-tracking/research/` ✅

## Key Discoveries

### Project Structure
Initial observation: Repository contains `samples/` with taxonomy-based organization (Environment/{Illumination, Particulate, Rain, Snow}/Handcraft vs Natural; Object/{Common/Appearance, Common/Posture, Uncommon}). Suggests labeling scheme for scenario variability & potential hazard trigger condition coverage.
Ontology Draft Mapping:
- Environment Conditions -> Trigger Conditions taxonomy candidates:
  - Illumination/Handcraft,Natural -> low illumination, glare, shadows
  - Particulate -> fog/smog/dust (reduced visibility)
  - Rain -> adverse weather (rain intensity classification potential)
  - Snow -> adverse weather (snow accumulation, reduced friction) 
- Object Variation Categories:
  - Common/Appearance -> appearance anomalies (color/pattern variations affecting detection confidence)
  - Common/Posture -> unusual pedestrian/rider posture affecting pose estimation & intent prediction
  - Uncommon -> rare/unseen obstacles (SOTIF unknown scenario risk) increasing uncertainty

JSON Field Mapping Draft:
- Relevant Objects: subset of detected classes + any unusual posture/appearance flags.
- Trigger Conditions: derived from environment condition classifiers + anomaly detectors mapping to enumerated set (glare, low_illumination, rain_heavy, snow_light, fog, unusual_object, occlusion, etc.).


### Implementation Patterns
Currently no processing code—greenfield design opportunity requiring explicit traceability & reproducibility scaffolding (proposed later).

### Complete Examples
```json
{
  "Scene Description": "<placeholder - generated from perception & reasoning>",
  "Relevant Objects": ["<objects>"],
  "Trigger Conditions": ["<conditions>"],
  "Severity": "S?",
  "Exposure": "E?",
  "Controllability": "C?",
  "S_Rationale": "<rationale>",
  "E_Rationale": "<rationale>",
  "C_Rationale": "<rationale>"
}
```

### API and Schema Documentation
Intermediate Representation (IR) Specification bridging perception outputs → risk primitives (all fields carry provenance for auditability):

| Field | Type | Description | Source / Derivation | Notes |
| ----- | ---- | ----------- | ------------------- | ----- |
| frame | int | Frame index within segment/scene | Frame iterator | Deterministic ordering principle. |
| objects[] | list | Detected / segmented objects | Panoptic segmentation + detector fusion | Tracking IDs future extension. |
| objects[].id | int | Local unique object identifier | Instance ID / tracker | Enables temporal risk metrics (TTC). |
| objects[].class | string | Internal normalized class label | Mapping table (e.g., nuScenes→internal) | Mapping version hashed. |
| objects[].bbox | [x,y,w,h] | 2D bounding box (pixels) | Detector / mask bbox | Origin top-left; width/height in px. |
| objects[].mask_id | int | Reference to mask store | Panoptic output | For occlusion & area calc. |
| objects[].confidence | float | Detector / mask confidence score | Model output | Future: temperature scaling tag. |
| objects[].entropy | float | Predictive entropy proxy | Softmax distribution | Aggregated to frame-level uncertainty. |
| objects[].occlusion | float | Fraction overlapped by other masks (0–1) | Mask overlap analysis | Thresholds feed controllability. |
| objects[].anomaly_score | float | Embedding distance anomaly metric | DINOv2 vs cluster centroid | Calibrated tail percentile. |
| objects[].is_uncommon | bool | Rare / unknown object indicator | anomaly_score>θ OR rare class list | Drives unusual_object trigger. |
| environment | object | Environmental condition metrics | Global stats + classifiers | Exposure & triggers. |
| environment.illumination_level | enum | Illumination bin (daylight, dusk_low_lux, etc.) | Luminance stats + classifier | Maps to OpenODD illumination. |
| environment.weather | enum | Precipitation / weather state | Weather classifier | Confidence stored separately. |
| environment.visibility_metric | float | Normalized visibility (0–1) | Contrast + fog estimator | Low → low_visibility primitive. |
| anomalies[] | list | High-level anomaly events | Post-processing of objects & embeddings | Elements: {type, score}. |
| embeddings.dino_hash | string | SHA256 of DINOv2 embedding vector | DINOv2 model | Hash only retained. |
| embeddings.clip_hash | string | SHA256 of CLIP embedding vector | CLIP model | Similarity / duplicate detection. |
| provenance | object | Model + timing metadata | Pipeline runtime | Included in audit chain. |

Planned Additions:
- Formal JSON Schema (Draft 2020-12) for IR validation.
- Calibration registry (temperature / isotonic) with versioned identifiers.

Cross-link: unresolved calibration & schema tasks are aggregated in Consolidated Open Questions.

### Configuration Examples
```yaml
pipeline:
  frame_extraction:
    fps_target: 5
    motion_blur_threshold: 0.7
  embedding:
    model: "clip-ViT-L/14"
  keyframe_selection:
    clustering: kmedoids
    max_frames: 40
  perception:
    segmentation_model: segformer_b5
    detection_model: yolov8m
  reasoning:
    multimodal_model: llava-1.5-13b
    temperature: 0.2
  risk_mapping:
    severity_rules: rules/severity.yaml
    exposure_stats: stats/exposure_distribution.json
    controllability_matrix: rules/controllability.yaml
```

### Small Multimodal Driving / Safety Models
This section catalogs candidate smaller (<= ~7B parameters where known) multimodal or vision-language models & domain-specialized resources relevant for: (a) structured safety rationale generation, (b) graph / relational reasoning over driving scenes, (c) predictive context (short-horizon risk cues), while balancing license suitability and computational footprint.

#### Comparative Snapshot
| Resource / Model | Type / Focus | Approx Size (If Stated) | License (Code / Data) | Source Location | Driving-Specific Capabilities | Notes / Integration Hooks |
| ---------------- | ------------ | ------------------------ | --------------------- | --------------- | ----------------------------- | ------------------------ |
| LLaVA 1.5 7B | General VLM instruction-following | 7.06B params | Llama 2 Community License | HuggingFace (llava-hf/llava-1.5-7b-hf) | Image-conditioned concise descriptions; multi-image support | Use for low-temp rationale generation with schema guard; offers 4-bit quantization guidance. |
| DriveLM-Agent (baseline) | Graph VQA for driving (Perception→Planning reasoning) | Not stated in accessed README (likely built atop open VLM) | Apache-2.0 (code), CC BY-NC-SA 4.0 (language data) | GitHub (OpenDriveLab/DriveLM) | Graph-structured QA pairs linking objects, relations, actions | Potential fine-tuning source for safety rationale templates leveraging GVQA reasoning chains. |
| DriveLM-Data | Dataset (nuScenes + CARLA derived QA) | N/A | Mixed: Apache-2.0 code; CC BY-NC-SA 4.0 language data | GitHub + HF leaderboard | Human-written reasoning chains for tasks | Use reasoning pairs to curate rule-to-text alignment examples. |
| Vista (DriveAGI) | World model (future prediction) | Not stated (world model scale unspecified) | Apache-2.0 | GitHub (DriveAGI / Vista link) | Long-horizon scene evolution prediction | Potential future extension: exposure dynamics or near-future hazard anticipation (predictive Severity cues). |
| GenAD (OpenDV) | Large-scale video dataset | 1700 hours raw (24 TB processed images) | Apache-2.0 (code), videos under YouTube license terms | GitHub (DriveAGI) | High geographic/weather diversity (244 cities, 40 countries) | Source for augmenting exposure frequency estimation & rare condition sampling. |
| LaneSegNet (lanesegnet_r50) | Lane segmentation model | Not stated | Presumed Apache-2.0 (repo/org pattern) | HuggingFace (OpenDriveLab) | Lane boundary context → assists controllability & path risk | Supplement panoptic segmentation when lane fidelity impacts TTC proxies. |

Limitations: Parameter counts for DriveLM-Agent, Vista, LaneSegNet not explicitly present in fetched fragments → marked as “Not stated”; deeper inspection required for capacity & compute planning.

#### Selection Considerations for Pipeline Roles
| Pipeline Need | Primary Candidate | Rationale | Fallback / Complement |
| ------------- | ----------------- | --------- | --------------------- |
| Structured concise rationales (S/E/C) | LLaVA 1.5 7B (quantized) | Well-documented inference optimizations; manageable size; instruction tuning reliability | Larger variant (13B) if rationale factual alignment insufficient; or distilled domain-tuned adapter. |
| Graph / relational reasoning (object interactions) | DriveLM reasoning patterns (data) | Provides curated reasoning chains to distill into prompt exemplars or lightweight fine-tune | Derive synthetic QA from IR to extend coverage (controlled generation). |
| Exposure frequency augmentation | GenAD (OpenDV) subset stats | Broad geographic/weather diversity to calibrate Exposure quantiles | Blend with nuScenes baseline + synthetic weather augmentation. |
| Predictive hazard context (future frames) | Vista world model | Anticipatory cues (emerging occlusions, motion trajectories) refine Severity & Controllability | Classical physics + detection tracking if world model inference cost high. |
| Lane / drivable area precision | LaneSegNet r50 | Specialized lane cues for path-based hazard relevance | Panoptic BEV methods (e.g., OccNet) if lane segmentation inconsistent. |

#### Integration Path (Incremental)
1. Phase 1 (Current Scope): Adopt LLaVA 1.5 7B (4-bit) with strict schema-constrained prompting; no domain fine-tune — rely on deterministic rule engine for categorical guardrails.
2. Phase 2: Curate micro-instruction set from DriveLM QA (filter for safety-relevant reasoning motifs); adapter or LoRA fine-tune (parameter-efficient) producing domain-aligned rationale style while retaining base generalization.
3. Phase 3: Introduce Vista predictive features (if accessible) to enrich primitives with near-future occupancy / motion risk scores (e.g., predicted pedestrian crossing intent) feeding Severity escalation heuristics.
4. Phase 4: Calibrate Exposure model with sampled GenAD distribution statistics (compute conditional frequency tables for (illumination, weather) vs event types) and re-normalize quantile thresholds.

#### Prompt Guard & Safety Alignment Enhancements
- Object List Assertion: Prepend system message enumerating allowed object & trigger tokens from IR; reject generation containing OOV tokens (auto-regenerate with tightened instructions).
- Rationale Length & Structure: Enforce max word count via regex post-filter; if exceed, truncate + append “[truncated]” with audit flag.
- Uncertainty Annotation: If rule engine & LLaVA disagree on S/E/C classification, append uncertainty_note field capturing divergence reason.

#### Open Questions (Models)
- Do we need domain-adaptive fine-tuning for LLaVA to reduce hallucinations in low-illumination / adverse weather frames? (Gather empirical hallucination rate first.)
- Parameter-efficient tuning method choice (QLoRA vs LoRA vs prefix-tuning) considering audit traceability & reproducibility — which yields best rationale factuality retention?
- Criteria for introducing predictive world model (Vista) — latency vs added predictive safety value threshold.

Cross-link: Related model items centralized in Consolidated Open Questions.

#### Risks & Mitigations
| Risk | Impact | Mitigation |
| ---- | ------ | ---------- |
| Hallucinated objects in rationales | Invalid safety justification | Dual validation: rule-engine object set + regex audit; auto-regenerate or fallback to rule-only textual template. |
| License incompatibility (LLAMA2 for commercial) | Deployment constraints | Track license flags in provenance; plan optional fully Apache-compliant stack (e.g., Mistral-based VLM) if commercialization path emerges. |
| Overfitting with small domain fine-tune | Reduced generalizability to unknown scenarios (SOTIF) | Maintain hold-out adverse condition frames; monitor novelty detection drift metrics. |
| World model inference latency | Real-time / batch throughput degradation | Defer world model usage to offline enrichment stage; cache predictive primitives. |

#### Preliminary Recommendation
Adopt LLaVA 1.5 7B quantized for rationale generation (Phase 1) with robust post-verification; leverage DriveLM QA dataset patterns to design a constrained prompt template before any fine-tune. Defer predictive world model integration until baseline risk mapping stability and hallucination mitigation metrics are established.

#### Next Research Targets (Model-Focused)
- Collect empirical hallucination statistics (N frames across varied conditions) → measure object mismatch rate & rationale factuality alignment.
- Retrieve parameter sizes & inference benchmarks for DriveLM baseline & Vista for resource planning.
- Investigate availability of smaller distilled driving VLM adapters (search HuggingFace for “driving” + “vlm” + size filters) to compare cost-benefit vs custom LoRA.

---

### Operational Design Domain (ASAM OpenODD) Integration
Incorporating ASAM OpenODD concepts ensures our risk pipeline’s Exposure (E) assessment and Trigger Condition articulation are explicitly bounded by the declared ODD, improving traceability and preventing misclassification of scenarios outside intended operational scope.

#### Key OpenODD Concepts (Mapped)
| OpenODD Concept | Description (Standard) | Pipeline Mapping | Implementation Note |
| ---------------- | ---------------------- | ---------------- | ------------------- |
| ODD (Declared Domain) | Set of allowed environmental, infrastructural, traffic, temporal & dynamic conditions | Baseline constraints for validating whether a frame is in-domain | Pre-load compiled YAML/CSV ODD spec → build fast predicate evaluators. |
| OD (Operational Domain) | Abstract model of possible operating conditions | Template schema for generating IR-derived condition vectors | Use OD taxonomy to structure primitives (weather, road_type, illumination). |
| COD (Current OD) | Instantiated real-time (or batch) observed subset of ODD | Frame-level condition snapshot (illumination_level, weather, road_context) | Compute COD from perception classifiers & metadata. |
| TOD (Target OD) | Future intended expansion of ODD | Roadmap for synthetic augmentation & dataset selection strategy | Mark triggers absent in current data but present in TOD for gap analysis. |
| Modular Inclusion/Exclusion Rules | Parametric constraints (e.g., no operation in heavy snow) | Gate risk scoring (if out-of-domain → mark ODD_violation) | Insert pre-risk gate returning structured violation record. |
| Multi-format Interoperability | YAML ↔ Spreadsheet ↔ OpenSCENARIO DSL | Unified ingestion pipeline -> internal normalized JSON schema | Parser abstraction with checksum logging for provenance. |

#### Exposure Classification Alignment
Current Exposure quantile approach must reference only in-domain frequency. Frames flagged outside ODD should NOT dilute exposure statistics; instead they produce ODD_violation events for separate safety case tracking.

Proposed Revision:
1. Maintain two counters: exposure_in_domain, violations_out_of_domain.
2. Exposure E-level mapping uses frequency distribution conditioned on ODD acceptance only.
3. Add field `odd_context` to final JSON:
```json
{
  "odd_context": {
    "in_domain": true,
    "violations": [],
    "matching_profile_id": "urban_daylight_rain_light_v1"
  }
}
```
4. If violation: set `in_domain: false`, enumerate violated clauses (e.g., `{"violations":[{"dimension":"weather","expected":"snow_none","observed":"snow_heavy"}]}`).

#### Trigger Condition Normalization via ODD Taxonomy
Map internal trigger tokens to OpenODD environmental & dynamic dimensions (illustrative subset):
| Internal Trigger | OpenODD Dimension | Example Taxonomy Value | Normalization Strategy |
| ---------------- | ----------------- | ---------------------- | ---------------------- |
| low_illumination | illumination      | dusk_low_lux           | Quantize luminance → taxonomy bins; store bin code. |
| rain             | weather_precip    | rain_light             | Precip classifier outputs intensity class aligned to ODD enumeration. |
| snow_light       | weather_precip    | snow_light             | If outside declared ODD (no_snow) → violation before risk scoring. |
| fog              | atmosphere        | fog_moderate           | Visibility metric → thresholded mapping + confidence. |
| unusual_object   | object_presence   | object_rare            | Anomaly detector converts high anomaly score into ODD rarity token. |
| occlusion        | visibility        | partial_occlusion      | Mask overlap & depth ordering derive discrete occlusion class. |

#### ODD-Aware Risk Processing Flow Adjustment
```mermaid
flowchart LR
  A[Frame IR] --> B[Compute COD Vector]
  B --> C[Validate vs ODD Spec]
  C -->|In Domain| D[Feature→Primitives]
  C -->|Violation| V[Record ODD Violation JSON]
  D --> E[Rule Engine]
  E --> F[LLM Rationale]
  F --> G[Consolidate JSON]
  V --> G
  G --> H[Provenance & Audit Log]
```

#### Data Structures
ODD Spec Normalized (internal JSON after parsing YAML/CSV):
```json
{
  "id": "baseline_city_v1",
  "environment": {
    "illumination": ["daylight", "dusk_low_lux"],
    "weather_precip": ["none", "rain_light"],
    "atmosphere": ["clear", "fog_light"],
    "snow": ["none"]
  },
  "road_infrastructure": {"road_type": ["urban_multi_lane"], "speed_limit_max_kph": 70},
  "traffic_participants": {"pedestrian_density": "medium", "cyclist_density": "medium"}
}
```

COD Vector Example (derived per frame):
```json
{
  "illumination": "dusk_low_lux",
  "weather_precip": "rain_light",
  "atmosphere": "clear",
  "snow": "none",
  "road_type": "urban_multi_lane",
  "speed_limit_estimate_kph": 50
}
```

#### Gap & Coverage Analysis
Maintain ODD coverage report summarizing proportion of processed frames per allowed enumeration value; highlight zero-frequency allowed values (prompting targeted data augmentation or focused scenario synthesis).

Metric Additions:
- `odd_coverage_gap_rate`: (# allowed values never observed) / (total allowed values).
- `odd_violation_rate`: (# violation frames) / (total frames processed).

#### Safety Case Benefits
- Clear separation of in-domain risk classification vs out-of-domain detection (supports SOTIF unknown scenario management & ISO 26262 context definition).
- Audit trace linking each JSON record to ODD spec checksum ensures configuration integrity.

#### Open Questions (OpenODD)
- Do we need dynamic ODD adaptation (e.g., degrade mode when certain sensors fail) tracked as TOD delta? 
- Strategy for merging multiple ODD specs if system variants (e.g., region-specific speed limits) coexist.
- Versioning policy for ODD spec evolution—trigger recalculation of historical Exposure metrics or maintain lineage?

Cross-link: Governance/versioning decisions tracked in Consolidated Open Questions.

#### Next Research Targets (ODD-Focused)
- Evaluate OpenODD YAML schema subsets needed for minimal viable integration (prioritize environment + road infrastructure + participant density).
- Investigate automatic alignment scripts (taxonomy diff) to detect drift between internal trigger taxonomy & OpenODD enumerations.
- Define test harness: synthetic COD vectors (edge cases) → expected accept/violation outcomes for regression.

---

### Pipeline Flow Diagram
```mermaid
flowchart LR
  A[Video Input] --> B[Frame Extraction]
  B --> C[Motion/Scene Change Gating]
  C --> D[Embedding (DINOv2 + CLIP)]
  D --> E[K-Medoids Clustering]
  E --> F[Keyframes]
  F --> G[Perception (Mask2Former + Det + Env Classifiers)]
  G --> H[Intermediate Representation]
  H --> I[Safety Primitive Derivation]
  I --> J[Rule Engine (S/E/C suggestions)]
  I --> K[LLM Rationale Generation]
  J --> L[Risk Consolidation]
  K --> L[Risk Consolidation]
  L --> M[Final JSON Output]
  subgraph Traceability
    B --> T1[Provenance Log]
    D --> T1
    G --> T1
    K --> T1
    L --> T1
  end
```

### Example Final JSON (Illustrative)
```json
{
  "Scene Description": "Rainy dusk urban street with low visibility; pedestrian near curb and cyclist ahead.",
  "Relevant Objects": ["person", "rider", "traffic_light", "car"],
  "Trigger Conditions": ["low_illumination", "rain", "occlusion"],
  "Severity": "S2",
  "Exposure": "E3",
  "Controllability": "C2",
  "S_Rationale": "Potential serious injury if pedestrian steps into lane in low visibility.",
  "E_Rationale": "Rainy dusk scenarios occur moderately often in target domain.",
  "C_Rationale": "Reduced visibility and partial occlusion make timely driver reaction harder."
}
```


## Technical Scenarios

### Video -> Key Frame Selection & Safety-Relevance Ranking
Alternatives:
1. Uniform Temporal Sampling + Redundancy Filtering
  - Pros: Deterministic, easy to audit.
  - Cons: Low sensitivity to transient hazards, produces redundant similar frames.
2. Motion / Scene Change Detection + K-Medoids on Embeddings (DINOv2 or CLIP)
  - Pros: Balances temporal coverage & semantic diversity; medoids are actual frames; scalable with subsampling.
  - Cons: Requires tuning cluster count; potential to miss extremely short rare events if gating thresholds high.
3. Determinantal Point Process (DPP) Selection over Embedding Candidate Set
  - Pros: Strong diversity guarantee; parameter-light after kernel selection.
  - Cons: Cubic selection cost for large candidate pools; harder to explain selection to safety auditors.
4. Learning-based Summarization (RL / Supervised Safety Relevance Ranker)
  - Pros: Can optimize directly for hazard relevance metrics (e.g., inclusion of rare weather/pedestrian conflict situations).
  - Cons: Requires labeled hazard relevance dataset; risk of distribution shift.

Preliminary Preferred Approach: (2) Gated candidate detection (scene change via embedding cosine distance > δ OR motion magnitude > τ OR trigger-condition classifier spike) followed by K-Medoids clustering to select N keyframes (target ~30–50 per 10 min segment). Include forced frames when environmental classifier confidence crosses thresholds (e.g., onset of rain, transition daylight→dusk) to ensure capture of evolving conditions (SOTIF unknown scenario coverage).

Safety & Traceability Considerations:
- Record for each candidate: frame_idx, sha256, motion_metric, embed_hash, selected_flag, selection_reason (medoid|forced_trigger|none).
- Deterministic seeds for embedding model & clustering for reproducibility.
- Parameter snapshot hashed into config_digest stored with output JSONs (supports ISO 26262 Part 8 configuration control).

Open Questions:
- Empirically derived thresholds δ, τ: need pilot run & ROC on detection of environmental transitions.
- Weighted clustering (giving higher weight to frames containing vulnerable road users) to bias selection toward safety-critical content—trade-off with diversity.

Cross-link: See Consolidated Open Questions for prioritization.

Metrics to Track:
- Coverage: % of annotated hazard events whose frames appear among keyframes.
- Redundancy: Average pairwise cosine similarity among selected frames (target below 0.85).
- Latency: Time difference between true trigger onset & first selected frame (target < 2s).

Decision Rationale: Approach (2) maximizes explainability (actual medoid frames) and computational practicality while still capturing semantic diversity and trigger transitions; superior traceability vs DPP and lower data labeling burden vs RL summarization.

### Perception & Scene Understanding Stack
Component Options:
- Detection: YOLOv8 (speed) vs Mask2Former (panoptic instance masks) vs hybrid.
- Segmentation: SegFormer (efficient semantic) vs Mask2Former (unified) — trade-off between specialization & consolidation.
- Environment Conditions: Lightweight classifiers (rain, snow, fog, illumination level) using global & local features (contrast, brightness distribution + ViT head).
- Anomaly Detection: DINOv2 embedding distance; threshold via tail distribution (e.g., 95th percentile) + optional reconstruction error ensemble.
- Occlusion Estimation: From panoptic mask overlaps & bounding box intersection ratios.

Preferred Preliminary Stack:
- Mask2Former for panoptic segmentation (single architecture reduces tool chain complexity, supports occlusion reasoning).
- Supplement small-object detector if empirical small object miss rate > threshold (e.g., traffic_cone AP drop).
- DINOv2 embeddings for anomaly & diversity tasks.
- CLIP embeddings for caption support & semantic clustering alignment.

Intermediate Representation (IR) Draft:
```json
{
  "frame": <int>,
  "objects": [
    {"id": 12, "class": "pedestrian", "bbox": [x,y,w,h], "mask_id": 5, "confidence": 0.91, "entropy": 0.23, "occlusion": 0.4, "anomaly_score": 0.02, "is_uncommon": false}
  ],
  "environment": {"illumination_level": "low", "weather": "rain", "visibility_metric": 0.62},
  "anomalies": [{"type": "uncommon_object", "score": 0.88}],
  "embeddings": {"dino_hash": "...", "clip_hash": "..."},
  "provenance": {"seg_model": "mask2former_vX", "det_model": "(if any)", "timestamp_ms": 1234567}
}
```

Uncertainty Capture:
- Store per-object predictive entropy & calibration version; aggregate frame-level uncertainty summary.

Validation Hooks:
- Cross-check object count consistency between detection & panoptic outputs.
- Sanity checks: illumination_level correlates with average pixel intensity; fallback rule triggers if mismatch > threshold.


### Risk Attribute Estimation & JSON Generation
Layered Approach:
1. Feature Extraction: Distill IR into safety primitives (vru_in_path, low_visibility, occluded_object, unusual_object, speed_context(optional)).
2. Rule Engine: Deterministic mapping tables (e.g., vru_in_path & low_visibility -> candidate higher Severity & Controllability difficulty).
3. Statistical Exposure Model: Maintain operational profile frequencies of environmental combos; map to E1–E4 quantiles (rare -> lower exposure classification unless domain-specific ODD states it is common).
4. LLM Rationale Drafting: Constrained prompt with enumerated output slots; temperature ≤ 0.2; enforce JSON schema via post-parse validation.
5. Verification: Compare LLM categorical outputs to rule engine suggestions; if divergence beyond allowed matrix, prefer conservative (higher risk) rule output and flag discrepancy.

Severity Heuristic Examples:
- Pedestrian / rider conflict course & short time-to-collision surrogate (< 2.0s) -> S2–S3 candidate.
- Only static traffic_cone far from lane -> S0–S1.

Controllability Factors:
- Occlusion ratio > 0.6 & sudden emergence -> escalate to C2/C3.
- Clear visibility + early detection (> 3.5s TTC) -> C0/C1.

Exposure Derivation:
- Rolling window frequency of condition tuple (weather, illumination, particulate) vs baseline distribution; percentile mapping: top 10% frequency -> E4, 10–30% -> E3, 30–60% -> E2, < 60% -> E1 (tunable; requires domain calibration).

Prompt Template (Pseudo):
"You are a safety analysis assistant. Using primitives: {primitives_json}. Provide fields: scene_description (1 sentence), severity S0-S3, exposure E1-E4, controllability C0-C3, and rationales each ≤ 18 words focusing on injury potential, occurrence frequency, avoidance difficulty."

Hallucination Mitigation:
- Disallow introduction of objects not present in primitives; regex enforce list membership.
- If mismatch detected, automatically regenerate with stricter system instruction.


### Traceability, Audit & Safety Case Artifacts
Metadata Schema (per final JSON record):
```json
{
  "frame_sha256": "...",
  "source_video_id": "vid_001",
  "frame_timestamp_ms": 1234567,
  "model_versions": {"seg": "mask2former_vX", "det": "yolov8m_vY", "embed": "dino_v2_base", "llm": "llava-1.5-13b"},
  "config_digest": "sha256:...",
  "selection_reason": "medoid",
  "uncertainty": {"avg_object_entropy": 0.31, "env_classifier_conf": {"rain": 0.92}},
  "rationale_prompt_hash": "sha256:...",
  "llm_response_hash": "sha256:...",
  "audit_chain_prev": "sha256:prev_record",
  "audit_chain_curr": "sha256:this_record"
}
```

Audit Log Strategy:
- Append-only JSONL or Parquet with chained hashes for tamper evidence.
- Periodic snapshot & signature (e.g., GPG) for external audit ingestion.

Safety Case Alignment:
- Supports ISO 26262 Part 8 (configuration, change, documentation) and Part 9 (risk classification reproducibility).
- Supports SOTIF by logging anomaly detection & uncertainty for analysis of unknown unsafe scenarios.

Open Traceability Enhancements:
- Tool qualification considerations (confidence metrics) for LLM & perception components.
- Automated diff generator between pipeline versions highlighting changes in S/E/C distributions.

---
Document will be iteratively enriched with evidence-backed findings, selected architectures, and implementation-ready examples.

## Calibration & Uncertainty Experimental Protocol

### Scope
Establish reproducible, quantitative calibration & uncertainty evaluation for all probabilistic / confidence outputs in the pipeline prior to safety rationale integration. Targets: detection confidences, panoptic segmentation class probabilities (if exposed), environment condition classifiers (illumination, weather, fog/visibility), anomaly detector scores, trigger-condition transition detectors, and (optionally) LLM categorical outputs (agreement metrics vs rule engine rather than probability calibration).

### Goals
- Quantify miscalibration (Expected Calibration Error, Maximum Calibration Error) and predictive quality (Brier, NLL) per modality & environmental slice.
- Derive post-hoc calibration transforms (Temperature Scaling, Isotonic Regression, Dirichlet Calibration for multi-class) with versioned registry entries.
- Select anomaly & trigger thresholds using principled criteria (Youden J, cost-weighted risk function) while preserving safety-oriented recall for hazardous / rare conditions.
- Provide acceptance criteria gating model promotion into safety assessment workflow.

### Data Splits & Stratification
| Split | Purpose | Composition Strategy | Notes |
| ----- | ------- | -------------------- | ----- |
| Train (Perception Base) | Base model fine-tune (if any) | External to calibration protocol (frozen before calibration) | Avoid leakage. |
| Calibration | Fit scaling / isotonic models | Stratified by: illumination (day/day-dusk/night_low_lux), weather (clear/light_rain/heavy_rain/fog/snow*), object density (low/med/high) | Use multi-source mixture: nuScenes + ACDC + BDD100K + Foggy Cityscapes + nuImages. |
| Validation | Threshold selection & early stopping | Same stratification bins; ensure ≥ N=500 samples per dominant class bin when possible | Rare bins may be combined (e.g., heavy_snow+moderate_snow) if insufficient volume. |
| Test (Hold-out) | Final unbiased metrics | Strictly no reuse in calibration fitting | Provides reported numbers for safety artifacts. |
| Stress / OOD | Stress testing (unseen conditions) | Rare weather (dense fog, snow heavy, night rain glare), synthetic augmentations | Used for overconfidence detection (Confidence vs Accuracy curves). |

*If snow extremely scarce in nuScenes → rely on ACDC / synthetic augmentation; note provenance.

Sampling Weights: When combining datasets, weight per frame inversely to dataset frequency of target condition to prevent calibration dominated by majority (e.g., clear daytime urban). Maintain per-frame `source_dataset` metadata in IR for audit.

### Metrics Definitions (Per Component)
- Detection (object-level): mAP (for sanity), ECE (binning 15 bins adaptive), MCE, Brier Score (treat per-class one-vs-rest), NLL.
- Segmentation: Mean IoU, per-class ECE (pixel-level; optionally reduce via histogram approximation), Calibration Error at Foreground vs Background separation.
- Condition Classifiers (illumination/weather/fog): Accuracy, Macro F1, ECE, AUROC (per one-vs-rest), AUPRC for rare classes (e.g., fog_dense), Expected Threat Score (if multi-label environmental tags emerge).
- Anomaly Detector: AUROC (normal vs anomaly), AUPRC (anomaly positive), False Negative Rate at 95% True Positive Rate, Coverage vs Risk curves, Empirical CDF of anomaly scores for tail modeling.
- Trigger Transition Detector: Time-to-detection latency distribution (median, 90th percentile), Precision/Recall at chosen threshold, ECE of transition probability (if modeled probabilistically).
- LLM Agreement: Categorical agreement rate vs rule engine for S/E/C; Disagreement severity (Δ ordinal) distribution; Hallucination Rate (object mention not in IR) — treat as quality not calibration metric.
- Overall Reliability: Prediction Interval Coverage Probability (if any probabilistic intervals derived, e.g., TTC distribution) vs nominal.

### Calibration Methods & Selection Logic
| Output Type | Candidate Methods | Selection Criterion | Notes |
| ----------- | ----------------- | ------------------- | ----- |
| Detector confidences | Temperature Scaling, Vector Scaling, Dirichlet Calibration | Lowest NLL on validation with ECE improvement ≥ X% | If per-class bias persists, escalate to Dirichlet. |
| Segmentation logits | Temperature Scaling (global), Class-wise TS, Isotonic (per aggregated logits) | mIoU unchanged (Δ < 0.2%) & ECE reduced | Monitor memory cost for class-wise. |
| Condition classifiers | Platt Scaling, Isotonic Regression | Lowest Brier + stable monotonic reliability curve | Use isotonic if non-monotonic reliability observed. |
| Anomaly score (distance) | Score normalization via Gaussian tail fit, EVT (Generalized Pareto), Quantile Threshold | Target TPR ≥ 0.95 at FPR ≤ 0.10 | EVT if sufficient tail sample size (> 200). |
| Trigger transitions | Hysteresis thresholds (θ_on, θ_off), Bayesian updating | Minimize latency while keeping FP/min ≤ target | Record both thresholds in config digest. |

### Threshold Setting Procedure (Example: Anomaly)
1. Collect anomaly scores for calibration split (normal frames) & validation split (labeled anomaly frames from Uncommon / Appearance / Posture categories + synthetic rare injections).
2. Fit tail model (e.g., Generalized Pareto) to top k% (e.g., 5%) of normal distribution.
3. Compute threshold at desired exceedance probability (e.g., 0.995) or optimize Youden J on validation.
4. Evaluate on test + stress: ensure FNR_anomaly ≤ target (e.g., 0.05). If exceeded → adjust to conservative (lower threshold) and re-report FPR impact.

### Acceptance Criteria (Initial Targets)
| Component | Metric | Threshold (Target) | Rationale |
| --------- | ------ | ------------------ | --------- |
| Detection | ECE | ≤ 0.05 | Ensures calibrated probabilities for confidence-based rule escalation. |
| Detection | MCE | ≤ 0.15 | Bound worst-case bin deviation supporting conservative reasoning. |
| Segmentation | Pixel ECE (fg) | ≤ 0.07 | Foreground accuracy critical for occlusion & VRU proximity. |
| Illumination Classifier | Macro F1 | ≥ 0.85 | Balanced performance across dusk/low_lux, etc. |
| Weather Classifier | Rare (fog/snow) Recall | ≥ 0.90 | Minimize missed adverse conditions (safety). |
| Anomaly Detector | FNR @ 90% precision | ≤ 0.10 | High recall of potential unknown objects. |
| Transition Detector | Median Latency | ≤ 2 frames | Rapid detection for onset triggers (rain start). |
| LLM Agreement | Ordinal Δ (median) | 0 | Prefer rule-aligned rationales baseline. |
| LLM Hallucination | Rate | ≤ 0.5% frames | Prevent justification contamination. |

All criteria failing → block promotion; require remediation (recalibrate, retrain classifier, threshold adjustment) and re-run.

### Reporting Template (Per Model Version)
```json
{
  "model_component": "detector_vY",
  "dataset_mix": {"nuScenes":0.5, "ACDC":0.2, "BDD100K":0.2, "FoggyCityscapes":0.1},
  "metrics": {
    "ece": 0.036,
    "mce": 0.11,
    "brier": 0.082,
    "nll": 0.942
  },
  "calibration_method": "temperature_scaling",
  "temperature": 1.27,
  "validation_timestamp": "2025-09-16T21:32:00Z",
  "calibration_digest": "sha256:...",
  "acceptance": true,
  "notes": "ECE improved from 0.091 → 0.036; no mAP change (Δ<0.1%)."
}
```

### Reproducibility & Traceability
- Persist raw reliability diagram bin stats (counts, mean_confidence, accuracy) for each slice (illumination × weather).
- Store calibration artifacts (temperature scalar, isotonic model pickled) with versioned hash; reference in final JSON `provenance.calibration`.
- Hash full calibration configuration (dataset list + weighting + random seed + git commit) into `calibration_digest`.

### Risks & Mitigations
| Risk | Impact | Mitigation |
| ---- | ------ | ---------- |
| Overfitting isotonic (small rare class samples) | Inflated confidence generalization error | Minimum sample per bin; fallback to temperature scaling. |
| Dataset shift (deployment vs calibration mix) | Drifted confidence reliability | Periodic online recalibration trigger (monitor live ECE proxy). |
| EVT tail instability | Unstable anomaly thresholds | Require tail goodness-of-fit test (KS or QQ) before acceptance. |
| Latency vs accuracy trade in transition detection | Delayed trigger recognition | Hysteresis tuning with cost function weighting latency higher than false positives. |

### Open Items (Calibration)
- Empirical evaluation of adaptive binning vs fixed bin counts for ECE (choose approach with variance reduction).
- Decide on unified multi-task calibration (vector scaling) vs per-class scaling for detectors.
- Explore temperature scaling separately per environmental slice if global fails to reduce high-lux vs low-lux discrepancy.

---

## Weather & Illumination Classifier Sources

### Objective
Identify authoritative datasets & modeling strategies to robustly classify environmental & visibility conditions aligned with internal trigger taxonomy and OpenODD enumerations, ensuring high recall for adverse / rare states and support for Exposure calculation.

### Target Trigger Taxonomy (Environment)
| Category | Internal Token | Description | Maps To (OpenODD Dimension) |
| -------- | -------------- | ----------- | --------------------------- |
| Illumination | low_illumination | Dusk/night low luminance | illumination |
| Illumination | glare | Overexposed/high dynamic range causing visibility reduction | illumination/visibility |
| Weather | rain_light / rain_heavy | Precipitation intensity tiers | weather_precip |
| Weather | snow_light / snow_heavy | Snowfall tiers (if in ODD) | weather_precip/snow |
| Atmosphere | fog_light / fog_dense | Visibility impairment via particulates | atmosphere |
| Visibility | low_visibility | Aggregate condition (fog, heavy rain/snow, glare) | visibility |

### Candidate Datasets Summary
| Dataset | Focus / Conditions | Size (Approx) | Weather / Illumination Coverage | License | Pros | Limitations |
| ------- | ------------------ | ------------- | ------------------------------- | ------- | ---- | ----------- |
| ACDC (Adverse Conditions) | Fog, rain, snow, night | 4006 images (train/val/test) | Strong adverse weather & night | CC BY-NC-SA 4.0 | High-quality severe conditions; semantic masks | Non-commercial; limited temporal continuity |
| BDD100K | Diverse driving (day/night, weather) | 100K videos + labels | Day, dawn/dusk, night, rain, snow, fog (limited) | Various (research) | Large scale; temporal sequences | Some weather labels sparse/inconsistent; class imbalance |
| Cityscapes | Urban daytime + limited variations | 5000 fine / 20K coarse | Mostly clear daytime | CC BY-NC 4.0 | High-quality segmentation baseline | Poor adverse weather/night coverage |
| Dark Zurich / Nighttime Driving | Night / twilight | ~3041 annotated (various) | Night, twilight | Research (varies) | Focused night domain adaptation resource | Limited weather diversity |
| Foggy Cityscapes | Synthetic fog from Cityscapes | Derived (multiple fog densities) | Fog (parametric) | Same as Cityscapes | Controlled fog intensity for calibration curves | Synthetic only (domain gap) |
| nuImages | Expansion of nuScenes images | 93K images | Additional variability (illumination, some rain) | nuScenes non-commercial | Matches nuScenes ontology & sensors | Still limited snow/fog |
| ACDC Night Subset | Night adverse combos | Subset of ACDC | Night + weather intersection | CC BY-NC-SA 4.0 | Combined adverse states | Smaller sample size |
| Rain Snow Synthetic Augmentations (Custom) | Generated via physics/GAN | Configurable | Rain streaks, snow particles, wet reflections | Derived (internal) | Fill missing heavy classes | Risk of unrealistic artifacts if unvalidated |

### Recommended Dataset Blending Strategy
1. Base Neutral Set: nuImages + (clear daytime from BDD100K) for baseline illumination distribution.
2. Adverse Augmentation: ACDC + Foggy Cityscapes (synthetic) for fog & snow representation.
3. Night & Transition: Dark Zurich twilight/night + BDD100K dusk frames.
4. Synthetic Tail Injection: Controlled generation for heavy_rain_heavy, snow_heavy (if not present) — restricted to training only; never in calibration/test unless flagged as synthetic.

Maintain per-image metadata: {source_dataset, is_synthetic, condition_label, original_label_confidence}.

### Label Normalization Pipeline
1. Collect raw condition labels (dataset-specific fields).
2. Map to canonical internal taxonomy (mapping table versioned).
3. Resolve conflicts (e.g., BDD frame labeled both dawn & overcast) using precedence rules (explicit precipitation > illumination ambiguity).
4. Assign composite low_visibility if any of: fog_* OR heavy_rain OR snow_heavy OR glare.
5. Export consolidated CSV: frame_id, canonical_condition(s), source_dataset, synthetic_flag.

### Model Architecture Candidates
| Architecture | Size (Variant) | Pros | Cons | Use Case |
| ------------ | -------------- | ---- | ---- | -------- |
| EfficientNetV2-S | ~24M params | Strong accuracy/latency trade-off | May underperform on high HDR/glare without augmentation | Baseline classifier backbone |
| ConvNeXt-T | ~28M | Modern conv performance, robust features | Slightly heavier inference | Alternative baseline |
| ViT-B/16 (pretrained) | ~86M | Strong transfer & attention interpretability | Higher compute | Multi-label condition classification |
| Swin-T | ~29M | Hierarchical attention good for scale variance (rain streaks vs global illumination) | Moderate complexity | Fog/rain multi-scale cues |
| Lightweight Head on DINOv2 Feats | (frozen backbone) | Reuse existing embeddings; reduces duplication | Embedding domain gap for weather semantics | Fast integration path |

Recommendation: Start with frozen DINOv2 embedding + shallow MLP head (fast to prototype). If recall for rare classes (snow_heavy, fog_dense) < threshold → escalate to ViT-B/16 fine-tune with targeted augmentation.

### Multi-Label vs Multi-Class
Adopt multi-label classification (sigmoid outputs) enabling concurrent tags (e.g., dusk + light_rain + glare). Derive single-valued illumination bucket for OpenODD mapping post-hoc (priority order: snow/sleet > rain > fog > glare > low_illumination > daylight).

### Data Augmentation
| Augmentation | Purpose | Constraints |
| ------------ | ------- | ----------- |
| HDR Exposure Shift | Simulate glare / low_lux | Avoid unrealistic sensor noise distribution |
| Gaussian Fog Layer (vol depth) | Fog density interpolation | Validate perceptual realism sample panel |
| Rain Streak Synthesis | Increase rain variability | Parameter log for reproducibility |
| Snow Particle Overlay | Introduce snow accumulation look | Use physically inspired kernel distribution |
| Contrast / Dehaze Ops | Domain generalization | Keep within plausible sensor pipeline ranges |

### Evaluation Slices
Report metrics per (illumination × precipitation) pair; ensure highlight of tail bins with sample counts.

### Calibration Integration
Post-training, feed classifier logits into calibration protocol (above). Store `env_classifier_calibration_id` in provenance.

### Trigger Confidence Handling
Define min recall for enabling trigger: if calibrated probability for rare adverse condition (fog_dense) ≥ θ_high (e.g., 0.75) → enable; if between θ_low and θ_high (e.g., 0.45–0.75) → soft flag requiring corroboration (visibility_metric threshold). Below θ_low → suppressed.

### Risks & Mitigations (Environment Classifiers)
| Risk | Impact | Mitigation |
| ---- | ------ | ---------- |
| Dataset labeling inconsistency (BDD100K) | Noisy supervision lowers calibration | Confidence-weighted loss; relabel small QA subset. |
| Synthetic artifacts bias model | Overfitting to artifact cues | Domain critic model; exclude synthetic from calibration/test. |
| Class imbalance (fog_dense, snow_heavy) | Poor recall on rare hazards | Focal loss / class-balanced weighting; oversample with augmentation. |
| Multi-label confusion | Ambiguous conditions degrade precision | Hierarchical decision layer post logits (priority rules). |

### Open Items (Environment Sources)
- Need authoritative coverage statistics of each condition in blended dataset for Exposure normalization baseline.
- Validate glare detection heuristics (median local saturation vs learned classification) — decide hybrid solution.
- Determine minimal per-condition sample counts for stable calibration (initial heuristic: ≥ 300 frames per rare class).

---

## Consolidated Open Questions
- (Calibration) Adaptive vs fixed bin ECE approach decision pending empirical variance study.
- (Calibration) Global vs slice-wise temperature scaling for detectors in heterogeneous illumination.
- (Calibration) Unified multi-task calibration viability for detectors vs per-class scaling trade-off.
- (Environment) Minimum sample threshold per rare condition for reliable recall estimation (target quantification).
- (Environment) Glare detection: purely photometric heuristic sufficiency vs need for learned classifier.
- (ODD) Versioning & lineage strategy when ODD spec changes (recompute historical exposure or freeze?).
- (Models) LLaVA domain adaptation necessity after baseline hallucination audit.
- (Models) Parameter-efficient tuning method selection criteria (QLoRA vs LoRA) for reproducibility.
- (nuScenes) Weather inference augmentation path (ACDC blend vs synthetic first) prioritization.


## Summary of Selected Approaches (Current)
- Keyframe Selection: Motion/scene change gating + K-Medoids over DINOv2(+CLIP) embeddings with forced trigger inclusion.
- Perception: Mask2Former unified panoptic + optional small-object detector; DINOv2 & CLIP for embeddings/anomaly & caption support.
- Risk Mapping: Hybrid deterministic rule engine + constrained multimodal LLM rationale synthesis with conservative override.
- Traceability: Hash-chained provenance records with full model/config/version metadata for each JSON.

## Open Questions (Next Iteration Targets)
- Threshold calibration methodology for gating & anomaly detection (propose pilot experiment spec).
- Exposure quantile mapping validation against real ODD statistical logs.
- Tool confidence / qualification strategy for LLM component (metrics & fallback criteria).

## Implementation Readiness Assessment
- Architectural patterns defined and justified ✅
- Evidence log populated with primary model references & ISO 26262 concepts ✅
- Example IR, config, final JSON, and flow diagram provided ✅
- Remaining risk: empirical calibration & uncertainty quantification strategy details ⏳

