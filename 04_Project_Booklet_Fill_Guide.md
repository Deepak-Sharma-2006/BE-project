# Project Work Book Pen-Fill Guide (2026–2027)

**Target Document:** [For Exam_1_Project Booklet_2026_2027_Hardcopy.pdf](file:///d:/BE_Project/For%20Exam_1_Project%20Booklet_2026_2027_Hardcopy.pdf)  
**Project Scope:** Stage I (Semester I — ~30% Progress: Literature Survey, IEEE SRS, Mathematical & UML Design, Native `672×672` Tiling + `ExG` PICD Prototype).  
**Note:** Write neatly in blue/black ballpoint pen; keep `Date` and `Sign of Guide` columns blank until signed by **Prof. Sabanaz Peerzade**.

---

## 1. Page 1 — Registration Form Fields

| Booklet Field | Exact Value to Write |
|---|---|
| **Group/Project ID** | `G` \| `1` \| `3` \| *(leave 4th box blank or write `G13` centered across boxes)* |
| **Team Members — 1.** | `Taksh Bansod (PRN / Exam Seat No: 72307035M)` |
| **Team Members — 2.** | `Mohit Deore (PRN / Exam Seat No: 72444267H)` |
| **Team Members — 3.** | `Deepak Sharma (PRN / Exam Seat No: 72307158G)` |
| **Team Members — 4.** | `Pratik Kadam (PRN / Exam Seat No: 72231144D)` |
| **Project Title** | `GeoWeed: Physics-Informed Chlorophyll Decoupling and Canopy-Gated Feature Pyramids for Aerial Aquatic Weed Segmentation` |
| **Project Guide** | `Prof. Sabanaz Peerzade` |
| **Area of the Project** | `Deep Learning / Computer Vision / Remote Sensing` |
| **Sponsored/In house** | `In-house (Option C: Internal Project)` |
| **Name of the sponsoring organization** | `N/A (Internal Project)` |
| **Name of the External Guide** | `N/A` |
| **Phone Number** | `N/A` |
| **Email Id** | `N/A` |

---

## 2. Page 16 — Undertaking by Students

> **Printed Booklet Typo Notice:** Page 16 prints `"for the academic year 2020 -2021"`. Confirm with the Project Guide/Coordinator, then neatly draw a single horizontal line through `2020 -2021` and write `2026 - 2027` above it before signing.

- **Project Title Blank:** `GeoWeed: Physics-Informed Chlorophyll Decoupling and Canopy-Gated Feature Pyramids for Aerial Aquatic Weed Segmentation`
- **Student Names & Signatures (Rows 1–4):**
  1. `Taksh Bansod` — *(Signature)*
  2. `Mohit Deore` — *(Signature)*
  3. `Deepak Sharma` — *(Signature)*
  4. `Pratik Kadam` — *(Signature)*

---

## 3. Weekly Progress Log Entries (Semester I — June to October 2026)

*Synchronized to Booklet Section 5 Schedule (p. 18) and ~30% Stage I completion.*

| Week | Period | Activity / Progress Summary (Write in Log) |
|---|---|---|
| **Week 1** | Mid-June (Wk 3 Jun) | Formed Group G13 (4 members); selected Option C (Internal Project); registered domain in UAV aquatic weed segmentation. |
| **Week 2** | Late June (Wk 4 Jun) | Surveyed 10+ IEEE/Nature papers (incl. Istiak et al. *AqUavplant* 2024, FPN, ExG, Lovász-Softmax); drafted initial Synopsis & target conferences. |
| **Week 3** | 1st Week July | Delivered Project Synopsis presentation; identified 0.04 cm/px GSD loss under 512×512 resizing and 79.28% open-water skew. |
| **Week 4** | 2nd Week July | Project finalized and allotted Internal Guide **Prof. Sabanaz Peerzade**; confirmed PyTorch 2.4 / Tesla T4 (16 GB VRAM) stack. |
| **Week 5** | 3rd Week July | Submitted Final Synopsis with ACM keywords, 18-paper bibliography plan, and 2-semester execution schedule. |
| **Week 6** | 4th Week July | Completed **Review-I** covering Problem Statement, Motivation, Objectives, and Literature Survey gap analysis. |
| **Week 7** | 1st Week Aug | Acquired AqUavplant dataset (197 4K orthomosaics); designed strict scene-level 70/15/15 split (`seed=42`: 137/29/31 flights) and 12-class clip `[0..11]`. |
| **Week 8** | 2nd Week Aug | Authored IEEE SRS (`FR-1`..`FR-5`, NFRs, Normal/Exceptional flows) and computed Function Point & COCOMO effort estimates. |
| **Week 9** | 3rd Week Aug | Delivered **Review-II** on Feasibility, Scope, Risk Plan, and standalone IEEE SRS soft copy. |
| **Week 10** | 4th Week Aug | Implemented `FR-1` & `FR-2` prototype: native 672×672 tiling (`336 px` stride, `>1%` veg + `15%` water filter) yielding `5,824` train / `1,293` val `mmap` `.pt` tensors. |
| **Week 11** | 1st Week Sept | Formulated IDEA Matrix, set-theoretic Mathematical Model `S={Ip, Op, Ac, Su, Ex, Fa}` (with Eq. 4 simplex `ε=10⁻⁶`), and NP-Hardness feasibility analysis. |
| **Week 12** | 2nd Week Sept | Delivered **Review-III** covering Requirement Analysis, external interfaces, analysis classes, and acceptance criteria. |
| **Week 13** | 3rd Week Sept | Built UML models (Use Case, Activity, Class, Sequence, State, Deployment, Architecture/DFD); verified `FR-3` (`ExG = 2Ĝ - R̂ - B̂` + 4-ch ResNet-34 `conv1` init). |
| **Week 14** | 4th Week Sept | Delivered **Review-IV** on System Design & UML consistency; executed Stage I unit/integration test cases on tiling bounds and 4-channel `conv1` forward pass. |
| **Week 15** | 1st Week Oct | Prepared/submitted GeoWeed manuscript (`Annex D`), compiled Annexes A–C & Referred Papers folder, and bound Stage I Preliminary Report (~30% completion). |

---

## 4. Semester-I Review Questions & Concise Answers (Pages 19–22)

### 6.1 Project Review-I (Semester-I) — *Page 19 (10 Questions)*
*Topic: Problem Statement, Motivation, objectives and Literature Review*

1. **Q:** *Does the statement gives clear identification about what project will accomplish?*  
   **A:** Yes. It specifies preserving native `0.04 cm/px` RGB UAV detail via `672×672` tiling, physics-informed `ExG` decoupling, and canopy-gated FPN segmentation to segment aquatic weeds over water.
2. **Q:** *Is the statement short and concise?*  
   **A:** Yes. It states the exact domain (UAV freshwater weed segmentation), core bottleneck (`512×512` downsampling loss & `79.28%` water skew), and proposed deep-learning solution in two sentences.
3. **Q:** *Can a person who is not familiar with the project understand scope of the project by reading the project problem statement?*  
   **A:** Yes. It explains in plain terms why manual surveys fail, how drone resizing erases small floating leaves, and how our RGB software pipeline maps weeds on a single 16 GB GPU.
4. **Q:** *The project’s objectives of study (what product, process, resource etc.) are being addressed?*  
   **A:** Product: 4K aquatic weed segmentation pipeline; Process: native-GSD tiling, `ExG` channel fusion, dual-head gating, and Hann stitching; Resource: single 16 GB Tesla T4 GPU without multispectral hardware.
5. **Q:** *Is similar type of methodology / model used for existing work?*  
   **A:** Existing AqUavplant baselines (Istiak et al., 2024) used DeepLabV3/V3+, U-Net, and Swin-T on downsampled `512×512` RGB images without `ExG` input or output-simplex canopy gating.
6. **Q:** *Is the studied literature sufficient to decide scope of the project?*  
   **A:** Yes. We reviewed 18 peer-reviewed IEEE/Nature papers covering AqUavplant `[5]`, `ExG` illumination priors `[6]`, FPN `[8]`, Lovász-Softmax `[12]`, Focal Loss `[13]`, and seamline blending `[16]`.
7. **Q:** *Are the objectives set will help to achieve goal of the project?*  
   **A:** Yes. Preserving `0.04 cm/px` tiles (`FR-2`), adding `ExG` (`FR-3`), decoupling canopy/species heads (`FR-4`), and Hann stitching (`FR-5`) directly solve small-leaf loss and water glare errors.
8. **Q:** *Does Research gap identified will lead to find motivation of project?*  
   **A:** Yes. Resizing 4K frames to `512×512` causes `31.64×` area loss and `69.22%` stratified / `52.83%` cross-location Dice ceiling; closing this resolution and glare gap motivates GeoWeed.
9. **Q:** *Does your project contribute to our society by any means and will lead to find motivation?*  
   **A:** Yes. Automated drone mapping helps environmental and irrigation agencies detect invasive hyacinth/lettuce blooms early, protecting freshwater flow, fisheries, and rural livelihoods.
10. **Q:** *Are the objectives clearly and unambiguously listed?*  
    **A:** Yes. Five measurable objectives map 1:1 to dataset splitting, native `672×672` mmap caching, `ExG` 4-channel adaptation, canopy-gated Stride-4 FPN training, and 4K Hann reconstruction.

---

### 6.2 Project Review-II (Semester-I) — *Page 20 (12 Questions)*
*Topic: Feasibility and Scope*

1. **Q:** *Is the project’s view point is understood??*  
   **A:** Yes. From both an ecological-monitoring and ML-engineering viewpoint, it delivers accurate native-4K weed maps while fitting within standard single-GPU (16 GB VRAM) memory limits.
2. **Q:** *Is the project goal statement is in alignmentwith the Sponsoring organization’s business goal and mission?*  
   **A:** This is an Internal Project (Option C; no external sponsor). It aligns directly with SCOE Computer Engineering's research mission on socially impactful AI and sustainable computing.
3. **Q:** *Who is the project’s end user?*  
   **A:** Freshwater ecologists, irrigation/watershed monitoring authorities, UAV survey analysts, and computer vision researchers evaluating high-resolution macrophyte segmentation.
4. **Q:** *What is the projected cost of producing a product?*  
   **A:** Zero software/hardware procurement cost using FOSS tools (Python 3.12, PyTorch 2.4, free cloud Tesla T4 runtime) and open-access AqUavplant data; COCOMO estimates ~6.14 person-months academic effort.
5. **Q:** *Is project achievable in specified (Time, Cost Budget)?*  
   **A:** Yes. Stage I (~30%: SRS, design, `672×672` mmap + `ExG` prototype) finishes in Oct; Stage II (~70%: 75–85 min full training, 4K Hann eval, testing) completes within Jan–March on free T4 sessions.
6. **Q:** *Are the requirements within the scope of the project?*  
   **A:** Yes. All five features (`FR-1` to `FR-5`) stay strictly within RGB orthomosaic segmentation, excluding out-of-scope drone flight hardware control or multispectral sensor acquisition.
7. **Q:** *Is the scope properly defined?*  
   **A:** Yes. Stage I covers ingestion, `seed=42` scene split, `672×672` tiling (`5,824/1,293` tiles), and `ExG` 4-ch adaptation; Stage II covers full 10-epoch FPN training, Hann stitching, and ablation evaluation.
8. **Q:** *Does the problem statement clearly define scope of the project?*  
   **A:** Yes. It bounds inputs (`3840×2160` RGB AqUavplant orthomosaics), GPU constraint (`16 GB` VRAM), core methods (`ExG`, Stride-4 FPN, canopy gating, Hann blending), and output maps.
9. **Q:** *Do the project requirements fit into available hardware?*  
   **A:** Yes. `uint8` `mmap` tensors avoid host-RAM spikes (`<13 GB`), and Stride-4 Lovász (`168×168`) + FP16 AMP keeps peak training memory around `12.9 GB` inside a `16 GB` Tesla T4 GPU.
10. **Q:** *Whether the milestones are stated completely and project timeline is given?*  
    **A:** Yes. A two-semester Gantt chart defines weekly milestones matching SPPU Schedule (p. 18): Sem I Reviews I–IV + 30% prototype by Oct; Sem II training, validation, publication, and final report by March.
11. **Q:** *Whether risks like technical risks, Operational risks, Schedule risks, business risks are identified correctly or not?*  
    **A:** Yes. Identified GPU OOM / session timeout (technical), disk space for `mmap` tensors & rare-class sparsity (operational), cloud GPU queue delays (schedule), and dataset licensing compliance (institutional).
12. **Q:** *Whether Risk prioritization is done properly or not and any back up plan is there or not?*  
    **A:** Yes. High-priority VRAM OOM is mitigated by FP16 AMP, `672×672` crops, and Stride-4 Lovász; session timeout is mitigated by epoch checkpointing (`checkpoint_best.pt`) and local fallback GPU execution.

---

### 6.3 Project Review-III (Semester-I) — *Page 21 (11 Questions)*
*Topic: Requirement Analysis*

1. **Q:** *Is information domain analysis complete, consistent and accurate?*  
   **A:** Yes. Data flow covers `3840×2160` RGB PNGs + discrete masks (`0..11`), `672×672` `uint8` `mmap` tensors (`5,824` train / `1,293` val), `4×672×672` `ExG`-augmented float tensors, and 4K probability overlays.
2. **Q:** *Is problem statement categorized in identified area and targeted towards specific area there in?*  
   **A:** Yes. Categorized under Deep Learning / Computer Vision and specifically targeted at fine-grained, small-object semantic segmentation in aerial freshwater remote sensing.
3. **Q:** *Is external and internal interfacing properly defined?*  
   **A:** Yes. External interfaces cover AqUavplant filesystem I/O, CUDA/Tesla T4 hardware, PyTorch/TorchVision APIs, and CLI/overlay outputs; internal interfaces connect `Tiling -> PICD -> FPN -> DualHeads -> Hann`.
4. **Q:** *Are requirement consistent with schedule, resources and budget?*  
   **A:** Yes. All functional/nonfunctional targets (`<90 min` training, `<=16 GB` VRAM, FOSS PyTorch stack) match our 2-semester timeline and zero-cost academic cloud/lab resources.
5. **Q:** *Are all requirements traceable to system level?*  
   **A:** Yes. Every `REQ-1.x` through `REQ-5.x` in the IEEE SRS traces directly to system features `FR-1`..`FR-5`, UML classes, and corresponding Stage I / Stage II test cases.
6. **Q:** *What is needed to make the product?*  
   **A:** Python 3.12, PyTorch 2.4 (`FP16 AMP`), TorchVision ResNet-34 weights, NumPy/OpenCV/Pillow, the 197-flight AqUavplant dataset, and a 16 GB CUDA GPU (Tesla T4) with ~10 GB disk storage.
7. **Q:** *Is there a demand for the produce?*  
   **A:** Yes. Freshwater agencies and researchers need low-cost, automated RGB-drone weed monitoring to replace slow manual surveys and expensive multispectral UAV rigs.
8. **Q:** *Is identification of stakeholders is done properly?*  
   **A:** Yes. Stakeholders are ML Pipeline Developers (Team G13), Academic Guide & Examiners (SCOE/SPPU), and End Users (aquatic ecologists and watershed survey teams).
9. **Q:** *Whether all requirements are captured and documented in line with scope?*  
   **A:** Yes. Requirements in SRS Sections 3–5 capture Stage I implemented modules (`FR-1`..`FR-3`) and Stage II designed modules (`FR-4`..`FR-5`) with explicit `NORMAL` and `EXCEPTIONAL` flows.
10. **Q:** *Whether all type of analysis classes are identified or not?*  
    **A:** Yes. Boundary classes (`OrthoIngestion`, `OverlayExporter`), Control classes (`SceneSplitter`, `TileFilterCache`, `TrainerPipeline`), and Entity/Model classes (`PICDEncoder`, `GeoWeedFormerV4`, `GeoWeedCriterion`) are defined.
11. **Q:** *Whether the Acceptance criteria is decided are not?*  
    **A:** Yes. Stage I criteria: zero scene leakage, valid `5,824/1,293` mmap shapes, finite `ExG` + 4-ch `conv1` pass; Stage II criteria: `>70%` Canopy Dice (beating `69.22%` DeepLabV3), `<=16 GB` VRAM, `<3.5 s` 4K stitching.

---

### 6.4 Project Review-IV (Semester-I) — *Page 22 (17 Questions)*
*Topic: Design*

1. **Q:** *Are requirement reflected in the system architecture?*  
   **A:** Yes. Each `FR-1`..`FR-5` maps directly to a dedicated architectural stage: Scene Partitioner, `672×672` Tiler/mmap Cache, PICD `ExG` Adapter, Stride-4 FPN + Dual Heads, and 2D Hann Stitcher.
2. **Q:** *Does the design support both project (product) and project goals?*  
   **A:** Yes. It fulfills product goals (native `0.04 cm/px` accuracy, glare rejection, seam-free 4K maps) and academic goals (reproducible modular design, Stage I 30% prototype, research publication).
3. **Q:** *Does the design address all the issues form the requirement?*  
   **A:** Yes. `672×672` stride-32 alignment stops small-frond erasure, `ExG` counters green water reflections, canopy gating suppresses `79.28%` water skew, and Stride-4 Lovász + `mmap` respects 16 GB VRAM.
4. **Q:** *Is effective modularity achieved and modules are functionally independent?*  
   **A:** Yes. Data ingestion/tiling, `ExG` feature augmentation, FPN backbone, dual-head simplex gating, compound loss, and Hann reconstruction are decoupled modules with clean tensor interfaces.
5. **Q:** *Are structural diagrams (class, Object, etc) are well defined?*  
   **A:** Yes. The Class diagram and Object/Component views specify exact attributes, tensor dimensions (`4×672×672`, `256×168×168`), and method signatures (`forward`, `renormalize_simplex`, `hann_blend`).
6. **Q:** *Are all class associations clearly defined and understood?(Is it cleat which classes provide which services)?*  
   **A:** Yes. Association, dependency, and composition links clearly show `ContiguousTensorDataset` supplying tiles to `GeoWeedFormerV4`, which delegates to `ResNet34FPN`, `CanopyHead`, and `SpeciesHead`.
7. **Q:** *Are the classes in the class diagram clear? (What they represent in the architecture design document?)*  
   **A:** Yes. Every class maps 1:1 to a concrete architecture component (`TilePreprocessor`, `PICDModule`, `Stride4FPN`, `CanopyGatedHead`, `CompoundLoss`, `HannStitcher`) and its PyTorch role.
8. **Q:** *Is inheritance appropriately used?*  
   **A:** Yes. Neural modules inherit from `torch.nn.Module` (`GeoWeedFormerV4`, `CanopyHead`, `SpeciesHead`, `GeoWeedCriterion`) and dataset loaders inherit from `torch.utils.data.Dataset`.
9. **Q:** *Are the multiplicities in the use case diagram depicted in the class diagram?*  
   **A:** Yes. One `Orthomosaic` (`1`) composes `1..*` `TileCrop` instances, one `GeoWeedFormerV4` (`1`) owns `1` `CanopyHead` and `1` `SpeciesHead`, matching use-case cardinalities.
10. **Q:** *Are all objects used in sequence diagram?*  
    **A:** Yes. All core runtime objects (`Operator`, `SceneSplitter`, `MmapCache`, `PICDModule`, `GeoWeedFormerV4`, `GeoWeedCriterion`, `HannStitcher`) participate in exact chronological lifelines.
11. **Q:** *Are the symbols used in all diagrams corresponding to UML standards?*  
    **A:** Yes. All diagrams use standard UML 2.x notation: stick actors, ovals (`<<include>>`/`<<extend>>`), swimlanes/diamonds, `+/-/visibility`, hollow-diamond aggregation, and dashed return arrows.
12. **Q:** *Are behavioral diagrams (use case, sequence, activity, etc.) well defined and understood?*  
    **A:** Yes. Use Case captures user/system goals; Activity models tiling/gating control flow with water-filter guards; Sequence traces tensor shapes and loss/stitching calls step-by-step.
13. **Q:** *Does each case have clearly defined actors and input/ output?*  
    **A:** Yes. Primary actor (`ML Engineer / Ecology Analyst`) supplies `3840×2160` RGB PNGs + config; system outputs validated `mmap` `.pt` archives (Stage I) and 4K overlays/metrics (Stage II).
14. **Q:** *Does the sequence diagram matches with class diagram?*  
    **A:** Yes. Every message call in the Sequence diagram (`slice_tiles()`, `compute_exg()`, `forward()`, `compute_loss()`, `reconstruct_4k()`) matches a declared method in the Class diagram.
15. **Q:** *Is aggregation/ containment (used) clearly defined and understood?*  
    **A:** Yes. `GeoWeedFormerV4` uses composition (filled diamond) for its encoder, FPN, and dual heads, while `TrainerPipeline` aggregates `ContiguousTensorDataset` and `GeoWeedCriterion`.
16. **Q:** *Whether State charts are capturing system’s dynamic behavior correctly or not?*  
    **A:** Yes. The State Transition diagram models `Idle -> Ingesting -> Tiling_Caching -> PICD_Ready [Stage I] -> Training_Epoch -> Validating -> Stitching_4K -> Exported [Stage II]` with error/OOM transitions.
17. **Q:** *Related to procedural thinking whether DFDs and CFDs along with transaction and transformation flow are done correctly or not?*  
    **A:** Yes. Level-0 and Level-1 DFDs model transformation flow (`4K RGB -> Tiles -> ExG Tensor -> Stride-4 FPN -> Renormalized Simplex -> Hann 4K Map`), and CFDs model training/inference control branches.

---

## 5. Page 32 — Contest Participation & Paper Publication Details

### Section A: Participation in Project Competition / Contest
*(Leave blank for Semester I; update in Semester II after Avishkar / Project Competition participation.)*

### Section B: Paper Publication / Presentation / IPR
Fill **Row 1** as follows:

| Sr. No. | Name of Organizer / Venue & Title | Date | Certificates / Prizes won if any |
|---|---|---|---|
| **1.** | **GeoWeed Research Manuscript (Annex D):** *"GeoWeed: Physics-Informed Chlorophyll Decoupling and Canopy-Gated Feature Pyramids for Aerial Aquatic Weed Segmentation"* — Target: IEEE / UoP / International Conference *(Manuscript prepared & submitted for Stage I Annex D)* | `Oct 2026` *(Stage I Submission)* | `Manuscript Submitted (Review Pending — Update in Sem II)` |
