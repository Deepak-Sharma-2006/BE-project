# GeoWeed Referred Papers Index (Stage I Examination Folder)

**Purpose:** Master index for the mandatory separate physical **Referred Papers File** (`For Exam_2_Signed Project Stage I Report.docx`: *"MAINTAIN SEPARATE FILE OF REFERRED PAPERS AND YOU SHOULD CARRY THE SAME AT THE TIME OF EXAMINATION"*).  
**Source:** All 18 references `[1]`–`[18]` cited in [Geoweed_paper.pdf](file:///d:/BE_Research/Geoweed_paper.pdf), formatted per SCOE [Report Writing Format & Guideline.docx](file:///d:/BE_Project/Report%20Writing%20Format%20%26%20Guideline.docx) citation rules.  
**Minimum Exam Requirement:** Carry printed copies of **at least 10 papers** (prioritize the **12 Core Priority Papers** marked **CORE** below, placing **[5] Istiak et al. (*Sci. Data* 2024)** first as the primary dataset benchmark).

---

## Physical Folder Assembly Checklist
- [ ] Print **all 12 CORE papers** (minimum ≥10 required by SPPU/SCOE guidelines).
- [ ] Insert this index sheet as **Cover Page** of the spiral/stick-file folder with numbered tab dividers (`[1]`–`[18]`).
- [ ] On **[5] Istiak et al. (2024)**, highlight Table/Metrics showing `512×512` resizing (`0.04 cm/px` native GSD), `79.28%` open water, and `69.22%` / `42.92%` DeepLabV3 baselines.
- [ ] On **[6] Wang et al. (2020)**, **[8] Lin et al. (2017)**, **[12] Berman et al. (2018)**, and **[13] Lin et al. (2020)**, highlight the `ExG = 2G - R - B`, FPN, Lovász-Softmax, and Focal Loss equations respectively.

---

## Core Priority Papers (Print Set — 12 Papers, Exceeds ≥10 Minimum)

### [5] Primary Dataset & Baseline Benchmark — **CORE #1 (MANDATORY)**
> M. A. Istiak, R. H. Khan, J. H. Rony, M. M. M. Syeed, M. Ashrafuzzaman, M. R. Karim, M. S. Hossain, and M. F. Uddin, "AqUavplant Dataset: A High-Resolution Aquatic Plant Classification and Segmentation Image Dataset Using UAV," *Scientific Data*, vol. 11, Art. no. 1411, Dec. 2024, doi: 10.1038/s41597-024-04155-6.
- **Relevance:** Provides the 197-flight `3840×2160` (`0.04 cm/px` GSD) aquatic macrophyte benchmark with `79.28%` open-water skew used across GeoWeed. Documents the `512×512` baseline ceiling (`69.22%` Canopy Dice / `42.92%` stratified mIoU / `31.21%` cross-location mIoU) that GeoWeed overcomes.

### [6] Physics-Informed Chlorophyll Prior (`ExG`) — **CORE #2**
> A. Wang, Y. Xu, X. Wei, and B. Cui, "Semantic Segmentation of Crop and Weed Using an Encoder-Decoder Network and Image Enhancement Method Under Uncontrolled Outdoor Illumination," *IEEE Access*, vol. 8, pp. 81724–81734, May 2020.
- **Relevance:** Establishes the Excess Green index (`ExG = 2G - R - B`) for separating green chlorophyll reflectance near 550 nm under shifting outdoor illumination. Directly motivates GeoWeed's Stage-2 Physics-Informed Chlorophyll Decoupling (`ExG = 2Ĝ - R̂ - B̂`) 4th input channel.

### [8] Multi-Scale Feature Pyramid Architecture (`FPN`) — **CORE #3**
> T.-Y. Lin, P. Dollár, R. Girshick, K. He, B. Hariharan, and S. Belongie, "Feature Pyramid Networks for Object Detection," in *Proc. IEEE Conf. Comput. Vis. Pattern Recognit. (CVPR)*, pp. 2117–2125, 2017.
- **Relevance:** Introduces top-down lateral feature pyramids (`P5`–`P2`) that fuse coarse semantic context with high-resolution shallow maps. Forms the backbone of GeoWeed's Stride-4 FPN decoder (`F_fused ∈ ℝ^{256×168×168}`) to preserve sub-15-pixel floating fronds.

### [12] Region-Level IoU Loss Surrogate (`Lovász-Softmax`) — **CORE #4**
> M. Berman, A. R. Triki, and M. B. Blaschko, "The Lovász-Softmax Loss: A Tractable Surrogate for the Optimization of the Intersection-Over-Union Measure in Neural Networks," in *Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. (CVPR)*, pp. 4413–4421, 2018.
- **Relevance:** Formulates a smooth Lovász extension for direct Jaccard/IoU optimization on multi-class probability outputs. Applied in GeoWeed's compound loss at Stride 4 (`168×168`) on the canopy-gated simplex to cut sorting memory by 16× within 16 GB VRAM.

### [13] Class-Imbalanced Dense Supervision (`Focal Loss`) — **CORE #5**
> T.-Y. Lin, P. Goyal, R. Girshick, K. He, and P. Dollár, "Focal Loss for Dense Object Detection," *IEEE Trans. Pattern Anal. Mach. Intell.*, vol. 42, no. 2, pp. 318–327, Feb. 2020.
- **Relevance:** Down-weights easy background pixels (open water) via modulating factor `(1 - p_t)^γ` so training focuses on hard, sparse foreground classes. Used in GeoWeed (`γ = 2.0`) to supervise native `672×672` species logits against `79.28%` water skew.

### [14] Residual Encoder Backbone (`ResNet-34`) — **CORE #6**
> K. He, X. Zhang, S. Ren, and J. Sun, "Deep Residual Learning for Image Recognition," in *Proc. IEEE Conf. Comput. Vis. Pattern Recognit. (CVPR)*, pp. 770–778, 2016.
- **Relevance:** Defines identity residual blocks enabling stable ImageNet-pretrained feature extraction across 32× total downsampling (`C2`–`C5`). Provides GeoWeed's ~26.7M-parameter ResNet-34 encoder adapted with a mean-initialized 4-channel `conv1`.

### [11] Foreground-Aware Geospatial Segmentation (`FarSeg++`) — **CORE #7**
> Z. Zheng, Y. Zhong, J. Wang, A. Ma, and L. Zhang, "FarSeg++: Foreground-Aware Relation Network for Geospatial Object Segmentation in High Spatial Resolution Remote Sensing Imagery," *IEEE Trans. Pattern Anal. Mach. Intell.*, vol. 45, no. 12, pp. 15462–15479, Dec. 2023.
- **Relevance:** Highlights how extreme background imbalance in remote sensing requires decoupling foreground awareness from class discrimination. GeoWeed simplifies and hardens this concept by gating at the output probability simplex (`Eqs. 2–4`) rather than latent attention.

### [16] Seamless UAV Orthomosaic Blending — **CORE #8**
> Y. Li, J. Yao, C. Lu, and X. Yuan, "A Seamline Network-Based Approach for UAV Orthomosaic Generation with Minimal Seam Visibility," *IEEE Geosci. Remote Sens. Lett.*, vol. 18, no. 11, pp. 1986–1990, Nov. 2021.
- **Relevance:** Demonstrates gradient/weight tapering across overlapping UAV image tiles to eliminate visible boundary seams. Inspires GeoWeed's separable 2D Hann window (`W(x,y) = sin²(πx/H)sin²(πy/W)`) overlap-add 4K reconstruction without CRF post-processing.

### [4] Small Object Detection & Sub-16px Spatial Loss — **CORE #9**
> G. Cheng, X. Yuan, X. Yao, K. Yan, Q. Zeng, X. Xie, and J. Han, "Towards Large-Scale Small Object Detection: Survey and Benchmarks," *IEEE Trans. Pattern Anal. Mach. Intell.*, vol. 45, no. 11, pp. 13467–13488, Nov. 2023.
- **Relevance:** Quantifies why objects smaller than `16×16` pixels lose boundary fidelity under early CNN downsampling and justifies overlapping tile cropping. Validates GeoWeed's choice of native-GSD `672×672` crops with 50% (`336 px`) overlap.

### [15] Weak & Small Optical Target Survey — **CORE #10**
> W. Han, R. Ding, L. Zhang, and Y. Zhong, "Methods for Small, Weak Object Detection in Optical High-Resolution Remote Sensing Images: A Survey of Advances and Challenges," *IEEE Geosci. Remote Sens. Mag.*, vol. 9, no. 4, pp. 8–34, Dec. 2021.
- **Relevance:** Surveys spatial detail erosion and background clutter in high-resolution aerial optical imagery. Supports GeoWeed's architectural decision to retain `0.04 cm/px` input resolution and fuse features at Stride 4.

### [1] UAV Agricultural Remote Sensing Foundation — **CORE #11**
> C. Zhang, J. M. Kovacs, Y. Chen, and D. Flores-Vargas, "Unmanned Aerial Vehicles in Agriculture: A Review of Perspective of Platform, Control, and Applications," *IEEE Access*, vol. 7, pp. 104597–104615, Aug. 2019.
- **Relevance:** Establishes low-altitude RGB UAV photogrammetry workflows as repeatable, low-cost alternatives to manual field surveys. Grounds GeoWeed's motivation for scalable automated drone monitoring across freshwater basins.

### [2] Aerial Weed Semantic Segmentation (`AgriSegNet`) — **CORE #12**
> T. Anand, S. Sinha, M. Mandal, V. Chamola, and F. R. Yu, "AgriSegNet: Deep Aerial Semantic Segmentation Framework for IoT-Assisted Precision Agriculture," *IEEE Sensors J.*, vol. 21, no. 16, pp. 17581–17590, Aug. 2021.
- **Relevance:** Demonstrates multi-scale aerial encoder-decoder segmentation for crop/weed delineation under compute constraints. Provides a domain benchmark contrasting terrestrial row-crop segmentation with unstructured freshwater mats.

---

## Extended Literature References (Complete 18-Paper Set)

### [3] Dual-Encoder Cross-Scale UAV Attention (`UAVSeg`)
> Z. Wang, Z. You, N. Xu, C. Zhang, and D.-S. Huang, "UAVSeg: Dual-Encoder Cross-Scale Attention Network for UAV Images' Semantic Segmentation," *IEEE Trans. Geosci. Remote Sens.*, vol. 63, Art. no. 3502401, pp. 1–17, 2025.
- **Relevance:** Proposes cross-scale attention for UAV segmentation but incurs heavier transformer/dual-encoder memory cost. Contrasts with GeoWeed's single-backbone ResNet-34 + Stride-4 FPN designed for 16 GB T4 VRAM.

### [7] Saliency & Multispectral UAV Weed Classification
> A. Naveed, W. Muhammad, M. J. Irshad, M. J. Aslam, S. M. Manzoor, T. Kausar, and Y. Lu, "Saliency-Based Semantic Weeds Detection and Classification Using UAV Multispectral Imaging," *IEEE Access*, vol. 11, pp. 11991–12003, Feb. 2023.
- **Relevance:** Explores vegetation spectral separation using multispectral UAV sensors and saliency cues under outdoor lighting. Motivates GeoWeed's RGB-only physics prior (`ExG`) as a zero-hardware substitute while informing Sem-II NIR/Red-Edge future work.

### [9] Boundary-Aware Multiscale Remote Sensing Segmentation
> C. You, L. Jiao, X. Liu, L. Li, F. Liu, W. Ma, and S. Yang, "Boundary-Aware Multiscale Learning Perception for Remote Sensing Image Segmentation," *IEEE Trans. Geosci. Remote Sens.*, vol. 61, Art. no. 5601215, pp. 1–15, 2023.
- **Relevance:** Emphasizes preserving sharp object edges using high-resolution skip pathways in aerial imagery. Supports GeoWeed's Stride-4 (`168×168`) fusion rather than standard Stride-8 or Stride-16 decoder heads.

### [10] Adaptive Frequency Enhancement for Aerial Segmentation
> F. Gao, M. Fu, J. Cao, J. Dong, and Q. Du, "Adaptive Frequency Enhancement Network for Remote Sensing Image Semantic Segmentation," *IEEE Trans. Geosci. Remote Sens.*, vol. 63, Art. no. 5619415, pp. 1–15, 2025.
- **Relevance:** Addresses high-frequency boundary preservation in remote sensing imagery via frequency-domain feature enhancement. Reinforces the importance of preserving fine leaflet edges before convolutional downsampling.

### [17] Flooded Paddy Rice Weed Segmentation (`Kite-Net`)
> G. Ujwal Sai, N. Tejasri, A. Kumar, and P. Rajalakshmi, "Deep Learning Based Overcomplete Representations for Paddy Rice Crop and Weed Segmentation," in *Proc. IEEE Int. Geosci. Remote Sens. Symp. (IGARSS)*, pp. 6461–6464, 2022.
- **Relevance:** Examines weed segmentation in flooded paddy fields, bridging dry-land agriculture and shallow aquatic scenes. Highlights how structured crop rows in paddies differ from unstructured open-water macrophyte clusters in AqUavplant.

### [18] Multispectral & Multitemporal UAV Weed Dataset (`WeedsGalore`)
> E. Celikkan, T. Kunzmann, Y. Yeskaliyev, S. Itzerott, N. Klein, and M. Herold, "WeedsGalore: A Multispectral and Multitemporal UAV-Based Dataset for Crop and Weed Segmentation in Agricultural Maize Fields," in *Proc. IEEE/CVF Winter Conf. Appl. Comput. Vis. (WACV)*, pp. 4767–4776, 2025.
- **Relevance:** Provides a recent UAV benchmark combining RGB and multispectral channels in agricultural fields. Contrasts terrestrial maize canopies against AqUavplant's specular water reflections and irregular natural shorelines.
