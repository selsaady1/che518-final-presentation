# Chiplet Packaging — Final Presentation

> AI-accelerated signal integrity analysis for chiplet-based semiconductor packaging

![Signal integrity (SI) analysis](https://img.shields.io/badge/Signal_integrity_%28SI%29_analysis-0a7?style=flat-square) ![Electromagnetic (EM) simulation](https://img.shields.io/badge/Electromagnetic_%28EM%29_simulation-0a7?style=flat-square) ![Machine learning surrogate models (neural networks, Gaussian processes)](https://img.shields.io/badge/Machine_learning_surrogate_models_%28neural_networks%2C_Gaussian_processes%29-0a7?style=flat-square) ![Design of Experiments (DOE)](https://img.shields.io/badge/Design_of_Experiments_%28DOE%29-0a7?style=flat-square) ![UCIe chiplet interconnect standard](https://img.shields.io/badge/UCIe_chiplet_interconnect_standard-0a7?style=flat-square) ![EDA tooling concepts (Cadence, Synopsys, Ansys, Siemens, Keysight)](https://img.shields.io/badge/EDA_tooling_concepts_%28Cadence%2C_Synopsys%2C_Ansys%2C_Siemens%2C_Keysight%29-0a7?style=flat-square) 

![Chiplet Packaging — Final Presentation](images/fig1.png)

### 🌐 Live project page → **https://selsaady1.github.io/che518-final-presentation/**

## Overview
A final presentation for CHE 518 (Fundamentals of Semiconductor Packaging) proposing a machine-learning-accelerated workflow for signal integrity (SI) analysis in chiplet-based advanced packages. It surveys the SI challenges of chiplet architectures (frequency-dependent loss, crosstalk, reflections, TSV/interposer effects, power-delivery noise) and proposes training ML surrogate models on full electromagnetic (EM) simulation data to predict SI metrics far faster than full EM solves. The deliverable is a 15-slide technical presentation including a UCIe channel case study.

**Highlight:** ML surrogate models claimed 100-1000x speedup per evaluation vs full EM simulation

**Highlight:** ML surrogate models claimed 100-1000x speedup per evaluation vs full EM simulation

## Key Achievements
- Designed a four-stage AI-accelerated SI workflow: design-space definition, DOE-based intelligent sampling, ML surrogate training/validation, and rapid optimization with targeted EM verification
- Compared three modeling approaches (full EM, traditional RC extraction, and ML surrogate models) with their accuracy, capacity, and runtime trade-offs, recommending a hybrid ML-plus-EM strategy
- Presented a worked UCIe 24 GT/s die-to-die channel case study: 50 design variants sampled, full 3D EM run, neural network trained to 94% validation accuracy, then 10,000 candidates evaluated in 5 minutes
- Documented technical and adoption challenges (data scarcity/cold-start, ML generalization limits, EDA toolchain integration, standardization gaps) and outlined future directions including on-device LLM design interfaces and SI-PI-thermal co-optimization

## Approach
The work frames signal integrity as the key bottleneck in chiplet packaging and argues that ML surrogate models, trained on validated EM simulation data, can predict VTF loss, crosstalk, and eye diagrams in seconds rather than days. Design of Experiments (Latin hypercube, orthogonal arrays, adaptive sampling) is used to sample the parameter space efficiently, neural networks and Gaussian processes serve as surrogates, and full EM simulation is reserved for validating optimized designs. The presentation is grounded in cited industry sources (SemiEngineering, Keysight, UCIe Consortium, Open Compute Project).

## Tools & Technologies
- Signal integrity (SI) analysis
- Electromagnetic (EM) simulation
- Machine learning surrogate models (neural networks, Gaussian processes)
- Design of Experiments (DOE)
- UCIe chiplet interconnect standard
- EDA tooling concepts (Cadence, Synopsys, Ansys, Siemens, Keysight)

## Gallery
![figure](images/fig2.png)
![figure](images/fig3.png)
![figure](images/fig4.png)
![figure](images/fig5.png)

## Repository Structure
```
.gitignore
.nojekyll
LICENSE
README.md
docs/CHE518_Final_Presentation_Elsaady.pdf
images/fig1.png
images/fig2.png
images/fig3.png
images/fig4.png
images/fig5.png
images/fig6.png
images/preview.png
index.html
```

## Results
In the presented UCIe channel case study, the ML-optimized design reportedly improved eye height to 48 mV vs a 40 mV target (+20% margin), cut crosstalk ~40%, and reached 25 ps timing margin vs a 20 ps target, with the ML surrogate hitting 94% validation accuracy and 50-100x faster design speed; see docs/CHE518_Final_Presentation_Elsaady.pdf for the full deliverable.

## Deliverable
See [`docs/CHE518_Final_Presentation_Elsaady.pdf`](docs/CHE518_Final_Presentation_Elsaady.pdf).

## License
MIT — see [`LICENSE`](LICENSE).

---
_Part of [Saif Elsaady's engineering portfolio](https://selsaady1.github.io/portfolio/). Deliverables only — routine homework/quizzes/exams excluded._