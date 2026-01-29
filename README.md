# Digital Phenotyping Cognitive Library
This repository hosts a standardized collection of cognitive modules (Competencies and Skills) designed to assist AI agents in **Digital Plant Phenotyping**.

The protocols are structured to enable **Human-in-the-Loop** workflows, where the AI handles complex computer vision tasks (adaptive segmentation, semantic calibration) under the scientific supervision of a researcher.

> ⚠️ **Status:** *Active Development / Work in Progress*
> This library is continuously updated. New skills regarding kinematic analysis and multi-sample processing will be released in upcoming versions.

## 🔗 Project Scope & Integration
This library is developed to work in strict synchronization with **The Cognitive Library** available at https://ai-library-jet.vercel.app/.

It strictly adheres to the **Cognitive Coding** methodology and grammar defined by **Alessio Antonini**. The modules provided here are designed to be directly importable into the *Cognitive Library* ecosystem to extend its capabilities into the domain of Plant Science.

## 📂 Repository Structure
- `competencies/`: High-level orchestration roles (e.g., The Phenotyping Manager).
- `skills/`: Atomic procedural protocols (e.g., Adaptive Segmentation, Reference Detection).
- `registry.json`: The manifest file for indexing this library within the federated ecosystem.

## 🔬 Scientific Context
These agents are designed to solve specific challenges in plant morphometry:
1.  **Adaptive Segmentation (Reflexion):** Uses a feedback loop where a VLM evaluates segmentation quality and tunes HSV/Morphological parameters in real-time.
2.  **Semantic Calibration:** Uses visual understanding to locate reference objects (pots, tags) within a numbered grid for robust pixel-to-metric conversion.

## 🗺️ Roadmap
Future updates will include:
- **Kinematic Analysis:** Agents for tracking plant movement (circumnutation) over time series.
- **Field Phenotyping:** Robust protocols for uncontrolled environments (complex backgrounds).
- **Specific Organ Analysis:** High-resolution focusing on leaf venation and fruit petioles.

## 🚀 Usage
To use these agents, import the `registry.json` URL into your instance of **The Cognitive Library**.

## ✍️ Authors

- **Walter Polilli** - *PhD student at University of Teramo and Council for Agricultural Research and Economics*

  *Concept, Protocol Design & Scientific Supervision.*

## 🛠️ Tools & Acknowledgements

- **Generative AI Tools** (Gemini 3) were used to assist in formatting the protocols into the specific schema definition required by the target ecosystem.
- Protocols utilize logic derived from standard Computer Vision libraries (OpenCV, YOLO).
