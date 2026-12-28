<div align="center">

# 🛢️ PetroARX

### AI-Assisted Petrophysical Analysis & Well Log Interpretation Platform

**An Integrated Python-Based Platform for Petrophysics, Formation Evaluation, Well Log Visualization, and Subsurface Analytics.**

<br>

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![PyQt](https://img.shields.io/badge/GUI-PyQt-green)
![Petrophysics](https://img.shields.io/badge/Domain-Petrophysics-orange)
![Machine Learning](https://img.shields.io/badge/AI-Machine%20Learning-purple)
![Status](https://img.shields.io/badge/Status-Under%20Development-yellow)
![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Windows-lightgrey)

<br>

**Developed by [Md Ashraf](https://github.com/Ashraf-ISM)**

[GitHub Repository](https://github.com/Ashraf-ISM/PetroARX) · [Portfolio](https://ash-geophysics.netlify.app/)

</div>

---

## 📌 Overview

**PetroARX** is a Python-based desktop application for petrophysical analysis and well-log interpretation. It integrates well-log data management, quality control, formation evaluation, and interactive visualization within a unified graphical interface.

The platform aims to simplify subsurface workflows by combining conventional petrophysical calculations with data visualization and emerging machine-learning capabilities, providing a practical environment for well-log analysis and reservoir characterization.

### 🎯 Project Objectives

- Develop an integrated desktop environment for well-log analysis.
- Automate conventional petrophysical calculations.
- Improve well-log quality control and visualization.
- Facilitate reservoir characterization through formation evaluation.
- Integrate machine learning into petrophysical interpretation workflows.
- Explore missing-log prediction and data-driven subsurface analytics.
- Provide an extensible architecture for future geoscience applications.

---

## ✨ Key Features

### 📂 1. Well Log Data Management
- Import LAS, DLIS, CSV, and Excel datasets.
- Manage well logs, curves, and metadata.

### 🔍 2. Well Log Quality Control
- Inspect and visualize well-log data.
- Identify missing or invalid measurements.
- Perform data quality and consistency checks.

### 🧪 3. Formation Evaluation
- Volume of Shale (Vsh)
- Effective Porosity (PHIE)
- Water Saturation (Sw)
- Net-to-Gross (NTG)
- Net Pay and Reservoir Flagging

### 📊 4. Well Log Visualization
- Interactive multi-track and multi-curve plots.
- Depth-based log visualization.
- Petrophysical parameter visualization.

### 📈 5. Crossplot Analysis
- Interactive crossplots of well-log curves.
- Explore relationships between petrophysical parameters.
- Support reservoir characterization.

### 🤖 6. AI & Machine Learning
- Dedicated environment for machine-learning integration.
- Electrofacies classification and missing-log prediction are planned features.

### 🪨 7. 3D Well Visualization
- Three-dimensional visualization through the `Well_3d` module.

### 🧰 8. Additional Modules
- Geomechanics
- ML-based Quality Control
- Facies Classification
- Borehole Image Analysis

---

## 🏗️ Project Architecture

PetroARX follows a modular organization to separate application functionality, computational workflows, visualization, and analytical components.

### Repository Structure

```text
PetroARX/
│
├── Facies_classifications/
│
├── Well_3d/
│
├── ai_analytics/
│
├── app/
│
├── assets/
│
├── borehole_image/
│
├── calculations/
│
├── controllers/
│
├── core/
│
├── data/
│
├── extra/
│
├── geomechanics/
│
├── images/
│
├── ml_qc/
│
├── plotting/
│
├── projects/
│
├── README.md
│
└── requirements.txt
```

*The structure above represents the major directories in the existing project. Individual modules may evolve as development progresses.*

### Architectural Components

| Component | Responsibility |
|---|---|
| `app/` | Main application interface and GUI components. |
| `core/` | Core application functionality. |
| `controllers/` | Application control and interaction logic. |
| `data/` | Well-log data handling and management. |
| `calculations/` | Petrophysical and subsurface calculations. |
| `plotting/` | Data visualization and plotting workflows. |
| `ai_analytics/` | Machine-learning-assisted analytical workflows. |
| `ml_qc/` | Machine-learning-related quality control. |
| `Facies_classifications/` | Facies classification workflows. |
| `Well_3d/` | Three-dimensional well visualization. |
| `geomechanics/` | Geomechanical analysis components. |
| `borehole_image/` | Borehole image-related functionality. |
| `projects/` | Project-related resources and workflows. |
| `assets/` | Application resources and assets. |
| `images/` | Image resources. |

---

## ⚙️ Technology Stack

PetroARX is developed primarily using Python and its scientific computing ecosystem.

| Technology | Application |
|---|---|
| Python | Core programming language |
| PyQt | Desktop graphical user interface |
| Qt Designer | GUI design |
| NumPy | Numerical computation |
| Pandas | Data manipulation |
| LASIO | LAS well-log file handling |
| Plotly | Interactive visualization |
| Matplotlib | Scientific plotting |
| Scikit-learn | Machine learning workflows |

Additional libraries may be used by individual modules.

---

## 🚀 Installation

### Prerequisites

- Python 3.x
- Git
- pip
- A compatible desktop environment

### 1. Clone the Repository

```bash
git clone https://github.com/Ashraf-ISM/PetroARX.git
```

### 2. Navigate to the Project Directory

```bash
cd PetroARX
```

### 3. Create a Virtual Environment

```bash
python -m venv petroarx-env
```

Activate the environment.

**Linux:**

```bash
source petroarx-env/bin/activate
```

**Windows:**

```bash
petroarx-env\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Launch the Application

The application entry point and launch command will be documented here after the startup configuration is finalized.

---

## 🔬 Typical Petrophysical Workflow

PetroARX is designed around a structured well-log interpretation workflow.

```text
          WELL LOG DATA
                │
                ▼
        DATA IMPORT & LOADING
                │
                ▼
        DATA QUALITY CONTROL
                │
                ▼
       LOG VISUALIZATION
                │
                ▼
        FORMATION EVALUATION
                │
          ┌─────┴─────┐
          ▼           ▼
      VOLUME OF    POROSITY
       SHALE       ANALYSIS
          │           │
          └─────┬─────┘
                │
                ▼
       WATER SATURATION
                │
                ▼
         NET PAY ANALYSIS
                │
                ▼
      RESERVOIR CHARACTERIZATION
                │
                ▼
       AI / ML ANALYTICS
                │
                ▼
        INTERPRETATION
```

This workflow represents the intended integrated interpretation process. Individual modules can also be used independently.


---

## 👨‍💻 Developer

**Md Ashraf**

M.Sc. (Tech.) Applied Geophysics  
Indian Institute of Technology (ISM), Dhanbad

**Connect:**

- GitHub: [Ashraf-ISM](https://github.com/Ashraf-ISM)
- Portfolio: [ash-geophysics.netlify.app](https://ash-geophysics.netlify.app/)
- LinkedIn: [Connect with me](https://www.linkedin.com/)
---

## ⭐ Support the Project

If you find PetroARX interesting or useful for your geoscience work, consider giving the repository a star ⭐.

Feedback, suggestions, and technical discussions are always appreciated.

---

<div align="center">

### PetroARX

**Bridging Petrophysics, Computational Geoscience & Artificial Intelligence.**

*Building smarter workflows for subsurface interpretation.*

</div>
