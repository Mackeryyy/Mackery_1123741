# Industrial Anomaly Detection Using PatchCore

<p align="center">
  <em>Final Project – Pattern Recognition</em>
</p>

<p align="center">
  **Student:** Mackery | **Student ID:** 1123741  
  **Model:** PatchCore
</p>

---

## 1. Project Overview

This project develops an industrial visual anomaly detection system using **PatchCore** and the **MVTec AD Bottle dataset**.

The system identifies abnormal bottle images, including broken bottles and contamination, and generates anomaly maps to highlight defective regions.

A **Streamlit web application** provides an interactive interface for image inspection, result visualization, inspection history, and model evaluation.

### Objectives

- Detect defective bottle images.
- Visualize anomaly maps and defect regions.
- Evaluate image-level and pixel-level performance.
- Develop an interactive inspection application.

### Technologies

| Technology | Purpose |
|---|---|
| Python 3.12 | Programming language |
| PyTorch | Deep learning |
| Anomalib 2.7.1 | Anomaly detection framework |
| PatchCore | Detection method |
| Streamlit | Web application |
| NumPy, Pandas | Data processing |
| Matplotlib | Visualization |

---

## 2. Dataset

This project uses the **Bottle category** of the MVTec Anomaly Detection (MVTec AD) dataset.

- Training images: 209 normal bottles
- Testing images: 83 images
- Defect categories: Broken Large, Broken Small, and Contamination

### Testing Data Distribution

| Category | Images |
|---|---:|
| Good | 20 |
| Broken Large | 20 |
| Broken Small | 22 |
| Contamination | 21 |
| **Total** | **83** |

### Dataset Samples

<table align="center">
  <tr>
    <td align="center">
      <img src="good.png" width="120" alt="Normal bottle"/>
      <br/>**Good**
    </td>
    <td align="center">
      <img src="contamination_1.png" width="120" alt="Contamination"/>
      <br/>**Contamination**
    </td>
    <td align="center">
      <img src="broken_small.png" width="120" alt="Broken small"/>
      <br/>**Broken Small**
    </td>
    <td align="center">
      <img src="broken_large_1.png" width="120" alt="Broken large"/>
      <br/>**Broken Large**
    </td>
  </tr>
</table>

**Dataset source:** [MVTec AD Official Website](https://www.mvtec.com/company/research/datasets/mvtec-ad)

The dataset is not included in this repository. Download it separately and follow its terms of use.

---

## 3. Methodology

PatchCore is a memory-bank-based anomaly detection method. It learns normal visual patterns from training images and identifies unusual patterns in test images.

### Detection Workflow

1. **Feature Extraction:** A pretrained Wide ResNet-50-2 extracts features from Layer 2 and Layer 3.
2. **Memory Bank Construction:** Normal image features are stored using coreset sampling.
3. **Feature Comparison:** Test features are compared with normal features using nearest-neighbor search.
4. **Anomaly Detection:** Larger feature distances indicate potentially abnormal patterns.
5. **Anomaly Localization:** Anomaly maps highlight potentially defective regions.

### Model Configuration

| Parameter | Value |
|---|---|
| Model | PatchCore |
| Backbone | Wide ResNet-50-2 |
| Feature Layers | Layer 2 and Layer 3 |
| Pretrained Weights | True |
| Number of Neighbors | 6 |
| Coreset Sampling Ratio | 0.1 |
| Precision | Float32 |
| Hardware | CPU |

PatchCore is implemented through the Anomalib framework. The configuration above represents the settings used in this project.

---

## 4. Project Structure

```text
Mackery_1123741/
│
├── app.py
├── train.py
├── detailed_evaluation.py
├── evaluate_dataset.py
├── inspect_dataset.py
├── training_size_experiment.py
├── threshold_analysis.py
├── compare_threshold_masks.py
├── smoothing_analysis.py
│
├── website_screenshots/
│   ├── Image Inspection/
│   ├── Inspection History/
│   ├── Model Evaluation/
│   ├── Overview/
│   └── Training Data Experiment/
│
├── good.png
├── contamination_1.png
├── broken_small.png
├── broken_large_1.png
│
├── requirements.txt
├── .gitignore
└── README.md
```

### Main Files

| File | Description |
|---|---|
| `app.py` | Streamlit application for image inspection and visualization. |
| `train.py` | Configures and runs PatchCore using Anomalib. |
| `detailed_evaluation.py` | Evaluates image-level classification performance. |
| `evaluate_dataset.py` | Runs the Anomalib evaluation pipeline. |
| `inspect_dataset.py` | Checks dataset organization. |
| `training_size_experiment.py` | Compares different training dataset sizes. |
| `threshold_analysis.py` | Investigates anomaly threshold selection. |
| `compare_threshold_masks.py` | Compares predicted defect masks. |
| `smoothing_analysis.py` | Evaluates the effect of smoothing. |

---

## 5. Installation and Usage

### Requirements

- Python 3.12
- CPU-compatible PyTorch
- Dependencies listed in `requirements.txt`

### Step 1. Clone the Repository

```bash
git clone https://github.com/Mackeryyy/Mackery_1123741.git
cd Mackery_1123741
```

### Step 2. Create a Virtual Environment

```bash
python -m venv anomaly_env
```

Activate it using Windows PowerShell:

```powershell
.\anomaly_env\Scripts\Activate.ps1
```

### Step 3. Install Dependencies

```bash
pip install -r requirements.txt
```

Install a compatible CPU version of PyTorch if it is not installed automatically. Refer to the [official PyTorch installation guide](https://pytorch.org/get-started/locally/).

### Step 4. Prepare the Dataset

Download MVTec AD and place the Bottle category in this structure:

```text
datasets/
└── MVTecAD/
    └── bottle/
        ├── train/
        ├── test/
        └── ground_truth/
```

### Step 5. Train the Model

```bash
python train.py
```

The trained model checkpoint and related outputs are saved in the `results/` directory.

### Step 6. Run Evaluation

```bash
python detailed_evaluation.py
python training_size_experiment.py
python threshold_analysis.py
python smoothing_analysis.py
```

Some application evaluation pages depend on the generated experiment outputs.

### Step 7. Launch the Web Application

```bash
python -m streamlit run app.py
```

Open the application:

[**http://localhost:8501**](http://localhost:8501)

Press `Ctrl + C` in the terminal to stop the application.

---

## 6. Experimental Results and Web Application

The Streamlit application provides an interactive interface for bottle inspection, anomaly visualization, inspection history, and model evaluation.

### 6.1 Image Inspection

Users can upload multiple bottle images and view anomaly maps, heatmaps, predicted defect masks, and final detection results.

<p align="center">
  <img src="website_screenshots/Image%20Inspection/image_inspection.png" width="90%" alt="Image inspection interface"/>
</p>

### 6.2 Anomaly Detection Example

The following example demonstrates how PatchCore identifies an abnormal bottle and highlights the suspected defect region.

<p align="center">
  <img src="website_screenshots/Image%20Inspection/test_3.png" width="90%" alt="Anomaly detection example"/>
</p>

### 6.3 Inspection History

The application records previous inspections and allows users to review inspection results.

<p align="center">
  <img src="website_screenshots/Inspection%20History/inspection_history.png" width="90%" alt="Inspection history"/>
</p>

### 6.4 Image-Level Evaluation

The custom evaluation correctly classified all 83 test images.

| Metric | Result |
|---|---:|
| Test Images | 83 |
| Accuracy | 100% |
| Precision | 100% |
| Recall | 100% |
| F1-Score | 100% |

<p align="center">
  <img src="website_screenshots/Model%20Evaluation/Confusion%20Matrix.png" width="75%" alt="Image-level confusion matrix"/>
</p>

### 6.5 Pixel-Level Evaluation

Pixel-level evaluation measures how closely predicted defect regions match the ground-truth masks.

| Metric | Result |
|---|---:|
| Pixel AUROC | 0.9855 |
| Pixel F1-Score | 0.7259 |

<p align="center">
  <img src="website_screenshots/Model%20Evaluation/pixel_level_evaluation.png" width="90%" alt="Pixel-level evaluation results"/>
</p>

### 6.6 Training Data Size Experiment

Four independent models were evaluated using different amounts of normal training data.

| Training Data | Images | Image AUROC | Pixel AUROC |
|---|---:|---:|---:|
| 25% | 52 | 1.0000 | 0.985515 |
| 50% | 104 | 1.0000 | 0.985555 |
| 75% | 157 | 1.0000 | 0.985447 |
| 100% | 209 | 1.0000 | 0.985450 |

The results show similar performance across all four training sizes. The 50% experiment achieved a slightly higher pixel AUROC, but the difference was very small.

*Note: These are results from the custom evaluation pipeline. They should not be confused with the separate Anomalib evaluation metrics.*

---

## 7. Conclusion and Limitations

This project demonstrates how PatchCore can be used for industrial visual anomaly detection on the MVTec AD Bottle dataset.

The custom evaluation achieved 100% image-level classification accuracy on the 83 test images. Pixel-level evaluation achieved a pixel AUROC of 0.9855 and a pixel F1-score of 0.7259.

### Limitations

- Only the Bottle category was evaluated.
- Model execution was performed on CPU.
- Defect localization can be improved.
- Performance in other real industrial environments has not been tested.

### Future Improvements

- Test additional MVTec AD categories.
- Improve defect localization.
- Use a separate validation dataset for threshold selection.
- Compare PatchCore with other anomaly detection methods.
- Explore GPU acceleration.

---

## 8. References and Acknowledgement

### References

1. Roth, K. et al. (2022). *Towards Total Recall in Industrial Anomaly Detection*. CVPR. [Research Paper](https://openaccess.thecvf.com/content/CVPR2022/html/Roth_Towards_Total_Recall_in_Industrial_Anomaly_Detection_CVPR_2022_paper.html)
2. Bergmann, P. et al. (2019). *MVTec AD – A Comprehensive Real-World Dataset for Unsupervised Anomaly Detection*. CVPR. [Research Paper](https://openaccess.thecvf.com/content_CVPR_2019/html/Bergmann_MVTec_AD_--_A_Comprehensive_Real-World_Dataset_for_Unsupervised_Anomaly_CVPR_2019_paper.html)
3. [Anomalib GitHub Repository](https://github.com/open-edge-platform/anomalib)
4. [Streamlit Documentation](https://docs.streamlit.io/)

### AI Tools Acknowledgement

ChatGPT (OpenAI) was used as a supporting tool for understanding technical concepts, debugging code, interpreting evaluation metrics, and improving project documentation.

The student reviewed the implementation, conducted the experiments, and verified the reported results.

### Usage and Copyright

This project was developed for academic purposes. PatchCore, Anomalib, and MVTec AD are acknowledged as the work and resources of their respective authors and providers. Please refer to their original publications, repositories, licenses, and dataset terms for usage conditions.
