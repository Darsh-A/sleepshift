# SleepShift

### Problem Statement
Deep learning models for automated sleep staging are trained almost exclusively on healthy subjects and fail when applied to clinical populations with disrupted sleep. Transfer learning partially recovers performance, but existing work only characterises this recovery at the group level — reporting aggregate metrics without asking whether the model's adaptation is clinically meaningful or consistent across individuals. This project addresses that gap.

### Core Question
When a sleep staging model is fine-tuned from healthy to pathological EEG, does it learn to attend to clinically meaningful EEG features — and does the degree of attention shift correlate with individual patient severity?

### Datasets
- Sleep-EDF Expanded — 197 recordings from healthy subjects, single-channel EEG (Fpz-Cz), expert-labelled 5-class sleep stages. Source domain for pretraining. Publicly available on PhysioNet, preprocessed, trivial to load with MNE.
- ISRUC-Sleep — 100 subjects with suspected sleep disorders including OSA, with polysomnography recordings and clinical metadata including AHI scores. Target domain for transfer. Publicly available, preprocessed subset exists.

### Methods
- Baseline model: TinySleepNet — a lightweight 1D-CNN + LSTM architecture pretrained on Sleep-EDF. Small enough to train on a laptop GPU in under an hour. Well-documented PyTorch implementation exists.
- Transfer learning: Fine-tune on a small subset of ISRUC (20 subjects), evaluate on held-out ISRUC subjects. Compare three conditions: healthy baseline, zero-shot transfer, fine-tuned.
- Interpretability: Apply 1D-GradCAM to extract per-epoch attention maps. Validate that healthy model attends to known EEG features — sleep spindles for N2, slow waves for N3.
- Individual-level analysis (original contribution): Compute per-patient attention shift vectors — the difference in average GradCAM maps before and after fine-tuning. Correlate shift magnitude with AHI severity scores. Cluster shift vectors and map clusters to clinical metadata.

### Expected Results
- Quantitative performance table across three conditions (healthy / zero-shot / fine-tuned) with per-stage F1 and Cohen's Kappa
- GradCAM heatmaps showing attention on physiologically meaningful vs spurious EEG features
- Correlation between attention shift magnitude and AHI severity
- Cluster analysis revealing whether adaptation patterns correspond to clinical subtypes
